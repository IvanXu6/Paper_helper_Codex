---
name: literature-evidence-ledger
description: Build and maintain a paper-focused literature evidence ledger. Use for academic writing, thesis work, ACL/ARR/NLP papers, systematic literature review, related-work organization, claim-to-source tracking, evidence tables, citation planning, DOI/arXiv/PDF source mapping, and Chinese requests such as 文献证据台账, 论文引用证据表, 相关工作整理, 文献综述证据链, 主张-文献对应关系.
---

# Literature Evidence Ledger

## 目标

把论文中的关键主张、引用文献、证据类型和可信度整理成可审计台账。输出应帮助作者知道：每个主张由哪篇文献支撑，支撑强度如何，哪些地方缺文献，哪些引用只适合放在背景而不是证据。

## 工作流

1. 明确范围：论文、章节、研究问题、相关工作或实验结论。
2. 抽取主张：优先抽取摘要、引言、相关工作、方法贡献和结论中的可验证主张。
3. 绑定来源：为每个主张记录文献、DOI/arXiv、页码/章节、引用位置和证据摘要。
4. 标注证据类型：背景、定义、方法来源、数据来源、经验结果、对比结论、理论依据。
5. 评估支撑强度：强、中、弱、缺失、疑似不匹配。
6. 输出台账：使用 Markdown 表格或 CSV 风格表格，保留可复制到论文材料中的结构。

## 建议表头

| 字段 | 含义 |
|---|---|
| claim_id | 主张编号 |
| paper_section | 论文位置 |
| claim | 需要支撑的主张 |
| cited_source | 文献或来源 |
| source_locator | DOI、arXiv、URL、页码、章节 |
| evidence_type | 证据类型 |
| support_level | 强/中/弱/缺失/不匹配 |
| note | 审计说明 |
| action | 保留、补文献、改写、删除、移到背景 |

## 质量要求

- 不得编造文献、页码、DOI、结果数值或作者观点。
- 如果没有原文，只能标为“待核验”，不能假定引用真实支撑主张。
- 对综述类表述区分“领域常识背景”和“需要直接证据的强主张”。
- 对最新研究进展或政策/投稿要求，优先要求用户提供来源，必要时联网核验。

## 输出格式

默认输出中文摘要加台账表格。若用户要求，可输出 BibTeX 检查清单、CSV、Zotero 导入准备表或论文修改建议。