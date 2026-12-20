---
name: ha-retrospective
description: Run the post-change retrospective for Home Assistant work — propose reusable learnings gatekept by the user. Use after any applied HA change or fixed incident to extract generalizable rules and record only the approved ones.
---

# HA Retrospective

Turn finished HA work into durable, reusable knowledge. The retrospective runs **unprompted** after every applied change — never wait to be asked — and writes nothing without explicit user approval.

## When to run

- After any applied Home Assistant change: automation created/edited, script/scene/helper updated, incident diagnosed and fixed.
- Skip on read-only work (state checks, audits, inventories, proposals not yet applied) — nothing changed, nothing to learn from yet.
- Run **before** the final summary of the task, and keep it short: proposed candidates in 1–2 lines each.

## How to run

1. **Extract.** From what just happened, pull only the reusable, testable rules. A candidate is only useful if a future agent could act on it without knowing this house.
2. **Filter.** Drop anything house-specific (real entity IDs, areas, device models, person names), incident anecdotes, and hunches that cannot be checked. If a line would only make sense to someone who was in this session, it does not survive the filter.
3. **Phrase.** Write each candidate as an imperative generic rule + why, in 1–2 lines. No example from the incident; no device or household names.
4. **Target.** Tag each candidate with its home:
   - `docs/` (e.g. `docs/good-practices.md`) — knowledge the agent needs to *know* before acting.
   - `skills/` — a repeatable *process* the agent must *do* (this skill, the audit skill, the local HA skill).
5. **Propose.** Present the candidates with targets and wait. The user approves, edits, or drops each one; if they edit the wording or scope, apply their version literally.
6. **Record.** On approval, write the learnings to their targets (patch the existing section when one covers the topic; otherwise add a new one), then commit and push the playbooks automatically and mention the commit hash in the report. Skill-local writes need the same approval; no commit applies outside the repo.

## Promotion: when a rule becomes a skill

The retrospective proposes not only new rules but also **new skills**, when the same multi-step procedure has now recurred. Detecting the recurrence is the agent's job — do not wait for the user to notice they keep asking for the same thing.

Promote a candidate to a skill proposal when **all** criteria hold:

- **Recurred:** the same procedure has been run at least twice in recent work (or once, if the user explicitly framed it as a standing process), with the same steps in the same order.
- **Codifiable:** it has a stable trigger ("when X, do Y") and named steps an agent can execute without improvising — a checklist, not a judgment call.
- **Reusable beyond this house:** expressed in generic terms (no real entity IDs, areas, or device models); only the *process* is generic, the *knowledge* stays in `docs/`.
- **Not already a skill:** check `skills/` (and the local HA skill) first; if the process already lives somewhere, propose extending that skill instead of creating a duplicate.

Present the promotion with the evidence of recurrence ("ran N×: inventory → snapshot → pause → convert → read-back") and a one-line scope ("new skill `ha-foo`: ..."). The user approves, edits, or drops it like any other candidate; on approval, create the skill, link it from `AGENTS.md` (and the local skill when it should load with every HA task), and commit + push.

## Quality bar

A good candidate reads like a lint rule: imperative, generic, falsifiable. "Gate automatic entry points on sun + sustained vacancy; never call the central decider directly from a trigger" passes. "The living-room arrival lit at 3pm because branch X called Y" does not — that is a log entry, not a rule.

If nothing in the session clears the bar, say there is no retro candidate worth recording instead of manufacturing one.

## Completion

Every applied change ends with either recorded learnings (approved + committed) or an explicit "no retro candidate" note. The task is not done until the retrospective has run.
