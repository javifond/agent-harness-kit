# Project profile

Prose values the kit's skills read. Numbers and patterns live in `kit.config.json`, never here.

kit: <the version in .agents/kit/VERSION when the kit was installed>

## Governance check

| Mode | Command |
| --- | --- |
| Hook | `<command> hook <path>` |
| Staged | `<command> staged` |
| Range | `<command> range` |

Tag placement in this project's tests: <in a comment on the line above the test | in the annotation above the test | in the test's name, where names are free text>.

## Review checks

Commands the council runs in the background on an own-branch review. Keep to the fast ones; slow suites stay with CI.

- `<lint>`
- `<type-check>`

Regenerate command for generated files, if any: `<command or none>`

## Tracker

| | |
| --- | --- |
| Name | <...> |
| Ticket id pattern | <for example ABC-123, or none> |
| Read a ticket | <tool or command> |
| Post a comment | <tool or command> |
| QA tests on | <environment a tester uses, for example the default branch's deployment> |

## Code host

| | |
| --- | --- |
| Default branch | <...> |
| Read a PR (base, head, body, threads) | <tool or command> |
| Open a draft PR | <tool or command> |
| Create a pending review | <tool or command> |
| Reply to and resolve a thread | <tool or command> |

## Conventions

| | |
| --- | --- |
| Branch name | <pattern> |
| Commit subject | <pattern, and whether a hook rewrites or validates it> |
| Commit body | <kept or stripped by a hook> |
| Merge style on the default branch | <squash, merge or rebase> |

## Council

| Seat | File | Joins |
| --- | --- | --- |
| Guardian | `.agents/kit/skills/hk-council/seats/guardian.md` | T2 |
| Analyst | `.agents/kit/skills/hk-council/seats/analyst.md` | T1, T2 |
| Chaos | `.agents/kit/skills/hk-council/seats/chaos.md` | T1, T2 |
| <Specialist> | `.agents/seats/<name>.md` | T2, when its trigger matches |

| Model tier | Model | Effort |
| --- | --- | --- |
| fast | <...> | <...> |
| standard | <...> | <...> |
| deep | <...> | <...> |

A person may override the model table in their own agent config.

## Consent bundles

Extra named sets one yes may cover, beyond the bundles the skills define themselves. Only for gates held by a skill's stop. Write "None" if there are none.

<None | a list>

## Paths

| | |
| --- | --- |
| Scratchpad | `.scratch/` (gitignored) |
| Decision records | `.agents/decisions/` |
| Ledger | `.agents/ledger.md` |
| Review worktrees | <a folder outside the repository> |
