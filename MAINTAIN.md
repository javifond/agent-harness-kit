# Maintaining the kit

How the kit stays coherent as it changes and as more projects copy it.

## Three kinds of file

| Kind | Rule |
| --- | --- |
| `core/` | Edited only here. A project holds a verbatim copy at `.agents/kit/`. |
| `starter/` | A template. Once instantiated the project owns the result and the kit never overwrites it. |
| `user/` | Belongs to a person. Never copied into a project. |

A file sits in exactly one. If a change seems to need a project to edit a `core/` file, the skill is missing an extension point: add the point.

## Where a value lives

| Kind of value | Owner |
| --- | --- |
| Why a practice exists | `core/PRINCIPLES.md` |
| Procedure | The skill that runs it |
| Register and check behaviour | `core/harness/SPEC.md` |
| Prose a project chooses (commands, tracker, conventions, roster) | The project's `.agents/PROFILE.md` |
| Numbers and patterns a project chooses | The project's `.agents/kit.config.json` |
| A default | `starter/` only |

A value has one owner; every other file links to it. A sentence that restates a rule from another file is a defect, even when it is correct today.

## Extension points

A skill lists its extension points by name. A project customises by writing `.agents/overlays/<skill>.md` with one section per point. An overlay adds steps or constraints. It cannot remove a step or relax a gate; the start check ignores such a section and reports it.

Adding a point is a `core-only` change. Renaming or removing one is an `overlay` change and needs a migration step.

## Size budgets

| File | Lines |
| --- | --- |
| Canonical agent file | 150 |
| Skill main file | 150 |
| Seat file | 40 |
| Scoped rulebook file | 60 |
| Invariant | One-line `must`, one-line `why` |

Over budget means disclose: move reference into a rule file that loads at the step needing it. A longer main file hides its own steps.

## Versions and updates

`core/VERSION` is the kit version. Every entry in [`core/CHANGELOG.md`](core/CHANGELOG.md) carries one tag; the tags and what each asks of a project are defined at the top of that file, which travels with the copy.

The steps for updating a project are in [`ADOPT.md`](ADOPT.md), under "Updating to a new kit version". The [start check](core/skills/_start.md) does the walking: it reads the changelog and moves the profile's `kit:` forward.

## Paths inside `core/`

A project reaches a skill through a symlink to its folder, so a relative link that climbs out of the skill folder breaks. Inside a skill folder, link relatively. To anything else in the kit, refer by its installed path, `.agents/kit/...`, written as code rather than as a link. In this repository `.agents/kit/` is `core/`.

## Changing a skill

1. State the behaviour change in one sentence. If it cannot be stated, it is not ready.
2. Make the edit in one owner file.
3. For the council's seats, tiers or thresholds: run the bug-replay smoke test before and after ([`learning.md`](core/skills/hk-council/rules/learning.md)).
4. Add the changelog entry with its tag.
5. Run the checklist below.

## Checklist before a kit change is accepted

- [ ] Every relative link in `core/`, `starter/` and the root resolves, and every `.agents/kit/...` path named in `core/` exists under `core/`.
- [ ] No link in a skill folder climbs out of that folder.
- [ ] Every profile field and config key named by a skill or the spec exists in the starter template, and every field in the templates is read somewhere.
- [ ] No rule, default or number appears in two files.
- [ ] Every file is within its budget.
- [ ] Every file sits in exactly one of `core/`, `starter/`, `user/`, or is a root guide.
- [ ] The spec's case table still describes the spec.
- [ ] No project, company, brand or stack-specific name appears outside a labelled example.
- [ ] Each step in a skill ends on a condition an agent can check.
- [ ] `VERSION` and the changelog agree.
