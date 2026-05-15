---
name: agent-iron-rules
description: 24 hard rules learned from production agent failures. Use as a checklist when building autonomous pipelines (Mode D/E), cron jobs, or dispatching CLI tools. Covers: long-running process safety, model fallback hazards, macOS BSD-tool quirks, npm package hallucination, CI permissions, dispatch ordering, and silent-death traps.
---

# Iron Rules — Production Agent Operations

These are **rules that have caused real failures** in 24/7 agent deployments. Every rule has a dollar cost or downtime story behind it. Treat violations as bugs.

## Long-Running Process Safety

### Rule 1 — Background pipelines need explicit long timeouts
Mode D/E (multi-stage autonomous pipelines) take 40+ minutes. Default 30-min exec timeout will kill them mid-run.
- ✅ `exec(timeout: 7200)` (2h)
- ✅ Run via `nohup ... > /tmp/log.log 2>&1 &`, watch via `tail -f`
- ❌ Pipe to `head/tail/grep` — `set -euo pipefail` + SIGPIPE = silent death

### Rule 11 — Never pipe long-running scripts
```bash
# WRONG: SIGPIPE kills script silently when head closes
nohup bash run-mode-d.sh ... | head -100

# RIGHT
nohup bash run-mode-d.sh ... > /tmp/mode-d.log 2>&1 &
tail -f /tmp/mode-d.log
```

### Rule 18 — Hourly zombie sweep for CLI agents
A `claude` CLI process ran for **12 days** silently consuming weekly quota before discovery. Run an hourly cron that kills any `claude`/`codex`/`copilot` process older than 4h and alerts.

## Bash + macOS Compatibility

### Rule 4 — BSD vs GNU tool differences
| GNU/Linux | macOS replacement |
|-----------|-------------------|
| `timeout` | `gtimeout` (brew install coreutils) |
| `lsof` | `/usr/sbin/lsof` (PATH may differ) |
| `ss` / `netstat` | `lsof -i` |
| `date -d` | `date -j -f` |

### Rule 12 — `set -e` + undefined function = silent exit
Calling a function before it's defined under `set -euo pipefail` kills the script with **no error message**.
```bash
# Guard with type check
type notify &>/dev/null && notify "starting" || echo "[warn] notify undefined"
```

### Rule 6 — Lock file mutual exclusion for pipeline modes
Mode A/D/E share `/tmp/agent-mode.lock`. Lock includes PID + mode name + timestamp. Stale locks are auto-cleared when the PID is gone.

## Model Routing Hazards

### Rule 13 — CLI help text ≠ actual model availability
`copilot --help` lists every model the CLI knows, but your account tier may not have access. Always probe before deploying:
```bash
copilot -p "test" --model claude-opus-4.7 -s
```

### Rule 19 — Copilot CLI: `-p` must come last
- ✅ `copilot --model gpt-5.4 -s -p "your prompt"`
- ❌ `copilot -p "prompt" --model gpt-5.4 -s` ← `-p` consumes `--model` as part of prompt

### Rule 20 — Quota-aware fallback chains
When weekly quota drops below threshold, switch primary model **explicitly**, don't rely on automatic fallback. Cron jobs especially must declare their model — empty `model` field = silent fallback to expensive default.

## NPM / CI Pitfalls

### Rule 7 — Validate AI-suggested package names
LLMs hallucinate package names that look real (e.g. `@capacitor-community/in-app-purchases-2`). Always:
```bash
npm view <package> version
```
before adding to `package.json`. CI failure starts here.

### Rule 8 — GitHub Release upload needs explicit permission
Workflows using `softprops/action-gh-release`:
```yaml
permissions:
  contents: write
```
Otherwise: `Resource not accessible by integration`.

### Rule 16 — SRI hash must be verified before deploy
Wrong `integrity` attribute = browser refuses to load entire library.
```bash
curl -s <cdn-url> | openssl dgst -sha384 -binary | openssl base64 -A
```

## Pipeline Discipline

### Rule 3 — Code/test agents must be dispatched via subprocess
Don't inline-write code in the orchestrator agent. Always dispatch to a child CLI (`codex exec`, `claude --print`, etc.) so the work is isolated and replayable.

### Rule 9 — Mode-E debate output: append-only writes
```bash
# WRONG: log() tees to stdout AND file → duplicate writes
log "$AGENT_OUTPUT"

# RIGHT
echo "$AGENT_OUTPUT" >> "$RUN_LOG"
```

### Rule 17 — All pipeline modes must emit completion events
Success or failure → push notification to your event channel. Don't rely on the user to check.

## Notification Best Practices

### Rule 2 — Direct push notification, not framework events
For per-stage progress (Phase 1 done, Round 2 starting, etc.), use direct API calls (Telegram Bot API, Slack webhook, etc.) — don't depend on framework event bus that may broadcast to wrong recipients.

### Rule 14 — Always wrap external CLI calls with `gtimeout`
After a 2-hour hang incident:
```bash
gtimeout 15 your-cli-tool ...
```
Especially for status/usage CLIs that may hit network issues.

## Application-Specific

### Rule 10 — Scan newly-installed skills for malicious code
Check for: `eval`, `exec`, `fetch`, `env` reads, `base64` decode, prompt injection markers, hidden Unicode. After supply-chain incidents, treat third-party skill registries as **untrusted by default**.

### Rule 15 — Event broadcasting needs targeting
A `system event --text` call that broadcasts to all paired users will leak context. Use targeted notification scripts (e.g. `notify-user.sh` wrappers that resolve to a single recipient) instead.

### Rule 21 — Disable third-party skill registry installs in untrusted environments
After supply-chain attacks (e.g. litellm 2026-03-24), default to only manually-vetted skills. Re-enable on case-by-case basis.

### Rule 23 — Don't dispatch via `claude` CLI from non-debate contexts
The Claude CLI consumes 5h subscription sessions and is prone to zombie processes (see Rule 18). Use OpenAI Codex CLI or GitHub Copilot CLI for general dispatch. Reserve Claude CLI for adversarial debate or other high-value, monitored tasks.

### Rule 24 — Cross-agent memory dispatch must go through wrapper
If you've built a cross-agent memory pool, all child dispatches must pass through your wrapper script (`dispatch-claude.sh`) — direct CLI calls bypass memory injection and break continuity.

## Documentation

### Rule 5 — Update task board on completion
Single source of truth (Kanban / issue tracker / GitHub Projects) **must** be updated when work completes. Tag with version. Add tasks that weren't tracked. "Done in chat but not on board" = not done.

### Rule 22 — AI suggestions must auto-flow into task board
Daily AI idea recommendations should auto-categorize and write into the board with `ai-suggested` tag — don't dead-end them in chat notifications. Skip duplicates by title match.

## Running Total

24 rules. Each one cost real money or downtime. Add more as you find them.
