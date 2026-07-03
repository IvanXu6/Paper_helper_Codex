# Codex Skills 安装与挂载说明

本文记录本机已安装的 Codex Skills、OpenAI 官方插件现状，以及在 Codex 中自动挂载和手动触发的方法。

## 安装位置

- 用户级 Skills 目录：`%USERPROFILE%\.codex\skills`
- OpenAI 官方插件缓存：`%USERPROFILE%\.codex\plugins\cache`
- 本次安装日期：2026-06-29

## Codex 兼容性审计

本次保留为“已安装”的条目都满足 Codex Skill 的基本装载形态：

- 每个 Skill 都位于 `%USERPROFILE%\.codex\skills\<skill-name>\`
- 每个目录都有 `SKILL.md`
- 没有把 Claude Code 插件市场包、桌面 App 本体或普通仓库根目录当作 Codex Skill 强行挂载
- `humanizer-zh-codex`、`github-repo-orient` 还带有 `agents/openai.yaml`

部分 Skill 来源于通用 `SKILL.md` 生态或 Open Design/Anthropic/NBL 的 Skill 集合，正文里可能仍提到 Claude Code、Anthropic artifacts 或 Open Design，但安装到 Codex 时采用的是标准 `SKILL.md` 目录形态，Codex 可以读取和触发。

## 自动挂载

安装完成后，重启 Codex Desktop。重启后 Codex 会扫描用户级 `skills` 目录，并把其中的 `SKILL.md` 加入可用 Skills。

如果重启后没有生效，检查：

1. Skill 是否在 `%USERPROFILE%\.codex\skills\<skill-name>\SKILL.md`
2. `SKILL.md` 顶部是否有 frontmatter，例如 `name` 和 `description`
3. 是否重启了当前 Codex 进程，而不只是新开一个对话

## 手动触发

Codex 里更稳妥的手动触发方式是直接点名 Skill：

```text
使用 $humanizer-zh-codex 帮我润色这段中文
使用 $github-repo-orient 分析 https://github.com/owner/repo
使用 $nbl.systematic-debugging 诊断这个 bug
使用 $frontend-design 设计这个页面
```

也可以用自然语言触发：

```text
先做系统化调试，不要直接改代码
把这个仓库做一次 GitNexus 前置分析
帮我去 AI 味，但不要改变事实
先写一个实施计划，再开始开发
```

注意：Codex 的 Skill 触发通常不是 Claude Code 那种真实 slash command。`xiaowei-goal` 会把需求整理成 `/goal` 风格命令文本，但 `/goal` 本身是否可执行，取决于当前 Codex 环境是否安装了对应的 goal/automation 能力。

## 已安装 Skills

### 1. Superpowers / NBL Superpowers

来源：

- `CoachSteff/superpowers-skill`
- `icefrag/nbl-superpowers`

已安装：

- `superpowers-skill`
- `nbl.brainstorming`
- `nbl.writing-plans`
- `nbl.using-git-worktrees`
- `nbl.executing-plans`
- `nbl.subagent-driven-development`
- `nbl.parallel-subagent-driven-development`
- `nbl.requesting-code-review`
- `nbl.receiving-code-review`
- `nbl.finishing-a-development-branch`
- `nbl.refactor-clean`
- `nbl.test-coverage`
- `nbl.tech-design`
- `nbl.deep-research`
- `nbl.systematic-debugging`
- `nbl.verification-before-completion`

用途：

- 把开发过程拆成需求澄清、计划、隔离 worktree、执行、审查、验证、收尾
- 强制先澄清和验证，减少直接乱改代码的风险
- 适合复杂开发任务、调试、测试覆盖率、代码审查和分支收尾

建议触发：

```text
使用 $nbl.systematic-debugging 先找根因
使用 $nbl.writing-plans 为这个需求写实施计划
使用 $nbl.verification-before-completion 做完成前验证
```

### 2. OpenAI 官方插件

本机已存在官方插件缓存：

- `openai-bundled`
- `openai-primary-runtime`

这些不是安装在 `skills` 目录里的第三方 Skill，而是 Codex Desktop 插件能力。当前会话已暴露的官方能力包括：

- 浏览器/Chrome 控制
- 文档、PDF、表格、演示文稿处理
- 图片生成
- Skill 安装器、Skill 创建器、插件创建器
- OpenAI 文档查询能力

用途：

- 给 Codex 提供浏览器、文件处理、图片生成、官方文档、插件与 Skill 管理等能力
- 不需要按第三方 Skill 的方式重复安装

建议触发：

```text
用浏览器打开本地页面并截图验证
帮我编辑这个 docx 并渲染检查
查 OpenAI 官方文档确认这个 API 用法
```

### 3. Agent Reach / Xiaowei Goal

来源：

- `siuserxiaowei/xiaowei-goal`

已安装：

- `xiaowei-goal`

用途：

- 把 App、网站、SaaS、SEO、增长、竞品、产品想法整理成可执行的 `/goal` 风格任务
- 强调先联网调研、Deep Research，再落到业务动作和验收标准
- Skill 文本中明确包含 `Agent Reach` 路由说明

建议触发：

```text
使用 $xiaowei-goal，把这个 App 想法整理成可执行 goal
先做 Agent Reach/竞品调研，再给我网站方案
```

### 4. GitNexus / GitHub Repo Orient

来源：

- `Yaohua-Leo/github-repo-orient-skill`

已安装：

- `github-repo-orient`

用途：

- 输入 GitHub 仓库 URL 后，先 clone/refresh 到本地，再结合 README、manifest、入口文件、示例和维护信号做结构化中文报告
- 默认先做轻量仓库定位，再询问是否进入 GitNexus 深度分析
- 适合判断一个仓库能不能二开、学习、集成或落地运行

建议触发：

```text
使用 $github-repo-orient 分析 https://github.com/owner/repo
帮我判断这个仓库是否值得二次开发，并给 GitNexus 后续分析建议
```

### 5. Humanizer-zh

来源：

- `TwilightXQY/humanizer-zh-codex`

已安装：

- `humanizer-zh-codex`

用途：

- 中文文案、论文、报告、README、博客、营销文字去除明显 AI 腔
- 保持事实、术语、引用和格式，不承诺绕过 AI 检测器
- 适合中文润色、改自然、降模板感

建议触发：

```text
使用 $humanizer-zh-codex，把这段中文改得更自然
帮我去 AI 味，但不要改动事实和数据
```

### 6. Open Design 核心设计 Skills

来源：

- `nexu-io/open-design`

已安装核心子集：

- `design-brief`
- `brandkit`
- `frontend-design`
- `frontend-dev`
- `web-artifacts-builder`
- `design-review`
- `image-to-code-skill`
- `impeccable-design-polish`
- `color-expert`
- `full-page-screenshot`

用途：

- 把模糊设计需求整理成结构化设计 brief
- 做品牌视觉、配色、前端界面设计、网页 artifact、图转代码、设计审查和最终 polish
- 适合网页、落地页、仪表盘、移动端页面、品牌板、视觉稿转前端

建议触发：

```text
使用 $design-brief 先把这个网页需求整理成设计规范
使用 $frontend-design 设计一个生产级 dashboard
使用 $image-to-code-skill 根据参考图实现页面
使用 $impeccable-design-polish 审查并打磨这个页面
```

### 7. 论文相关 Skills

详细引用页：[PAPER_RELATED_SKILLS_REFERENCE.zh-CN.md](PAPER_RELATED_SKILLS_REFERENCE.zh-CN.md)

已安装：

- `jupyter-notebook`
- `literature-evidence-ledger`
- `citation-grounding-auditor`
- `evaluation-validity-auditor`
- `experiment-statistics-auditor`
- `arr-review-simulator`
- `acl-latex-compliance`

用途：

- `jupyter-notebook`：处理论文实验 notebook、结果复算、表格和可视化。
- `literature-evidence-ledger`：建立主张、文献、证据类型和支撑强度台账。
- `citation-grounding-auditor`：审计引用是否真正支撑正文主张。
- `evaluation-validity-auditor`：审计实验评估设计是否支撑论文结论。
- `experiment-statistics-auditor`：审计显著性、置信区间、效应量、方差和随机种子。
- `arr-review-simulator`：模拟 ACL Rolling Review 风格审稿意见和 rebuttal 风险。
- `acl-latex-compliance`：检查 ACL/ARR LaTeX 模板、匿名、页数、参考文献和附录合规风险。

建议触发：

```text
使用 $literature-evidence-ledger 为这篇论文建立证据台账
使用 $citation-grounding-auditor 审计引用是否支撑主张
使用 $evaluation-validity-auditor 审计实验设计和结论有效性
使用 $experiment-statistics-auditor 检查统计显著性和方差报告
使用 $arr-review-simulator 模拟 ARR 审稿
使用 $acl-latex-compliance 检查 ACL LaTeX 投稿格式
使用 $jupyter-notebook 复核这个实验 notebook
```
## 未安装或需确认

### Claude-men

目前没有安装。

原因：用 `Claude-men`、`claude-men`、`Claude men`、`SKILL.md` 等关键词没有找到足够明确的 Codex Skill 源仓库。为保证“安装的内容都是用于 Codex 的”，没有把不确定仓库或 Claude Code 插件本体强行安装。

如果你能提供它的 GitHub URL 或准确仓库名，可以按下面方式安装：

```text
安装这个 Codex Skill：https://github.com/<owner>/<repo>
```

## 本次安装命令摘要

使用的是 Codex 自带 `skill-installer`：

```powershell
python %USERPROFILE%\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo <owner>/<repo> --path <skill-path>
```

安装完成后请重启 Codex Desktop，以便自动挂载新 Skills。
