# SELF.OS Agent Runtime Instructions

本仓库启用本地路由规则与本地 skills。

## 规则入口

- 必须加载：`.agent/rules/self-os.md`
- 触发方式：`always_on`（每个新会话首轮执行一次路由）

## Skills 目录

- 主目录：`.agent/skills/`
- 兼容目录：`.agent/SKILL/`
- 每个 skill 入口文件均为：`SKILL.md`

## 路由约定（首轮）

1. 命中帮助关键词（`/help`、`帮助`、`如何使用`）：
   - 输出帮助信息，不调用 skill。
2. 命中导入/处理 `.md` 文件意图：
   - 调用 `memory-ingest`。
3. 命中审核候选/沉淀（`review`、`insights_queue`）意图：
   - 调用 `memory-review`。
4. 其他普通对话：
   - 调用 `memory-load`，先装配再回答。

## 执行约束

- 若 skill 与 prompt 规范冲突，以 `.memory_system/prompts/*.md` 与 `.memory_system/protocol.yaml` 为准。
- L4 与 intent 文件仅允许读取与建议，默认不自动改写。
