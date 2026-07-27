---
name: ui-gauntlet
description: Iterative multi-skill UI/UX improvement loop. Runs three design skills (frontend-design, ux-designer, ui-ux-pro-max) in PARALLEL against the target UI, then pits their reports against each other with a Fable 5 judge to produce one ranked changeset. Reports after every round and only continues, or applies edits, on the user's explicit permission. Use when the user wants to critique, polish, harden, or iteratively improve a frontend, or asks to "run the gauntlet" / "run the design loop" on a project.
---

# UI Gauntlet — parallel design-skill loop with a Fable 5 judge

An orchestration loop that improves a project's UI by running multiple design
skills against it, adjudicating their advice adversarially, applying the
winners, and repeating — **pausing for the user's permission after every
round.** Works on any project (any framework); the loop detects the stack.

## Core principles (do not violate)

- **Never apply edits without explicit approval.** Each round ends by
  reporting and asking. Applying files, and starting the next round, are two
  separate yeses.
- **The design skills only PROPOSE.** File edits happen in the Apply phase
  (this parent session), never inside the critique subagents.
- **Fan out truly in parallel.** Spawn the three critique agents in a *single*
  message (background agents), then wait for all three to report before
  judging.
- **The judge is adversarial, not a summarizer.** Fable 5 must resolve
  conflicts, discard weak/generic advice, and rank — not merely concatenate.
- **Compounding, not thrashing.** Each round runs against the *current* state
  of the files, so improvements build. Stop when the judge reports
  convergence (diminishing returns) or the user says stop.

## Phase 0 — Scope (once, at the start)

Do this only on the first invocation for a target (skip on later rounds):

1. Identify the target UI. If the user named pages/components/routes, use
   those. Otherwise detect the frontend entry points (e.g. `src/pages`,
   `src/components`, `app/`, `index.html`) and propose a scope.
2. Confirm scope + framework with the user in one line if there's any
   ambiguity. Otherwise state the scope you inferred and proceed.
3. Create a running log at
   `<scratchpad>/ui-gauntlet-log.md` (or the session scratchpad dir) recording
   round number, files touched, and the judge's changeset each round. Use it to
   detect convergence and avoid re-proposing rejected ideas.

## Phase 1 — Fan out: three critique agents IN PARALLEL

In ONE message, spawn three background subagents (subagent_type
`general-purpose`). Give each the **same target file list** and this contract:

> Load the `<SKILL>` skill via the Skill tool and apply it to these files:
> `<paths>`. Produce a **prioritized list of concrete, specific changes** for
> THIS codebase — each item with: the file (and line/anchor if known), what to
> change, the exact rationale from the skill, and a severity (critical /
> high / medium / low). Reference real selectors, tokens, components, copy.
> Do NOT edit any files — propose only. Be specific to what you actually read;
> reject the urge to give generic advice. Return the list as your final report.

Map:
- Agent A → skill `frontend-design` (aesthetic direction, typography, palette, distinctiveness)
- Agent B → skill `ux-designer` (a11y/WCAG, forms, IA, mobile, microcopy, design systems)
- Agent C → skill `ui-ux-pro-max` (style/palette/font-pairing DB, UX guideline lookups, motion, charts)

Wait for all three completion notifications. Do not proceed until you have all
three reports. (Do not fabricate a report for an agent that hasn't returned.)

## Phase 2 — The gauntlet: Fable 5 judge

Spawn ONE agent with `model: "fable"` (Fable 5), subagent_type
`general-purpose`, passing the three full reports verbatim plus the target file
list. Contract:

> You are an adversarial design judge. Below are three independent critiques of
> the same UI from three design skills. Pit them against each other:
> 1. Group overlapping proposals; keep the sharpest version of each.
> 2. Where two proposals CONFLICT, pick a winner and justify why the loser
>    loses (cite the tradeoff).
> 3. Discard anything generic, unjustified, or not grounded in the actual
>    files. Be ruthless — a shorter, stronger changeset beats a long one.
> 4. Emit ONE ranked changeset in tiers: **Must / Should / Optional**. Each
>    item: file, concrete change, one-line rationale, and which skill won it.
> 5. End with a **Convergence** verdict: is the UI approaching "done" (few
>    high-value changes left), or is there still material headroom?
>
> Reports A/B/C: <paste>. Files: <paths>. Prior rounds (avoid re-proposing
> rejected items): <log excerpt>.

## Phase 3 — Report to the user + gate

Present concisely in the parent session:
- **One line per skill** — the headline of what each flagged.
- **The judge's ranked changeset** — Must / Should / Optional, with rationale.
- **Convergence verdict.**
- **Notable conflicts** the judge resolved (this is the interesting part).

Then ask for permission with clear options (use AskUserQuestion), e.g.:
- Apply **all** (Must + Should) and run another round
- Apply **Must only** and run another round
- Apply a **custom subset** (let the user name items)
- **Re-critique without applying** (rare)
- **Stop** — leave a summary

## Phase 4 — Apply (only on approval)

Apply exactly the approved items by editing the real files in this session.
Then verify appropriately for the stack:
- Web with a dev server: use the preview/browser tools (console, network,
  screenshot) per the verification workflow.
- Otherwise: typecheck / build / lint as available.
Report what landed and any verification proof. Append the round to the log.

## Phase 5 — Loop

If the user approved "run another round," return to **Phase 1** against the
now-updated files. Otherwise stop. Recommend stopping when the judge reports
convergence two rounds running, even if the user hasn't said stop — surface
that so they can decide.

## Notes

- Fable 5's model id is `claude-fable-5`; via the Agent tool pass `model: "fable"`.
- If a critique subagent can't find the `<SKILL>` skill, it means the skill
  isn't installed in that project — tell the user which one is missing rather
  than silently dropping it from the gauntlet.
- Keep each round's parent-session output tight; the depth lives in the
  subagents and the log file.
