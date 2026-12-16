# Changelog

## 1.0.0 - 2026-12-16

**Added**
- Five skills taken from [obra/superpowers](https://github.com/obra/superpowers) 7.1.0 (commit `522986d`):
  `superpowers-systematic-debugging`, `superpowers-verification-before-completion`,
  `superpowers-test-driven-development`, `superpowers-brainstorming`, `superpowers-writing-plans`.

**Changed from upstream**
- Every skill has `disable-model-invocation: true`: it runs only when you type its command.
- No `SessionStart` hook and no `using-superpowers` skill, so nothing is injected into a new session.
- `superpowers-brainstorming` and `superpowers-writing-plans` never use subagents: checks and plan execution run inline.
- Cross-skill references renamed from `superpowers:<name>` to `superpowers-<name>`.
