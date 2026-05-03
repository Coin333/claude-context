# claude-context

Operational instructions for Claude Code: design system, coding standards, slash commands, and hooks.

Forked from [D1-Vibe-Coding](https://github.com/calebnewtonusc/D1-Vibe-Coding).

## What's here

- `CLAUDE.md` — full design system, behavioral rules, coding standards
- `.claude/commands/` — 36 slash commands covering the full dev lifecycle
- `.claude/rules/` — 18 rules files injected as context by file type
- `.claude/hooks/` — PostToolUse formatters and linters

## How to use

```bash
cp CLAUDE.md /path/to/project/
cp -r .claude/ /path/to/project/.claude/
```

Or copy globally: `cp CLAUDE.md ~/.claude/CLAUDE.md`
