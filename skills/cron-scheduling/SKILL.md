---
name: cron-scheduling
description: Decision matrix for cron vs heartbeat task scheduling, plus patterns for both. Use when designing periodic agent tasks (research, monitoring, reports) and you need to choose between exact-time cron jobs vs batched heartbeat checks.
---

# Cron vs Heartbeat: Decision Matrix

Two scheduling primitives, very different use cases. Pick wrong and you either spam the API or miss the moment.

## Decision Matrix

| Use cron when... | Use heartbeat when... |
|-------------------|------------------------|
| Exact timing matters ("9:00 AM Monday") | Timing can drift ±15 min |
| Task needs isolation from session history | Multiple checks can batch together |
| Different model than main session | Same context as main agent |
| One-shot reminders ("in 20 min") | Recurring lightweight checks |
| Output goes to channel without main session | Conversational response wanted |
| Standalone enough to run if main is down | Only useful if main agent is alive |

## Cron Pattern

```jsonc
{
  "id": "morning-briefing",
  "schedule": "0 7 * * *",       // exact: 07:00 daily
  "agentId": "cron-light",        // isolated agent
  "model": "github-copilot/gpt-4.1",  // explicit (Iron Rule #20)
  "lightContext": true,
  "task": "Run morning briefing: weather + calendar + 3 priorities. Push to channel."
}
```

## Heartbeat Pattern

`HEARTBEAT.md` — small checklist the main agent runs each polled wake:
```markdown
# HEARTBEAT.md

## Research queue
Read `tasks/research-queue.json`; if pending items qualify, dispatch:
`bash scripts/process-queue.sh 2`

## Usage tracking
Parse rate-limit events from gateway log; alert if any model
hit > 20 limits in 24h:
`bash scripts/track-usage.sh`

## Critical webhook health
Check that the production webhook workflow is still active.
```

## Anti-Patterns

### ❌ Heartbeat for exact-time alerts
"Remind me at 14:00" — heartbeat polls every ~30 min, you'll be late.
**Fix:** one-shot cron entry.

### ❌ Cron for batched routine checks
3 separate cron jobs for inbox/calendar/weather every 30 min = 3× session bootstrap cost.
**Fix:** one heartbeat checklist that batches all three.

### ❌ Cron without explicit model
Empty `model` falls through to expensive default (Iron Rule #20).
**Fix:** every cron declares `model.primary`.

### ❌ Heartbeat without quiet hours
Polling at 03:00 = wake user with notifications.
**Fix:** add quiet-hours guard:
```markdown
## When to stay quiet
- 23:00-08:00 unless urgent
- User clearly busy
- Just checked < 30 min ago
```

### ❌ Long-running tasks in cron
Cron tasks > 30 min compete with main agent for resources and may overlap.
**Fix:** dispatch to background pipeline (Mode D) and let cron just kick it off.

## Quiet Hours Configuration

Define once:
```json
{
  "quiet_hours": {
    "start": "23:00",
    "end": "08:00",
    "timezone": "Asia/Taipei",
    "override_for_severity": ["P0", "incident"]
  }
}
```

Cron jobs check this before sending; heartbeats respect it for proactive messages but still do silent housekeeping.

## State File Pattern

Heartbeats keep tiny state to avoid repeating work:
```json
{
  "lastChecks": {
    "email": 1747340000,
    "calendar": 1747332800,
    "weather": null
  }
}
```

Update timestamp after each check; skip if delta < N minutes.

## Migration: cron → heartbeat

Before:
- Cron: inbox at :00, :30
- Cron: calendar at :15, :45
- Cron: weather at :05

After:
- One heartbeat every 30 min runs all three (with state file dedup)
- Saves ~6× session bootstrap per hour

## Migration: heartbeat → cron

Move out when you notice:
- Drift causes user complaints ("you're always late")
- Task is genuinely standalone (no main-agent context needed)
- Different model would be cheaper / better

## Logging

Every cron run should write a result line to a daily log:
```
[2026-05-16 07:00] cron=morning-briefing status=ok duration=12s aic=14
```

Periodic `cost-optimization` audit reads this to find runaway crons.
