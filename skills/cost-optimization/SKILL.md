---
name: cost-optimization
description: Manage AI model costs across GitHub Copilot AIC billing (effective June 2026), Anthropic Claude, and OpenAI APIs. Use when configuring fallback chains, cron job models, LCM summary models, or auditing monthly spend. Includes per-million-token rates and concrete cost-reduction patterns.
---

# AI Model Cost Optimization

## GitHub Copilot AIC Billing (effective 2026-06-01)

GitHub Copilot moved from **Premium Request Units (PRU)** to **AI Credits (AIC)**. Pricing is now strictly per-token. **1 AIC = $0.01 USD**.

### Plan Allowances

| Plan | Monthly fee | Base AICs | Flex top-up | Total AICs |
|------|-------------|-----------|-------------|------------|
| Pro | $10 | 1,000 | 0 | 1,000 |
| Pro+ | $39 | 3,900 | 3,100 | 7,000 |
| Business | $19/user | varies | pooled | pooled |
| Enterprise | $39/user | varies | pooled | pooled |

Overage is billed at $0.01/AIC.

### Per-Model Rates (per 1M tokens)

**Included models (0 AIC for paid plans):**
- GPT-4.1
- GPT-5 mini
- GPT-4o
- Code completions / Next Edit Suggestions (unlimited)

**OpenAI:**
| Model | Input | Cached | Output |
|-------|-------|--------|--------|
| GPT-5.4 | $2.50 | $0.25 | $15.00 |
| GPT-5.4 mini | $0.75 | $0.075 | $4.50 |
| GPT-5.4 nano | $0.20 | $0.02 | $1.25 |
| GPT-5.2 / 5.3-Codex | $1.75 | $0.175 | $14.00 |
| GPT-5.5 | $5.00 | $0.50 | $30.00 |

**Anthropic** (note: cache-write extra cost):
| Model | Input | Cached | Cache write | Output |
|-------|-------|--------|-------------|--------|
| Claude Haiku 4.5 | $1.00 | $0.10 | $1.25 | $5.00 |
| Claude Sonnet 4.5/4.6 | $3.00 | $0.30 | $3.75 | $15.00 |
| Claude Opus 4.5/4.6/4.7 | $5.00 | $0.50 | $6.25 | $25.00 |

**Google:**
| Model | Input | Cached | Output |
|-------|-------|--------|--------|
| Gemini 3 Flash | $0.50 | $0.05 | $3.00 |
| Gemini 2.5 Pro | $1.25 | $0.125 | $10.00 |
| Gemini 3.1 Pro | $2.00 | $0.20 | $12.00 |

**Lightweight options:**
| Model | Input | Cached | Output |
|-------|-------|--------|--------|
| Grok Code Fast 1 | $0.20 | $0.02 | $1.50 |
| Raptor mini | $0.25 | $0.025 | $2.00 |

## Cost Hazards

### Hazard 1 — Opus fallback chains
Default agent fallback like `["claude-opus-4.7"]` is dangerous: a single Sonnet failure → Opus burst → 5× input cost / 1.67× output cost per call. **Replace with cheaper fallback:**
```json
"fallbacks": ["github-copilot/gpt-4.1"]
// or
"fallbacks": ["github-copilot/claude-haiku-4.5"]
```

### Hazard 2 — LCM summary model selection
Long context management auto-summarizes background. If `summaryModel` points to Sonnet/Opus, every compaction event burns AICs.
```json
"lossless-claw": {
  "summaryModel": "github-copilot/gpt-4.1"  // 0 AIC included
}
```

### Hazard 3 — Cron jobs without explicit model
Cron tasks that omit `model` field fall back to agent default — usually a flagship paid model. **Always declare:**
```json
{
  "id": "cron-research",
  "model": { "primary": "github-copilot/gpt-4.1" }
}
```

### Hazard 4 — Heartbeat polling on expensive models
Heartbeats fire every 1h. Use included models:
```json
"heartbeat": {
  "every": "1h",
  "model": "github-copilot/gpt-4.1",
  "isolatedSession": true,
  "lightContext": true
}
```

### Hazard 5 — Provider misconfiguration → silent expensive fallback
If a model alias has no provider configured, the framework silently routes to a paid alternative. Real incident: 5,070 unintended premium requests in one month from a misrouted Groq alias. **Audit:**
```bash
# Check that every model in your config has a real provider mapping
grep -A2 "models:" config.json
```

## Monthly Cost Estimation Pattern

Before deploying a new cron / pipeline, estimate:
```
estimated_aic = (input_tokens × input_rate + output_tokens × output_rate) / 1_000_000 / 0.01
```

For a Mode-D pipeline using Sonnet 4.6:
- Avg 50K input + 10K output per stage × 5 stages
- = (250,000 × $3 + 50,000 × $15) / 1M / $0.01
- = (0.75 + 0.75) / 0.01 = **150 AICs per run**

At 1 run/day = 4,500 AICs/month → already over Pro+ allowance.

## Quick Wins Checklist

- [ ] Replace `Opus 4.7` fallback with `gpt-4.1` or `Haiku 4.5`
- [ ] Set LCM `summaryModel` to `gpt-4.1` (included)
- [ ] All cron jobs declare explicit `model.primary`
- [ ] Heartbeat uses `gpt-4.1` + `lightContext: true`
- [ ] Audit provider mapping for every model alias
- [ ] Add weekly cost report cron that flags overage
- [ ] Cache prompts where possible (cached input is 10× cheaper)
