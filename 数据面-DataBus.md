# DataBus · 文件系统数据面

> 实现：`core/storage-redirect-databus/.../DataBus.kt` + `DataBusProtocol.kt`。
> 根目录 `BUS_ROOT = /data/local/tmp/cleaner/bus`（物理布局归 DataBus 持有，见 [[架构总览]]）。
> 设计原则：控制面 Binder 只做注册/刷新/诊断兜底；一切高频、可轮询、可恢复的数据走文件。
> `DataBusProtocol` 承载协议命名/校验白名单/数据模型/健康口径/事件格式，不持有传输实现。

## 1. 目录布局

```text
/data/local/tmp/cleaner/bus/
├── snapshots/        # 快照（JSON，0644）
├── signals/          # 信号（空文件，0666，用于无内容通知）
├── events/
│   ├── filesystem/   # 文件系统事件队列
│   ├── filesystem.quarantine/ # 毒丸隔离证据
│   ├── redirect_notice/ # 重定向提示队列
│   ├── redirect_notice.quarantine/ # 毒丸隔离证据
│   └── consumed/     # 已消费归档（审计用，不可回放）
├── leases/
│   └── query_sessions/ # query 会话短期 lease
├── cursors/          # 各消费者游标 + *.attempts/ 重试计数 + media_provider_recovery.json 恢复总账
├── counters/         # 事件序号持久化分配
└── tmp/              # 原子写暂存
```

目录权限 0755 / 01777，数据文件默认 0644，仅 signal 保留 0666。

## 2. 快照（snapshots/）

| 文件 | 内容 | 生产者 | 消费者 |
| --- | --- | --- | --- |
| `redirect_policy.json` | 路由投影：MAP + PRESERVE 有序规则 | `SnapshotPublisher` | VFS、Hook（`HookPolicyCache`）、UI |
| `read_only.json` | 访问投影：只读 + 禁止访问 | `SnapshotPublisher` | FUSE Java 门、UI |
| `configured_mount_points.json` | Native 专用：`points + generation + publisherEpoch + redirectRevision`，native 只消费 points+generation | `SnapshotPublisher` | `HookPolicyCache` → `FuseNativePolicyAdapter.commitPolicy` |
| `platform_capabilities.json` | 三层能力快照：`fuseJniLoadMode`、`supportedNativeHookMode`、MediaProvider API 形态 | `PlatformCapabilitiesDetector` | Hook 装配门控、UI |
| `orchestrated_status.json` | 五层聚合状态 | `LayerOrchestrator` | UI 健康页、诊断归档 |
| `native_hook_status.json` | Native Hook 状态回传 | Hook 侧 | server 聚合、UI |

读取语义：`HookDataBusBridge` 读快照 + `signals/` 时间戳粗判 + epoch/generation 细判；缺失则 keep 旧值，空数组表示显式清空 native。

## 3. 信号（signals/）

| 文件 | 含义 |
| --- | --- |
| `redirect_policy_changed` | 路由快照已更新 |
| `read_only_changed` | 访问快照已更新 |
| `configured_mount_points_changed` | mount points 已更新 |
| `platform_capabilities_changed` | 平台能力已更新 |
| `native_hook_status_changed` | native 状态回传 |
| `filesystem_events_changed` | 文件事件有新增 |
| `redirect_notice_events_changed` | 重定向提示有新增 |
| `query_session_leases_changed` | query 会话 lease 有新增 |

## 4. 事件（events/）与消费

- 文件名格式：`{20位序号}-{…}-{…}-{hex}.json`，序号经 `counters/` 持久化分配。
- `filesystem/`：`FuseJavaGate` 分发的文件操作事件 → `FileSystemEventConsumer` 消费 → 文件系统记录（见 [[规则配置]]）。
- `redirect_notice/`：`InsertHooker` 等产生的重定向提示 → `RedirectNoticeConsumer` → 通知/UI。
- `consumed/`：已消费归档；`cursors/` 保存各消费者游标，支持断点续消费。

## 4.1 消费推进协议（at-least-once，以游标可信可读为前提）

观察者副作用完成 → 归档或隔离完成 → 游标原子写成功 → 才允许越过该事件。任一步失败即不前移游标：

- 毒丸（不可解析）：隔离证据 + 推进游标跳过；隔离或提交失败则立即中止本轮，不越过坏事件。
- 瞬时故障（基础设施）：保留游标，下轮重放；`*.attempts/` 记录重试计数，成功/跳过终态在游标提交成功后清除计数（清除失败不回退游标），孤儿计数由 GC 回收（计数对应事件已不在队列则删）。

## 4.2 有界保留与游标三态

源事件保留期 30min、隔离证据 24h，消费侧 5min 节流清理（失败 30s 重试，不阻断消费）：

- 游标三态：`ABSENT`（新队列）、`OK`（可信水位）、`UNREADABLE`（空白/格式非法/枚举失败/越顶）。只有 `OK` 授权删除（`name ≤ cursor` 且超保留期）。
- 越顶异常检测：游标大于队列实际最大文件名判 `UNREADABLE`。这是异常检测，不是真实性证明——范围内假游标仍可通过（设计接受，见 [[常见问题与限制]]）。
- `UNREADABLE` 长期持续时源事件清理删 0（保安全），队列可能增长，由独立游标故障告警覆盖，不得与积压告警混用。
- **保证边界**：游标损坏不承诺完整历史重放；`consumed/` 仅审计取证，不可回放。清理与消费对事件文件的判定是同一套规则（常规文件 + `.json` + 字典序边界）。

## 4.3 模块拆分

`DataBus` 保留公开委托，实现分置：`DataBusPrune`（游标三态 + 保留清理 + 文件判定）、`DataBusEventWriter`（序号分配 + 原子落盘）、`DataBusLease`（短期会话）、`DataBusEventQuarantine`（毒丸隔离 + 重试计数 + 孤儿 GC）、`DataBusRecoveryLedger`（恢复总账原子存取，不解释语义）。低层原语模块内复用。

## 5. Lease（leases/query_sessions/）

`QueryHooker` 记录 query 会话路径 → `QuerySessionCache` → DataBus lease 文件；
`QuerySessionLeaseConsumer` 在 server 侧消费。短期会话语义：只在 cutover/一致性窗口内有效，过期即失效（见 [[MediaProvider钩子]] 与 ADR-0008）。

## 6. 健康检查

`DataBus.checkHealth(repair=true)` 检查：已初始化、目录齐全、权限正常、关键快照（redirect_policy + read_only + configured_mount_points）就绪。
`DiagnosticArchive` 会把 `databus/health.json` 与 snapshots/signals/cursors/events/leases 打包进诊断 zip。

健康口径：`criticalSnapshotsReady` 缺任何一个都算 DataBus 未就绪，UI 会提示缺失的快照名（`databus_missing_snapshots`）。

## 7. 快照写入 / 读取 / 权限规范

- 快照表示当前事实，应含 `schemaVersion / generation / createdAt / publisher / payload`（checksum 可选）。
- 写入：写 tmp 文件 → 写完整内容 → flush/fsync → rename 到目标 → touch 对应 signal。
- 读取：校验 `schemaVersion` + `generation`；失败保留最后一次有效缓存，不因一次坏快照清空内存状态。
- 事件表示历史：不可覆盖、单调 seq、可断点消费、server 重启可补消费、消费者二次校验。
- Signal 只表示"某类事实变化，请重读快照"，不承载完整数据。
- 权限：server/root 是权威快照发布者；MediaProvider 只读必要 snapshots/signals、只写指定 events 队列；
  App UI 不直接篡改 Hook 消费的权威快照；server 消费 Hook 事件时二次校验。
- 三面分离：文件系统总线 = 数据面；Binder = 控制面（启动/注册/授权/即时命令/提示触发/诊断）；
  `LayerOrchestrator` = 生命周期面。三层只共享事实，不互相依赖进程存活。

## 8. 相关代码

- 生产：`runtime/cleaner-server/.../SnapshotPublisher.kt`、`VfsRuntimeConfigStore.kt`、`RuntimeRedirectPolicyFactory.kt`
- 消费（Hook）：`runtime/media-provider-hook/.../HookDataBusBridge.kt`、`HookPolicyCache.kt`、`FuseNativePolicyAdapter.kt`、`QuerySessionCache.java`
- 消费（server）：`runtime/cleaner-server/.../consumer/FileSystemEventConsumer.kt`、`QuerySessionLeaseConsumer.kt`、`RedirectNoticeConsumer.kt`
- 诊断：`runtime/cleaner-server/.../DiagnosticArchive.kt`（`addDataBus`）
