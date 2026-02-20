# 字段中英对照（v0.1）

说明：
- 文档与提示词使用中文，便于阅读。
- YAML/JSON 字段 key 保持英文，便于检索、脚本和后续扩展。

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

## 协议（protocol.yaml）
- `defaults`: 默认配置
- `task_types`: 任务类型配置
- `write_gate`: 写入闸门规则
- `assemble_contract`: 装配契约
- `guardrails`: 安全约束

## 任务类型（task_types.id）
- `default`: 默认兜底
- `daily_life`: 日常生活
- `planning`: 规划
- `decision`: 决策
- `reflection`: 复盘

## Memory Processor 输出
- `run_meta`: 本次执行元信息
- `l1_summary`: L1 摘要
- `l2_candidates`: L2 候选列表
- `l3_candidates`: L3 候选列表
- `situation_card`: 情境指纹
- `decision_trace`: 决策轨迹（可选）
- `manifest_patch`: 对台账的状态更新建议

## Context Loader 输出
- `task_type`: 当前任务类型
- `selected_items`: 入选记忆条目
- `why_selected`: 入选原因
- `evidence_refs`: 证据引用
- `budget_usage`: 上下文预算使用情况
- `no_hit_report`: 未命中报告
- `assistant_guidance`: 给助手的使用指引

## Review 动作
- `confirm`: 确认
- `edit`: 编辑后确认
- `reject`: 否决
- `defer`: 延后处理
