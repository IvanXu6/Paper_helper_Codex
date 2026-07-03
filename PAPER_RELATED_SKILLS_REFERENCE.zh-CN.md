# 论文相关 Codex Skills 引用页

本文统一记录论文写作、文献证据、实验审计、ARR/ACL 投稿相关 Skills。安装位置均为：`%USERPROFILE%\.codex\skills`。

## 总览

| Skill | 类型 | 主要作用 | 推荐触发方式 |
|---|---|---|---|
| `jupyter-notebook` | 官方数据分析 Skill | 处理、分析、执行和修改 Jupyter Notebook，适合实验复现、结果表格、可视化和数据检查。 | `使用 $jupyter-notebook 分析这个实验 notebook` |
| `literature-evidence-ledger` | 论文证据台账 | 建立“主张-文献-证据类型-支撑强度”台账，适合文献综述和相关工作证据链。 | `使用 $literature-evidence-ledger 为这篇论文建立证据台账` |
| `citation-grounding-auditor` | 引用支撑审计 | 检查引用是否真的支撑正文主张，识别弱引用、错引、过度推断和疑似幻觉引用。 | `使用 $citation-grounding-auditor 审计这些引用是否支撑主张` |
| `evaluation-validity-auditor` | 评估有效性审计 | 检查实验设计、数据集、指标、baseline、消融和结论是否匹配。 | `使用 $evaluation-validity-auditor 审计这篇论文的实验有效性` |
| `experiment-statistics-auditor` | 实验统计审计 | 检查显著性、置信区间、效应量、随机种子、方差和多重比较问题。 | `使用 $experiment-statistics-auditor 检查这些实验结果的统计可靠性` |
| `arr-review-simulator` | ARR 模拟审稿 | 生成 ACL Rolling Review 风格预审意见、问题清单和 rebuttal 优先级。 | `使用 $arr-review-simulator 模拟 ARR 审稿` |
| `acl-latex-compliance` | ACL/ARR LaTeX 合规 | 检查 ACL/ARR LaTeX 模板、匿名、页数、参考文献、附录和 camera-ready 风险。 | `使用 $acl-latex-compliance 检查这个 LaTeX 项目` |

## 推荐组合

### 写论文前期：文献和主张管理

1. `literature-evidence-ledger`：先把文献证据和主张建成台账。
2. `citation-grounding-auditor`：再检查正文引用是否真正支撑主张。

适用场景：相关工作、引言、文献综述、论文贡献陈述。

### 实验完成后：实验可信度审计

1. `evaluation-validity-auditor`：检查实验设计能不能支撑论文结论。
2. `experiment-statistics-auditor`：检查统计显著性、方差、种子和效应量。
3. `jupyter-notebook`：在 notebook 中复核结果、重算表格或生成图。

适用场景：实验章节、结果表、消融实验、benchmark 对比。

### 投稿前：审稿和格式风险

1. `arr-review-simulator`：模拟 ARR/ACL 审稿，提前暴露主要弱点。
2. `acl-latex-compliance`：检查 LaTeX、匿名、页数、引用和附录格式。
3. `citation-grounding-auditor`：对强主张和关键引用做最后一轮 grounding。

适用场景：ACL、EMNLP、NAACL、EACL、ARR 投稿前检查。

## 单个 Skill 说明

### `jupyter-notebook`

来源：OpenAI curated Skill。

作用：处理 Jupyter Notebook，包括读取 notebook 结构、检查代码单元、运行分析、整理实验结果、生成图表、修复 notebook 中的数据处理或可视化逻辑。

论文用途：实验复现、指标重算、消融表格生成、错误分析 notebook 整理、统计图生成。

### `literature-evidence-ledger`

来源：本地创建的论文相关 Codex Skill。

作用：把论文中的关键主张、引用文献、证据类型和支撑强度整理成可审计台账。它强调“每个主张必须能追溯到文献或数据”。

输出通常包括：`claim_id`、论文位置、主张、引用来源、DOI/arXiv/页码、证据类型、支撑强度、修改建议。

### `citation-grounding-auditor`

来源：本地创建的论文相关 Codex Skill。

作用：检查引用是否真正支撑正文主张。它适合发现引用堆砌、错引、弱引用、二手引用冒充一手证据、引用不匹配和可能的幻觉文献。

典型输出：引用位置、原主张、引用、grounding 等级、问题、建议改法。

### `evaluation-validity-auditor`

来源：本地创建的论文相关 Codex Skill。

作用：审计实验评估设计是否能支撑论文结论，重点看数据集、指标、baseline、公平性、消融、泛化和结论边界。

适合在论文实验章节初稿完成后使用，优先找出“实验不支持结论”的高风险问题。

### `experiment-statistics-auditor`

来源：本地创建的论文相关 Codex Skill。

作用：检查实验统计报告是否可靠，包括显著性检验、置信区间、效应量、样本量、随机种子、多重比较和方差报告。

它不会凭空计算 p-value；如果缺少原始结果或每种子结果，会明确列出需要补充的数据。

### `arr-review-simulator`

来源：本地创建的论文相关 Codex Skill。

作用：模拟 ACL Rolling Review 风格审稿，输出 summary、strengths、weaknesses、questions、reproducibility/ethics notes、score risk 和 rebuttal priorities。

注意：这是模拟审稿，不代表真实 ARR 结果；正式提交前仍需核对当年官方 review form。

### `acl-latex-compliance`

来源：本地创建的论文相关 Codex Skill。

作用：检查 ACL/ARR LaTeX 投稿格式风险，包括模板、匿名、页数、参考文献、附录、图表、宏包和 camera-ready 差异。

注意：ACL/ARR 规则会随年份变化。正式提交前必须核对目标会议或 ARR 官方最新 CFP、author guideline 和 style 文件。

## 安装和挂载状态

这些 Skills 均已安装到用户级目录，并有 `SKILL.md`：

```text
%USERPROFILE%\.codex\skills\jupyter-notebook
%USERPROFILE%\.codex\skills\literature-evidence-ledger
%USERPROFILE%\.codex\skills\citation-grounding-auditor
%USERPROFILE%\.codex\skills\evaluation-validity-auditor
%USERPROFILE%\.codex\skills\experiment-statistics-auditor
%USERPROFILE%\.codex\skills\arr-review-simulator
%USERPROFILE%\.codex\skills\acl-latex-compliance
```

重启 Codex Desktop 后会自动扫描并挂载。手动触发时直接写 `$skill-name` 最稳。