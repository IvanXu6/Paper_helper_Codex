---
name: arr-review-simulator
description: Simulate an ACL Rolling Review style review for NLP/ACL/ARR manuscripts. Use for pre-submission review, rebuttal preparation, paper weakness discovery, soundness/excitement/reproducibility assessment, reviewer questions, meta-review risk, and Chinese requests such as ARR 模拟审稿, ACL 审稿意见, NLP 论文预审, rebuttal 准备, 找论文弱点.
---

# ARR Review Simulator

## 目标

以 ACL Rolling Review 风格模拟审稿，帮助作者提前发现论文在新颖性、可靠性、实验充分性、写作清晰度、可复现性和伦理讨论上的风险。

## 评审流程

1. 快速概括论文贡献，不超过 5 句。
2. 分别从支持者和怀疑者角度阅读论文。
3. 给出主要优点、主要缺点、需要作者回应的问题。
4. 按审稿维度给出定性评分建议。若用户需要精确评分，应提醒以当年 ARR 官方表格为准。
5. 给出 rebuttal 优先级：必须回应、建议回应、可选回应。

## 输出结构

- Summary
- Strengths
- Weaknesses
- Questions for Authors
- Reproducibility and Ethics Notes
- Score Risk
- Rebuttal Priorities
- Revision Checklist

## 审稿重点

- 主张是否被实验和引用支撑。
- 方法是否足够新，和最接近工作相比差异是否清楚。
- baseline 是否强且公平。
- 实验是否覆盖核心假设。
- 错误分析、消融、统计报告是否足以说服审稿人。
- 写作是否存在贡献夸大、术语混乱、图表不可读。

## 约束

- 这是模拟审稿，不代表真实 ARR 结果。
- ARR 表格、评分项和政策可能变化；涉及正式提交时应核对当年官方 CFP 和 review form。
- 不为了“严厉”而制造不存在的问题；每个批评应绑定论文证据。