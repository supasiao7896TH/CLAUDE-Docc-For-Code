# CLAUDE-Docc-For-Code

Version-controlled copies of Supasit.A's personal [Claude Code Skills](https://docs.claude.com/en/docs/claude-code/skills)
— the `SKILL.md` files that shape how Claude Code behaves in Supasit.A's own projects (Vibe Coding
architecture, VI stock analysis, entry timing).

The live copies Claude Code actually loads at runtime live at `~/.claude/skills/`. This repo exists
so those skills have real history, review, and an audit trail instead of only existing as
uncommitted local files.

## Contents

```
skills/
├── vibe-coding-core/        ← Architecture for building new single-file HTML PWAs
│   └── references/          ← Design system, tech stack, AI patterns, a11y, etc. (loaded on demand)
├── vibe-coding-workflow/     ← Session hygiene, iteration keywords, Loop Engineering protocol
│   └── references/
├── vibe-coding-firebase/     ← Real-time / multi-user Firebase stack (used with vibe-coding-core)
├── vi-analysis/               ← Value-Investing analysis framework for Thai (SET) stocks
└── technical-timing/          ← Entry-timing helper, subordinate to vi-analysis
```

Each skill follows the standard `SKILL.md` shape: YAML frontmatter with `name` + `description`
(the only fields Claude Code's skill loader actually reads), a markdown body under ~500 lines, and
— for the two larger skills — a `references/` folder of deep material loaded only when the task
actually needs it (progressive disclosure).

## REVIEW.md

[`REVIEW.md`](./REVIEW.md) documents the 2026-07 professional review of all five skills: the
concrete cross-file bugs found (broken section references, a scorecard mismatch, an inconsistent
git branch name) and the security/structure changes made to fix them.

## Keeping this in sync

These files are mirrored to `~/.claude/skills/<name>/SKILL.md` on the machine that runs Claude Code
so changes take effect immediately. If you edit a skill, update both places (or copy this repo's
`skills/` directory over the live one) so they don't drift apart again.
