---
name: align-intent
description: Align intent with the user through an interactive browser interview with option-reactive animated visuals, plain-language /bro summaries with expandable details, Submit and Clarify rounds, and live glossary and decision docs. Use for /align-intent, visual grill-with-docs sessions, or resolving ambiguous specs, plans, and issues before writing code.
---

# Align Intent

Interview the user through a live local web page until every branch of the design tree is settled and shared understanding is confirmed. Combines relentless design-tree grilling, active domain modeling (glossary and sparse ADRs), plain-English `/bro` framing, and option-reactive animated visuals.

Bundled runtime assets live beside this file in this skill's directory (`<skill>/`):
- `scripts/grill-server.mjs`: local HTTP + SSE server (`GET /`, `GET /api/state`, `GET /api/events`, `POST /api/answer`, `POST /api/clarify`).
- `scripts/wait-answer.mjs`: one-shot background waiter that exits with new `inbox.jsonl` events (`answer` or `clarify`).
- `assets/grill.html`: interactive UI served automatically by `grill-server.mjs`.

Run the scripts with `node` and the absolute path to this skill directory (`<skill>/scripts/...`).

## Step 1: Research facts before asking anything

Finding facts is your job, never the user's. Before drafting questions:
1. Read the relevant codebase files, open issues, specs, and existing docs (use a read-only subagent for broad codebase lookups so your main context stays clean).
2. Read the repo's glossary if present (`CONTEXT.md`, `GLOSSARY.md`, or `GLOSSARY-MAP.md`) and any decision records (`docs/decisions/` or `docs/adr/`).
3. Note concrete contradictions between what the user said, what the glossary defines, and what the code currently does. Bring those contradictions forward as specific scenarios.

## Step 2: Map the design tree and draft the Round 1 frontier

Model the design as a **decision tree** where each choice unblocks the decisions beneath it:
- Include only **frontier** questions whose prerequisites are already settled. Hold downstream questions for later rounds.
- Word each question so accepting your recommendation takes one click, and pre-select the recommended option (`recommended: true`).
- **Recommend for the best product and end-user outcome, never budget savings:** We are not constrained by implementation budget or shortcut convenience. Always choose `recommended: true` based on what yields the best outcome for the end user and the product across user experience, correctness, performance, maintainability, and code quality—even when it requires more engineering effort.
- Actively challenge domain language: flag fuzzy, overloaded, or conflicting terms against the glossary and add pending terms to `state.glossary` so the user sees terminology crystallizing in the top drawer.

Write every question card with four required layers:
1. **Plain `/bro` summary (`plain`)**: 2-4 short everyday-English sentences explaining what is happening and what the user will see or feel. Cut jargon, type names, and internal architecture from the default view.
2. **Concrete pros and cons on every option (`options[].pros`, `options[].cons`)**: Give every choice 1-3 honest pros and 1-3 honest cons covering end-user impact, performance, maintainability, and code quality so trade-offs are immediately visible on every option card.
3. **Expandable technical details (`details`, `edgeCases`, `codeRefs`)**: Put deeper rationale, code locations, constraints, and corner cases here. The page collapses this inside a native `<details>` drawer so the user expands it only when they want depth.
4. **Option-reactive animated visuals (`options[].visualSvg` or unified `diagramSvg`)**: Every graphic must demonstrate both the question and the **concrete effect of each choice**. Selecting Option A, B, or C in the browser must visibly change the displayed graphic, animation, caption (`visualCaption`), and `implications` chips so the user can inspect what each option actually produces before committing.

Read [references/state-schema.md](references/state-schema.md) before writing `state.json` for the exact JSON shape, option-reactive SVG authoring rules, and custom CSS `@keyframes` field.

## Step 3: Launch the local server and background waiter

1. Create a session directory outside the git working tree (for example `$TMPDIR/align-intent-<topic-slug>` or your harness's scratch directory) and write `state.json` atomically (`tmp` file + rename).
2. Start `scripts/grill-server.mjs --dir <session-dir>` as a persistent background daemon, wait for `GRILL_SERVER_READY http://127.0.0.1:<port>/` (or read `<session-dir>/port.txt`), and open the URL in the user's browser (`open` on macOS, `xdg-open` on Linux). Print the URL in chat.
3. Arm `scripts/wait-answer.mjs --dir <session-dir> --after 0` as a background task, post a brief intro in chat noting how many frontier questions are ready, and end your turn to wait reactively.

Read [references/harness-loop.md](references/harness-loop.md) for the exact background daemon and reactive waiter invocations in Antigravity, Claude Code, Codex, and generic shell harnesses.

## Step 4: Process browser events (`answer` and `clarify`)

Each time `wait-answer.mjs` completes, it prints `{ "lastSeq": N, "received": [ ... ] }`. Re-read `<session-dir>/state.json` fresh from disk before editing so concurrent browser submissions stay intact, then handle every event in `received`:

### When `entry.kind === "answer"`
- Record the user's choice and comment.
- Set `q.status = "settled"` and write a concise `q.agentResolution` confirming the decision and its immediate effect.
- Update `state.glossary` entries (`state: "resolved"`) as terminology settles.
- Recompute the design tree: append newly unblocked follow-up questions (`round: state.round + 1`, `parentQuestionId: q.id`) with their own `/bro` prose, `<details>` deep dive, and option-reactive visuals, and revise or remove questions invalidated by the answer.

### When `entry.kind === "clarify"`
The user pressed **Clarify** to send comments **without committing to any presented option** because the choices were unclear or the question revealed misaligned assumptions.
- Keep the question uncommitted: leave `q.userAnswer` unset.
- Read `entry.comment` (and `entry.previewedChoiceId` if present) carefully, and investigate any new codebase facts or design constraints the user raised.
- Revise the question: rewrite `plain`, `details`, `options` (including each option's `pros` and `cons`), `recommendation`, and option-reactive `visualSvg`s to address their remark, or restructure the tree if they uncovered a foundational requirement.
- Set `q.status = "open"`, remove `q.clarificationRequest`, and set `q.revisionNote` to a concise plain-English note explaining how you updated the question based on their comment.

After processing the batch:
1. Increment `state.version`, update `state.agentMessage`, and set `state.agentStatus` to `"waiting"` (if any question is still `open` or `clarifying`) or `"aligned"` (when the frontier is empty).
2. Write `state.json` atomically (`tmp` + `rename`). The page's SSE stream notifies the user immediately and their next Submit/Clarify or Refresh reloads the updated state.
3. If open or clarifying questions remain (or you want to keep listening for revisions before final sign-off), re-arm `wait-answer.mjs --dir <session-dir> --after <lastSeq>` in the background.
4. Post a concise chat update summarizing what settled, what was revised from Clarify feedback, and any new follow-up questions added.

## Step 5: Confirm alignment, clean up, and write docs

The interview finishes only when:
- Every branch of the design tree is settled (zero `open`, `submitted`, or `clarifying` questions), and
- The user explicitly confirms in chat that you have reached shared understanding.

Once confirmed:
1. Terminate the background `grill-server.mjs` daemon and any running `wait-answer.mjs` task so no orphan processes stay bound.
2. Apply the agreed documentation updates:
   - **Glossary** (`CONTEXT.md` or `GLOSSARY.md`; create `GLOSSARY.md` lazily only if the repo has none and terms were resolved): tight 1-2 sentence definitions plus `_Avoid_` synonyms, completely free of implementation details.
   - **Decisions / ADRs** (`docs/decisions/` or `docs/adr/`, matching the repo's existing convention): record an ADR only when all three hold: **hard to reverse**, **surprising without context**, and **the result of a real trade-off**.
   - **Issues / specs**: update or file the agreed issues and spec notes with the settled decisions.
