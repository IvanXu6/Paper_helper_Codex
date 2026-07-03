---
name: citation-grounding-auditor
description: Audit whether citations actually ground the claims made in a manuscript. Use for academic papers, theses, related work, literature review, ACL/ARR submissions, citation quality checks, claim-source alignment, hallucinated citation detection, overclaiming review, and Chinese requests such as 引用是否支撑主张, 论文引用审计, 文献引用核查, 引用不匹配检查, 查找虚假或弱引用.
---

# Citation Grounding Auditor

## 目标

检查论文正文中的引用是否真正支撑相邻主张，识别弱引用、错引、过度推断、二手引用冒充一手证据、引用堆砌和可能的幻觉文献。

## 输入优先级

1. 论文正文片段、PDF、LaTeX 或 Markdown。
2. 参考文献列表、BibTeX、DOI、arXiv、链接。
3. 被引用文献原文或摘要。

如果缺少被引用文献原文，明确标注“无法完全核验”，只做基于可见信息的初审。

## 审计步骤

1. 提取引用附近的完整主张，不只看引用前后一个短句。
2. 判断主张类型：定义、背景、方法来源、实验事实、比较结果、因果解释、综述判断。
3. 对照引用来源：核查标题、摘要、方法、结果和限制是否与主张一致。
4. 给出 grounding 等级：
   - A：直接支撑，主张和来源一致。
   - B：基本支撑，但需要更精确表述。
   - C：间接相关，支撑不足。
   - D：不支撑或引用错误。
   - U：来源不足，无法核验。
5. 给出修改建议：补引用、替换引用、降低语气、拆分主张或删除主张。

## 输出表格

| 位置 | 原主张 | 引用 | grounding | 问题 | 建议改法 |
|---|---|---|---|---|---|

## 约束

- 不为了“看起来完整”而补造引用。
- 对强因果、SOTA、首次提出、显著优于等表述提高审计严格度。
- 对引用多个文献支撑一个主张时，逐一说明每篇文献的实际支撑范围。