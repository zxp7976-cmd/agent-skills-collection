---
name: kanban-workflow
description: Lightweight kanban-driven task management for autonomous agents. JSON-backed board, agents auto-update status on completion, AI-suggested ideas auto-categorize and inject into todo column. Use when an agent needs persistent task state across sessions and you want a single source of truth.
---

# Agent Kanban Workflow

A simple JSON-backed kanban board agents can read, write, and use to track work across sessions. Designed to survive agent restarts and prevent duplicated work.

## File Layout

```
project/
  kanban-data.json          # board state
  scripts/
    kanban-add.sh           # add task
    kanban-mark-done.sh     # mark complete
    kanban-suggest.sh       # AI idea ingestion
```

## Schema (`kanban-data.json`)

```json
{
  "version": 1,
  "updated_at": "2026-05-16T00:00:00Z",
  "tasks": [
    {
      "id": "1747340000123",
      "title": "Add export button to dashboard",
      "category": "frontend",
      "priority": "medium",
      "status": "todo",
      "tags": ["v1.5", "ai-suggested"],
      "assignee": null,
      "created_at": "2026-05-15T22:00:00Z",
      "completed_at": null,
      "notes": ""
    }
  ]
}
```

## Required Categories

Stay disciplined: pick **5-8 categories** for your domain and never grow beyond that. Examples:
- `frontend`, `backend`, `infra`, `ops`, `research`, `family`

## Status States

- `todo` — accepted, not started
- `in_progress` — picked up by agent
- `blocked` — needs human input
- `done` — verified complete (with version tag in notes)
- `frozen` — deferred / out of scope

## Iron Rules for Agents Touching the Board

### 1. Single source of truth
Completed task **must** be reflected on the board with version note. "Done in chat but not on board" = not done.

### 2. AI suggestions auto-flow
When an agent generates idea recommendations, classify and inject directly into the board with `ai-suggested` tag and `todo` status. Skip duplicates by title match.

### 3. Frozen ≠ deleted
Use `frozen` status for ideas that are stale but might revive. Don't delete — agents learn from the corpus.

### 4. Atomic writes
Use a temp file + rename pattern to avoid corruption when concurrent agents update:
```bash
jq '.tasks += [{...}]' kanban-data.json > kanban-data.tmp && mv kanban-data.tmp kanban-data.json
```

### 5. Backup before bulk edit
Cleanup operations (mass freeze, dedup) must snapshot first:
```bash
cp kanban-data.json "backups/kanban-$(date +%Y%m%d-%H%M%S).json"
```

## Helper Scripts

### `kanban-add.sh`
```bash
#!/usr/bin/env bash
title="$1"
category="${2:-misc}"
priority="${3:-medium}"
tags="${4:-}"

new_task=$(jq -n \
  --arg id "$(date +%s)$RANDOM" \
  --arg title "$title" \
  --arg category "$category" \
  --arg priority "$priority" \
  --arg created "$(date -u +%FT%TZ)" \
  --argjson tags "[$(echo "$tags" | jq -R 'split(",") | map("\"\(.)\"") | join(",")')]" \
  '{id:$id, title:$title, category:$category, priority:$priority, status:"todo", tags:$tags, assignee:null, created_at:$created, completed_at:null, notes:""}')

jq ".tasks += [$new_task] | .updated_at = \"$(date -u +%FT%TZ)\"" \
   kanban-data.json > kanban-data.tmp && mv kanban-data.tmp kanban-data.json
```

### `kanban-mark-done.sh`
```bash
#!/usr/bin/env bash
id="$1"
note="$2"

jq "(.tasks[] | select(.id == \"$id\")) |= (.status = \"done\" | .completed_at = \"$(date -u +%FT%TZ)\" | .notes = \"$note\")" \
   kanban-data.json > kanban-data.tmp && mv kanban-data.tmp kanban-data.json
```

### `kanban-suggest.sh`
Auto-ingest AI ideas into the board:
```bash
#!/usr/bin/env bash
ideas_file="$1"   # markdown file with bullet ideas

while IFS= read -r line; do
  [[ "$line" =~ ^[[:space:]]*[-*][[:space:]]+(.+) ]] || continue
  title="${BASH_REMATCH[1]}"
  # skip if title already exists
  if jq -e ".tasks[] | select(.title == \"$title\")" kanban-data.json > /dev/null; then
    continue
  fi
  ./kanban-add.sh "$title" "research" "medium" "ai-suggested"
done < "$ideas_file"
```

## Periodic Maintenance

Cron job (weekly): freeze stale `todo` items > 90 days old.
```bash
threshold=$(date -d "-90 days" +%s)
jq "(.tasks[] | select(.status == \"todo\" and (.created_at | fromdateiso8601) < $threshold)) |= .status = \"frozen\"" \
   kanban-data.json > kanban-data.tmp && mv kanban-data.tmp kanban-data.json
```

## Web View (optional)

Host a simple Node.js server that reads `kanban-data.json` and renders columns. Skip if you're CLI-only.

## Anti-Patterns

| Anti-pattern | Why it hurts |
|--------------|--------------|
| Letting `todo` column grow > 100 items | Signal-to-noise dies; agents pick wrong tasks |
| Sub-tasks as nested arrays | jq operations get ugly; flatten with `parent_id` instead |
| Auto-deleting completed tasks | Lose audit trail and learning corpus |
| Editing JSON directly without temp+mv | Concurrent agent overwrites |
| No `ai-suggested` tag | Can't distinguish human goals from AI noise |
