---
name: zombie-process-guard
description: Auto-detect and kill long-running CLI agent processes (Claude/Codex/Copilot) that silently burn quota. Includes detection script, hourly cron pattern, and notification. Use when running 24/7 agent harnesses where forgotten subprocesses can run for days.
---

# Zombie Process Guard

CLI agents like `claude`, `codex`, and `copilot` can stay running for days when their parent dies, silently consuming subscription quota. This skill detects and kills them.

## The Problem (Real Story)

A `claude` CLI process started during a debug session ran for **12 days** before discovery. It quietly drained the weekly Claude subscription quota, blocking other tasks. No error, no log — just gone money.

## Detection Script

`scripts/kill-zombie-claws.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# Configurable
MAX_AGE_HOURS=4
PROCESSES_TO_CHECK=("claude" "codex" "copilot")
NOTIFY_WEBHOOK="${ZOMBIE_NOTIFY_WEBHOOK:-}"

# Don't touch system apps named similarly
EXCLUDE_PATHS=("Claude.app" "claude-devtools")

now_epoch=$(date +%s)
killed=()

for cmd in "${PROCESSES_TO_CHECK[@]}"; do
  # Get PIDs whose ucomm matches the CLI exactly
  while IFS= read -r line; do
    pid=$(echo "$line" | awk '{print $1}')
    elapsed_seconds=$(echo "$line" | awk '{print $2}')
    full_path=$(ps -p "$pid" -o command= 2>/dev/null || true)

    # Skip excluded paths (system apps)
    skip=0
    for excl in "${EXCLUDE_PATHS[@]}"; do
      [[ "$full_path" == *"$excl"* ]] && skip=1 && break
    done
    [ "$skip" -eq 1 ] && continue

    # Compare elapsed seconds vs threshold
    threshold_seconds=$((MAX_AGE_HOURS * 3600))
    if [ "$elapsed_seconds" -gt "$threshold_seconds" ]; then
      hours=$((elapsed_seconds / 3600))
      echo "Killing zombie: $cmd PID=$pid age=${hours}h"
      kill -TERM "$pid" 2>/dev/null && sleep 2
      kill -0 "$pid" 2>/dev/null && kill -KILL "$pid" 2>/dev/null
      killed+=("$cmd PID=$pid age=${hours}h")
    fi
  done < <(ps -eo pid,etimes,ucomm | awk -v c="$cmd" '$3 == c {print $1, $2}')
done

if [ ${#killed[@]} -gt 0 ] && [ -n "$NOTIFY_WEBHOOK" ]; then
  payload=$(printf '%s\n' "${killed[@]}" | sed 's/$/\\n/g' | tr -d '\n')
  curl -s "$NOTIFY_WEBHOOK" \
    -d "text=⚠️ Zombie processes killed:%0A${payload}" > /dev/null
fi
```

## Cron Setup

Run every hour:
```cron
0 * * * * /path/to/kill-zombie-claws.sh >> /tmp/zombie-guard.log 2>&1
```

Or as a OpenClaw / similar harness scheduled task.

## Detection Heuristics

The script uses **process elapsed time** (`ps -o etimes`) as the primary signal. Tune `MAX_AGE_HOURS`:

| Use case | Recommended MAX_AGE_HOURS |
|----------|---------------------------|
| Cron-only environment (no interactive debugging) | 1 |
| Mixed (some debugging) | 4 |
| Heavy interactive use | 8 |
| Mode E debate runs (long-form) | 12 (or whitelist debate PIDs) |

## Whitelisting Long-Running Tasks

If you legitimately run long Mode E debates / batch jobs, write the PID to a sentinel file:
```bash
echo $$ > /tmp/long-running-tasks/$$.pid
trap 'rm -f /tmp/long-running-tasks/$$.pid' EXIT
```

Then update the killer script to skip:
```bash
# Skip if PID has a sentinel
if [ -f "/tmp/long-running-tasks/${pid}.pid" ]; then
  continue
fi
```

## Excluded Process Names

System apps that share names with CLIs (don't kill these):
- `Claude.app` (Anthropic desktop app on macOS)
- `claude-devtools` (browser extension)
- Any GUI process at known app paths

Check with:
```bash
ps -p <PID> -o command=
```

If output contains `.app/Contents/MacOS/`, it's a desktop app — never kill from this script.

## Logging

Log every action so you can audit later:
```
[2026-05-16 03:00:01] zombie scan: 0 killed
[2026-05-16 04:00:01] zombie scan: 1 killed (claude PID=7462 age=288h)
```

Keep last 30 days of logs. Patterns reveal which workflows leak processes.

## Anti-Patterns

| Anti-pattern | Consequence |
|--------------|-------------|
| Killing by name without etime check | Kills active legitimate runs |
| No exclusion for desktop apps | Kills user's interactive Claude.app |
| `kill -KILL` without TERM first | No graceful shutdown |
| No notification on kill | You don't learn which workflows leak |
| Running too aggressively (every 5 min) | Race conditions with legitimate startup |

## Acceptance Test

A working zombie guard:
- [ ] Detects CLIs older than threshold
- [ ] Sends TERM, waits, then KILL
- [ ] Skips desktop apps with same names
- [ ] Notifies via webhook with PID + age + command
- [ ] Logs every scan (even when nothing killed)
- [ ] Whitelists legitimately long-running tasks
- [ ] Runs hourly via cron / scheduler
