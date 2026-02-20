# insights_queue_history 归档说明

该目录用于保存每次 review 的审计归档，按月分文件：

- 文件命名：`YYYY-MM.yaml`
- 示例：`2026-02.yaml`

## 设计目标

- `insights_queue.yaml` 只保留 `pending`，保持轻量与高频可读。
- 已决策条目（confirm/edit/reject）按月归档，支持追溯与审计。
- 正式内容仅存在于 `memory/L2_procedural` 与 `memory/L3_semantic`，归档不重复存完整 content。

## 归档建议字段

- `archive_id`：幂等去重主键（建议：`{date}-{candidate_id}-{action}`）
- `candidate_id`
- `action`
- `applied_at`
- `source_file`
- `reason`
- `target_memory_file`（仅 confirm/edit）
- `index_id`（仅 confirm/edit）

## 写入规则

- 文件不存在则创建。
- 文件存在则追加。
- 追加前按 `archive_id` 去重，避免重复归档。

