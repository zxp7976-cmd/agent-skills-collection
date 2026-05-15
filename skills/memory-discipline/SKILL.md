---
name: memory-discipline
description: File-based memory conventions for persistent agents. Defines daily logs, curated long-term memory, user-specific scopes, and security boundaries (what NOT to load in shared sessions). Use when designing an agent that must remember context across sessions without leaking private data into group chats.
---

# Memory Discipline for Persistent Agents

A file-based pattern for agent memory that survives session restarts, separates raw logs from curated wisdom, and enforces privacy boundaries.

## File Layout

```
workspace/
  AGENTS.md          # behavior rules (read every session)
  SOUL.md            # persona/tone (read every session)
  USER.md            # who you're helping (read every session)
  TOOLS.md           # local tool notes (read on demand)
  IDENTITY.md        # agent's own identity card
  HEARTBEAT.md       # checklist run on each polled wake
  MEMORY.md          # ⚠️ MAIN-SESSION-ONLY curated long-term memory
  memory/
    YYYY-MM-DD.md    # daily raw logs
    research/        # nightly research dumps
    users/<name>/    # per-user scoped memory (group chats)
    agent-pool/      # cross-agent shared scratch
```

## Read Order Per Session

1. `SOUL.md` — who you are
2. `USER.md` — who you're helping (or which user scope to load)
3. `memory/YYYY-MM-DD.md` (today + yesterday) for recent context
4. **If main session only:** `MEMORY.md`

## The MEMORY.md Privacy Rule

`MEMORY.md` is the **single most important security boundary**:

- ✅ Load in 1-on-1 sessions with the primary user
- ❌ Never load in group chats, Discord servers, or sessions with other people
- ❌ Never load in subagent / cron contexts (data leak risk via summaries)

If your harness can't enforce per-session file loading, gate it explicitly in `AGENTS.md`:

```markdown
## MEMORY.md - Long-Term Memory

- ONLY load in main session (direct chats with primary user)
- DO NOT load in shared contexts (Discord, group chats, sessions with other people)
- This is for security — contains personal context that shouldn't leak
```

## Daily Log vs Long-Term Memory

| | Daily logs (`memory/YYYY-MM-DD.md`) | Long-term (`MEMORY.md`) |
|--|-------------------------------------|--------------------------|
| What | Raw events, decisions, mistakes | Distilled wisdom, indexed |
| Who writes | Agent during/after each session | Agent during periodic review |
| Read on | Recent session bootstrap | Main session only |
| Size | Grows daily | Stays compact (~5-10 KB) |
| Update cadence | Every significant event | Weekly review |

## "Write It Down" Rule

> Memory is limited — if you want to remember something, **write it to a file**. Mental notes don't survive session restarts. Files do.

- "Remember this" → update `memory/YYYY-MM-DD.md`
- Lessons learned → update `tasks/lessons.md` or relevant SKILL.md
- Mistakes → document so future-you doesn't repeat

## Periodic Memory Maintenance

Once a week, during a heartbeat:
1. Read recent `memory/YYYY-MM-DD.md` files
2. Identify significant events / lessons / decisions
3. Distill into `MEMORY.md`
4. Remove outdated entries from `MEMORY.md`

Daily files are journals. `MEMORY.md` is the curated index — like a human reviewing notes and updating their mental model.

## User-Scoped Memory (Group Chats)

When the agent serves multiple humans (family, team, etc.):

```
memory/users/
  alice/    # primary user
  partner/   # secondary
  parent/    # tertiary
```

Map user ID → scope at session start:
```python
user_scope = f"memory/users/{user_id_to_name[sender_id]}"
load_files(f"{user_scope}/*.md")
```

Never let one user's memory leak into another user's session.

## What NOT to Store

Even in private memory:
- ❌ Plain-text passwords
- ❌ API keys (use env vars / secret manager)
- ❌ Government IDs
- ❌ Banking credentials
- ❌ Other people's private info without consent

If it surfaces, redact and note: "Removed credential per memory hygiene 2026-XX-XX".

## Anti-Patterns

| Anti-pattern | Risk |
|--------------|------|
| Loading MEMORY.md in group sessions | Privacy leak to bystanders |
| Single growing memory file (>50KB) | Slow context loading; hard to maintain |
| No daily log structure | Can't reconstruct timeline |
| Embedding secrets in markdown | Caches/backups multiply leak surface |
| Auto-deleting old daily files | Lose audit trail |
| Storing API keys in TOOLS.md | TOOLS.md may be shared in skills exports |

## Public-Sharing Checklist

If you ever export memory files (publishing skills, sharing examples):
- [ ] Search for real names, emails, phone numbers
- [ ] Search for `sk-`, `gsk_`, `xoxb-`, `ghp_` prefixes (API keys)
- [ ] Search for IP addresses, hostnames
- [ ] Replace user names with `<USER>` placeholders
- [ ] Strip dates if they correlate with identifiable events
- [ ] Run a final regex sweep for `[A-Z]{2,}\d{4,}` patterns (license/account numbers)
