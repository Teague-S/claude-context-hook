# claude-context-hook

A Claude Code hook that injects current context-window usage into the model's conversation as a `<system-reminder>`. Claude Code shows a context-% HUD to the human; this closes the loop and tells the model too.

## What it does

Fires on **UserPromptSubmit** (every turn) and **SessionStart** (once per session). Reads the transcript JSONL, finds the most recent assistant message with a `message.usage` block, computes:

```
total context = input_tokens + cache_read_input_tokens + cache_creation_input_tokens
```

…and emits one line via `hookSpecificOutput.additionalContext`:

```
Context: 47% used (94k / 200k tokens, ~106k headroom remaining).
```

Output tokens are NOT counted (they aren't in the next turn's input context). Model is detected from the transcript (`message.model`), not the hook payload. Model→limit table is calibrated against Claude Code's own statusline `context_window.remaining_percentage`: Opus 4.x and Sonnet 4.x → 1M, Haiku 4.x → 200k, default 200k.

Fails silent on any error — never blocks a turn. Tail-reads only the last 512KB of the transcript so it stays fast on large sessions.

## Files

- `context-injector.mjs` — the hook itself. Single file, Node built-ins only (`fs`, `path` not needed, just `node:fs`).
- `fixture-transcript.jsonl` — synthetic 2-turn transcript used to verify the math (94k of 200k → 47%).
- `README.md` — this file.

## Install

Requires Node 18+ (uses `node:fs` and `node:url` built-ins only — no dependencies).

1. Copy `context-injector.mjs` into your Claude Code hooks directory:

   ```bash
   # macOS / Linux
   mkdir -p ~/.claude/hooks
   cp context-injector.mjs ~/.claude/hooks/context-injector.mjs
   ```

   ```powershell
   # Windows (PowerShell)
   New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\hooks" | Out-Null
   Copy-Item context-injector.mjs "$env:USERPROFILE\.claude\hooks\context-injector.mjs"
   ```

2. Back up `~/.claude/settings.json` before editing.

3. Add a new entry to **both** the `hooks.UserPromptSubmit` array and the `hooks.SessionStart` array in `~/.claude/settings.json`:

   ```json
   {
     "hooks": [
       {
         "type": "command",
         "command": "node \"${CLAUDE_CONFIG_DIR:-$HOME/.claude}/hooks/context-injector.mjs\""
       }
     ]
   }
   ```

   Leave existing entries in those arrays untouched. The `${CLAUDE_CONFIG_DIR:-$HOME/.claude}` form works on Linux/macOS; Windows users may need to substitute an explicit path (e.g. `%USERPROFILE%\.claude\hooks\context-injector.mjs`) depending on how their settings file resolves env vars.

4. Restart `claude` (or start a new session). The hook fires on every prompt.

## Verify

Round-trip with the fixture:

```bash
echo '{"transcript_path":"./fixture-transcript.jsonl","session_id":"test","hook_event_name":"UserPromptSubmit"}' \
  | node context-injector.mjs
```

Expected output (the bundled fixture uses `claude-opus-4-7` → 1M limit):

```json
{"continue":true,"hookSpecificOutput":{"hookEventName":"UserPromptSubmit","additionalContext":"Context: 9% used (94k / 1000k tokens, ~906k headroom remaining)."}}
```

End-to-end — open a fresh `claude` session in any folder and run:

```
claude --print "Read your system-reminders this turn and report your current context percentage verbatim."
```

The model should quote a line like `Context: NN% used (Xk / Yk tokens, ~Zk headroom remaining).` from a system-reminder it received that turn.

## Uninstall

1. Remove the two entries you added from `hooks.SessionStart` and `hooks.UserPromptSubmit` in `~/.claude/settings.json` (or restore your backup).
2. Delete `~/.claude/hooks/context-injector.mjs`.

## Notes

- Standalone — no plugin framework coupling. Drop the file in `~/.claude/hooks/` and wire it into `settings.json`.
- The model→limit table is intentionally minimal. If a future model ships with a non-200k context window not yet matched by `MODEL_LIMITS`, add a regex entry. The fallback (200k) is conservative — it under-reports headroom rather than over.
- Fresh sessions before the first assistant turn emit `{continue:true, suppressOutput:true}` — no noisy placeholder.
- Related: [anthropics/claude-code#36678](https://github.com/anthropics/claude-code/issues/36678) is the upstream feature request proposing first-party exposure of context-window usage to the model. This hook is a working third-party implementation of one of its proposed options (system-reminder injection).
