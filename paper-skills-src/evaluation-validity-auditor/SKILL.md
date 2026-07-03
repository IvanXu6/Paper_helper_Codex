---
name: evaluation-validity-auditor
description: Audit whether a paper's evaluation design supports its claims. Use for ML/NLP/ACL/ARR papers, experiment design review, benchmark validity, metric choice, baseline fairness, ablation design, dataset split leakage, external validity, conclusion overreach, and Chinese requests such as 实验评估有效性审计, 指标是否合理, baseline 是否公平, 消融实验是否充分, 结论是否被实验支持.
---

# Evaluation Validity Auditor

## 目标

审计论文实验评估是否足以支撑论文主张，重点关注任务定义、数据集、指标、baseline、公平性、消融、鲁棒性和结论边界。

## 审计维度

1. 主张-实验对应：每个核心贡献是否有直接实验支撑。
2. 数据有效性：数据集是否适配任务，划分是否清楚，是否存在泄漏或重复样本。
3. 指标有效性：指标是否衡量了论文真正声称改善的能力。
4. baseline 公平性：是否使用强 baseline、相同资源、相同数据、合理调参。
5. 消融实验：是否隔离关键组件，而不是只展示整模型结果。
6. 鲁棒性与泛化：跨数据集、跨语言、跨领域、随机种子、错误分析是否充分。
7. 结论边界：实验结论是否超过证据范围。

## 输出结构

先给总体风险等级，再给表格：

| claim | required_evidence | provided_evidence | validity_risk | fix |
|---|---|---|---|---|

风险等级：

- Low：证据与主张匹配，主要是表述优化。
- Medium：有证据但不完整，需要补实验或降语气。
- High：关键主张缺乏直接支撑，可能影响论文接受。

## 约束

- 不把“指标提高”自动等同于“方法更好”；检查指标是否对应目标能力。
- 不只看平均值；关注方差、种子、数据规模和统计稳定性。
- 对新的 benchmark 或自建数据集要求更严格的数据说明和偏差讨论。