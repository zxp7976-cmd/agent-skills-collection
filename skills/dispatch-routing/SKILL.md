---
name: dispatch-routing
description: Route tasks across multiple agents and CLI tools (Codex, Claude, Copilot, Gemini). Includes capability matrix, fallback ordering, dispatch wrapper pattern for cross-agent memory continuity, and per-task routing rules. Use when one orchestrator agent must delegate to specialized child agents or external CLIs.
---

# Multi-Agent Dispatch & Routing

When you have multiple LLM CLIs available (Codex, Claude Code, Copilot CLI, Gemini CLI), choosing which one runs which task isn't obvious. This skill encodes the routing rules.

## Capability Matrix

| Capability | Codex CLI | Claude CLI | Copilot CLI | Gemini CLI |
|------------|-----------|-----------|-------------|------------|
| Read+write workspace | ✅ | ✅ | ⚠️ limited | ❌ |
| Long agentic tasks | ✅ | ✅ (zombie risk) | ✅ | ❌ |
| Cheap one-shot Q&A | $$ | $$$ | $ (with included models) | $ |
| Image input | ✅ | ✅ | ❌ | ✅ |
| Web search baked in | ❌ | ✅ | ❌ | ✅ |
| Sandbox safety | ✅ (sandbox flag) | ⚠️ | ⚠️ | n/a |
| Quota visibility | API | session-based | AIC tracking | API |

## Routing Rules

### Rule 1 — Code edits: Codex first
Codex's sandbox model (`--sandbox workspace-write`) is the safest for "write code, run tests, commit". Reserve for actual code changes.

### Rule 2 — One-shot Q&A: Copilot with included models
Quick questions, summaries, classification — use Copilot CLI with `gpt-4.1` (0 AIC) before any paid model.

### Rule 3 — Long agentic with web search: Claude CLI
When task needs web research + reasoning + writing, Claude Code is strongest. **Caveat:** zombie process risk (see Rule 18 in agent-iron-rules).

### Rule 4 — Image analysis: Gemini Flash for cheap, Claude/Codex for accuracy
Gemini 3 Flash is cheapest per image; Claude/GPT for nuanced visual reasoning.

### Rule 5 — Cron/scheduled: always Codex or Copilot
Avoid Claude CLI in cron — its 5-hour subscription session model + zombie risk = silent quota burn.

## Dispatch Wrapper Pattern

If your agents share a memory pool, **all** child dispatches must pass through a wrapper that injects shared context. Bypassing the wrapper breaks continuity.

`scripts/dispatch.sh`:
```bash
#!/usr/bin/env bash
# Usage: dispatch.sh <cli> <model> "<prompt>"

set -euo pipefail
cli="$1"
model="$2"
prompt="$3"

# inject shared context
shared=$(cat tasks/shared-context.md 2>/dev/null || echo "")
full_prompt="Shared context:
$shared

Your task:
$prompt"

case "$cli" in
  codex)
    gtimeout 1800 codex exec --model "$model" --sandbox workspace-write "$full_prompt"
    ;;
  copilot)
    gtimeout 600 copilot --model "$model" -s -p "$full_prompt"
    ;;
  claude)
    gtimeout 1800 claude --model "$model" --print "$full_prompt"
    ;;
  *)
    echo "Unknown CLI: $cli" >&2; exit 1
    ;;
esac

# Append result back to shared context
echo "[$(date)] dispatched to $cli/$model" >> tasks/shared-context.md
```

## Per-Task Routing Examples

```bash
# Quick classification → free model
dispatch.sh copilot github-copilot/gpt-4.1 "Classify this idea: $idea"

# Research with web → Claude
dispatch.sh claude claude-opus-4.7 "Research X and write a 2-page brief"

# Code change → Codex
dispatch.sh codex github-copilot/gpt-5.4 "Add feature Y per tasks/current-plan.md"

# Image OCR → Gemini Flash
dispatch.sh gemini gemini-3-flash "Extract all text from this image: $img"
```

## Fallback Chain Strategy

Don't fall back across providers blindly. Use **same-tier** fallbacks where possible:

| Primary | Safe fallback | Why |
|---------|---------------|-----|
| Sonnet 4.6 | GPT-4.1 (free!) | Cheap recovery |
| Opus 4.7 | Sonnet 4.6 | Same family, cheaper |
| GPT-5.4 | GPT-4.1 (free!) | Cheap recovery |
| Gemini 3 Flash | GPT-4.1 (free!) | Different provider safety net |

**Avoid:** falling back from cheap → expensive (e.g., GPT-4.1 → Opus). One outage = budget blown.

## Anti-Patterns

| Anti-pattern | Cost / risk |
|--------------|-------------|
| Direct CLI call bypassing wrapper | Memory continuity broken |
| Hard-coding model name in dispatch script | Can't swap models without code edit |
| Using Claude CLI in unattended cron | Zombie processes burn quota |
| Same model for all roles in Mode E debate | No real debate; same biases |
| Falling back from cheap → expensive | Outage = bill spike |
| No `gtimeout` wrapper | Hung CLI = blocked pipeline |

## Acceptance Test

A working dispatch system should:
- [ ] Route by task type, not by random preference
- [ ] Respect quota awareness (cheap first)
- [ ] Wrap all CLI calls with `gtimeout`
- [ ] Log every dispatch for audit
- [ ] Pass shared context to children when memory pool exists
- [ ] Have at most 1 fallback hop per call
