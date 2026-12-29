# Good practices

Reference for `ha-automation-audit` merge/remove decisions.

## Automations are code

Treat the house as a codebase: automations are functions, scripts are shared libraries, scenes are constants. Apply the highest standard of software engineering — DRY (one definition of "which climate now", N one-line callers), decoupling (automation-to-automation calls go through scripts, never by simulating a physical button press — button behavior must stay free to evolve without side effects on automations), single responsibility (one automation owns one intent). When a third caller needs the same decision, extract it.

## Merge signals

- Same trigger, different action per room/time: merge with `trigger_id` + `choose`.
- Same condition repeated in 3+ automations: extract to helper (`group`, `schedule`, `input_boolean`, `template` binary sensor).
- Scene-like bursts of `light.turn_on` / `switch.turn_on`: prefer `scene` or `script`.

## Dead signals

- Disabled for 30+ days with no linked request to keep.
- Trigger entity no longer exists (`unavailable` / `unknown` permanently).
- No trace in 90 days and trigger is not seasonal (heating, Christmas). Seasonal goes to `keep` with a note, never `remove`.

## Fragility to flag

- `time_pattern` polling faster than 5 min where a state/event trigger fits.
- Missing `mode`: default `single` silently drops overlaps; use `restart` for motion/buttons, `queued` for sequences that must not overlap, `parallel` only with a `max` bound.
- Missing `alias` or `description`: blocks future audits.
- Broad state triggers with no `for:` / `from:` / `to:`: fires on every attribute write.

## Multi-sensor presence

- Room with N occupancy sensors: `occupancy.is_not_detected` with `target: [all sensors]` + `behavior: all` (empty only when every sensor is clear). `behavior: any` here means empty when any single sensor clears — wrong for large rooms.
- Occupied is the mirror: `occupancy.is_detected` with `behavior: any`.
- Apply the same sensor list everywhere the room's presence is checked (arrival, good-night, away detection, light-on conditions); one stale single-sensor check defeats the second sensor.
- Whole-house presence = person trackers OR any occupancy sensor (`condition: or`); put the empty-house outcome in `default` so `unknown` trackers fail toward it, not toward lighting the empty house. An above-default light-on rule still needs well-evidenced occupancy (cleared flag, tracked person home, or detected occupancy) — clean guards before removing fallthrough shutdown, or a single cleared condition falsely lights the house.

## Relocation re-audits location, not just the zone

After moving house, re-audit every location dependency — home-zone center/radius, sun times, person/device trackers, arrival/departure guards and away/sleep flags — because a stale center makes an occupied house look empty.

## Trigger guard per branch

Every branch of a multi-trigger automation needs a `condition: trigger` with its trigger ID. Without it, the second trigger falls through into the first branch (e.g. a 21:00 time trigger re-running the sunset scene).

## Fixed times for circadian regularity

Prefer fixed clock times over sun offsets for steps meant to entrain the sleep cycle (e.g. a 21:00 warm-down): fixed times reinforce the rhythm; sun offsets drift daily. Keep sun triggers only where the astronomical event itself matters (dusk lighting).

## One source per time threshold

A clock-time threshold duplicated between a scheduled trigger and a decider's time condition is two copies of one constant: point both at a time-only `input_datetime` helper — the time trigger's `at:` and the time condition's `after:`/`before:` both accept a helper entity. Changing the hour then means editing the helper only, and descriptions should name the helper's role rather than a literal time.

## Confirm actuator semantics (when in doubt)

When unsure what a command physically does on the device, check before designing triggers and schedules around it (e.g. `turn_on` on a smart plug energizes the outlet — it doesn't start the appliance). No check needed for well-known actuators.

## Light commands (no-flash)

- Color + brightness + `transition` always in the same `light.turn_on` — never a bare `turn_on` followed by an adjustment (that's what causes the white flash at the last state).
- Order: turn off first what stays off, turn on what stays on already with final parameters.
- `transition` in seconds for changes with someone in the room; scenes apply instantly.
- `color_temp_kelvin`, never `color_temp` (mireds removed in 2026.3).
- For dim bulbs, keep 100% brightness and get coziness from color temperature alone (e.g. fade 3000K → 2200K) — dimming them makes the light nearly invisible.

## Area targets are domain-bound

`light.turn_off` on an area only touches lights — wall switches (`switch.*`) in the same area need their own explicit action. Always list both domains when a shutdown must cover relays too.

## Two-way mirrors need a difference guard

Some devices re-publish their state even when the new value equals the old one, so "writing the same state is silent" is not a safe assumption. In a mirror automation, every branch must also require the other side to be different (`A on` + `B off` → turn on `B`) — otherwise the echo re-triggers the automation and the pair oscillates.

## Mirrors: equality guard + authority, never context filter

A two-way mirror (one logical light, two switches/gangs) stays reliable with three rules: (1) act only when the two sides disagree — compare current states, not who caused the change; success re-triggers then no-op. Filtering by trigger context (`parent_id`) blinds the mirror to changes made by other automations/scenes. (2) Designate an authority side that wins on restart/reconnect/drift; pick the side closer to the load or less prone to spurious reports. (3) Never act when either side is `unavailable`/`unknown`. Prefer `mode: single` + `max_exceeded: silent` so stale queued commands cannot resurrect a superseded state. A blueprint encapsulating this (authority/follower inputs) makes the pattern copy-pasteable across rooms.

## Name fixed-temperature circuits

Wall switches driving fixed-temperature loads carry the temperature in the friendly name — suffix `quente` or `branca` (e.g. `Luz mesa de jantar quente`). Only the display name; never rename `entity_id` for this.

## Fail-safe for all-off

- A destructive action's condition must fail toward NOT acting when the sensor/entity is `unavailable` (native conditions already do this — don't bypass with templates).
- Cross-signals: TV on = room in use.
- Vacancy with `for:` (15 min for the whole house) instead of instant "not detected" — sensors don't see someone sitting still.
- Read a group's member list before using it in a destructive action — groups hide members (e.g. the cats' light inside the room group).

## Flaky mesh: repeat destructive commands

On an unstable mesh, all-off commands get lost silently. Send, wait 5s, send again (commands are idempotent, so repeating is safe). Use mode `restart` so a new press during the delay cancels the pending re-send instead of being swallowed by mode `single`.

## Indicator sync needs quarantine

An "any on?" indicator that follows a behavior automation will resurrect it mid-shutdown: lights turning off one by one look like "something still on". Require the master to have been off for longer than the slowest device report (60s here) before the sync may turn it back on.

## Canonical scenes own the look

One scene per room-moment (`Sala anoitecer`, `Sala madrugada`, `Quarto anoitecer`): automations decide *when* (`scene.turn_on`), the scene decides *how*. A tone change edits one scene instead of every automation. Transitions (fades) stay in automations — they are behavior, not look.

## Verify entities exist before referencing

A dead entity (`ENTITY_NOT_FOUND`, e.g. a device left over from a previous house) copied into a new scene or automation fails silently at runtime. One `get` per referenced entity before writing.

## Match trigger domain to the sensor

An area `motion.detected` trigger never fires for an `occupancy` sensor — different domains. Five traces, zero runs, all logic correct. Before debugging branches, confirm the trigger actually sees the sensor (check traces for the trigger firing at all).

## Snapshots must cover wall switches too

A "restore as it was" snapshot that only captures smart lights leaves wall relays out — the room comes back half-lit. Snapshot the full look (lights + switches + outlets the scene touches).

## Manual beats auto, with quarantine

After a manual all-off, presence must stay quiet for a while (10 min here) before auto-on resumes. Without the quarantine, the sensor re-lights the room the user just darkened on purpose.

## Master buttons are time-aware

A room master ("mestre"/"apagão" button: on = light, off = all off) never turns on a fixed look. On-press picks the scene for the current moment (evening scene vs madrugada dim), the same way scheduled automations do. A master is a smart light that knows what time it is.

## Central deciders own the look, wrappers own the moment

A central climate/scene decider picks the look (evening/cozy/dim by clock and mode); it must not gate on sun or occupancy, because manual buttons call it in full daylight on purpose. Each *automatic* entry point (arrival, schedule, presence) wraps the call with its own gates — sun window and sustained vacancy — before invoking the decider. Conversely, never call the decider directly from an automatic trigger: route it through the guarded wrapper, keeping flag/routine steps unconditional when only the light part should be gated.

## Mode exits must be testable and non-cancelling

Every mode flag needs a clear, testable way out. Audit exit conditions for contradictions that cancel each other before they can act; avoid conditions that nullify one another.

## Goal-first design (understand before building)

Never accept a request at face value when the intent behind it is unclear. Before proposing:
- Restate the user's goal in one sentence (the outcome, not the mechanism).
- If the request looks wrong or incomplete (wrong device, missing branch, underspecified trigger), say so and offer options instead of assuming.
- Physical controls must work on the first press — any design where a press can silently do nothing is rejected.

Every proposal names the exact changes plus the daily-life scenarios where it fails or annoys (stale flags, offline devices, sensor blind spots, mesh loss). Apply only on explicit confirmation. Failures must notify (a mode that silently stops working is a bug, not a limitation).

In the premortem, beyond the failure scenarios, trace the cross-automation impact: list every automation that watches the entities this change writes (wall gang, flag, light, scene), follow the chain initiator → mirrors/syncs → masters/flags → scripts by timestamp/context, and name the intended owner and blast radius at each hop. A room-scoped write amplified by a sync into a house-wide sweep is a design bug — fix scope at the source before approving.

## Shared comfort sets: update every consumer

When a light joins a shared set (e.g. a comfort/pet light), update every consumer of that set in the same pass — look scenes, shutdown scripts, and button/aggregate guard lists — not just the entry point that turns it on. An orphan member otherwise survives shutdowns, or blocks first-press guards that do not know it exists.

## Aggregate mirrors must share the master's all-off guard

When adding a light to an "any on" aggregate that mirrors a master, add it to the master automation's "all off" guard in the same pass: otherwise the mirror turns the master on while that light alone is lit, the master's empty-room guard still passes, and it calls the room's scene — lighting the whole room.
