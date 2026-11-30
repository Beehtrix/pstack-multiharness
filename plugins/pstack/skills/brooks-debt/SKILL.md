---
name: brooks-debt
description: "Read-only technical debt assessment that scans six structural decay risks, scores findings with Pain x Spread, classifies intentional vs. accidental debt, and builds a prioritized repayment roadmap. Run ONLY when requested by name (/brooks-debt, brooks-debt) or when explicitly asked for a technical debt audit or debt repayment roadmap. Do not trigger on general code-quality, architecture, refactoring, or infrastructure health discussion."
---

> **Provenance.** Vendored from [hyhmrright/brooks-lint](https://github.com/hyhmrright/brooks-lint) (`skills/brooks-debt/`) by hyhmrright at commit `b383a3d8520563e8967ec9da47584876dce78df1` (MIT License, see [LICENSE.brooks-lint](LICENSE.brooks-lint)). Fork changes: explicit-invocation description, `../brooks-audit/_shared/` paths, removed `metadata` frontmatter key, and closing read-only, language-agnostic discovery, decision-log, and `poteto-mode` hand-off note.

# Brooks-Lint — Tech Debt Assessment

## Setup

Read in order:

1. `../brooks-audit/_shared/common.md` — Iron Law, Project Config, Report Template, Health Score
2. `../brooks-audit/_shared/source-coverage.md` — book coverage, exceptions, tradeoffs
3. `../brooks-audit/_shared/decay-risks.md` — symptom definitions and source attributions
4. `debt-guide.md` (this directory) — the debt classification framework

## Process

**Scope:** if the user did not describe the codebase or point to specific areas, apply
Auto Scope Detection (`../brooks-audit/_shared/common.md`) first.

1. Scan for all six decay risks (Step 1 of the guide); list every finding before scoring
2. Apply the Pain × Spread priority formula and classify debt intent (Steps 2–3 of the guide)
3. Group findings by decay risk (Step 4 of the guide)
4. Output using the Report Template from common.md, plus the Debt Summary Table

**Mode line in report:** `Tech Debt Assessment`

## Fork boundaries and hand-off

- **Read-only.** Output the report in the conversation and never edit code or write files into the project. Skip the History Tracking write to `.brooks-lint-history.json` and the Post-Report Triage writes to `.brooks-lint.yaml` in `../brooks-audit/_shared/common.md`.
- **Language-agnostic discovery.** Discover the project's language, framework, and tooling stack from the repository itself, along with its own lint, type-check, test, and audit commands. Treat those repository-defined commands and configurations as the authoritative source of language-specific standards rather than imposing external language-, framework-, or tool-specific rules.
- **Decision records.** Do not write decision records or introduce a new ADR format. When this audit surfaces a decision worth recording, note it in the report and point to the project's existing decision-log convention, such as `docs/decisions/`.
- **Implementing changes.** Do not apply fixes from this skill. Route any recommended changes through pstack's normal workflow with the **poteto-mode** skill.
