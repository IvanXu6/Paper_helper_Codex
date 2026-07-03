# paper_helper_Codex

A public Codex Skill helper collection for academic paper workflows.

This repository focuses on paper writing and review support for literature evidence tracking, citation grounding, evaluation validity, experiment statistics, ARR-style review simulation, and ACL/ARR LaTeX compliance checks.

## Included local Skills

The local Codex Skills are under `paper-skills-src/`:

- `literature-evidence-ledger`: build claim-to-source evidence ledgers for papers and literature reviews.
- `citation-grounding-auditor`: audit whether citations actually support manuscript claims.
- `evaluation-validity-auditor`: check whether evaluation design supports paper conclusions.
- `experiment-statistics-auditor`: review significance, uncertainty, effect sizes, random seeds, and statistical reporting.
- `arr-review-simulator`: simulate ACL Rolling Review style feedback before submission.
- `acl-latex-compliance`: check ACL/ARR LaTeX formatting, anonymity, references, appendix, and submission risks.

## Related official Skill

`jupyter-notebook` is an OpenAI curated Skill and is not vendored in this repository. Install it from `openai/skills` when needed.

## Install local Skills

Copy each directory in `paper-skills-src/` into your Codex user Skills directory:

```powershell
Copy-Item -LiteralPath .\paper-skills-src\* -Destination "$env:USERPROFILE\.codex\skills" -Recurse
```

Restart Codex after installation so the Skills are loaded.

## Reference docs

- `PAPER_RELATED_SKILLS_REFERENCE.zh-CN.md`: Chinese reference page for paper-related Skills.
- `CODEX_SKILLS_README.zh-CN.md`: broader Codex Skills reference and grouping notes.

## Privacy note

This repository intentionally avoids machine-specific absolute paths, usernames, personal contact details, local environment details, and sensitive values. Use generic paths such as `%USERPROFILE%\.codex\skills` or `~/.codex/skills` in public documentation.

## Disclaimer

These Skills are workflow aids. They do not replace official ACL/ARR submission rules, venue-specific author guidelines, statistical review by a qualified methodologist, or manual verification of cited sources.