# _testset 骨架说明

这个目录用于存放回归测试用的历史对话样本。

## 目标

- 每次调整 memory_processor / review 规则后，用同一批样本复跑
- 对比提取结果是否变好（更稳定、更少误报/漏报）

## 建议节奏

- 先收集 3 条作为最小集
- 稳定后扩展到 5-10 条
- 每条样本在 `expectations.yaml` 维护期望结果

## 命名建议

- `YYYY-MM-DD_topic_xxx.md`

