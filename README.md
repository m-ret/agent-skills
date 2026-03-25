# agent-skills

Custom agent skills for [Claude Code](https://claude.ai/code) and [Codex CLI](https://github.com/openai/codex).

Skills are behavioral instruction documents that teach agents reusable techniques and workflows. Each skill lives in its own directory with a `SKILL.md` and optional supporting files.

## Skills

### [codex-prompt-clarifier](skills/codex-prompt-clarifier/)

Detects ambiguous user prompts and automatically routes them to Codex (`gpt-5.3-codex`, reasoning `xhigh`) for improvement before execution.

**Triggers when a prompt shows 2+ of:**
- Vague verbs ("fix it", "make it better")
- Unresolved pronouns ("it", "that") with no prior context
- Missing constraints ("make it faster" — no target, no scope)
- Missing tech context ("add auth" — no language or framework)
- Undefined references ("fix the config" — which one?)
- Cross-session references ("like we discussed" — fresh session)
- Contradictory requirements ("keep it simple but handle every edge case")

Codex rewrites the prompt, shows you original vs improved side-by-side, and waits for confirmation before proceeding. All failures fall back to the original prompt — execution is never blocked.

**Requires:** [Codex CLI](https://github.com/openai/codex) (`npm i -g @openai/codex`)

## Installation

### Claude Code

```bash
# Single skill
ln -s ~/.agents/skills/codex-prompt-clarifier ~/.claude/skills/codex-prompt-clarifier

# Or clone directly into your skills directory
git clone https://github.com/m-ret/agent-skills ~/.agents
```

### Codex / other agents

Skills follow the standard `SKILL.md` format. Place the skill directory anywhere your agent resolves skills from.

## How Skills Work

Skills are loaded by the agent at runtime and influence behavior for that session. They are not code — they are structured instruction documents the agent reads and follows.

Built using the [writing-skills](https://github.com/anthropics/claude-code) TDD methodology: each skill is baseline-tested (RED), written to fix observed failures (GREEN), and hardened against rationalizations (REFACTOR).
