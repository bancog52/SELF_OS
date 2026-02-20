---
trigger: always_on
glob:
  - "**/*"
description: SELF.OS 记忆系统首轮路由规则与帮助说明
---

# SELF.OS 首轮路由规则

## 1. 首轮读取要求（必须执行）

每次新对话开始时，在回答任何问题之前，必须先判断以下路由规则，决定调用哪个 skill。

---

## 2. 路由规则（按优先级从高到低）

### 规则 1：帮助指令（最高优先）
**触发条件**：用户首轮输入包含以下任意内容：
- `/help`、`/帮助`、`help`、`帮助`
- "如何使用"、"怎么用"、"使用说明"

**执行**：输出以下简要帮助说明，不调用任何 skill：

```
## SELF.OS 记忆系统使用指南

### 三种使用模式：
1. **普通对话**（默认）
   直接开始对话，系统会自动从记忆库装配相关背景。

2. **导入新对话**（沉淀记忆）
   说：「帮我处理这个对话文件：inbox/conversations/xxx.md」
   → 系统自动提取 L1 摘要 + L2/L3 候选

3. **审核候选**（确认落库）
   说：「review insights_queue」或「确认候选记忆」
   → 系统逐条展示待确认的 L2/L3，你逐一决策

### 人工维护：
- L4 核心价值观：手动编辑 `.memory_system/memory/L4_core_identity/core.yaml`
- 目标/偏好/约束：手动编辑 `.memory_system/intent/` 下三个文件

### 查看帮助：
随时输入 /help 或 /帮助
```

---

### 规则 2：导入对话文件（memory-ingest）
**触发条件**：用户首轮输入满足以下**任一**条件：
- 包含 `.md` 文件路径（含 `inbox`、`conversations` 等路径特征）
- 包含"处理这个文件"、"导入"、"ingest"、"总结这段对话"

**执行**：调用 `.agent/SKILL/memory-ingest/SKILL.md` skill。

---

### 规则 3：审核候选记忆（memory-review）
**触发条件**：用户首轮输入满足以下**任一**条件：
- 包含"review"、"审核"、"确认候选"、"沉淀内容"
- 包含"insights_queue"

**执行**：调用 `.agent/SKILL/memory-review/SKILL.md` skill。

---

### 规则 4：普通对话（默认，memory-load）
**触发条件**：上述规则均未命中

**执行**：调用 `.agent/SKILL/memory-load/SKILL.md` skill，完成记忆装配后再回答用户问题。

---

## 3. 注意事项
- 路由只在**新对话首轮**执行一次，同一对话内不重复判断。
- 如果用户在首轮同时触发多条规则，按优先级从高到低取第一条。
- L4 和 intent 文件由用户手工维护，AI 在装配阶段读取，不自动修改。
