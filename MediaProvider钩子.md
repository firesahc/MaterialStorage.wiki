# MediaProvider-Hook · Java 层 Hook

> 代码：`runtime/media-provider-hook/`，以 `assets/main.jar`（DEX）形式打包（见 [[构建部署]]）。
> 需要 LSPosed 加载到 MediaProvider 进程；FUSE 部分见 [[FUSE原生钩子]]。

## 1. 入口与装配

- `XposedInit.handleLoadPackage` 只放行三种包：`com.android.providers.media`、`.module`、Google 版 `.module`；hook `ContentProvider.attachInfo`，`authority == MediaStore.AUTHORITY` 才 `new MediaProviderHook`。
- `MediaProviderHook`：先装 `MediaDatabaseAdapter`（scan + insert 常驻），再按 `platform_capabilities.json` 快照决定是否 `initQueryHookIfFuseAvailable + new FuseJavaGate`。首轮快照缺失时回退 `SDK >= R 或 persist.sys.fuse`。
- 保护：`AbstractGuardedHook` 统一 guard；`HookHandlerCircuitBreaker` 熔断；`HookPolicyRefreshScheduler` 调度策略刷新；`BridgeRegistrationRetryGate/Policy` 控制桥注册重试与 ACK。

## 2. Hook 点清单

| 点 | 注册位置 | 条件 | 作用 |
| --- | --- | --- | --- |
| insert | `MediaDatabaseAdapter` 遍历 `getDeclaredMethods` 名为 `insertFile` 全量 hook（`InsertHooker`，Q/R 参数位不同） | Q+（<Q 不注册） | `_data` 路径替换 |
| scan | `MediaProvider.call(String,String,Bundle)`（`ScanCallHooker`，仅 `method == scan_file`） | Q/R 分支 | R 改 `args[1]` 路径；Q 改 extras `EXTRA_STREAM` Uri |
| query | `query(Uri,String[],Bundle,CancellationSignal[,boolean])` 双重载兼容 | R+；跳过 FUSE 线程与自扫描包 | 预查 DATA 列 → `QuerySessionCache.recordQueriedPaths` → lease |
| FUSE Java | `FuseJavaGate` 自动驾驶（见下） | FUSE 可用 | 路径重定向 + 事件 + 只读 EPERM |

## 3. InsertHooker `_data` 替换逻辑

1. 跳过 FUSE 线程。
2. `wasPathEmpty` 时 `ensureUniqueFileColumns` 先算后写（working 副本算完一次性 `putAll` 回写）：按 match 补 `DISPLAY_NAME` / `RELATIVE_PATH` 缺省（Audio→Music、Video→Movies、Image→Pictures、Downloads、缩略图二级目录）；R 调 `FileUtils.sanitizeValues/computeDataFromValues/buildUniqueFile`，Q 调 `sanitizePath/sanitizeDisplayName + buildUniqueFile`。
3. 取 `DATA` 后 `remove DATA` 放行 `mkdir`。
4. `getMountedPath(callingPkg, data)`：命中且不等、且目标非 `Android/data|media|obb|sandbox` 归属包（`KNOWN_APP_DIR_PATHS` 反检）才 `values.put(DATA, mountedPath)` + DataBus `EVENT_REDIRECT_NOTICE`。

## 4. QueryHooker 会话

- `DatabaseUtils.resolveQueryArgs/getQueryBuilder` 预查 DATA 列，`QuerySessionCache.recordQueriedPaths` 记录。
- `QuerySessionCache` 消费 DataBus `uidTracking` 相关内容；会话以 lease 文件形式发往 server（`leases/query_sessions/`），供 cutover 一致性使用（ADR-0008）。

## 5. FuseJavaGate 自动驾驶

- `scanFuseMethods`：方法名含 `fuse`（不分大小写）+ 至少一个 String 参数。
- `BehaviorRegistry` 精确 9 个：`insertfileifnecessary / deletefile / rename / openwith / onfilelookup / onfileopen / isdiraccess / isdirectorycreation / isuidallowed`，另有子串/前缀启发回退。
- 6 行为模板：`fileOp / renameOp / simpleRedirect / multiArgConsistency / accessCheck / uidTracking`；`ParameterAnalyzer` 推 path/uid 参数位，`resolveUid` 静态 + 运行时 `>= 10000` 启发。
- 统一动作：`redirectFusePath`（`HookPolicyCache.getMountedPath`）+ `dispatchFileSystemEvent`（`EVENT_FILESYSTEM`）+ 只读则 EPERM。

## 6. 策略消费链

`HookDataBusBridge` 读快照 → `HookPolicyCache.loadAndPushConfiguredMountPoints`（唯一分发入口，epoch/generation 判定）→ `FuseNativePolicyAdapter.applyConfiguredMountPoints` 单次下发 native（见 [[FUSE原生钩子]]）。
失败映射错误码：`HOOK_FUSE_LIB_LOAD / GOT_PATCH / SYMBOL_MISSING / CAPABILITY_UNAVAILABLE`。

## 7. 相关文件

`XposedInit.java`、`MediaProviderHook.java`、`MediaDatabaseAdapter.java`、`InsertHooker.java`、`QueryHooker.java`、`QuerySessionCache.java`、`FuseJavaGate.java`、`HookPolicyCache.kt`、`HookDataBusBridge.kt`、`FuseNativePolicyAdapter.kt`、`InlineHookConfig.kt`、`HookPolicyRefreshScheduler.kt`、`SnapshotSignalCursorPolicy.kt`、`MediaProviderHooksService.java`、`HookBridgeRegistrar.java`。
