# Fuse-Native-Hook · FUSE 兼容层

> 载体：`libinline.so`（`app/src/main/cpp/inline/`：`inline.cpp`、`bpf_hook.cpp`、`xhook/`）。
> Java 桥：`InlineHookConfig.kt`（`a/commitPolicy` + `init/initializeXHook`）。
> 消费快照：`configured_mount_points.json`（native 只看 points+generation）。

## 1. 双模式

| 模式 | 触发条件 | 原理 | 状态 |
| --- | --- | --- | --- |
| XHOOK / SYSTEM_LIB | `dlopen("libfuse_jni.so")` 成功 | `xhook_register`（正则 `.*(libfuse_jni.so\|MediaProvider.apk).*`）+ `xhook_refresh`，拦截 5 个符号 | `XHOOK` / `XHOOK_PARTIAL`，失败自动走 GOT 回退合并为 `XHOOK_WITH_GOT_FALLBACK` |
| EMBEDDED_GOT_PATCH / APEX_APK_EMBEDDED | handle 为空但 maps 含 `MediaProvider.apk` 或 `libfuse_jni` | `dl_iterate_phdr` 找 `SONAME == libfuse_jni.so`，解析 `JMPREL/JUMP_SLOT`，先精确 `strcmp` mangled 名，失败用 Itanium 解析 shortName+namespace+paramCount 模糊匹配，`mprotect` 改 GOT 槽 | `EMBEDDED_GOT_PATCH` |

模式选择由 `PlatformCapabilities.fuseJniLoadMode` 决定：`SYSTEM_LIB → XHOOK`，`APEX_APK_EMBEDDED → EMBEDDED_GOT_PATCH`，`UNKNOWN → NONE` 直接禁用 native。

## 2. 拦截的 5 个符号

- `StartsWith`（仅 API 31+ 必需）：抑制私有目录优化。
- `containsMount_31`（单参）/ `containsMount_30`（双参）二选一：`mountPoint` 命中（`/storage/emulated` 前缀精确集合，`commitPolicy` 原子交换，含父目录展开）返回 true，否则走原函数。
- `IsFuseBpfEnabled`：缓存标志。
- `fuse_req_userdata`：存 thread_local。
- `fuse_bpf_install`：record 偏好或 uid == 0 时跳过。

## 3. FUSE 可用门

`fuse_policy.h` + `PlatformCapabilitiesDetector`：`SDK >= 30 或 persist.sys.fuse == true` 才认为 FUSE 可用。
`mediaProviderApiShape` 分 `LEGACY / R / ANDROID_15`；HyperOS / sdcardfs / BPF 变体只影响策略分支。

## 4. 策略下发

`HookPolicyCache.loadAndPushConfiguredMountPoints`（唯一入口）→ `FuseNativePolicyAdapter.applyConfiguredMountPoints` 单次 `commitPolicy(points, recordExternalAppSpecificStorage)` 原子下发。
缺失 keep 旧值；空数组显式清空 native；失败映射 `HOOK_FUSE_LIB_LOAD / GOT_PATCH / SYMBOL_MISSING / CAPABILITY_UNAVAILABLE`。

## 5. 状态回传

Hook 侧写 `native_hook_status.json`（见 [[数据面-DataBus]]），server 经 `NativeHookLayerReporter` 聚合进 `orchestrated_status.json`，UI 展示 FUSE 层健康。

## 6. 相关文件

`app/src/main/cpp/inline/inline.cpp`、`bpf_hook.cpp/.h`、`xhook/xhook.c/.h`、`CMakeLists.txt`、`app/src/main/cpp/include/fuse_policy.h`、
`runtime/media-provider-hook/.../InlineHookConfig.kt`、`FuseNativePolicyAdapter.kt`、`HookPolicyCache.kt`、`NativeHookStatus.kt`、
`core/.../ConfiguredMountPointsSnapshot.kt`、`PlatformCapabilities.kt`、`runtime/cleaner-server/.../PlatformCapabilitiesDetector.kt`。
