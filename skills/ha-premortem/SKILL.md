---
name: ha-premortem
description: Run the premortem before any state-changing Home Assistant proposal — restate the goal, enumerate daily-use failure scenarios, and trace cross-automation impact. Use before creating, editing, disabling or deleting automations, scripts, scenes, helpers, or flags/gangs, so approval covers the risks, not just the happy path.
---

# HA Premortem

Challenge a proposal before it touches live Home Assistant. Approval must cover the risks, not just the intended path: a change that fails silently, annoys in daily use, or amplifies through a sync/mirror chain is rejected or redesigned here, not discovered in production.

## When to run

- **Before any state-changing proposal:** creating, editing, disabling, or deleting automations, scripts, scenes, helpers; touching flags (`input_boolean`), wall gangs, or their syncs; and any diagnosis that is about to become a fix.
- **Skip** on read-only work (state checks, audits, inventories, trace reading) — nothing will change, so there is nothing to premortem.
- If the request itself is wrong or underspecified (wrong device, missing branch, unclear trigger), the premortem **stops and asks** — never silently build on a guess.

## How to run

1. **Goal in one sentence.** Restate the outcome the user wants (not the mechanism they named). If you cannot state it crisply, stop and ask.
2. **Daily-use failure scenarios.** Enumerate where the proposal fails or annoys in real life: stale mode flags restored across restarts, mesh commands dropped silently, sensor blind spots (person sitting still, untracked occupant), `unavailable`/`unknown` members, restart losing dwell/quarantine timers, empty house vs. occupied room, someone mid-film with a setup they chose. A destructive action must fail toward *not* acting when its evidence is missing.
3. **Cross-automation chain.** List every automation that watches the entities this change writes (wall gang, flag, light, scene, timer). Follow initiator → mirrors/syncs → masters/flags → scripts by timestamp and trace context (`parent_id`), and name the intended owner and blast radius at each hop. A room-scoped write amplified by a sync into a house-wide sweep is a design bug — fix scope at the source before approving.
4. **First press.** A physical control must work on the first press, every time. Any design where a press can silently do nothing (strict condition on an offline member, quench window, mode-`single` drop) is rejected or redesigned. Failures must notify, not vanish.
5. **Present and stop.** Deliver the goal, the exact changes, and the scenarios/chain above, then **wait**. Apply only on explicit user confirmation. For a trivial one-line change with zero blast radius, keep it to two lines — breadth scales with risk, not ceremony.

## Output shape

- Proposal first: exact edits + premortem findings, so approval is informed.
- If the user asks only "does this meet what I described?", answer briefly: yes/no, one line per desired behavior mapped to the implementation, and only material caveats. Do not dump the full causal chain or trace evidence unless asked.

## Pairing

The premortem runs **before** applying; the retrospective (`skills/ha-retrospective/SKILL.md`) runs **after**. The premortem prevents creating the incident the retrospective would otherwise have to record.

## Completion

No state-changing proposal leaves this skill without: goal stated, failure scenarios enumerated, cross-automation chain traced with owner/blast radius per hop, and explicit user confirmation before anything is written.
