---
name: memory-load
description: 新对话开始时，从 SELF.OS 记忆库装配上下文 Context Pack，为当前对话提供相关背景。
---

# Memory Load Skill

## 触发场景
新对话开始，用户未指定特定操作（即普通对话模式）。

## 执行步骤

1. **读取规则文件**：加载 `.memory_system/protocol.yaml` 了解装配预算和规则。

2. **全量加载固定层**：
   - 读取 `.memory_system/memory/L4_core_identity/core.yaml`（核心价值观锚点）
   - 读取 `.memory_system/intent/goals.yaml`
   - 读取 `.memory_system/intent/preferences.yaml`
   - 读取 `.memory_system/intent/constraints.yaml`

3. **执行检索装配**：
   - 按照 `.memory_system/prompts/context_loader.md` 的完整规范执行
   - 根据用户首轮输入生成 `situation_card`
   - 用打分规则从 `.memory_system/meta/indexes/memory_index.yaml` 检索 L3/L2/L1

4. **输出 Context Pack**：按 `context_loader.md` 的输出格式输出结果

5. **告知用户**：简短说明已完成记忆装配（1 行），然后正常回答用户的问题。

## 装配预算（来自 protocol.yaml）
- L4：最多 3 条
- L3：最多 4 条
- L2：最多 4 条
- L1：最多 3 条（仅最近 14 天）

## 关键注意
- 仅使用 `confirmed` 状态的 L2/L3/L1 条目
- L4 和 intent 全量加载，不做过滤
- 若索引未命中，输出 no_hit_report 而非强行填充
