# 人格自学习迭代指南

人格自学习迭代让机器人从**管理员指定的群与用户**的真实表达中，安全地迭代一个具名的 AstrBot Persona。核心原则是：原始群聊语料只进入本地处理与风格分析阶段，生成和审查阶段只看结构化结果；始终保留完整 Run / Revision / 逐字 Diff，支持审批、冲突保护和非破坏性回滚。

## 启用条件

1. 在插件配置页开启 `persona_evolution.enable`（默认关闭）。
2. 配置 Provider：
   - `persona_evolution.provider`：风格归纳与候选生成的分析/生成模型（留空回退 AstrBot 当前对话 Provider）。
   - `persona_evolution.review_provider`：完整人格的独立审查模型（留空复用生成模型，但建议独立配置以降低同源偏见）。
3. 语料保留参数（按需调整）：`sample_retention_days`（默认 30 天）、`sample_max_count`（默认 20000 条，超出最旧先删）。

关闭总开关后不采集语料、不调度迭代任务，已有数据不删除。模块为**后台初始化**，初始化失败会降级，不影响记忆与主动回复等其他功能。

## 核心概念

| 概念 | 说明 |
| --- | --- |
| Job（迭代任务） | 定义一个迭代目标：目标 Persona、学习来源群/用户、目标方向、触发门槛与审批模式。 |
| Sample（语料） | 从指定群和用户采集的真实表达，采集前执行注入拒绝、PII 脱敏、去重、限长与均衡抽样。 |
| Run（运行记录） | 一次迭代的完整审计，含各阶段状态、LLM/token 统计与失败原因。 |
| Revision（候选版本） | 一次生成的 Persona 变更候选，含逐字 Diff、哈希基线与审批状态。 |
| `IRIS_EVOLUTION` 区块 | 默认只维护 Persona 中这个受控区块，避免覆盖管理员手写内容；可显式切换为完整人格模式。 |

## 工作流

```
指定群/用户消息
  → 采集（拒绝规则 + PII 脱敏 + 去重 + 限长 + 均衡抽样）
  → 风格分析（A：结构化画像，原始语料到此为止）
  → 候选生成（B：只接收结构化结果）
  → 独立审查（C：只接收结构化结果）
  → 确定性校验（区块外零改动 / marker / 哈希 / 改动率 / 长度 / 保护片段 / 隐私复用 / Persona ID）
  → 自动发布 或 等待人工审批
  → 保存 Run + Revision + 逐字 Diff
```

## 创建任务（Dashboard）

在 AstrBot Dashboard 的 Iris Memory 页面进入「人格自迭代」：

1. **克隆 Persona**：内置 `default` Persona 需先克隆（点击「克隆 default Persona」），不要直接迭代内置人格。
2. **创建 Job**：选择目标 Persona、学习来源群 ID 与用户 ID、迭代目标方向（`goals` 预设）、触发门槛、审批模式（自动/人工）。
3. **观察语料分布**：在 Job 详情查看语料统计，确认采样来源符合预期。

对应管理 API（均经 AstrBot Dashboard 鉴权桥接，前缀 `/<插件名>/persona-evolution`）：

| 方法 | 端点 | 用途 |
| --- | --- | --- |
| GET | `/personas`、`/goals` | Persona 列表、目标预设 |
| POST | `/personas/clone-default` | 克隆 default Persona |
| GET/POST | `/jobs` | 任务列表 / 创建 |
| GET/PUT | `/jobs/<job_id>` | 详情 / 更新（另有 `POST /jobs/<job_id>/update` 桥接别名） |
| POST | `/jobs/<job_id>/{pause,resume,run}` | 暂停 / 恢复 / 立即执行 |
| GET | `/jobs/<job_id>/revisions` | 版本时间线 |
| POST | `/jobs/<job_id>/conflict/adopt-current` | 采纳外部版本为新基线 |
| GET | `/revisions/<revision_id>` | Revision 详情 |
| POST | `/revisions/<revision_id>/{approve,reject,rollback}` | 批准 / 拒绝 / 回滚 |
| GET/POST | `/samples/stats`、`/samples/clear` | 语料统计 / 清除 |
| GET/POST | `/export`、`/import` | 数据导出 / 导入 |

## 触发条件

- **自动触发**：默认累计 100 条新增有效语料，且距上次成功至少 24 小时。本地消息钩子只做计数，达到任一 active Job 的门槛后把触发扫描放入串行调度队列（防重入），完整条件由扫描任务复核。
- **手动执行**：至少 20 条有效样本（隐藏配置 `manual_min_samples` 可调），跳过 100 条/24h 门槛。
- **每小时兜底扫描**：`run_trigger_scan` 同时做启动恢复对账与条件判定。

## 审批与发布

- **人工审批**（推荐）：迭代产出停在 `candidate`，在 Revision 时间线审阅逐字 Diff 后批准或拒绝。批准前会复核确定性与哈希基线，外部若改动过 Persona 则拒绝发布。
- **自动发布**：校验通过直接发布。
- 任何**外部编辑冲突**（目标 Persona 在基线之外被人工或其他插件修改）都会停止自动发布，Job 显示 `conflict`。处理方式：在 Dashboard 审阅并「采纳外部版本为新基线」，或人工处理冲突后恢复任务。
- 发布后回读验证；失败按 30/120/360 分钟退避重试（默认最多 3 次，不推进游标、不刷新冷却），连续解析/校验失败达阈值则熔断为 `paused_error`。

## 回滚

回滚采用 **git-revert 语义**：生成一条新的 Revision 把 Persona 恢复到目标版本，而不是修改历史记录——可追溯、非破坏性。回滚后刷新冷却，游标不动。

管理指令（管理员）：

```text
/iris_mem evolve status [job_id]
/iris_mem evolve run <job_id>
/iris_mem evolve pause <job_id>
/iris_mem evolve resume <job_id>
/iris_mem evolve rollback <job_id> <revision_id>
```

## 安全边界

- 原始群聊语料**仅**进入采集与风格分析阶段；候选生成与完整人格审查只接收结构化画像，不接触原始语料。
- 采集阶段：注入拒绝、PII 脱敏、去重、保留期与总量限制、均衡抽样。
- 发布前确定性校验：区块外零改动、marker、哈希、改动率、长度、保护片段、隐私复用与 Persona ID 校验，全部通过才允许自动发布。
- `persona_evolution.db` 的全部写操作共用组件级 `asyncio.Lock` 单写者；LLM 调用一律在锁外执行。

## 常见问题

- **任务显示 conflict**：目标 Persona 在任务基线之外被改动。审阅并采纳当前 Persona 为新基线，或人工处理冲突后恢复。
- **迭代没触发**：检查 `enable`、active Job 的新增语料数与距上次成功时间；手动执行至少需 20 条样本。
- **迭代不覆盖我手写的 Persona**：这是预期行为——默认只维护 `IRIS_EVOLUTION` 受控区块；如需完整人格模式需显式配置。
