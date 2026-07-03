---
name: acl-latex-compliance
description: Check ACL/ARR-style LaTeX submission compliance. Use for ACL, EMNLP, NAACL, EACL, ARR, NLP paper LaTeX, anonymity, page limits, bibliography, appendix, camera-ready checks, template usage, formatting risks, and Chinese requests such as ACL LaTeX 合规检查, ARR 投稿格式, 匿名检查, 页数限制, 参考文献格式, camera-ready 检查.
---

# ACL LaTeX Compliance

## 目标

检查 ACL/ARR 论文 LaTeX 项目的投稿格式风险，重点是模板、匿名、页数、参考文献、附录、图表、宏包和 camera-ready 差异。

## 检查顺序

1. 定位主 TeX 文件、style 文件、BibTeX 文件和编译方式。
2. 确认使用目标会议/ARR 官方模板；若模板年份或 venue 不明确，要求用户确认。
3. 检查匿名提交：
   - 作者名、机构、致谢、项目链接、数据路径、PDF metadata。
   - 自引用是否泄露身份。
4. 检查结构：
   - 摘要、正文、limitations、ethics、references、appendix。
   - 页数和附录是否符合目标 venue。
5. 检查图表和公式：
   - 字体过小、表格溢出、图片分辨率、caption 信息不足。
6. 检查参考文献：
   - BibTeX 缺字段、重复条目、非规范 venue、URL/DOI 格式。
7. 给出风险等级和修复建议。

## 输出表格

| check | status | evidence | risk | fix |
|---|---|---|---|---|

## 约束

- ACL/ARR 规则会随年份变化。正式提交前必须核对目标会议或 ARR 官方最新 CFP、author guideline 和 style 文件。
- 不直接断言“合规”除非已经看到模板、PDF 或编译输出。
- 对不确定项标为“需人工确认”，不要猜测。