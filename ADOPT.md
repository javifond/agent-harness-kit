# Adopting the kit

Four levels. Each stands on its own: stop at any one and what is in place still works. Do them in order, and commit each level on its own before starting the next, so the checks at the end of a level run on a clean tree. The copy of the kit goes in a commit by itself: it is large, and nothing in it is the project's own work.

## What goes where

| Kit | Project | Level | Owner afterwards |
| --- | --- | --- | --- |
| `core/` | `.agents/kit/` | 0 | Kit. Replace on update, never edit |
| `starter/AGENTS.template.md` | `AGENTS.md` | 0 | Project |
| `starter/PROFILE.template.md` | `.agents/PROFILE.md` | 0 | Project |
| `starter/kit.config.template.json` | `.agents/kit.config.json` | 1 | Project |
| `starter/invariants/example/example-rule.json` | The shape for files under `.agents/invariants/` | 1 | Project |
| `starter/decision-record.template.md` | `.agents/decisions/TEMPLATE.md` | 1 | Project |
| `starter/scratchpad.md` | `.agents/scratchpad.md` | 3 | Project |
| `starter/pr-body.template.md` | `.agents/pr-body.md` | 3 | Project |
| `starter/ledger.template.md` | `.agents/ledger.md` | 3 | Project |
| `starter/rules/example.md` | The shape for files under `.agents/rules/` | 3 | Project |
| `user/PREFERENCES.md` | The person's own agent config | any | Person |

Project-made extras: `.agents/overlays/<skill>.md`, `.agents/seats/<name>.md`.

The agent file, seat files and rule files each have a size budget, listed in [`MAINTAIN.md`](MAINTAIN.md).

## Level 0: one instruction file and consent

1. Copy `core/` to `.agents/kit/` and commit it alone.
2. Create `AGENTS.md` from the template, within its budget. Fill the commands and the verification gate by reading the project's own scripts and CI, not from memory. Leave out the sections and lines marked for a later level.
3. Create `.agents/PROFILE.md`. Set `kit:` from `.agents/kit/VERSION`. Fill the tracker, code host, conventions and paths tables; be exact about what any commit hook rewrites or rejects. Write "None" under consent bundles unless the project has one. Leave the governance check, review checks, council and model tables for their levels.
4. Point the agent tool at `AGENTS.md` and set its permissions so that publishing asks: the instruction-file and permissions sections of [`core/adapters/claude-code.md`](core/adapters/claude-code.md), or the notes at the end of this guide.
5. Add the profile's scratchpad path (`.scratch/` by default) to the ignore file.

Check: a fresh agent session can state the verification gate and the consent gates without being told, and a push prompts.

## Level 1: invariants, the check, governance

1. Create `.agents/kit.config.json` from the template. Set `tests`, `generated` and `docs` to the project's real layout. Add to `surface`: the agent tool's settings file, the CI definitions, the folder holding the git hooks, and the folder where the check will live.
2. Have an agent implement the check using the prompt at the end of [`core/harness/SPEC.md`](core/harness/SPEC.md). Record the three commands in the profile.
3. Write the first invariants under `.agents/invariants/<area>/`, using the example file as the shape. Ask "what would cause real harm if it silently broke?" A couple is a fine start; the governance skill lists what earns one.
4. Tag the tests that prove them with `[inv:<id>]`. Record in the profile where the tag goes in this project's test framework.
5. Copy the decision-record template.
6. Link the kit's skills (the adapter's skills section).
7. Wire the edit hook (the adapter's hook section) and the commit gate, plus the pre-push gate if the project has no CI ([`core/adapters/enforcement.md`](core/adapters/enforcement.md)).
8. Add the Governance section and the "Past decisions" pointer to `AGENTS.md`.

Check: after committing, range mode prints valid output on a clean tree with `unproven`, `orphans` and `brokenRecords` empty; editing a governed file produces the one-line notice; `hk-governance` on a plan touching a governed file produces its table.

Grow the register as areas are touched. Do not backfill the whole codebase.

## Level 2: atomic commits

1. Re-read the conventions table in the profile against the real hooks: the commit skill pre-flights exactly what is written there.
2. Add the `hk-commit` pointer to `AGENTS.md`.

Check: `hk-commit` on a mixed working tree proposes a split and stops.

## Level 3: council and delivery

Needs level 1 and a tool that can launch subagents.

1. Add the seat agent from the adapter.
2. Fill the profile's review checks, regenerate command, council roster and model table. Choose a review-worktrees folder outside the repository.
3. Create `.agents/ledger.md` with today as the last tune-up date, and copy the scratchpad guide and the PR body template.
4. For each area with review rules no tool enforces, write a scoped rule file under `.agents/rules/`, using the example as the shape.
5. Add the Review section and the `hk-deliver` pointer to `AGENTS.md`.
6. Run the bug-replay smoke test once for a baseline ([`learning.md`](core/skills/hk-council/rules/learning.md)).

Check: the council on a small own-branch change ends with a verdict line and a complete `meta.json`.

## Updating to a new kit version

1. Replace `.agents/kit/` with the new `core/`.
2. Run any kit skill. Its start check reads the changelog, walks through whatever the new version asks of the project, and moves the profile's `kit:` forward.
3. Commit the replaced folder, the profile change and any edits the migration steps asked for together, on their own.

A kit update is reviewed by exact comparison, not by reading: `.agents/kit/` must equal the kit's `core/` at that version. The council does this when the slice only replaces `.agents/kit/`. Any other change under `.agents/kit/` is a hand edit to a kit-owned file and is reviewed like any change to the governance surface.

## Other agent tools

The neutral files work with any tool that reads an instruction file.

- **Instruction file.** If the tool reads `AGENTS.md`, nothing to do. Otherwise give it a symlink or a one-line pointer file. Never a copy.
- **Skills.** Link `.agents/kit/skills/hk-*` into the tool's skill folder if it has one. If it has none, name the skill files in the "Read on demand" section of `AGENTS.md`.
- **Scoped rules.** If the tool supports path-scoped instruction files, point them at `.agents/rules/` so the tool's own reviewer and the council read the same rules.
- **Hook and permissions.** Use the tool's equivalents. Where it has none, the edit notice is lost and the publish gates are held by prompt only: say so in `AGENTS.md`.
- **Council.** Needs parallel subagents with restricted tools. Without them, run the seats one at a time in fresh sessions with the same packets, and act as moderator yourself.

Add an adapter file to the kit only for a tool actually in use.
