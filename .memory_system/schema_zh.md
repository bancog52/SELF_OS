# 字段中英对照（v0.3）

说明：
- 文档与提示词使用中文，便于阅读。
- YAML/JSON 字段 key 保持英文，便于检索、脚本和后续扩展。
- 本文件定义的是当前实现契约，和 `prompts/` 保持一致。

## 全局字段
- `version`: 版本号
- `last_updated` / `updated_at`: 更新时间
- `status`: 条目状态
- `confidence`: 置信度（0-1）
- `source`: 来源证据
- `content`: 结构化内容
- `tags`: 标签

## 记忆状态枚举（memory_status_values）
- `pending`: 待确认
- `confirmed`: 已确认
- `archived`: 已归档
- `rejected`: 已否决

## 输入台账状态枚举（source_manifest_status_values）
- `new`: 新登记，未处理
- `processing`: 处理中
- `l1_done`: 已完成 L1 产出
- `load_ready`: 已可用于 load
- `ongoing`: 会话未结束，暂缓沉淀
- `skipped`: 人工跳过
- `failed`: 处理失败，待重试

## 领域枚举（domain_values）
- `work`: 工作
- `social`: 社交/人情世故
- `life`: 生活
- `learning`: 学习
- `health`: 健康
- `finance`: 财务
- `creative`: 创意

## 任务类型（task_types.id）
- `default`: 默认兜底
- `daily_life`: 日常生活
- `planning`: 规划
- `decision`: 决策
- `reflection`: 复盘

## 问题类型枚举（situation_card.problem_type）
- `career_decision`
- `job_search`
- `relationship`
- `self_healing`
- `reflection_and_learning`
- `planning`
- `daily_coordination`
- `conflict_resolution`
- `social_etiquette_decision`
- `other`

## 协议（protocol.yaml）
- `defaults`: 默认配置
- `task_types`: 任务类型配置
- `domain_values`: 领域枚举
- `write_gate`: 写入闸门规则
- `assemble_contract`: 装配契约
- `guardrails`: 安全约束
- `field_governance`: 字段治理策略

## 字段治理分层（关键）

### A. 强约束字段（必须命中枚举，不允许自造值）
- `layer`
- `status`
- `task_type` / `task_type_guess`
- `domain`
- `problem_type`
- `proposed_layer`
- `action`
- `manifest_patch.new_status`

兜底策略：
- `problem_type` 无法可靠判断时使用 `other`
- `task_type` / `task_type_guess` 无法可靠判断时使用 `default`

### B. 半约束字段（模板化自由文本）
- `content.theme`：短主题标签，4-24 字
- `content.pattern`：1-2 句，20-120 字，描述稳定行为模式
- `content.method`：1-2 句，20-120 字，描述可执行做法
- `content.principle`：1-2 句，20-120 字，描述认知原则
- `content.anti_pattern`：1-2 句，20-120 字，描述反例/应避免模式
- `situation_card.goal`：8-80 字
- `situation_card.constraints[]`：最多 5 条，每条 <= 40 字
- `situation_card.risks[]`：最多 5 条，每条 <= 40 字
- `situation_card.keywords[]`：最多 8 条，每条 <= 16 字

### C. 可扩展字段（允许自定义，但统一入口）
- 仅允许放在：
  - `content.extra`
  - `extensions`
- 规则：
  - key 使用 `snake_case`
  - 最大深度 2 层
  - 每个对象最多 8 个 key
  - 单值建议 <= 120 字
  - 不得覆盖主字段含义
  - 默认不参与检索与评分
  - 需要参与检索时，先升级为正式字段并更新 schema/protocol

## Memory Processor 输出契约
- `run_meta`:
  - `source_file`
  - `extracted_at`
  - `source_lines`
  - `task_type_guess`
  - `confidence`
- `l1_summary`:
  - `id`
  - `layer`
  - `status`
  - `content.summary`
  - `content.key_topics[]`
  - `source[]`
  - `tags[]`
- `l1_index_patch`:
  - `id`
  - `layer`
  - `tags[]`
  - `updated_at`
  - `filepath`
  - `situation.problem_type`
  - `situation.domain`
  - `situation.keywords[]`
  - `has_decision_trace`（bool）
- `l2_candidates[]`:
  - `candidate_id`
  - `proposed_layer`
  - `status`
  - `confidence`
  - `content.domain`
  - `content.theme`
  - `content.pattern`
  - `content.method`
  - `content.extra`（可选）
  - `evidence[]`
- `l3_candidates[]`:
  - `candidate_id`
  - `proposed_layer`
  - `status`
  - `confidence`
  - `content.domain`
  - `content.theme`
  - `content.principle`
  - `content.anti_pattern`
  - `content.extra`（可选）
  - `evidence[]`
- `situation_card`:
  - `domain`
  - `problem_type`
  - `goal`
  - `constraints[]`
  - `risks[]`
  - `time_horizon`
  - `stakeholders[]`
  - `keywords[]`
- `decision_trace`（可选）:
  - `date`
  - `situation_card`
  - `principles_used[]`
  - `methods_used[]`
  - `choice`
  - `rationale`
  - `outcome`
  - `learnings`
  - `followups[]`
- `manifest_patch`:
  - `source_file`
  - `new_status`
  - `notes`
- `extensions`（可选，根级扩展对象）

## Evidence 结构
- `quote`: 原文片段
- `line`: 行号（1-based）

## Context Loader 输出契约
- `task_type`
- `situation_card`
- `selected_items[]`:
  - `id`
  - `layer`（`L1 | L2 | L3 | L4 | intent`）
  - `summary`
  - `why_selected`
  - `evidence_refs[]`
- `budget_usage`
- `no_hit_report`（命中不足时必填）
- `assistant_guidance[]`

## Review 动作
- `confirm`: 确认
- `edit`: 编辑后确认
- `reject`: 否决
- `defer`: 延后处理
