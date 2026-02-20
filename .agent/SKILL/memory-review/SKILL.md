---
name: memory-review
description: 读取 insights_queue 中的 pending 候选，引导用户逐条确认是否落库为 L2/L3 正式记忆。
---

# Memory Review Skill

## 触发场景
用户要求审核/确认待定的 L2/L3 候选记忆（insights_queue 中的 pending 条目）。

## 执行步骤

1. **读取候选列表**：
   - 读取 `.memory_system/meta/insights_queue.yaml` 中的 `pending` 条目
   - 如果 pending 为空，告知用户「当前没有待确认的候选，queue 为空。」并结束

2. **逐条展示候选**（默认每次展示 3–5 条）：
   - 以清晰易读的格式展示每条候选的核心内容：
     - candidate_id、layer（L2/L3）、domain、theme
     - pattern/method（L2）或 principle/anti_pattern（L3）
     - evidence 原文片段
     - confidence 值
   - 对每条询问用户：「这条你的决定是？confirm / edit / reject / defer」

3. **处理用户决策**：
   - **confirm**：记录决策，生成 index_patch 条目
   - **edit**：请用户告诉你修改内容，生成修改后的完整 content 和 index_patch
   - **reject**：记录拒绝原因，标记为 rejected
   - **defer**：保持 pending 不动

4. **输出 decisions + index_patch + archive_patch**：
   - 按照 `.memory_system/prompts/memory_review.md` 的完整输出格式生成结果
   - 展示需要执行的文件操作列表：
     - 哪些文件需要创建（confirmed 的 L2/L3 yaml 文件）
     - insights_queue.yaml 如何更新（pending 移除已决策项，仅保留 defer/未处理）
     - insights_queue_history/YYYY-MM.yaml 如何更新（不存在则创建，存在则追加）
     - memory_index.yaml 如何更新（追加 index_patch 条目）
     - source_manifest.yaml 如何推进（`l1_done -> load_ready` 或保持 `l1_done`）

5. **等待用户确认落库**：
   - 询问：「以上操作是否确认执行？」
   - 用户确认后，逐一完成文件写入操作，并执行完成校验

6. **完成校验（必做）**：
   - 核对 pending/archive 数量变化是否符合本次 decisions
   - 核对确认条目的记忆文件与索引条目是否已写入
   - 核对归档文件写入是否成功（按 `archive_id` 去重）
   - 核对 source_manifest 状态是否正确推进
   - 向用户回报闭环结果（变更文件清单 + 校验摘要）

## 关键注意
- 没有用户**显式**操作的条目，不得变成 confirmed
- reject/defer 的条目不产生 index_patch
- 每次 review 最多处理 10 条，超出的保留在 pending 下次继续
- 若无法唯一定位候选来源文件，不得自动推进 source_manifest；必须先询问用户确认 source_id/source_file
