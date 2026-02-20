---
name: memory-ingest
description: 处理 inbox 中的对话 Markdown 文件，提取 L1 摘要和 L2/L3 候选，写入记忆系统。
---

# Memory Ingest Skill

## 触发场景
用户提供了 inbox 中的对话 `.md` 文件路径，要求导入/处理/沉淀该对话。

## 执行步骤

1. **确认输入文件**：
   - 从用户消息中提取文件路径
   - 确认文件位于 `.memory_system/inbox/conversations/` 下
   - 读取文件内容，统计总行数（source_lines）

2. **按 memory_processor 规范执行处理**：
   - 完整按照 `.memory_system/prompts/memory_processor.md`（v0.3）的规范执行
   - 输出完整的结构化 YAML 结果

3. **输出以下内容**（输出给用户确认）：
   - **L1 摘要**（散文格式，直接展示 summary 内容）
   - **L2/L3 候选列表**（简表格式，每条显示：candidate_id、theme、confidence）
   - **manifest_patch 建议**（需要更新的台账状态）

4. **等待用户确认**：
   - 询问用户：「以上内容是否正确？如需调整，告诉我要修改哪条。」
   - 如果用户确认无误，提示：「可以运行 /review 对 L2/L3 候选进行逐条确认。」

## ⛔ 强制约束（不可违反）

1. **L2/L3 候选严禁直接写入 `memory/` 目录**
   - 所有 L2/L3 候选只能作为文本输出给用户，等待写入 `insights_queue.yaml`
   - 即使用户没有明说，也**不得**主动创建任何 `L2_procedural/` 或 `L3_semantic/` 下的文件

2. **输出完成后必须停止，等待用户指令**
   - 输出 L1 摘要 + L2/L3 候选列表后，明确告知用户：
     `「以上是处理结果，L2/L3 候选需要你复制到 insights_queue.yaml 的 pending 列表，或告诉我你要如何处理。」`
   - 不得自行判断"下一步应该做什么"并继续执行

3. **L1 文件本身也需用户确认后再写入**
   - 先输出 L1 内容，询问用户是否正确，确认后再写入 `memory/L1_episodic/`
