# Iris Memory Plugin — 开发规范

> 面向 AstrBot 的轻量化三合一插件（记忆 + 主动回复 + 人格自学习迭代），Python 3.12。
> 本文件描述 **v3.x** 实际架构。任何与旧版（v1/v2）ChromaDB / services/modules / ConfigStore 相关的描述均已废弃。

请使用第一性原理思考：不要假设需求方完全清楚自己要什么。从原始需求出发，目标不清就停下来讨论；目标清楚但路径不最优就说明并给出更好的办法。

## 构建与测试

虚拟环境在 `.venv`（用 uv 管理）：

```bash
# 安装依赖
uv pip install -r requirements.txt -r requirements-dev.txt
# 运行全部测试
.venv/bin/python -m pytest tests/ -q
# 常用过滤
.venv/bin/python -m pytest -m asyncio          # 仅异步测试
.venv/bin/python -m pytest -m "not slow"       # 跳过慢测
.venv/bin/python -m pytest tests/l2_memory/    # 指定模块
.venv/bin/python -m pytest --cov=iris_memory   # 覆盖率
```

- 所有异步测试用 `@pytest.mark.asyncio` 标注。
- 全局 fixture 在 `tests/conftest.py`：把仓库根以固定包名 `astrbot_plugin_iris_memory` 注册进 `sys.modules`，模拟 AstrBot 运行时的 `data.plugins.<插件目录名>` 前缀，使 `main.py` / `iris_memory` 的相对导入可用且不污染 `sys.path`。
- 测试需要 `astrbot` 核心包（提供 `astrbot.api` / `astrbot.core`）；CI 在 Python 3.12 下 `pip install astrbot>=4.23.6` 后运行 pytest。
- 慢测（真实 embedding 加载等）标注 `@pytest.mark.slow`。

## 架构

### 入口与顶层结构

- **`main.py`** — AstrBot 插件注册类 `IrisMemoryPlugin`。`__init__` 用 `StarTools.get_data_dir()` 取得数据目录并调用 `init_config`；`initialize()` 分四步：记忆组件初始化 → v2 旧数据迁移 → 主动回复侧初始化（KV/统计/Web API/proactive.start）→ 功能重叠插件检测；`terminate()` 反向清理后台任务、KV 与组件。
- 钩子编排（见 `main.py` 顶部注释）：
  ```
  群消息 → on_message（主动回复门控）
        → on_all_message（入 L1、图片入队）
  门控命中 → 统一决策（llm_generate 直调）
        → 决策发言：劫持主管线，注入 SPEAK_HINTS
  on_llm_request → 清空 contexts，注入 L1/L2/L3/画像
  on_llm_response → bot 回复入 L1 → 主动回复侧记账
  after_message_sent → 滑动窗口 + ThreadAnchor
  initiate 直发 → 手动记账 + 回填 L1
  ```
- 注入走 `extra_user_content_parts`（`mark_as_temp`），不直接改 `contexts`。

### iris_memory 分包（替代旧版 services/modules）

| 包 | 职责 |
| --- | --- |
| `core/` | 组件基类与管理器、生命周期、钩子处理、persona 解析、运行日志、conversation cleanup |
| `config/` | `Config`（扁平键 + 三层优先级）、`HiddenConfigManager`、`Defaults`；配置结构见 `_conf_schema.json` |
| `l1_buffer/` | 近期消息 FIFO 缓冲、滚动总结、Outbox（崩溃恢复） |
| `l2_memory/` | FAISS + SQLite 长期记忆、混合检索（向量 + FTS5）、适配器与检索器 |
| `l3_kg/` | SQLite 知识图谱（节点/边）、提取、路径扩展检索、persona 隔离 |
| `dream/` | 梦境五阶段增量加工（时间锚定/协调/知识归纳/L2 清理/L3 维护）、游标持久化 |
| `profile/` | 用户与群画像、好感度、批量分析 |
| `learning/` | 群聊表达模式与暗语学习、审查队列 |
| `persona_evolution/` | 人格自学习迭代（Job/Run/Revision、发布/回滚）；见 `docs/PERSONA_EVOLUTION.md` |
| `proactive/` | 主动回复（SignalGate 门控、统一决策、状态/统计/票券/调度） |
| `platform/` | 平台适配器工厂：`aiocqhttp`、`qq_official`/`qq_official_webhook`、`cron`，其余降级 `GenericAdapter` |
| `llm/` | LLMManager + Governor（并发/限流/熔断/优先级/租约）、token 统计与预算 |
| `tools/` | Function Calling 工具（save/search memory、knowledge、profile、proactive 等） |
| `commands/` | `/iris_mem` 指令解析与各模块 handler |
| `web/` | Dashboard 路由（`routes/`）+ Vue3/Vite 前端（`frontend/`），构建产物提交在 `pages/iris` |
| `legacy_migration/` | v2 → v3 一次性迁移（见 `docs/MIGRATION.md`） |
| `image/`、`tasks/`、`extras/`、`utils/` | 图片解析协调、有界工作队列、辅助功能、通用工具 |

### 组件生命周期

- `core/lifecycle.py::create_components(context, star)` 按配置组装组件元组：`LLMManager`（最先，供其他组件依赖）→ `PersonaResolver` → `L1Buffer` → `LearningComponent` → `PersonaEvolutionComponent` → `L2MemoryAdapter` → `L3KGAdapter` → `TaskScheduler` → `ProfileStorage` → 图片三件套。
- `initialize_components()` 中 EAGER 组件同步初始化，BACKGROUND 组件（L2/L3/学习/人格迭代）后台异步初始化；定时任务延迟到后台组件就绪后注册。
- `ComponentManager` 持有组件并提供 `get_component(name, type)`；跨模块取组件统一走 `get_component_manager()`，不要在模块层级做隐式单例。

### 配置系统

- 用户配置在 `_conf_schema.json` 定义，通过 `config.get("l1_buffer.enable")` 这类扁平键访问，优先级：用户配置 > 默认值。
- 隐藏配置（调优参数）在 `hidden_config.json`，通过 `config.get("l2_embedding_batch_size")` 等单层键访问，优先级：隐藏配置 > 默认值。
- 两套配置键不重叠；热修改经观察者通知。新增键时须同步更新 `_conf_schema.json` 与 `config/defaults.py`，并有守卫测试防止三方默认值漂移。

### 会话隔离键

- 用户会话以 `user_id + group_id` 为复合键；私聊为 `private:<user_id>`（见 `platform/base.py::PRIVATE_SESSION_PREFIX`）。
- 多 Bot 人格时附加 `persona_id`（`core/persona.py::resolve_persona`）。L2/L3/画像均支持 persona 隔离。

## 关键模式与规范

- **组合优于继承**：组件持有依赖而非 Mixin；通过 `ComponentManager` 注入。
- **单写者**：`persona_evolution.db` 的全部写操作共用组件级 `asyncio.Lock`；LLM 调用在锁外 `await`。
- **有界队列**：L1 总结、图片解析、学习审查、人格复审统一走 `tasks/work_queue.py::BoundedWorkQueue`，禁止无界 `asyncio.create_task` 堆积。
- **LLM 调用**：统一走 `llm/` 的 LLMManager/Governor，按模块声明优先级；直接调用支持 singleflight 与退避，主管线用交互租约。
- **热路径无阻塞 I/O**：SQLite/FAISS/PIL 操作下放线程池，不阻塞事件循环。
- **安全**：图片下载走 SSRF 防护（逐跳校验 + IP pin）；L3 LIKE 查询必须 `ESCAPE` 转义；所有外部输入展示前做转义。

## 测试规范

- 测试目录 `tests/` 与 `iris_memory/` 分包一一对应（commands/config/core/dream/l1_buffer/l2_memory/l3_kg/learning/llm/persona_evolution/platform/proactive/profile/tasks/tools/utils/web/...）。
- 每模块可放 `conftest.py` 与 `fakes.py` 构造 AstrBot 4.x 真实形状的事件夹具；禁止用 Mock 自动伪造字段掩盖形状漂移（见 `tests/platform/test_astrbot_compat.py`）。
- 异步测试用 `@pytest.mark.asyncio`；测试之间保持隔离（临时数据目录 / reset）。
- 修改配置键、删除语义或用户可见行为时，必须同步更新 `CHANGELOG.md` 并补回归测试。

## 常见陷阱

- 不要在初始化阶段之外直接实例化组件——通过 `ComponentManager` 取用。
- 新增平台适配器：在 `platform/factory.py` 的 `_ADAPTER_REGISTRY` 注册并补四场景夹具，不要改共享钩子路径。
- FAISS 索引写入走原子替换（`os.replace`），不要直接覆盖目标文件。
- 修改 `_conf_schema.json` 描述时以实际存储为准（L2 是 FAISS + SQLite，不是 ChromaDB）。
- Web 管理页复用 AstrBot Dashboard 的鉴权与路由注册（`context.register_web_api`），不另起独立端口。
