# 测试目录结构

本目录按业务逻辑组织，与 `iris_memory/` 源码分包一一对应。共 139 个 `test_*.py`、约 210 个测试函数（含参数化展开后全量约 1800+ 用例，见 CHANGELOG 3.2.0）。

## 目录结构

```
tests/
├── conftest.py              # 全局 fixture：固定包名注册 + tmp_data_dir
├── README.md                # 本文档
├── commands/                # /iris_mem 指令解析、clear、learning remember
├── config/                  # Config、HiddenConfigManager、默认值一致性守卫
├── core/                    # 组件管理、生命周期、消息/LLM 钩子、persona、run_log
├── dream/                   # 梦境五阶段（时间锚定/协调/归纳/清理/维护）
├── e2e/                     # 消息 → 总结端到端流程
├── image/                   # 图片解析、配额、缓存、SSRF 安全
├── integration/             # 生命周期与 L1↔LLM 集成
├── l1_buffer/               # L1 缓冲、模型、总结、Outbox、画像批处理
├── l2_memory/               # FAISS+SQLite 适配器、IO、混合检索、持久化韧性
├── l3_kg/                   # 知识图谱适配器、提取、检索、删除作用域、淘汰
├── learning/                # 表达/暗语学习、审查、注入
├── legacy_migration/        # v2→v3 迁移各模块
├── llm/                     # LLMManager、Governor、token 统计、预算
├── persona_evolution/       # 人格迭代 service/revision/publisher/validator 等
├── platform/                # 平台适配器 + AstrBot 形状兼容契约
├── proactive/               # 门控、决策、状态、统计、调度、私聊、安全清理
├── profile/                 # 用户/群画像、存储、批量分析
├── tasks/                   # 调度器、有界工作队列
├── tools/                   # Function Calling 工具注册与行为
├── utils/                   # 遗忘评分、token 计数
└── web/                     # Dashboard 路由（数据/记忆/统计/人格迭代等）
```

每个业务目录可含 `__init__.py`、`conftest.py`（局部 fixture）与 `fakes.py`（AstrBot 事件/对象夹具）。

## 测试分类

### 1. 单元测试（Unit）

单函数/单方法，位置为各业务目录下的 `test_*.py`。例：`config/test_config.py`、`utils/test_forgetting.py`。

### 2. 组件测试（Component）

单组件完整功能。例：`l1_buffer/test_buffer.py`、`llm/test_manager.py`、`l3_kg/test_adapter.py`。

### 3. 集成测试（Integration）

多组件协作，位于 `integration/`。例：`test_lifecycle_flow.py`、`test_l1_llm_integration.py`。

### 4. 端到端测试（E2E）

完整业务流程，位于 `e2e/`。例：`test_message_to_summary_flow.py`。

### 5. 兼容性契约测试

`platform/test_astrbot_compat.py` 直接断言真实 AstrBot 4.x 的字段/组件/会话形状，防止 Mock 自动伪造属性掩盖形状漂移。新增平台适配器必须配套真实形状的 `fakes.py` 夹具。

## 运行测试

```bash
# 全部（.venv 或已装 astrbot 的环境）
.venv/bin/python -m pytest tests/ -q

# 按类型过滤
.venv/bin/python -m pytest -m asyncio          # 异步
.venv/bin/python -m pytest -m "not slow"       # 跳过慢测
.venv/bin/python -m pytest -k "not integration and not e2e"

# 指定模块 / 文件
.venv/bin/python -m pytest tests/l2_memory/
.venv/bin/python -m pytest tests/l2_memory/test_adapter.py -q

# 覆盖率
.venv/bin/python -m pytest --cov=iris_memory --cov-report=html
```

前置依赖：`pip install -r requirements.txt -r requirements-dev.txt`，另需 `astrbot>=4.23.6`（CI 已配置自动安装）。本机若缺 `astrbot`/`faiss`/`quart`/`tiktoken`，pytest 收集阶段会报模块缺失错误——这是环境问题，不是代码缺陷。

## 测试隔离与最佳实践

- **固定包名**：`tests/conftest.py` 把仓库根注册为 `astrbot_plugin_iris_memory`，使相对导入可用；不要改回 `sys.path.insert` hack（v3.2 已根治该加载问题）。
- **Fixture**：用 `tmp_data_dir` 等临时目录隔离数据，测试结束自动清理。
- **Patch**：`with patch('astrbot_plugin_iris_memory.iris_memory.xxx')` 注意包名前缀。
- **异步**：`@pytest.mark.asyncio`。
- **慢测**：真实 embedding 加载、Chroma/LLM 网络调用标 `@pytest.mark.slow`。
- **隔离**：每个测试独立，不依赖执行顺序。

## 持续集成

`.github/workflows/ci.yml` 在 push/PR 时于 Python 3.12 下自动运行全量 pytest。提交前请在本地至少跑通受影响模块。

## 相关文档

- 架构与开发规范：`../.github/copilot-instructions.md`
- 更新日志：`../CHANGELOG.md`
- 配置结构：`../_conf_schema.json`
