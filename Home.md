# MaterialStorage Wiki · 首页

> 一款 Android 存储重定向工具，通过 **bind mount + MediaProvider Hook + FUSE Native Hook** 实现文件系统级路径重定向。
> 需要 Root（KernelSU / APatch / Magisk）和 LSPosed 框架。最低支持 Android 8.0（API 26）。
>
> 阅读顺序：工程规范见 `docs/architecture/spec.md`，设计理念见 `docs/architecture/principles.md`，实现映射见 `docs/architecture/current.md`。

## 三分钟速览

| 问题 | 答案 |
| --- | --- |
| 它解决什么问题？ | 把应用的指定可见路径子树重定向到你想要的承载位置（MAP），并可设保留例外（PRESERVE）、只读、禁止访问 |
| 核心由谁执行？ | `cleaner_server` Root 进程（VFS bind mount + 快照发布）+ MediaProvider 进程内 LSPosed Hook（Java + Native） |
| 数据怎么流转？ | 控制面 Binder 只做注册/刷新/诊断兜底；规则、挂载点、native 状态、文件事件、提示、query 会话全部走 [[数据面-DataBus]] 文件系统数据面 |
| 健康看哪里？ | 主界面按 VFS、MediaProvider Hook、FUSE Native Hook、DataBus、控制面五层展示，见 [[诊断监督]] |
| 术语怎么读？ | 先读 [[领域模型]]，再读 [[架构总览]]，否则 MAP / 投影 / 有效策略等词极易误解 |

```text
┌──────────────────────┐       Binder        ┌──────────────────────┐
│  cleaner_server      │◄───────────────────►│  App Process         │
│  (root, app_process) │ HooksBridgeProvider │  UI / Binder Bridge  │
│  VFS / observers     │                     └──────────┬───────────┘
│  LayerOrchestrator   │                                │ Binder
└──────────┬───────────┘                                ▼
           │ DataBus                          ┌──────────────────────┐
           ▼                                  │  MediaProvider        │
┌────────────────────────────────┐                      │  LSPosed Hook        │
│  /data/local/tmp/cleaner/bus   │◄────────────────────►│  Query/Insert/FUSE   │
│  snapshots/events    │                      │  native status       │
│  leases/status       │                      └──────────────────────┘
└──────────────────────┘
```

实际路径为 `/data/local/tmp/cleaner/bus`，见 [[数据面-DataBus]]。

## 三层重定向机制

| 机制 | 层 | 原理 | 依赖 | 详情 |
| --- | --- | --- | --- | --- |
| bind mount | VFS 层 | `fork() → setns() → mount(MS_BIND)` 在目标进程 namespace 建绑定挂载 | Root | [[服务进程-CleanerServer]] |
| MediaProvider Java Hook | MediaStore 层 | Hook query / insert / scan，在 Java 层读 DataBus 策略快照 | LSPosed | [[MediaProvider钩子]] |
| FUSE Native Hook | FUSE 兼容层 | xhook 或 embedded GOT patch 拦截 `libfuse_jni.so` | LSPosed + libinline | [[FUSE原生钩子]] |

## Wiki 导航

### 架构与概念

- [[架构总览]] — 三进程、模块结构、三层机制总览
- [[三层重定向详解]] — 每层解决什么问题、代码落点、该做与不该做的边界
- [[领域模型]] — 统一语言：MAP / PRESERVE / 路由投影 / 访问投影 / 有效策略等
- [[数据面-DataBus]] — 快照 / 事件 / lease / 信号 / 游标文件布局
- [[架构决策ADR索引]] — `docs/adr` 十五篇架构决策索引

### 运行时

- [[服务进程-CleanerServer]] — 启动链、supervisor、VFS、Observer、快照发布、Binder 控制面
- [[MediaProvider钩子]] — Java 层 Hook 点与 InsertHooker `_data` 替换
- [[FUSE原生钩子]] — XHOOK 与 EMBEDDED_GOT_PATCH 双模式
- [[应用端]] — 单 Activity UI、导航、权限、ServerStateMachine
- [[诊断监督]] — 五层健康、状态只读模式、监督铁律、排障

### 使用与构建

- [[规则配置]] — 规则、模板、向导、文件系统记录
- [[构建部署]] — 环境、Gradle、main.jar、native、安装、LSPosed 作用域
- [[常见问题与限制]] — 已知限制、兼容性、常见问题

## 模块结构速查

```text
MaterialStorage/
├── app/                         # Android App（UI / ViewModel / native 打包）
├── core/
│   ├── ipc-contract/            # AIDL 与跨进程模型
│   ├── common/                  # 通用运行时工具（含错误码体系）
│   ├── config-store/            # 服务配置与安全初始化
│   ├── storage-redirect-domain/ # 领域模型与策略推导
│   └── storage-redirect-databus/# DataBus 快照、事件、lease、游标
├── runtime/
│   ├── cleaner-server/          # root server、VFS、observer、consumer、orchestrator
│   └── media-provider-hook/     # LSPosed MediaProvider Hook runtime
├── platform/
│   └── hidden-api/              # Android hidden API 桥接与 SystemService 封装
├── app/src/main/cpp/            # native：libstorage / libinline / starter
├── shared/                      # 历史兼容公共库（迁移中瘦身）
├── docs/adr/                    # 架构决策记录（10 篇）
└── MaterialStorage.wiki/        # 本 Wiki（GitHub Wiki 格式）
```

## 环境要求

- Android 8.0+（API 26），target/compile 34
- Root：KernelSU / APatch / Magisk
- LSPosed（Xposed Framework API 82），作用域勾选本机实际 MediaProvider 包后重启
- 构建：Android SDK + NDK 26.1.10909125 + CMake 3.22.1（版本已 pin，不可随意升级）

## 监督铁律（必读）

1. Root 授权通常稳定，只在创建新 supervisor 的启动边界检查，不作为运行期心跳。
2. 运行期持续监督对象是 `cleaner_server` Root 进程，依据 supervisor token、子进程退出、Binder death/回传和服务状态快照。
3. 单次 Binder 状态事务失败 ≠ Root 授权丢失，不能仅凭该失败杀死仍由 supervisor 管理的 Root 进程。

详情见 [[诊断监督]]。

## 构建一句话

```bash
./gradlew :app:assembleDebug
```

完整流程见 [[构建部署]]。
