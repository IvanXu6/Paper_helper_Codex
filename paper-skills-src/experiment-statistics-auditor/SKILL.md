---
name: experiment-statistics-auditor
description: Audit statistical validity in paper experiments. Use for ML/NLP/ACL/ARR papers, significance tests, confidence intervals, effect sizes, sample size, multiple comparisons, random seeds, variance reporting, bootstrap/permutation tests, statistical claims, and Chinese requests such as 显著性检验审计, 统计有效性, 置信区间, 效应量, 多重比较, 随机种子方差.
---

# Experiment Statistics Auditor

## 目标

检查论文实验统计报告是否可靠，尤其是显著性、置信区间、效应量、样本量、随机种子和多重比较问题。

## 审计步骤

1. 提取所有统计性主张：显著优于、稳定提升、鲁棒、泛化、更高效。
2. 检查报告内容：均值、标准差/标准误、置信区间、种子数量、样本数量。
3. 判断测试方法是否匹配：
   - 配对结果：优先配对检验、bootstrap 或 permutation。
   - 多模型多数据集比较：检查多重比较控制。
   - 小样本或非正态：避免机械套用 t-test。
4. 检查实际意义：显著性不等于有意义，要求报告效应量或实际提升幅度。
5. 输出风险与修复建议。

## 常见问题

- 只报告单次运行结果。
- 只报告 p-value，不报告效应量。
- 多个数据集/指标反复比较但未控制多重比较。
- 把微小提升写成重大改进。
- 没有说明随机种子、硬件、训练预算或调参预算。

## 输出表格

| result_claim | reported_stats | missing_stats | statistical_risk | recommended_fix |
|---|---|---|---|---|

## 约束

- 不凭空计算 p-value；必须有原始结果、每种子结果或足够统计量。
- 如果数据不足，明确列出需要用户补充的最小统计材料。