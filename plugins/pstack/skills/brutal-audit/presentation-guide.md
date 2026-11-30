# Brutal Audit HTML Presentation Guide

Read this guide only at Step 4, after `$RUN_DIR/reconciled.md` is verified complete.

Build one self-contained HTML file at `$RUN_DIR/presentation.html` that presents the reconciler's complete final report as an interactive, executive-and-engineer-readable presentation.

## Non-Negotiable Rules

- **Comprehensive, never abridged.** Every finding from all four groups (`Confirmed by both`, `Confirmed, single source`, `Not supported`, `Unresolved`), every contradiction, every entry in `Decisions worth revisiting`, and every point in `About the audits` must appear in full with its file/line citations, code evidence, and recommended next step.
- **Standalone offline HTML.** Inline all CSS and vanilla JavaScript. Zero CDN stylesheets, fonts, or scripts so the file works directly via `file://` or as a published Artifact.
- **Safe HTML escaping.** Escape `<`, `>`, `&`, and quotes inside all code snippets, file paths, and quoted auditor prose so repository symbols or generics never break markup.
- **Opinion boundary stays visible.** Keep `Decisions worth revisiting` visually distinct from evidenced findings with an explicit `OPINION — NOT COUNTED TOWARD VERDICT` banner and badge.

## Layout and Sections

Structure the page with a sticky top navigation bar (or left sidebar on desktop, top bar on mobile), light/dark theme toggle (respecting `prefers-color-scheme` by default), print-friendly CSS (`@media print` expands all details), and clear typography using system UI + monospace font stacks:

1. **Hero / Verdict Header**
   - Repository name, pinned commit SHA, audit date, and panel badge (`Auditor A: Antigravity Gemini 4 Neon XHigh`, `Auditor B: Claude Opus Max`, `Reconciler: Claude Fable High`).
   - Prominent color-coded verdict pill (`PASS` green, `CONCERNS` amber, `FAIL` red, `BLOCKED` slate) with the reconciler's verdict justification sentence.
   - KPI summary strip: counts for `Confirmed by both`, `Confirmed (single source)`, `Not supported`, `Unresolved`, `Contradictions`, and `Decisions revisited (opinion)`.
2. **Top 3 Consequential Confirmed Findings**
   - Featured callout cards right below the hero showing priority (`P0`-`P3`), affected boundary, source (`Both`, `Auditor A`, or `Auditor B`), concrete impact, code citations, and smallest safe next step.
3. **Interactive Findings Explorer (The Four Groups)**
   - Filter controls by group (`All`, `Confirmed by both`, `Confirmed, single source`, `Not supported`, `Unresolved`), by priority (`P0`-`P3`), by auditor (`Both`, `Auditor A`, `Auditor B`), and a live keyword search box.
   - Each finding rendered as an expandable card (`<details open>` for confirmed findings, `<details>` for not-supported/unresolved) with:
     - Priority badge, group badge, and auditor attribution badge.
     - Affected boundary and clickable/copyable repo-relative `path:line` citations.
     - Reconciler's verified evidence from the code, consequence at current scale, and smallest safe next step (or what the code showed instead for `Not supported`, or what settles it for `Unresolved`).
4. **Contradictions**
   - Side-by-side comparison cards showing `Auditor A claimed`, `Auditor B claimed`, `What the code shows`, and a highlighted `Reconciler ruling` block. Omit empty table/placeholder noise if zero contradictions occurred and state `No contradictions between the two audits.`
5. **Decisions Worth Revisiting (Opinion Only)**
   - Visually separated section with an explicit callout banner noting that this section is opinion only, not counted toward the verdict, and that two models agreeing on a design preference is weak evidence.
   - One three-column comparison card per decision: `Auditor A (Neon XHigh)`, `Auditor B (Opus Max)`, and `Reconciler (Fable High)`, each with a clear `Keep` / `Revisit` / `Mixed` stance badge and reasoning.
6. **About the Audits (Meta-Observations & Coverage)**
   - Blind spots neither auditor examined, coverage asymmetries between Auditor A and Auditor B, verification gaps, and methodological notes.
7. **Appendix / Provenance**
   - Exact file paths for `reconciled.md`, `auditor-neon.md`, and `auditor-opus.md` inside `$RUN_DIR` (or collapsible raw-report tabs if compact enough without bloating the file).

## Quick Verification Before Finishing

After writing `$RUN_DIR/presentation.html`, verify with a quick script (e.g., Python or Node):
- File is non-empty and starts with `<!DOCTYPE html>`.
- Every finding heading or ID from `$RUN_DIR/reconciled.md` appears in the HTML.
- No placeholder strings (`TODO`, `TBD`, `[insert`, `<PATH_A>`, `<BASE_SHA>`) remain.
- Inline `<script>` syntax parses cleanly (`node --check` on extracted script block if JS is present).
