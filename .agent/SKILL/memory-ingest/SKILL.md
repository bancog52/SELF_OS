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

## 关键注意
- L1 自动 confirmed，无需用户逐条确认
- L2/L3 候选默认 pending，不自动写入 memory 文件
- 所有候选必须有 evidence 引用，否则不生成
- 本 skill 只输出结构化结果，**不直接写入任何文件**（写入步骤在用户确认后由你手动完成，或后续通过 memory-review skill 完成）
