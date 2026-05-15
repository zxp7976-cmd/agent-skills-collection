---
name: mode-d-pipeline
description: Multi-stage autonomous coding pipeline. Plans → writes code via subprocess → tests → verifies acceptance criteria → commits. Use when an agent needs to ship a non-trivial code change without human babysitting. Includes lock-file mutex, progress notification, lessons-learned capture, and rollback hooks.
---

# Mode D — Autonomous Coding Pipeline

A 5-phase pipeline an agent runs end-to-end without intervention.

## Phases

```
Phase 1: Plan      → write tasks/current-plan.md with acceptance criteria
Phase 2: Health    → git status clean? existing tests pass? bail if not
Phase 3: Code      → dispatch to code-agent subprocess (codex / copilot CLI)
Phase 4: Test      → dispatch to test-agent subprocess; iterate until green
Phase 5: Verify    → check all acceptance criteria; commit + push if pass
```

## Core Principles

1. **Plan First.** Tasks with 3+ steps must have a written plan before any code.
2. **Health Check.** Don't start on a dirty tree.
3. **Verify Before Done.** Every acceptance criterion must be auto-checked.
4. **Demand Elegance.** During review, ask "is there a simpler way?"
5. **Autonomous Bug Fix.** If a bug surfaces in scope, fix it.
6. **Lessons Learned.** Mistakes get logged to `tasks/lessons.md`.

## Skeleton Script

```bash
#!/usr/bin/env bash
set -euo pipefail

LOCK=/tmp/agent-mode.lock
LOG=/tmp/mode-d-$(date +%s).log
NOTIFY_URL="${NOTIFY_WEBHOOK:-}"
START=$(date +%s)

# --- lock mutex (Iron Rule #6) ---
acquire_lock() {
  if [ -f "$LOCK" ]; then
    pid=$(awk -F: '{print $1}' "$LOCK")
    if kill -0 "$pid" 2>/dev/null; then
      echo "[!] Another mode running (PID $pid)" >&2; exit 1
    fi
    rm -f "$LOCK"
  fi
  echo "$$:mode-d:$(date)" > "$LOCK"
  trap 'rm -f "$LOCK"' EXIT
}

notify() {
  local msg="$1"
  local elapsed=$(( $(date +%s) - START ))
  local m=$(( elapsed / 60 ))
  echo "[$(date +%H:%M:%S)] $msg (elapsed ${m}m)" | tee -a "$LOG"
  [ -n "$NOTIFY_URL" ] && curl -s -X POST "$NOTIFY_URL" \
    -d "text=Mode D: $msg (${m}m)" > /dev/null || true
}

# --- Phase 1: Plan ---
plan_phase() {
  notify "Phase 1 — planning"
  local task="$1"
  cat > tasks/current-plan.md << EOF
# Plan: $task
## Acceptance criteria
- [ ] Tests pass
- [ ] Lint clean
- [ ] (add task-specific criteria here)
EOF
}

# --- Phase 2: Health ---
health_check() {
  notify "Phase 2 — health check"
  if ! git diff --quiet || ! git diff --cached --quiet; then
    notify "DIRTY TREE — aborting"; exit 2
  fi
  npm test --silent 2>&1 | tail -5 >> "$LOG" || {
    notify "Existing tests RED — aborting"; exit 3
  }
}

# --- Phase 3: Code (subprocess) ---
code_phase() {
  notify "Phase 3 — dispatching code-agent"
  gtimeout 1800 codex exec --sandbox workspace-write \
    --auto-edit --auto-merge \
    "$(cat tasks/current-plan.md)" 2>&1 | tee -a "$LOG"
}

# --- Phase 4: Test ---
test_phase() {
  notify "Phase 4 — running tests"
  for attempt in 1 2 3; do
    if npm test 2>&1 | tee -a "$LOG"; then
      return 0
    fi
    notify "Tests failed attempt $attempt — dispatching fix"
    gtimeout 900 codex exec "Fix failing tests; output is below" \
      < <(npm test 2>&1) 2>&1 | tee -a "$LOG"
  done
  notify "Tests still red after 3 attempts — bail"; exit 4
}

# --- Phase 5: Verify ---
verify_phase() {
  notify "Phase 5 — verifying acceptance criteria"
  if grep -q "^- \[ \]" tasks/current-plan.md; then
    notify "Unchecked criteria remain — review needed"; exit 5
  fi
  git add -A
  git commit -m "Mode D: $TASK" -m "$(cat tasks/current-plan.md)"
  git push
  notify "✅ Phase 5 complete — pushed"
}

# --- Main ---
TASK="${1:?usage: run-mode-d.sh '<task description>'}"
acquire_lock
notify "🚀 Mode D start: $TASK"
plan_phase "$TASK"
health_check
code_phase
test_phase
verify_phase
notify "🎉 All phases complete"
```

## Configuration

Mode D config lives in `agent-teams/mode-d-config.json`:
```json
{
  "code_agent": "codex",
  "test_agent": "codex",
  "max_test_retries": 3,
  "code_timeout_seconds": 1800,
  "lessons_file": "tasks/lessons.md",
  "rollback_on_failure": false
}
```

## Lessons Capture

After each run (success or failure), append to `tasks/lessons.md`:
```markdown
## L-YYYY-MM-DD-NN: short title
**Context:** what task
**Mistake:** what went wrong
**Root cause:** why
**Fix:** what now prevents it
```

## Common Pitfalls

| Pitfall | Mitigation |
|---------|-----------|
| `set -e` + missing function = silent exit | Define functions before use; guard with `type fn` |
| `codex exec` defaults to read-only sandbox | Pass `--sandbox workspace-write` |
| Pipeline pipes to `head/tail` → SIGPIPE death | Use `tee -a "$LOG"` instead |
| 30-min default timeout truncates pipeline | Run via `nohup` + monitor via `tail -f` |
| Lock file from crashed run blocks restart | Auto-clear stale locks via `kill -0` PID check |

## Acceptance Tests

A minimum viable Mode D pipeline is "complete" when:
- [ ] One full task runs end-to-end without human input
- [ ] Notification fires at each phase boundary
- [ ] Lock prevents concurrent runs
- [ ] Failed test triggers automatic retry (max N times)
- [ ] Lessons file accumulates after each run
