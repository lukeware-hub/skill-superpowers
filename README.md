# skill-superpowers

English | [Português](README.pt-BR.md)

A Claude Code plugin with five skills from [obra/superpowers](https://github.com/obra/superpowers), rebuilt to cost
**zero tokens until you call them**. Each skill loads only when you type its command. Nothing is injected when a
session starts, and Claude never picks one on its own.

## Contents

- [Why this exists](#why-this-exists)
- [The skills](#the-skills)
- [Requirements](#requirements)
- [Install](#install)
- [Use it](#use-it)
- [Rules the skills follow](#rules-the-skills-follow)
- [Update and uninstall](#update-and-uninstall)
- [Limits](#limits)
- [Credits](#credits)
- [License](#license)

## Why this exists

The upstream Superpowers plugin installs a `SessionStart` hook that injects the `using-superpowers` skill into
**every** session, and again after every `/clear` and compaction. That skill tells Claude to look for and use skills
before almost any reply, and some skills start subagents. On a tight token budget this adds up fast.

This plugin keeps the five skills with the most value and removes everything that loads by itself:

| upstream | here |
| --- | --- |
| `SessionStart` hook on startup, clear and compact | no hook |
| `using-superpowers` injected in every session | not included |
| 15 skills, any of them auto-invoked by Claude | 5 skills, `disable-model-invocation: true` |
| subagent-driven plans and reviews | everything runs inline, in the session |

## The skills

| command | what it does |
| --- | --- |
| `/superpowers-systematic-debugging` | find the root cause before any fix: reproduce, trace, one hypothesis at a time |
| `/superpowers-verification-before-completion` | run the real check and read its output before saying "done" |
| `/superpowers-test-driven-development` | red, green, refactor: a failing test first, then the smallest code that passes |
| `/superpowers-brainstorming` | turn a rough idea into an approved design through short questions, before any code |
| `/superpowers-writing-plans` | turn a design into a step-by-step plan with exact files, code and checks |

## Requirements

- Claude Code (CLI, desktop app or IDE extension) with plugin support.
- Nothing else: the skills are Markdown only, no scripts and no dependencies.

## Install

**Option A: inside Claude Code** (type these in the chat box):

```
/plugin marketplace add lukeware-hub/skill-superpowers
/plugin install skill-superpowers@skill-superpowers
```

**Option B: from a terminal:**

```
claude plugin marketplace add lukeware-hub/skill-superpowers
claude plugin install skill-superpowers@skill-superpowers
```

**Option C: ask Claude.** Say: "install the skill-superpowers plugin from the lukeware-hub/skill-superpowers
marketplace". Claude runs the commands of option B.

Then **start a new Claude Code session** (or restart the app). Check it with `claude plugin list`: you should see
`skill-superpowers@skill-superpowers`, status enabled.

If you have the upstream `superpowers` plugin installed, uninstall it first, or its hook keeps loading in every
session. If you have manual copies in `~/.claude/skills/superpowers-*`, remove them so the skills are not loaded twice.

## Use it

Type the command at the start of your message, followed by what you need:

| you type | what you get |
| --- | --- |
| `/superpowers-systematic-debugging the login test fails only on CI` | a root-cause investigation, then one tested fix |
| `/superpowers-brainstorming an export-to-CSV button for the report page` | questions one at a time, then a short design to approve |
| `/superpowers-writing-plans` (after a design) | a plan file with small steps, each with its check |
| `/superpowers-test-driven-development add a slugify helper` | a failing test, the code, the green run |
| `/superpowers-verification-before-completion` | the checks run again and their real output, before any claim |

The full form also works: `/skill-superpowers:superpowers-brainstorming`. Typing only "superpowers" does nothing.

## Rules the skills follow

- A skill runs only when you type its command. Claude cannot start one by itself.
- No subagents. Reviews, builder checks and plan execution happen in the current session.
- A skill that mentions another (for example debugging pointing to TDD) only suggests it; you decide whether to call it.

## Update and uninstall

Update (then start a new session):

```
claude plugin marketplace update skill-superpowers
claude plugin update skill-superpowers@skill-superpowers
```

Uninstall:

```
claude plugin uninstall skill-superpowers@skill-superpowers
claude plugin marketplace remove skill-superpowers
```

## Limits

- Five of the fifteen upstream skills. Worktrees, code review, parallel agents and plan execution are not included.
- The skill text follows upstream 7.1.0 (commit `522986d`). Upstream changes are not pulled in automatically.
- `brainstorming` and `writing-plans` are long, so calling them costs more tokens than the other three.

## Credits

The skills were written by Jesse Vincent and the Superpowers contributors:
[obra/superpowers](https://github.com/obra/superpowers). This repository only changes how they load. See
[CHANGELOG.md](CHANGELOG.md) for the exact changes.

## License

[MIT](LICENSE), keeping the original copyright notice.
