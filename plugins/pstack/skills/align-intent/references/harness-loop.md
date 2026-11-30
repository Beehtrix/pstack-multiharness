# Harness Loop Reference (Server + Background Waiter)

Canonical script paths (where `SKILL_DIR` is the directory containing `align-intent/SKILL.md`):
- `SERVER="$SKILL_DIR/scripts/grill-server.mjs"`
- `WAITER="$SKILL_DIR/scripts/wait-answer.mjs"`

Choose an isolated session directory outside git, e.g.:
```sh
SESSION_DIR="${TMPDIR:-/tmp}/align-intent-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$SESSION_DIR"
```
Write initial `$SESSION_DIR/state.json` before starting the server.

## 1. Antigravity (AGY)

Antigravity supports daemon commands and reactive background-task wakeups via `run_command` and `manage_task`.

Start the server as a daemon (`IsDaemon: true`, `WaitMsBeforeAsync: 1500`):
```sh
node "$SKILL_DIR/scripts/grill-server.mjs" --dir "$SESSION_DIR"
```
Read the URL and open the browser:
```sh
PORT=$(cat "$SESSION_DIR/port.txt")
URL="http://127.0.0.1:${PORT}/"
open "$URL" 2>/dev/null || xdg-open "$URL" 2>/dev/null || true
echo "$URL"
```
Arm the one-shot waiter as a background task (`IsDaemon: false`, `WaitMsBeforeAsync: 500`, omit polling):
```sh
node "$SKILL_DIR/scripts/wait-answer.mjs" --dir "$SESSION_DIR" --after 0
```
End your turn with no more tool calls. When the user clicks **Submit** or **Clarify**, `wait-answer.mjs` exits `0` with `{ lastSeq, received }`, waking you automatically. After updating `state.json` atomically, re-arm `wait-answer.mjs --dir "$SESSION_DIR" --after <lastSeq>` and end your turn again.

When finished, call `manage_task` (`Action: "list"` then `"kill"`) to terminate the server daemon and any waiting task.

## 2. Claude Code

Claude Code supports background shell tasks via `Bash` with `run_in_background: true` (the harness notifies you when a background task completes).

Start the server in the background (`run_in_background: true`):
```sh
node "$SKILL_DIR/scripts/grill-server.mjs" --dir "$SESSION_DIR"
```
Wait briefly for `$SESSION_DIR/port.txt`, open the browser URL, and start the waiter with `run_in_background: true`:
```sh
node "$SKILL_DIR/scripts/wait-answer.mjs" --dir "$SESSION_DIR" --after 0
```
End your turn. When the waiter finishes, Claude Code wakes you with its JSON output; update `state.json` atomically, re-arm the waiter with `--after <lastSeq>` (`run_in_background: true`), and reply concisely. Kill the server PID (`kill` / `TaskStop`) on completion.

## 3. Codex, OpenCode, Pi, OMP & generic shell harnesses

For harnesses without reactive background-task wakeups (or where every shell command runs synchronously):
1. Detach `grill-server.mjs` and record its PID so you can stop it cleanly at the end:
   ```sh
   nohup node "$SKILL_DIR/scripts/grill-server.mjs" \
     --dir "$SESSION_DIR" >"$SESSION_DIR/server.log" 2>&1 </dev/null &
   echo $! > "$SESSION_DIR/server.pid"
   ```
   Wait up to 3 seconds for `$SESSION_DIR/port.txt`, open `http://127.0.0.1:<port>/`, and print the URL in chat.
2. Choose one of two wait loops depending on whether your shell tool supports long-running commands:
   - **Blocking waiter (if long commands are allowed):** run `node "$WAITER" --dir "$SESSION_DIR" --after <lastSeq> --timeout 300`. Exit `0` returns `{ lastSeq, received }`; exit `124` means timeout (check with the user or re-run).
   - **Turn-based fallback (if commands have short timeouts):** tell the user the URL and ask them to submit or clarify in the browser and type a quick ping in chat (or reply directly); on the next turn read all lines in `$SESSION_DIR/inbox.jsonl` with `seq > lastSeq` by running `node "$WAITER" --dir "$SESSION_DIR" --after <lastSeq> --timeout 1`.
3. On completion, stop the detached server:
   ```sh
   kill "$(cat "$SESSION_DIR/server.pid")" 2>/dev/null || true
   ```

## Safety checks for every harness

- Always bind only to `127.0.0.1` (default in `grill-server.mjs`).
- Never use `sleep` loops to poll `inbox.jsonl`; always use `wait-answer.mjs`.
- Always pass `--after <lastSeq>` using the highest `seq` returned by the previous batch so concurrent submissions are never skipped or replayed.
- Always stop `grill-server.mjs` and any active `wait-answer.mjs` once alignment is confirmed.
