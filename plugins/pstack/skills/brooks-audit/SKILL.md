---
name: brooks-audit
description: "Read-only architecture audit that maps the module dependency graph (Mermaid), detects circular dependencies, checks layering integrity, assesses testability seams, and checks Conway's Law alignment (plus an optional codebase onboarding tour). Run ONLY when requested by name (/brooks-audit, brooks-audit) or when explicitly asked for a dependency-graph or cycle architecture audit. Use architecture-auditor instead for system boundaries, component ownership, contracts, and state lifecycles; use codebase-auditor for whole-codebase code-level health and security; use architect for pre-implementation design; use improve-codebase-architecture for refactoring proposals. Do not trigger on general code-quality, architecture, or refactoring discussion."
---

> **Provenance.** Vendored from [hyhmrright/brooks-lint](https://github.com/hyhmrright/brooks-lint) (`skills/brooks-audit/`) by hyhmrright at commit `b383a3d8520563e8967ec9da47584876dce78df1` (MIT License, see [LICENSE.brooks-lint](LICENSE.brooks-lint)). Fork changes: explicit-invocation description, local `_shared/` paths, removed `metadata` frontmatter key, and closing read-only, language-agnostic discovery, decision-log, and `poteto-mode` hand-off note.

# Brooks-Lint — Architecture Audit

## Setup

Read in order:

1. `_shared/common.md` — Iron Law, Project Config, Report Template, Health Score
2. `_shared/source-coverage.md` — book coverage, exceptions, tradeoffs
3. `_shared/decay-risks.md` — symptom definitions and source attributions
4. `architecture-guide.md` (this directory) — the audit framework

## Process

**Onboarding mode:** If the user asks for an onboarding report, codebase tour, or
"explain this codebase to a new developer", read `onboarding-guide.md` from this
directory and follow it instead of `architecture-guide.md`. This mode explains rather
than diagnoses — no Health Score, no Iron Law findings.

**Scope:** if the user did not specify files or a directory, apply Auto Scope Detection
(`_shared/common.md`) first.

1. Gather codebase context and draw the module dependency graph as Mermaid (Steps 0–1 of the guide)
2. Scan for each decay risk in the order specified (Steps 2–4 of the guide)
3. Run the Testability Seam Assessment (Step 5 of the guide)
4. Run the Conway's Law check (Step 6 of the guide)
5. Assign node colors after all findings, then output using the Report Template from common.md — Mermaid graph FIRST, then Findings

**Mode line in report:** `Architecture Audit`

## Fork boundaries and hand-off

- **Read-only.** Output the report in the conversation and never edit code or write files into the project. Skip the History Tracking write to `.brooks-lint-history.json` and the Post-Report Triage writes to `.brooks-lint.yaml` in `_shared/common.md`.
- **Language-agnostic discovery.** Discover the project's language, framework, and tooling stack from the repository itself, along with its own lint, type-check, test, and audit commands. Treat those repository-defined commands and configurations as the authoritative source of language-specific standards rather than imposing external language-, framework-, or tool-specific rules.
- **Decision records.** Do not write decision records or introduce a new ADR format. When this audit surfaces a decision worth recording, note it in the report and point to the project's existing decision-log convention, such as `docs/decisions/`.
- **Implementing changes.** Do not apply fixes from this skill. Route any recommended changes through pstack's normal workflow with the **poteto-mode** skill.
