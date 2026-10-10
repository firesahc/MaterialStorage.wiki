# ADR-Index · 架构决策记录索引

> 源码：`docs/adr/`（15 篇）。ADR 是最高效力的设计依据，代码与本 Wiki 冲突时以 ADR + `CONTEXT.md` 为准。

| 编号 | 标题 | 一句话 |
| --- | --- | --- |
| 0001 | `0001-use-typed-ordered-storage-policies.md` | 类型化有序存储策略：MAP / PRESERVE / 只读 / 禁止的类型与顺序语义 |
| 0002 | `0002-separate-denied-paths-from-mount-rules.md` | 禁止访问路径独立于挂载规则（访问投影 vs 路由投影） |
| 0003 | `0003-use-namespace-domain-steady-state-activation.md` | 命名空间域 + 稳态激活：批次整体验证/生效/隔离 |
| 0004 | `0004-use-4_0_0-release-migration-baseline.md` | 正式 v4.0.0 为一次性升级参考基线（非新版版本号） |
| 0005 | `0005-use-no-force-kill-and-minimum-safe-isolation.md` | 不强制杀进程 + 最小安全隔离单元 |
| 0006 | `0006-separate-config-lineage-from-domain-effectiveness.md` | 配置血缘与领域有效性分离（修订 vs 有效策略） |
| 0007 | `0007-mount-transaction-rollback-and-pid-identity.md` | 挂载事务回滚与 PID/激活成员身份 |
| 0008 | `0008-hook-consistency-batch-and-cursor.md` | Hook 一致性批次与游标（query 会话 lease） |
| 0009 | `0009-server-fake-death-watchdog.md` | server 假死看门狗（连续超时才重启，单次失败不杀） |
| 0010 | `0010-configured-policy-store-compatibility-migration.md` | 配置策略存储兼容迁移（含旧 Wizard 全局模板） |
| 0011 | `0011-p0-hook-hotpath-optimization.md` | Hook 热路径优化 |
| 0012 | `0012-p1-responsibility-convergence.md` | P1 职责收敛 |
| 0013 | `0013-r8-stub-dontwarn-tolerance.md` | R8 stub dontwarn 容忍（已被 0014 反转） |
| 0014 | `0014-restore-hidden-api-stub-compileonly-boundary.md` | 恢复 hidden-api stub 编译边界 |
| 0015 | `0015-recovery-fail-closed-and-evidence-bound-operations.md` | 恢复失败关闭与证据约束操作（预先记账/语义校验/范围收敛） |

阅读建议：0001 → 0002 → 0006（概念地基），0003 → 0007 → 0005（激活与容错），0008（Hook 一致性），0004 → 0010（迁移），0009（监督）。
过程性笔记在 `notes/`（含四轮讨论决策索引、理想架构分析、日志审计报告等），仅供追溯，不作为规范。
