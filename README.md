# UX Gauntlet — Claude Code skill bundle

An iterative UI/UX improvement loop for Claude Code. It runs three design
skills **in parallel** against your UI, then pits their critiques against each
other with a **Fable 5 judge** to produce one ranked changeset. It reports
after every round and only applies edits (or continues) on your explicit
permission.

## What's in here

| Skill | Role |
|---|---|
| `ui-gauntlet` | The orchestrator loop (fan-out → Fable 5 judge → report → gate → apply → repeat) |
| `frontend-design` | Aesthetic direction, typography, palette, distinctiveness *(Anthropic)* |
| `ux-designer` | Accessibility (WCAG/EAA), forms, IA, mobile, microcopy, design systems *(szilu)* |
| `ui-ux-pro-max` | Searchable design DB: styles, palettes, font pairings, UX guidelines, motion, charts *(nextlevelbuilder)* |

`ui-gauntlet` depends on the other three — keep all four together.

## Install

**Global (available in every project):**
```bash
cp -R ui-gauntlet frontend-design ux-designer ui-ux-pro-max ~/.claude/skills/
```

**Per-project:**
```bash
mkdir -p .claude/skills
cp -R ui-gauntlet frontend-design ux-designer ui-ux-pro-max .claude/skills/
```

Restart Claude Code so the skills load. Then run:
```
/ui-gauntlet
```
or just say "run the design loop on <page/component>".

## How a round works

1. **Fan out** — 3 parallel subagents, one per design skill, each critiques the
   target UI and proposes concrete, file-specific changes (they don't edit).
2. **Gauntlet** — a Fable 5 judge agent resolves conflicts between the three
   reports, discards weak/generic advice, and emits one ranked changeset
   (Must / Should / Optional) plus a convergence verdict.
3. **Report + gate** — you get a summary and choose: apply all / Must-only /
   a subset / stop. Nothing is edited without your yes.
4. **Apply + loop** — approved edits land, get verified, and the loop re-runs
   against the improved files until you stop or it converges.

## Notes

- `ui-ux-pro-max` ships Python helper scripts for its database queries; they run
  on demand and need Python available.
- Third-party skills retain their original `LICENSE` files. `frontend-design`
  is from Anthropic's skills repo; `ux-designer` from github.com/szilu;
  `ui-ux-pro-max` from github.com/nextlevelbuilder.
