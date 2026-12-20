# ha-playbooks

Skills and docs for Home Assistant automation.

## Repo layout

- `docs/` is knowledge: definitions, the current organization, best practices, pitfalls. Anything an agent needs to **know** before acting lives here.
- `skills/` is action: recurring operations and processes (e.g. audit, cleanup, consolidation). Anything an agent needs to **do** lives here, and skills reference `docs/` instead of embedding knowledge.

## Environment

All live Home Assistant state (automations, entities, traces, logbook) is read and changed **only via the Home Assistant MCP**. The MCP must be connected in the agent session before any skill runs. Never parse `automations.yaml` dumps by hand when the MCP is available; never invent entity IDs or states.

If the MCP is not connected, stop and ask the user to connect it instead of guessing.

## Safety

Propose first, change later. Never create, edit, disable, or delete automations, helpers, or scripts without explicit user approval. Present the proposal and stop; apply only what the user confirms.

## Privacy

This is a public repo: never put real household data in `docs/`, `skills/`, commit messages, or PR descriptions. That includes real device models, entity IDs, person names, areas, and automation contents from the house. Always use fictitious examples (e.g. `TV Philips 55P700`, `media_player.tv_philips_55p700`) and mark them as such. Use brands you do not own so examples can't be mistaken for real devices. Real values may only appear in live MCP tool calls, never in files or history.

## Learning loop

After any HA change, improvement, or update, run the retrospective skill (`skills/ha-retrospective/SKILL.md`) before the final summary — don't wait to be asked. It extracts reusable, testable learnings, presents them as 1–2 line candidates with targets (`docs/` for knowledge, `skills/` for process), and records only what the user approves. Playbooks commits are auto-approved: apply, commit, push, and report the hash.

## Workflow

Re-read config before every write (optimistic locking: the hash changes between reads). Verify after every write by reading back. Never assume entity IDs — inventory via MCP first. Verify trigger devices (`ha_get_device`) before editing: a friendly name can hide a different device (wireless button vs wall panel). Before any state-changing proposal, run the premortem skill (`skills/ha-premortem/SKILL.md`): restate the goal, enumerate daily-use failure scenarios, and trace cross-automation impact with owner/blast radius per hop — then present and wait for explicit confirmation before applying.

When renaming an entity_id, map all consumers first (`references` on the get); the validator flags the dead ID afterward as a safety net. Prefer full-config replacement (no hash) when optimistic locking conflicts spuriously.
