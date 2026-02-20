# SELF.OS 记忆系统（v0.1）

这个目录用于存放 SELF.OS 的本地记忆工作流文件。

## 当前范围（v0.1）
- 仅支持从 `.md` 文件手动摄取。
- 不依赖数据库、向量索引或后台常驻服务。
- L1 可由已结束对话直接生成。
- L2/L3 先进入候选队列，再由你人工审核。
- L4 仅允许人工维护。

## 日常使用流程
1. 把单个对话文件放入 `.memory_system/inbox/conversations/`。
2. 用 `prompts/memory_processor.md` 执行沉淀。
3. 保存 L1 结果，并更新 `meta/source_manifest.yaml`。
4. 新对话开始前，用 `prompts/context_loader.md` 生成 Context Pack。

## 审核流程（当前默认）
- 审核模式：聊天内逐条确认。
- 操作类型：`confirm | edit | reject | defer`。
- 审核归档：`insights_queue.yaml` 仅保留 `pending`，已决策条目写入 `meta/insights_queue_history/YYYY-MM.yaml`。

## 状态约定
- 记忆条目状态：`pending | confirmed | archived | rejected`。
- 输入台账状态：`new | processing | l1_done | load_ready | ongoing | skipped | failed`。

## 编码规则
- 所有文件统一 UTF-8。
- YAML 统一 2 空格缩进（禁止 Tab）。
- 文件命名允许中文，但禁止 emoji 和 Windows 保留字符（如 `<>:\"/\\|?*`）。

## 骨架组件（先建框架，再增量填充）
- `meta/vocab.yaml`：同义词表骨架，默认 `boost_only`，按运行数据增量维护。
- `memory/L1_episodic/monthly_digest/`：月度摘要骨架，建议当月 L1 >= 8 再启用。
- `memory/L1_episodic/case_library/`：案例库骨架，建议可复用案例 >= 3 再启用。
- `inbox/conversations/_testset/`：测试样本骨架，先 3 条最小集，再扩展到 5–10 条。
