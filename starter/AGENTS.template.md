# <Project> — agent instructions

<!-- Sections and lines marked with a level are added when the project reaches that level of the kit's adoption guide. Remove each marker as you add its section; remove this note at level 0. -->

<One line: what this is, the main language and tooling.>
This is the only instruction file. Other tools read it through a symlink or pointer.

## Commands

Delete the rows the project does not have.

| Task | Command |
| --- | --- |
| Install | `<...>` |
| Run locally | `<...>` |
| Test, all | `<...>` |
| Test, one file | `<...>` |
| Lint | `<...>` |
| Type-check | `<...>` |
| Build | `<...>` |

**Verification gate, run before claiming done (mirrors CI):** `<command>` · `<command>` · `<command>`

## Architecture

<Three to six lines: the layers, where business logic goes, where shared code goes. Only what cannot be seen by listing the folders.>

## Hard rules

<Rules no tool enforces yet. One line each, stated as what to do. When a tool starts enforcing one, delete it here.>

- <...>

## Consent

Each of these needs its own explicit yes, after evidence: commit · push · force-push · open or ready a PR · post to any external system. "Go" and "continue" authorise building only.

<!-- Add at level 1 -->
## Governance

Some behaviour is protected by invariants in `.agents/invariants/`. The edit hook names the ones that govern a file you touch. Before changing the behaviour of a governed file, run `hk-governance`.

<!-- Add at level 3 -->
## Review

`hk-council` is the only review path for a branch, a diff or a PR, including a kit update, which it checks by exact comparison. Other review skills and agents stay out of it. Scoped review rules live in `.agents/rules/`.

## Read on demand

- Project values the kit's skills read → `.agents/PROFILE.md`, `.agents/kit.config.json`
- Why the practices exist → `.agents/kit/PRINCIPLES.md`
- Committing → `hk-commit` <!-- level 2 -->
- Past decisions → `.agents/decisions/` <!-- level 1 -->
- Delivering a ticket end to end → `hk-deliver`, user-invoked <!-- level 3 -->
- <Docs, guides, anything else worth a pointer: say when to read it.>
