# ctx.ai Lite

An Agent Skill that helps an AI assistant settle the requirements that matter **before** it does a task, and stay out of the way when nothing needs settling.

It is not a prompt rewriter. It asks only what would change the result, then does the work.

## How it works

1. Reads your request.
2. Checks what it can already see: the conversation, your preferences, project instructions and relevant files.
3. Looks for gaps that could change the outcome.
4. If there are none, it just does the task.
5. Otherwise it asks, using the host's question UI if there is one and numbered text if not. The number of questions and rounds scales with the task, and you can add comments where the host allows.
6. Applies your answers, asks again only if something important is still open, and executes.

A question has to pass three tests: the answers lead to materially different results, the assistant cannot settle it itself, and a wrong guess is costly or is your call to make.

You stay in control. You can answer in your own words, say "you decide", change an earlier answer, say "just do it", or cancel.

## Status indicator

When ctx.ai is applied, the reply starts with one short line:

| Indicator | Meaning |
| --- | --- |
| `ctx.ai · Clarifying` | Something consequential needs your answer |
| `ctx.ai · Ready` | There was enough context; work starts now |
| `ctx.ai · Resolved` | Clarification is finished; work starts now |

It stays out of code, files and other deliverables, and is omitted when a strict output format or the host does not allow it.

The indicator is written by the model, not by the host. **A missing indicator does not prove the skill was not loaded**, and its presence is not a system-level guarantee. Where your host shows which skills were loaded, trust that.

## Install

The skill is the `ctx-ai` folder containing `SKILL.md`. Keep the folder name: it must match the skill name. The commands below assume you are in the directory that contains `ctx-ai/` and use a Unix-like shell; on other systems, copy the folder by hand.

| Host | Project location | Personal location |
| --- | --- | --- |
| Claude Code | `.claude/skills/ctx-ai/` | `~/.claude/skills/ctx-ai/` |
| OpenAI Codex | `.agents/skills/ctx-ai/` | `~/.agents/skills/ctx-ai/` |
| GitHub Copilot in VS Code | `.github/skills/ctx-ai/` | `~/.copilot/skills/ctx-ai/` |

For example, for Claude Code:

```sh
mkdir -p ~/.claude/skills
cp -r ctx-ai ~/.claude/skills/
```

**Claude apps:** enable code execution, ZIP the `ctx-ai` folder, and upload it. Depending on your interface this is **Plugins → Add → Upload plugin**, or **Customize → Skills → + → Create skill → Upload a skill**. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Other hosts:** use the skills directory your host documents. If it has no skill support, you can paste the body of `SKILL.md` into its custom or project instructions; this is a workaround, not the Agent Skills mechanism.

Locations come from the [Claude Code](https://code.claude.com/docs/en/skills) and [VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference) documentation, checked December 2026. Hosts change, so check yours if the skill does not appear.

## Use

The host decides when to load a skill from its description. ctx.ai Lite asks to be loaded before any substantial task; loading it does not mean you will be asked anything. To ask for it directly, say "use ctx-ai". In Claude Code you can also type `/ctx-ai`.

If it does not load when you expect, add a line like this to your host's project instructions file:

```text
Before starting any substantial task, load the ctx-ai skill.
```

This makes loading more likely but does not guarantee it.

## Examples

Illustrative, not recorded output. Actual questions depend on the request and context.

**Underspecified**

> **You:** Make me a game.
>
> **Assistant:** `ctx.ai · Clarifying`
>
> Two things change what I'd build:
> 1. Where should it run? (a) browser, recommended for quick sharing (b) desktop (c) mobile
> 2. What should it feel like? (a) quick arcade (b) puzzle (c) story-driven
>
> Answer like "1a, 2b", describe your own, or say "you decide".

**Already actionable**

> **You:** Rename `get_usr` to `get_user` across this module.
>
> **Assistant:** *(does it; no indicator, because a trivial edit normally does not load the skill)*

**Conflict**

> **You:** Add this feature using a new ORM.
>
> **Assistant:** `ctx.ai · Clarifying`
>
> Your project instructions say all data access goes through the existing query layer. Should I follow that, or is this an intentional exception?

## What depends on the host

| Capability | If the host lacks it |
| --- | --- |
| Interactive controls, conditional questions, Back/Next/Submit | Numbered text questions; revise by replying |
| File and repository access | Uses the conversation and what you paste |
| Persistent memory | Preferences last only for the current context |
| A person to answer (unattended runs) | Does safe, reversible work and reports what it left undone |

## Limitations

- A skill is instructions, not enforcement. The model may skip it, load it when not needed, or follow it imperfectly.
- Automatic loading is the host model's decision. A detailed request may look ready and be executed without the skill.
- Question quality depends on the model and on the context it can see.
- It does not replace the host's permission or approval controls.
- Live testing is limited, and the current activation description has not been retested. See [`tests/evaluation.md`](tests/evaluation.md).

## Lite and Full

**Lite** (this repository) is one instruction file. It has no code, server, API key or storage, and uses whatever the host already provides.

A **Full** edition is planned as a separate project and may add dedicated interfaces, custom persistent filters, preference storage, model routing and programmatic context compilation. None of these exist in Lite.

## License

Not yet chosen.
