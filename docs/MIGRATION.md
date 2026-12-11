# v2 → v3 迁移指南

Iris Memory v3 将存储从 **ChromaDB + KuzuDB** 迁移到 **FAISS + SQLite**，并把架构从 `services/modules` 重构为 `iris_memory/` 分包组件。升级到 v3 后，插件会在首次启动时**自动、一次性**迁移 v2 遗留数据，无需手动导数据。本指南说明迁移范围、验证方式与回滚办法。

## 迁移前准备

1. **完全停止 AstrBot**，确认当前已能正常启动的 v2 配置与数据目录仍在。
2. **手动备份整个插件数据目录**（AstrBot 的 `data/plugins/<插件目录名>/data`，其中含 `chroma/`、`knowledge_graph.db` 及各类 `.db`）。自动迁移也会备份，但自己留一份更稳妥。
3. 升级插件代码到 v3，确认 `metadata.yaml` 版本为 `v3.x`。
4. 确认 AstrBot 版本 `>= 4.23.6`。

> 自动迁移**只复制、不删除**旧数据：迁移前会把旧资产整体复制到 `<数据目录>/legacy_backup/`。备份失败则中止本轮迁移，原始数据保持原样。

## 自动迁移流程

启动时（`main.py` 初始化组件之后）执行，全程故障隔离，任一模块失败都不阻断插件启动：

| 步骤 | 行为 |
| --- | --- |
| 1. 幂等检查 | KV 键 `legacy:migration_done` 存在则整体跳过；单模块用 `legacy:migrated:<模块>` 标记跳过，失败模块下次启动重试 |
| 2. 检测 | 只读探测 `chroma/` 目录、`knowledge_graph.db`、旧 KV 键、残留旧配置键 |
| 3. 备份 | 复制到 `legacy_backup/`（ChromaDB 目录整目录、图谱库含 `-wal`/`-shm` 伴生文件、KV/配置快照写 `kv_backup.json`），写入 `.backup_complete` 标记 |
| 4. 等待组件 | 等后台初始化的 L2 就绪（最多 90 秒），超时由迁移器自行判可用 |
| 5. 分模块迁移 | L2 记忆 → L3 图谱 → 用户画像 → 主动回复 KV → 配置键，逐项隔离 |
| 6. 写标志 | 全部成功写总完成标志；存在可重试失败则标记 `incomplete`，下轮只重跑失败模块 |

可从启动日志观察结果，典型输出：

```
检测到旧版数据：ChromaDB 目录 ...；知识图谱库 ...；旧 KV 键 [...]
旧数据已备份到 .../legacy_backup（原始数据保留，未做修改）
旧版数据迁移流程完成：L2=ok(1234 条)，L3=ok(节点 56/边 78)，画像=ok(9 个)，KV=ok，配置=ok。备份位于 ...
```

## 迁移内容明细

### L2 记忆（ChromaDB → FAISS + SQLite）

- 需要额外安装 `chromadb` 才能读取旧库；**未安装时只跳过 L2 迁移，不阻塞其他模块与插件启动**。可在迁移前 `pip install chromadb`，迁移完成后可卸载。
- 逐批读取旧 collection 内容并重新写入新 L2，触发 Embedding（需 Embedding Provider 可用）。迁移刻意不做相似度去重，因此**重跑会产生重复记忆**——这正是单模块完成标记 `legacy:migrated:l2` 必须保留的原因。
- 若 Embedding Provider 中途不可用，本次 L2 迁移记为可重试失败，下次启动自动重试，已成功模块不会重跑。

### L3 图谱（KuzuDB → SQLite）

- 读取 `knowledge_graph.db`，导入节点与边；同名节点合并，天然幂等。

### 用户画像 / 主动回复 KV / 配置键

- 画像：导入旧用户画像记录，已存在则跳过。
- 主动回复 KV：迁移旧白名单（如 `proactive_reply_whitelist`）等键。
- 配置键：按下表保守映射，**仅在新键仍为默认值时才写入**，用户已自定义的值不会被覆盖：

| 旧配置键 | 新配置键 |
| --- | --- |
| `embedding.source`（local/auto/astrbot） | `l2_memory.embedding_source`（local/provider） |
| `embedding.astrbot_provider_id` | `l2_memory.embedding_provider` |
| `embedding.local_model` | `l2_memory.embedding_model` |
| `knowledge_graph.enabled` | `l3_kg.enable` |
| `persona.enabled` | `profile.enable` |
| `proactive_reply.enable` | `proactive.enabled` |
| `error_friendly.enable` | `extras.error_friendly.enable` |
| `markdown_stripper.enable` | `extras.markdown_stripper.enable` |
| `llm_providers.knowledge_graph_provider_id` | `l3_kg.extraction_provider` |
| `llm_providers.persona_provider_id` | `profile.analysis_provider` |

> AstrBot 4.x 在加载配置时会按新 schema 清除未知旧键，因此升级后**可能检测不到旧配置键**——这是正常现象，旧键若已被清除也就无需迁移。配置不可直写时会退化到 `hidden_config.json` 的 `legacy_config_suggestions` 记录建议，并在日志给出手动修改提示。

## 迁移后验证

1. 检查启动日志无 `迁移失败`、`incomplete` 字样。
2. 管理页或指令查看数据：
   ```
   /iris_mem l2 stats
   /iris_mem l3 stats
   /iris_mem profile show
   ```
3. 在 Dashboard 的 Iris Memory 页面抽查几条 L2 记忆能正常检索注入。
4. 确认 `<数据目录>/legacy_backup/` 存在且含 `.backup_complete` 标记。

## 回滚

自动迁移**不会删除或改写原始数据**，因此回滚只需：

1. 停止 AstrBot。
2. 将手动备份（或 `legacy_backup/` 中的副本）还原回原路径：`chroma/`、`knowledge_graph.db`、旧 KV 与配置。
3. 换回 v2 插件代码并启动。

若需让 v3 重跑迁移（例如 L2 失败后修复了 Embedding Provider）：删除 KV 键 `legacy:migration_done` 及需要重跑模块的 `legacy:migrated:<模块>`，重启插件。

## 已知边界

- **梦境阶段开关不参与迁移**：v3 用 5 个新阶段开关替代了旧 6 开关，旧键不会被读取。升级后需按需要在面板重新设置 `scheduled_tasks.dream_stage_*`。
- `identity.user_id_aliases`（用户身份映射）迁移的是**画像**，L1/L2/L3 中已有记忆不做 ID 重写。
- 空串命名空间下的用户画像会合并到 `default`，删除源记录前写入备份键，迁移可重复执行。
- v4 版本将随 `main.py` 的 `LEGACY_MIGRATION_ENABLED` 开关一并移除整套迁移逻辑；在那之前请完成迁移并核对数据。
