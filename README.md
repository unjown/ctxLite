# ctx.ai Lite

An Agent Skill that resolves important requirements before AI execution, reducing unnecessary clarification and rework.

**Ask only what matters. Use existing context. Execute when ready.**

## Features

- Dynamic, task-specific questionnaires.
- Context and preference awareness.
- Conflict and ambiguity detection.
- Custom answers and delegated decisions.
- Native interactive controls where supported.
- Automatic bypass when clarification is unnecessary.

No additional API keys, dependencies, servers or databases required.

## Installation

Download `SKILL.md` and place it inside a folder named `ctx-ai`.

| Platform | Project location | Global location |
|---|---|---|
| Claude Code | `.claude/skills/ctx-ai/` | `~/.claude/skills/ctx-ai/` |
| Codex | `.agents/skills/ctx-ai/` | `~/.agents/skills/ctx-ai/` |
| VS Code Copilot | `.github/skills/ctx-ai/` | `~/.copilot/skills/ctx-ai/` |

**Claude web/desktop:** ZIP the `ctx-ai` folder and upload it through Claude's skill management interface.

For other platforms, follow their Agent Skills installation instructions.

## Recommended system prompt

Automatic skill activation depends on the host model. For more reliable activation, add the following to your global, custom or project instructions:

```text
Proactively load the ctx-ai skill before substantial planning, design, research, creation, implementation, or modification tasks, even when the request appears detailed or complete.

Let ctx-ai determine whether clarification is necessary. Do not assume that activating the skill requires asking questions.

Skip it for simple factual questions, trivial edits, and routine low-impact tasks.
```

You can also invoke the skill explicitly by saying `Use ctx-ai`.

## How it works

```mermaid
flowchart TD
    A[User request] --> B[Resolve existing context]
    B --> C{Clarification needed?}
    C -->|Yes| D[Dynamic questionnaire]
    D --> E[Integrate answers]
    E --> C
    C -->|No| F[Execute task]
```

## Status indicators

| Indicator | Meaning |
|---|---|
| `ctx.ai · Clarifying` | Important requirements need clarification. |
| `ctx.ai · Ready` | Sufficient context exists. |
| `ctx.ai · Resolved` | Clarification is complete. |

Indicators are model-generated and are not guaranteed runtime activation signals.

## Example

**User:** Create a multiplayer survival game.

**ctx.ai · Clarifying**

The assistant may ask about the gameplay loop, target platform, multiplayer requirements and development scope.

Questions are generated dynamically from the request and available context. Users can provide custom answers or delegate decisions to the AI.

## Project status

**v0.1.0 — Experimental**

Automatic activation, interactive questionnaires and preference persistence depend on the host platform. Cross-model validation and token-efficiency benchmarking are ongoing.

## Future development

ctx.ai Lite will remain a lightweight, standalone skill.

A separate Full edition is planned with:

- Persistent custom filters and preferences.
- Dedicated JSON-driven questionnaire interfaces.
- Programmatic context resolution.
- Browser and coding-agent integrations.
- Optional model routing.