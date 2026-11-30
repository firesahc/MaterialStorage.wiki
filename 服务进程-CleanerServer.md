# Cleaner-Server · Root 服务进程

> 代码：`runtime/cleaner-server/`。它是运行期持续监督对象（见 [[诊断监督]] 铁律），承担 VFS 挂载、快照发布、事件消费、状态聚合、Binder 控制面。

## 1. 启动链

```text
App → Shell.cmd(Starter.command) → start.sh → starter (ELF)
  → execvp app_process → CleanerServerLoader.main()
    → loadLibrary(android/compiler_rt/jnigraphics/storage)
    → CleanerServer() → onStorageManagerServiceReady()
      → LayerOrchestrator.initialize()
      → ObserverManager.startAllObservers()
      → SnapshotPublisher.publishAll()
      → DataBus consumers / status scheduler
      → BinderSender.register() → sendBinderToManger()
```

- `Starter.kt` 把 APK 内 `lib/<abi>/libstarter.so` 还原为 `files/starter`（+x），写 `start.sh: exec starter --apk=<当前sourceDir>`，并断言脚本指向当前 APK（覆盖安装不刷新会显式失败，属预期保护）。
- `CleanerServer()` 先等 `activity/package/user/app_ops/mount` 系统服务就绪，再以 user 0 的包 Context 初始化 `SecurityHelper`、`ServicePreferences`（DeviceProtectedStorage，支持 DirectBoot）。
- `onDestroy()` 依次发布 stopped 快照、刷新 Hook 停止策略、关闭 VFS、停止全部 Observer。

## 2. 核心类

| 类 | 职责 |
| --- | --- |
| `CleanerServer.java` | Root 进程入口（ContextWrapper），组装 service/callback/orchestrator/VFS/notice |
| `CleanerServerLoader` | `app_process` 启动类 |
| `LayerOrchestrator.kt` | 运行层总编排：初始化、状态聚合、native 健康检查 |
| `VfsLayerController.kt` | VFS 层控制：存储挂载/卸载事件处理 |
| `SnapshotPublisher.kt` | 快照发布：redirect_policy / read_only / mount_points / capabilities / status |
| `VfsRuntimeConfigStore.kt`、`RuntimeRedirectPolicyFactory.kt` | 运行时策略工厂：配置 → 投影 → 快照 |
| `PlatformCapabilitiesDetector.kt` | 推导 `fuseJniLoadMode` / `supportedNativeHookMode` / MediaProvider API 形态 |
| `orchestrator/*LayerReporter` | VFS / Hook / FUSE / DataBus / 控制面五层 reporter + `RuntimeStatusAggregator` |
| `orchestrator/MediaProviderRecoveryStrategy.kt` + `MediaProviderRecoveryPolicy.kt` + `PreStopScanPolicy.kt` | MediaProvider 恢复：探测优先 + 预先记账熔断（见 §6） |
| `DiagnosticCommandRunner.kt` | 诊断单命令执行：有界截断 + 管道排空 + 超时收尾（`DiagnosticArchive` 只做归档组装） |
| `hookbridge/MediaProviderHookGateway.kt`、`CleanerHooksClient.kt` | Hook 桥接与重连（`HookBridgeReconnectThrottlePolicy`） |
| `consumer/` | `FileSystemEventConsumer`、`QuerySessionLeaseConsumer`、`RedirectNoticeConsumer` + `EventConsumerScheduler` |
| `observer/Mounter.kt` | 挂载执行：PID 记录、失败重试（最多 3 次，2s→5s→15s）、`MountFailure` 结构化记录 |
| `BinderSender.java` | Binder 下发（见下节） |
| `DiagnosticArchive.kt` | 诊断打包（含 DataBus 全量） |
| `ServerErrorJournal.kt`（`orchestrator/`） | 服务端错误账本 |

## 3. VFS bind mount

- 机制：`fork() → setns() → mount(MS_BIND)` 进入目标进程 mount namespace 建绑定挂载（native：`app/src/main/cpp/Mount.cpp` + `libstorage.so`）。
- 调度：`Mounter` 记录 pidRecords / mkdirRecords / mountFailedPids；失败按 `MountFailureRetryPolicy`（2s→5s→15s，最多 3 次）重试；`ProcessMountSelectionPolicy` 决定挂载对象选择。
- 事务语义（ADR-0003/0005/0007）：命名空间激活批次整体验证/生效/隔离；补偿无法确认则进入脏命名空间隔离（停变更、等自然退出或重启，不强制杀应用）；故障隔离到最小安全隔离单元。
- 观察者：`ObserverManager.startAllObservers` 启动 `StorageMountObserver`、`ActivityManagerLogsObserver`、`FileSystemObserver`、`IntentReceiver`、`DataAppDirObserver`。

## 4. Observer 一览

| Observer | 作用 |
| --- | --- |
| `StorageMountObserver` | 存储挂载/卸载事件（`IStorageEventListener`） |
| `ActivityManagerLogsObserver` | 进程活动日志采集 |
| `FileSystemObserver` | 文件系统变化观察 → 文件记录 |
| `IntentReceiver` / `BaseIntentObserver` | 包安装/替换等 intent |
| `DataAppDirObserver` | data/app 目录观察 |
| `PackageReceiver.java` | 包事件接收 |
| `BaseProcessObserver`（+ `ProcessObserver`/`UidObserver`） | 进程/UID 活跃 → 触发 Binder 下发与重连 |

## 5. Binder 控制面（只做注册/刷新/兜底）

`BinderSender`：

- `register(CleanerService)` 注册 `ProcessObserver`（前台变化/进程死亡/状态变化/API 35+ `onProcessStarted`）与 `UidObserver`（`onUidActive`）。
- `onActive(uid, pid)`：查 UID 对应包，命中 `me.gm.cleaner` 自身则经 `MediaProviderHookGateway.reconnectIfNeeded()` 触发重连，并 `sendBinderToManger`。
- `sendBinderToUserApp`：经 `getContentProviderExternal("me.gm.cleaner.binder")` 下发 `EXTRA_BINDER`，token 传 null（BinderProxy hashCode 陷阱的已知 workaround），finally 中 `removeContentProviderExternal`。

## 6. 快照发布与消费

- 发布：`SnapshotPublisher.publishAll()`（启动）与策略变更时增量发布；`SnapshotBatchCommitter` 保证批次提交。
- 消费：`FileSystemEventConsumer`（文件事件→记录）、`QuerySessionLeaseConsumer`（query 会话）、`RedirectNoticeConsumer`（提示分发经 `NoticeDispatcher`）。
- 恢复：`HookRecoveryCoordinator`、`MediaProviderRecoveryStrategy`、`RuntimeRecoverySnapshot` 处理 Hook/策略恢复。恢复语义见下（ADR-0015）。

## 6.1 MediaProvider 恢复失败关闭（ADR-0015）

- 探测优先：75s 观察窗 + Hook Binder 真正可用才算恢复；同进程实例（PID+starttime）硬约束最多 1 次；总量 3 轮熔断后只允许低频唤醒（`WAKE_ONLY`）。
- 预先记账：组装新账 → 落盘成功 → 更新内存 → 执行强杀；写失败禁杀。`destructiveRounds` 计尝试次数。
- 总账三态：`Absent/Ok/Corrupted`；语义校验（缺失/类型错/负轮次/失配一律腐败，`{}` 不是空账本）；清账用 `NOFOLLOW` 语义并复验消失。腐败态强制 `PROBE_ONLY`，只有清账成功才退出。
- 操作范围收敛：操作集合 = 观测 `(package,userId)` ∩ 该用户下已安装；单次执行前扫描贯穿准入、记账与操作；确认无活进程只唤醒重探测，不借机包级强杀。
- 证据：划 App 实测 Hook 媒体侧 ~0.8s 自注册，MediaProvider PID 不变、总账保持 Absent（2026-10-10，真机）。

## 7. 架构事实落点（AGENTS.md）

1. 启动边界才检查 supervisor 创建（`Starter`/`CleanerServerLoader` 链路），运行期不做 Root 心跳。
2. 健康依据：supervisor token、子进程退出、`BinderSender` 的 death/回传、`orchestrated_status.json`（`RuntimeStatusAggregator` + `OverallHealth`）。
3. 单次 Binder 事务失败只记入 `ServerErrorJournal`/错误码（`core/common/err/ErrorCodes`），不杀 supervisor 管理下的 Root 进程。
