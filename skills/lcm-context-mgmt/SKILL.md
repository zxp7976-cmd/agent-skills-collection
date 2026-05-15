---
name: lcm-context-mgmt
description: Configure Lossless Context Management for long-running agent sessions. Covers summary model selection (cost-critical), fresh-tail size, expansion patterns, and cost hazards specific to background compaction. Use when context windows fill quickly or session costs spike unexpectedly.
---

# Lossless Context Management (LCM)

LCM keeps long agent sessions usable by compacting old turns into searchable summaries while preserving the original messages for on-demand expansion. The wrong config quietly burns money.

## Core Concepts

- **Fresh tail** — recent N messages kept verbatim
- **Summary** — compressed older context (cheaper to load)
- **DAG** — summaries form a tree; expand on demand
- **Summary model** — the LLM that does the compression (cost driver!)

## Recommended Configuration

```json
{
  "lossless-claw": {
    "freshTailCount": 32,
    "contextThreshold": 0.75,
    "incrementalMaxDepth": -1,
    "summaryModel": "github-copilot/gpt-4.1",
    "ignoreSessionPatterns": [
      "agent:*:cron:**",
      "agent:*:subagent:**"
    ]
  }
}
```

### Field Reference

| Field | Recommendation | Why |
|-------|---------------|-----|
| `freshTailCount` | 24-48 | Below 16 = lose conversational thread; above 64 = waste context |
| `contextThreshold` | 0.70-0.80 | Trigger compaction at this % of model context |
| `incrementalMaxDepth` | -1 (unlimited) | Lets DAG grow as needed |
| `summaryModel` | `gpt-4.1` (included) or `haiku-4.5` ($1/$5 per 1M) | **Single biggest cost lever** |
| `ignoreSessionPatterns` | exclude cron/subagent | Their sessions are short-lived; no need to compact |

## Cost Hazards

### Hazard 1 — Summary model on a flagship tier
If `summaryModel` = Sonnet 4.6 or Opus 4.7, every compaction event burns 30-150 AICs. With background activity over weeks, this dominates monthly spend.

**Fix:** Use included models (GPT-4.1) or cheap tier (Haiku 4.5).

### Hazard 2 — Cron sessions compacting needlessly
Short-lived cron sessions don't benefit from compaction but trigger it anyway if not excluded. Add their session patterns to `ignoreSessionPatterns`.

### Hazard 3 — Tiny `freshTailCount` causes repeated expansion
If `freshTailCount` is too small (e.g. 8), agent constantly expands summaries to find recent context. Each expansion costs tokens. Counter-intuitive: bigger tail = sometimes cheaper.

### Hazard 4 — Auto-expansion on every recall
Some setups expand summaries on every keyword match. Configure expansion to be **explicit** — agent calls `lcm_expand_query` only when summaries clearly lack the answer.

## Expansion Patterns

```
Pattern A: Direct answer from summary
  → No expansion needed; cite summary ID

Pattern B: Specific value missing from summary
  → lcm_expand_query(query="exact_value", prompt="What was X?")
  → Returns answer + cited summary IDs

Pattern C: User asks about old message verbatim
  → lcm_expand(summaryIds=[id], includeMessages=true)
  → Retrieves original user/assistant messages
```

## When NOT to Expand

- Summary already has the value verbatim
- Question is answerable from common knowledge
- User wants summary, not detail
- You're in a quota-constrained context (Mode E debate, etc.)

## When TO Expand (mandatory)

- Specific number, address, credential, command, SHA, timestamp
- User asks "what exactly did I say about X?"
- Compliance / audit / debugging incident reconstruction

## Diagnostic Queries

Inspect compaction activity:
```bash
# Recent summaries created
sqlite3 ~/.openclaw/lcm.db \
  "SELECT id, depth, descendant_count, created_at FROM summaries ORDER BY created_at DESC LIMIT 10;"

# Storage footprint
du -sh ~/.openclaw/lcm.db ~/.openclaw/lcm-files

# Top expanded summaries (find redundant compactions)
sqlite3 ~/.openclaw/lcm.db \
  "SELECT summary_id, COUNT(*) FROM expansion_log GROUP BY summary_id ORDER BY 2 DESC LIMIT 10;"
```

## Anti-Patterns

| Anti-pattern | Mitigation |
|--------------|-----------|
| `summaryModel` defaults to main agent model | Explicitly set to GPT-4.1 |
| Compaction logs hidden from cost tracker | Tag LCM token usage in usage CSV |
| Aggressive `contextThreshold` (0.5) | Increase to 0.7+; less frequent compaction |
| Expansion on every search | Make explicit; require agent reasoning |
| No cleanup of old summaries | Periodic prune of summaries > 90 days unused |

## Quick Wins Checklist

- [ ] `summaryModel` = `gpt-4.1` or other 0-AIC model
- [ ] `freshTailCount` between 24-48
- [ ] Cron/subagent patterns excluded
- [ ] Diagnostic queries scheduled weekly
- [ ] Expansion calls require explicit reasoning, not auto-trigger
- [ ] Old summaries pruned after retention window
