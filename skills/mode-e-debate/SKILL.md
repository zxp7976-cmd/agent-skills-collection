---
name: mode-e-debate
description: Cross-model adversarial debate framework. Three independent agents (each on a different model) take stances, critique each other across rounds, then a moderator synthesizes a verdict. Use for high-stakes decisions, plan reviews, or anywhere single-model bias would be costly.
---

# Mode E — Cross-Model Adversarial Debate

A pipeline that pits 3 different LLM providers against each other on a single question, then synthesizes the result via a 4th moderator pass.

## Why

Single-model planning anchors on whatever bias that model has (Sonnet over-engineers, GPT under-tests, Gemini glosses over edge cases). Forcing 3 models to attack each other's plans surfaces blind spots within minutes.

## Roles

| Role | Suggested model | Purpose |
|------|-----------------|---------|
| Agent A | OpenAI GPT-5.4 | Pragmatic / cost-aware stance |
| Agent B | Claude Sonnet 4.6 | Detail / safety stance |
| Agent C | Claude Opus 4.6/4.7 (or any frontier) | Aggressive / first-principles stance |
| Moderator | Claude Opus 4.7 (or any frontier) | Synthesizer; may overrule consensus |

## Round Structure

```
Round 1: Each agent writes initial stance independently
Round 2: Each agent reads the other two stances and critiques
Round 3: Each agent revises position
Moderator: Reads all 6 outputs, writes final verdict + action items
```

## Skeleton

```bash
#!/usr/bin/env bash
set -euo pipefail

TOPIC="${1:?usage: run-mode-e.sh 'topic'}"
RUN_DIR="/tmp/mode-e-$(date +%s)"
mkdir -p "$RUN_DIR"
RUN_LOG="$RUN_DIR/debate.md"

# WARNING (Iron Rule #9): never use log() helpers that tee — append directly
notify() {
  echo "[$(date +%H:%M:%S)] $1"
  curl -s "$NOTIFY_URL" -d "text=Mode E: $1" > /dev/null || true
}

agent_call() {
  local model="$1" cli="$2" prompt="$3"
  case "$cli" in
    copilot) gtimeout 600 copilot --model "$model" -s -p "$prompt" ;;
    codex)   gtimeout 600 codex exec --model "$model" "$prompt" ;;
    claude)  gtimeout 600 claude --model "$model" --print "$prompt" ;;
  esac
}

# --- Round 1: independent stances ---
notify "Round 1 — initial stances"
A_PROMPT="Topic: $TOPIC. Write a pragmatic, cost-aware position. 300 words max."
B_PROMPT="Topic: $TOPIC. Write a detail-oriented, safety-first position. 300 words max."
C_PROMPT="Topic: $TOPIC. Write an aggressive, first-principles position. 300 words max."

A1=$(agent_call gpt-5.4 copilot "$A_PROMPT")
B1=$(agent_call claude-sonnet-4.6 copilot "$B_PROMPT")
C1=$(agent_call claude-opus-4.7 claude "$C_PROMPT")

cat >> "$RUN_LOG" << EOF
## Round 1 Stances

### Agent A (GPT-5.4)
$A1

### Agent B (Sonnet 4.6)
$B1

### Agent C (Opus 4.7)
$C1
EOF

# --- Round 2: cross-critique ---
notify "Round 2 — cross-critique"
critique() {
  local me="$1" them1="$2" them2="$3" model="$4" cli="$5"
  agent_call "$model" "$cli" "Your stance:\n$me\n\nOther stances:\n$them1\n---\n$them2\n\nCritique their weakest points. 200 words."
}

A2=$(critique "$A1" "$B1" "$C1" gpt-5.4 copilot)
B2=$(critique "$B1" "$A1" "$C1" claude-sonnet-4.6 copilot)
C2=$(critique "$C1" "$A1" "$B1" claude-opus-4.7 claude)

# --- Round 3: revisions ---
notify "Round 3 — revisions"
revise() {
  local original="$1" critiques="$2" model="$3" cli="$4"
  agent_call "$model" "$cli" "Original stance:\n$original\n\nCritiques received:\n$critiques\n\nRevise. Concede where critique is valid, defend where not. 250 words."
}

A3=$(revise "$A1" "$B2 / $C2" gpt-5.4 copilot)
B3=$(revise "$B1" "$A2 / $C2" claude-sonnet-4.6 copilot)
C3=$(revise "$C1" "$A2 / $B2" claude-opus-4.7 claude)

# --- Moderator synthesis ---
notify "Moderator — synthesis"
SYNTH=$(claude --model claude-opus-4.7 --print "Read this 3-agent debate on '$TOPIC' and produce: (1) Verdict, (2) Top 3 action items with owner, (3) Risks dissenters raised that the verdict acknowledges. Source:\n\nA1: $A1\nB1: $B1\nC1: $C1\nA2: $A2\nB2: $B2\nC2: $C2\nA3: $A3\nB3: $B3\nC3: $C3")

echo -e "\n## Final Verdict\n$SYNTH" >> "$RUN_LOG"
notify "✅ Done — $RUN_LOG"
```

## Cost Considerations

A full 9-prompt debate (3 agents × 3 rounds) plus moderator burns roughly:
- 50K input + 10K output × 10 calls
- Mixing model tiers averages ~$1-3 in AICs per debate

Don't run Mode E on trivial questions. Reserve for: architectural decisions, financial commitments, security trade-offs.

## Anti-Patterns

- ❌ Same model for all 3 roles → same biases, no real debate
- ❌ Skipping Round 2 (cross-critique) → stances never sharpen
- ❌ Using a weak moderator → can't overrule when 3 strong agents converge wrongly
- ❌ Running in foreground without lock → concurrent debates spiral on quotas
- ❌ Output via tee/pipe → silent SIGPIPE deaths (Iron Rule #11)

## Acceptance Test

A minimum viable Mode E:
- [ ] Three different model providers represented
- [ ] Each agent reads other agents' stances before critique
- [ ] Moderator produces actionable verdict (not just summary)
- [ ] Total runtime < 15 minutes
- [ ] Notification at each round boundary
