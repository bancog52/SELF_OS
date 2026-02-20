# SELF.OS

> 一个把“聊天内容”慢慢变成“长期记忆资产”的本地项目。
> 你可以把它理解成：给自己配一个会复盘、会归档、会记住你做事方式的 AI 搭档（当前命名：**Echo**）。

---

## 这个项目到底在做什么？

很多人用 AI 的痛点是：
今天聊得很深，明天又要从头解释一遍。

SELF.OS 解决的是这件事：

1. 把有价值的对话整理成结构化记忆。
2. 把记忆分层保存，避免“想到啥存啥”的混乱。
3. 新对话开始时先装配相关记忆，让 AI 不再每次都“失忆”。

简单说：
**它不是聊天机器人本身，而是你和 AI 对话背后的“记忆系统”。**

---

## 适合谁用？

如果你有以下任一情况，基本都适合：

1. 经常和 AI 讨论同一类问题（工作、决策、复盘、关系、成长）。
2. 不想每次都重复讲背景。
3. 希望把“零散灵感”变成“可复用的方法”。
4. 追求长期迭代，而不是一次性输出。

---

## 你每天怎么用？（最实用）

### 方式 A：直接聊天（默认）

你正常聊天就行。
系统会在首轮先做记忆装配，再回答你。

### 方式 B：沉淀一段历史对话

当你觉得某段聊天值得留下来时：

1. 把对话放到 `.memory_system/inbox/conversations/`（`.md` 文件）。
2. 对 AI 说：`帮我处理这个对话文件：.memory_system/inbox/conversations/xxx.md`
3. 系统会产出：
   - L1（这次聊了什么）
   - L2/L3 候选（你的做事模式、思维原则）

### 方式 C：审核候选并落库

对 AI 说：`review insights_queue`

你逐条决定：

1. `confirm`：确认
2. `edit`：改完再确认
3. `reject`：不要
4. `defer`：先放着

---

## 实现过程（核心四步骤）

你可以把 SELF.OS 理解为一个固定流水线，核心就是这四步：

1. 提取（Extract）
2. 沉淀（Ingest/Store）
3. 审核（Review）
4. 加载历史对话（Load）

下面是每一步在项目里的实际对应：

### 1. 提取（Extract）

目标：从原始对话里抽取“有长期价值的内容”。

你做的事：
1. 把 `.md` 对话文件放到 `.memory_system/inbox/conversations/`
2. 触发：`帮我处理这个对话文件：...`

系统做的事：
1. 读取原文
2. 产出 L1 摘要
3. 产出 L2/L3 候选（先不直接入正式记忆）

### 2. 沉淀（Ingest/Store）

目标：把“可直接落库的内容”先存起来。

系统做的事：
1. 先落 L1 到 `memory/L1_episodic/`
2. 更新 `source_manifest.yaml`（记录处理进度）
3. 把待确认候选放进 `insights_queue.yaml`（pending）

说明：这一步先保证“有序入库”，不追求一步到位。

### 3. 审核（Review）

目标：由你拍板，决定哪些候选变成正式记忆。

你做的事：
1. 触发：`review insights_queue`
2. 对每条候选选择：`confirm / edit / reject / defer`

系统做的事（闭环）：
1. confirm/edit：写入 L2/L3 正式文件
2. 更新 `memory_index.yaml`
3. 从 queue 的 pending 移除已决策项
4. 写入 `meta/insights_queue_history/YYYY-MM.yaml` 审计归档
5. 推进 `source_manifest.yaml` 状态（如 `l1_done -> load_ready`）

### 4. 加载历史对话（Load）

目标：新对话开始前，让 AI 带着你已有记忆进入对话。

你做的事：
1. 直接开始对话（默认会走 load）
2. 或显式触发普通模式，让系统先装配上下文

系统做的事：
1. 读取 L4 + intent（你的核心原则和当前目标）
2. 从索引匹配已确认的 L2/L3
3. 选取近期相关 L1
4. 组装 Context Pack 再回答你

### L1/L2/L3 是怎么查找和加载的？（当前实现）

不是按文件名硬匹配，而是按“索引 + 打分 + 回读正文”来做。

1. 先根据当前问题生成 `situation_card`（如 `domain / problem_type / keywords`）。
2. 检索入口是 `.memory_system/meta/indexes/memory_index.yaml`。
3. 先过滤候选：
   - 只看 `status=confirmed` 的 L1/L2/L3
   - L1 只看最近 14 天
4. 再计算相关分（L1/L2/L3 都算）：
   - `score = keyword_exact*3 + tag_overlap*2 + problem_type_match*2 + domain_match*1 + recency_bonus`
5. 按层级阈值筛选：
   - L2/L3：`score >= 2`
   - L1：`score >= 1`
6. 命中后按 `filepath` 打开真实文件，读取完整条目再装配进 Context Pack。
   - 排序规则：`score -> L3>L2>L1 -> updated_at -> id`

装配顺序固定为：
1. 先全量加载 L4 + intent（不参与同一打分）
2. 再加载命中的 L3/L2
3. 最后可选补充 0–3 条 L1

一句话总结：  
**提取负责“找出来”，沉淀负责“放进去”，审核负责“定生死”，加载负责“用得上”。**

### 流程图（简化）

#### 1) 沉淀与审核流程

```mermaid
flowchart LR
  A[inbox 对话文件] --> B[memory_processor]
  B --> C[L1 摘要]
  B --> D[L2/L3 候选]
  B --> E[source_manifest 更新]
  D --> F[insights_queue pending]
  F --> G[memory_review]
  G --> H{用户决策}
  H -->|confirm/edit| I[写入 L2/L3]
  H -->|reject| J[不落库]
  H -->|defer| K[保留 pending]
  I --> L[memory_index 更新]
  I --> M[history 月度归档]
  J --> M
  L --> N[source_manifest 推进]
  M --> N
```

#### 2) 新对话加载流程

```mermaid
flowchart LR
  A1[新对话开始] --> B1[context_loader]
  B1 --> C1[L4 全量]
  B1 --> D1[intent 全量]
  B1 --> E1[index 检索]
  E1 --> F1[L2/L3 命中]
  E1 --> G1[L1 近14天匹配]
  C1 --> H1[Context Pack]
  D1 --> H1
  F1 --> H1
  G1 --> H1
  H1 --> I1[回答用户]
```

---

## 现在的闭环规则（重点）

为了避免“半完成”，当前 review 按闭环执行：

1. 决策条目从 `insights_queue.yaml` 的 `pending` 移除（defer 可保留）。
2. confirm/edit 写入正式 L2/L3 文件。
3. 索引 `memory_index.yaml` 同步更新。
4. 审计记录写入 `meta/insights_queue_history/YYYY-MM.yaml`。
5. `source_manifest.yaml` 同步推进状态（如 `l1_done -> load_ready`）。

也就是说：
**不是只改一个 status 就算完成，而是相关文件都同步完成才算结束。**

---

## 记忆分层（通俗版）

| 层级 | 你可以理解为 | 例子                       |
| ---- | ------------ | -------------------------- |
| L1   | 事件记录     | 这次聊了什么、得出什么结论 |
| L2   | 做事习惯     | 你平时怎么推进、怎么沟通   |
| L3   | 思维原则     | 你长期稳定的判断逻辑       |
| L4   | 核心身份     | 你最底层的价值观和边界     |

---

## 哪些内容是你手动维护的？

这几项建议你亲自维护，不自动改：

| 文件                                                 | 作用                 |
| ---------------------------------------------------- | -------------------- |
| `.memory_system/memory/L4_core_identity/core.yaml` | 你的核心价值观       |
| `.memory_system/intent/goals.yaml`                 | 你当前目标           |
| `.memory_system/intent/preferences.yaml`           | 你偏好的交互方式     |
| `.memory_system/intent/constraints.yaml`           | 你当前边界和不做事项 |

---

## 项目架构（文字版）

你可以把整个项目看成 4 个区块：

1. 输入区：放原始对话（待处理素材）
2. 记忆区：放已经确认的长期记忆（L1/L2/L3/L4）
3. 治理区：放队列、索引、台账、归档（保证流程闭环）
4. 规则区：放 prompts 和路由规则（告诉系统怎么做）

核心路径就是：
`inbox -> 提取候选 -> review确认 -> memory落库 -> 索引与归档 -> 下次对话加载`

### 目录结构（主干）

```text
SELF.OS/
├── README.md                              # 项目说明（你现在看的）
├── plan-codex.md                          # 实施计划与阶段目标
├── .agent/
│   ├── rules/self-os.md                   # 首轮路由规则（Echo）
│   └── skills/                            # memory-ingest / memory-review / memory-load
└── .memory_system/
    ├── inbox/conversations/               # 原始 .md 对话入口
    │   └── _testset/                      # 回归测试样本
    ├── memory/                            # 正式记忆库（已确认内容）
    │   ├── L1_episodic/                   # 事件层（每次对话摘要）
    │   │   ├── monthly_digest/            # 月度摘要骨架
    │   │   └── case_library/              # 案例库骨架
    │   ├── L2_procedural/                 # 方法/习惯层
    │   ├── L3_semantic/                   # 原则/认知层
    │   └── L4_core_identity/              # 核心价值观（手动维护）
    ├── intent/                            # 当前目标、偏好、边界（手动维护）
    ├── meta/                              # 流程治理与审计数据
    │   ├── insights_queue.yaml            # 待审核候选（仅 pending）
    │   ├── insights_queue_history/        # 已决策归档（按月 YYYY-MM.yaml）
    │   ├── source_manifest.yaml           # 原始文件处理台账（状态流转）
    │   ├── indexes/memory_index.yaml      # 轻量检索索引
    │   └── vocab.yaml                     # 同义词/主题词骨架（增量维护）
    ├── prompts/                           # 三个核心流程提示词
    │   ├── memory_processor.md            # 提取与初步沉淀
    │   ├── memory_review.md               # 审核与落库闭环
    │   └── context_loader.md              # 新对话加载历史记忆
    ├── protocol.yaml                      # 协议与约束（状态、枚举、预算）
    └── schema_zh.md                       # 字段说明（中英对照）
```

### 最关键的几个文件（优先理解）

1. `.memory_system/inbox/conversations/`：你把对话放进来的入口
2. `.memory_system/meta/insights_queue.yaml`：待你确认的候选池
3. `.memory_system/memory/`：最终沉淀后的正式记忆
4. `.memory_system/meta/indexes/memory_index.yaml`：给加载流程加速用的索引
5. `.memory_system/meta/source_manifest.yaml`：每个原始文件处理到哪一步
6. `.memory_system/prompts/memory_review.md`：决定 review 是否“闭环完成”的规则

---

## 常见问题（FAQ）

### Q1：会不会越来越复杂？

不会。你只要记住两句：

1. 要沉淀：`处理这个文件`
2. 要确认：`review insights_queue`

其余是系统内部在做文件管理。

### Q2：为什么不一步自动落库？

因为自动一步到位容易把“猜测”当“事实”。
现在这套分步流程是为了提高质量和可追溯性。

### Q3：历史会不会越积越大？

会，所以现在已经做了：

1. `queue` 只留待处理项
2. 已处理项按月归档
3. 正式知识在 L2/L3，不重复堆在队列里

---

## 当前状态（你可以放心用）

项目已经跑通核心闭环：

1. 导入 -> 提取 -> 候选
2. review -> 落库 -> 索引
3. 归档 -> 台账推进 -> 下次装配可用

后续再做的，主要是提效，不是重构。

---

## 和 plan-codex 对比：还没完成的内容（后续迭代）

下面这些是当前仍应持续补齐的重点（按优先级整理）：

1. 测试集从“骨架”变成“实战集”
   - `_testset` 里补齐 5–10 段真实历史对话
   - 每段写清 `expectations`（期望提取出的 L1/L2/L3）
2. 指标开始周度记录
   - 处理时长、误报率、首轮 load 成功率、启动摩擦（额外指令数）这些指标要开始持续记
3. `memory-orchestrator` 统一入口 skill
   - 现在三条流程能跑，但统一编排入口还没正式封装完成
4. `vocab.yaml` 从骨架变成真实词表
   - 随真实对话沉淀同义词/主题词，持续提升召回质量
5. 冲突治理规则落到执行层
   - 把 `append / replace / deprecate` 和 `update_rule` 真正用于冲突条目处理
6. L1 控量策略从“有模板”到“有内容”
   - `monthly_digest / case_library` 已有骨架，后续要用真实数据持续填充并参与装配
7. 可选自动化脚本（按需）
   - `memory_stats.py / build_index.py / export_report.py` 仍是后续可选项

补充说明：`plan-codex.md` 里有些任务虽然文件已存在，但 DoD 级别的“稳定验证与指标化”仍未完全打勾，这部分是下一阶段重点。

---

输入以下任意关键词可查看帮助：

```text
/help
/帮助
帮助
如何使用
```

---

*SELF.OS · 让对话变成长期复利*
