---
name: codex-prompt-clarifier
description: Use when a user prompt is ambiguous, uses unresolved pronouns, vague verbs, missing constraints, or undefined references — automatically routes to Codex for improvement before execution. Triggers when you are tempted to make assumptions or ask the user to rephrase.
---

# Codex Prompt Clarifier

## Overview

When a user prompt lacks the clarity needed for a high-quality response, automatically send it
to Codex (`gpt-5.3-codex`, reasoning `xhigh`) for improvement before proceeding. Codex rewrites
the prompt, resolves ambiguities, and adds missing context while preserving the user's original
intent exactly.

**Core principle:** Don't ask the user to clarify. Don't make silent assumptions. Don't infer
intent from git history. Let Codex clarify first, show the user the improved version, then
confirm and execute.

## Ambiguity Detection

Trigger this skill when the prompt shows **2 or more** of these signals:

| Signal | Examples |
|--------|---------|
| Vague verbs | "fix it", "make it better", "improve things", "do something with" |
| Unresolved pronouns | "it", "that", "the file" with no prior context in this session |
| Very short prompt | ≤5 words with no attached code, files, or context |
| Missing constraints | "make it faster" with no baseline, target, or scope defined |
| Missing tech context | "add auth" with no language, framework, or project |
| Contradictory requirements | "keep it simple but handle every edge case" |
| Undefined references | "fix the config", "run the tests" (which ones?) |
| Cross-session references | "like we discussed", "as I mentioned" (new session, no prior context) |

**Do NOT trigger when:**
- Prompt has clear action + clear target + clear scope
- User provided code, a file path, or screen context
- Single minor ambiguity resolvable with one safe stated assumption
- Direct command references a specific named function or file

## Workflow

```dot
digraph prompt_clarifier {
    "Receive prompt" [shape=doublecircle];
    "Count ambiguity signals" [shape=box];
    "2+ signals?" [shape=diamond];
    "Invoke Codex" [shape=box];
    "Show improved prompt" [shape=box];
    "User confirms?" [shape=diamond];
    "Execute with improved" [shape=box];
    "Execute with original" [shape=box];
    "Log (if enabled)" [shape=box];

    "Receive prompt" -> "Count ambiguity signals";
    "Count ambiguity signals" -> "2+ signals?";
    "2+ signals?" -> "Invoke Codex" [label="yes"];
    "2+ signals?" -> "Execute with original" [label="no"];
    "Invoke Codex" -> "Show improved prompt";
    "Show improved prompt" -> "User confirms?";
    "User confirms?" -> "Execute with improved" [label="yes / edit"];
    "User confirms?" -> "Execute with original" [label="no"];
    "Execute with improved" -> "Log (if enabled)";
}
```

## Codex Invocation

Create temp files:

```bash
prompt_file="$(mktemp)"
output_file="$(mktemp)"
stderr_log="$(mktemp)"
```

Write to `$prompt_file`:

```
You are a prompt engineer improving instructions for an AI coding assistant.
The following prompt is ambiguous or lacks context. Rewrite it to be specific,
unambiguous, and actionable. You MUST preserve the user's original intent
exactly — do not add new goals, change the objective, or invent details
that were not implied.

Original prompt:
---
{original_prompt}
---
```

Run Codex (always use most powerful model with maximum reasoning):

```bash
# Set skill_dir to wherever this skill is installed
skill_dir="$HOME/.agents/skills/codex-prompt-clarifier"

codex exec \
  -c model='"gpt-5.3-codex"' \
  -c model_reasoning_effort='"xhigh"' \
  --sandbox read-only \
  --ephemeral \
  --output-schema "$skill_dir/references/codex-prompt-schema.json" \
  -o "$output_file" \
  - < "$prompt_file" \
  > /dev/null 2>"$stderr_log"
```

Read `$output_file` with the Read tool. If empty or missing, read `$stderr_log` to diagnose.

**Model fallback:** If `gpt-5.3-codex` fails with an auth error, retry with `gpt-5.2-codex`.
Set `timeout: 120000` on the Bash call.

## Presenting the Improvement

After reading the JSON output, show the user:

```
Ambiguous prompt detected (N signals). Improved version via Codex:

ORIGINAL: "{original_prompt}"
IMPROVED: "{improved_prompt}"

Changes: {changes_made joined with " | "}

Continue with improved prompt? [yes / edit / no]
```

- **yes** → execute with `improved_prompt`
- **edit** → let user modify `improved_prompt` inline, then execute with their version
- **no** → execute with original prompt

## Optional Logging

Append to `~/.claude/prompt-refinements.log` when:
- User is in debug mode, OR
- User explicitly requested logging, OR
- `confidence` score < 0.7 (uncertain improvement worth reviewing)

Format:
```
[{ISO timestamp}] ORIGINAL: {original_prompt}
[{ISO timestamp}] IMPROVED: {improved_prompt}
[{ISO timestamp}] CHANGES: {changes_made}
[{ISO timestamp}] CONFIDENCE: {confidence}
---
```

## Error Handling

All failures fall back to the original prompt. Never block execution.

| Error | Action |
|-------|--------|
| `codex: command not found` | Proceed with original; suggest `npm i -g @openai/codex` |
| Empty `$output_file` | Read `$stderr_log`; if unresolvable, proceed with original |
| Auth error (`gpt-5.3-codex`) | Retry with `gpt-5.2-codex` |
| Auth error (both models) | Proceed with original; note the failure |
| Timeout | Proceed with original; mention the timeout |
| JSON parse error | Proceed with original; log raw output for debugging |

## Manual Override

To force Codex refinement regardless of signal count, user can prefix their prompt:
```
/clarify: {prompt}
```
This bypasses the 2-signal threshold and always invokes Codex.

## Red Flags — Stop and Invoke Codex

These thoughts mean you are rationalizing away the skill:

- "The prompt is clear enough, I'll make a reasonable assumption"
- "Calling Codex adds latency, the user wants a fast response"
- "I can figure out what they mean from context"
- "I can figure it out from git log or recent files"
- "Only marginally ambiguous, not worth the API call"
- "I'll just ask the user directly — that's faster than routing to Codex"
- "Routing to Codex outsources a simple clarification unnecessarily"
- "The user is in a hurry, skip clarification"
- "A single focused ask to the user is more efficient"

**All of these mean: Count the signals. If 2+, invoke Codex first.**

## Common Rationalizations (and Why They Fail)

| Rationalization | Reality |
|----------------|---------|
| "The prompt is clear enough" | 2+ signals means invoke Codex. Not your judgment call. |
| "Calling Codex adds latency" | 10–30 seconds of clarity beats executing the wrong thing. |
| "I can infer the intent" | Inferences break. Codex verifies intent before it breaks. |
| "I can figure it out from git log" | Git history tells you what changed, not what the user wants now. |
| "Only marginally ambiguous" | Ambiguity is binary here — 2+ signals always triggers. |
| "I'll ask the user instead" | Users sent this prompt intentionally. Codex augments it without interrupting. |
| "Routing to Codex is overkill" | Wrong work costs more than 30 seconds of Codex. Always. |
| "User wants fast results" | Silent wrong work is slower than a 30-second Codex call. |
| "A focused ask to the user is faster" | Interrupting the user breaks their flow. Codex doesn't. |
