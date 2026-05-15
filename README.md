# Agent Skills Collection

A curated collection of reusable AgentSkills extracted from real-world AI agent operations. Each skill is self-contained and ready to drop into your OpenClaw / Claude Code / similar agent harness.

## What's Inside

| Skill | Purpose |
|-------|---------|
| [`agent-iron-rules`](./skills/agent-iron-rules/) | 24 hard-learned rules to prevent common agent failure modes |
| [`mode-d-pipeline`](./skills/mode-d-pipeline/) | Multi-stage autonomous coding pipeline (Plan → Code → Test → Verify) |
| [`mode-e-debate`](./skills/mode-e-debate/) | Cross-model adversarial debate template (3 agents + moderator) |
| [`cost-optimization`](./skills/cost-optimization/) | AI model cost management for GitHub Copilot AIC / Anthropic / OpenAI |
| [`kanban-workflow`](./skills/kanban-workflow/) | Lightweight kanban-driven task management for agents |
| [`cron-scheduling`](./skills/cron-scheduling/) | Scheduled vs heartbeat decision matrix + patterns |
| [`lcm-context-mgmt`](./skills/lcm-context-mgmt/) | Lossless Context Management config & expansion patterns |
| [`dispatch-routing`](./skills/dispatch-routing/) | Multi-agent task dispatch & routing strategies |
| [`memory-discipline`](./skills/memory-discipline/) | Daily/long-term memory file conventions for persistent agents |
| [`zombie-process-guard`](./skills/zombie-process-guard/) | Auto-detect and kill long-running CLI zombies (e.g. Claude/Codex) |

## Why Share This?

Most agent failures are **operational**, not model-quality issues. These skills encode lessons from running production agents 24/7 — things like:
- Why your `set -euo pipefail` script silently dies when piped to `head`
- Why GPT-4.1 looks "free" but still consumes AICs under the new billing
- Why `claude` CLI processes can run for **12 days** quietly burning your weekly quota
- How to structure cross-model debate so weaker models can't anchor on stronger ones

## Usage

Drop any skill folder into your agent's skills directory. Each `SKILL.md` follows the AgentSkills spec — readable as a manual or loaded by an agent on demand.

## License

MIT — use freely, attribution appreciated.

## Contributing

Found a bug or have a battle-tested skill to share? PRs welcome.
