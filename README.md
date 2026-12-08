# 🧰 Agent Harness Kit

**Your AI agent writes code fast. This kit makes it ask before it ships, prove what it claims, and keep the rules that matter.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1.0-orange)
![Markdown and JSON only](https://img.shields.io/badge/markdown%20%2B%20JSON-no%20dependencies-brightgreen)

A small, technology-agnostic set of practices and guardrails for building software with AI coding agents. No framework, no package to install, no lock-in: copy a folder into your project and adopt as much as you want.

## Sound familiar?

| The problem | What the kit does |
| --- | --- |
| Every tool has its own rules file, and they drift apart | One instruction file, `AGENTS.md`, that every agent reads |
| "Sounds good" turns into a push you never approved | Explicit consent gates before anything is committed, pushed or posted |
| A safety rule quietly breaks in a refactor | A register of invariants, each proven by a tagged test |
| "It works!" with nothing to back it up | Every claim cites a line, a command output or a reproduction |
| The agent reviews its own work and loves it | A council of blind reviewers, sized to the risk of the change |
| Decisions vanish when the context is compacted | A scratchpad as working memory for each task |

## How work flows

```mermaid
flowchart TB
    subgraph make [Make it]
        direction LR
        A([Intake]) --> B[Plan +<br/>invariant check] --> C[Build in slices] --> D[Verify]
    end
    subgraph ship [Ship it]
        direction LR
        E{Council} --> F[Atomic commits] --> G[Draft PR] --> H[Triage feedback] --> I([Close])
    end
    make --> ship
```

Small work skips phases; the scope table in the [deliver skill](core/skills/hk-deliver/SKILL.md) says which.

## Quick start

```bash
git clone https://github.com/javifond/agent-harness-kit.git
```

From your project's root, copy the core into place (adjust the path to your clone):

```bash
mkdir -p .agents && cp -R ../agent-harness-kit/core .agents/kit
```

Then follow [`ADOPT.md`](ADOPT.md). There are four levels, and each one stands on its own:

| Level | You get |
| --- | --- |
| **0** | One instruction file and consent before publishing |
| **1** | Invariants, the governance check and the governance skill |
| **2** | Atomic commits |
| **3** | The review council and the delivery flow |

Stop at any level and what is in place still works.

## Skills

| Skill | Does |
| --- | --- |
| [`hk-governance`](core/skills/hk-governance/SKILL.md) | Checks a plan against the invariants that apply, and changes the register when a rule changes |
| [`hk-commit`](core/skills/hk-commit/SKILL.md) | Groups changes into atomic commits and creates them after approval |
| [`hk-council`](core/skills/hk-council/SKILL.md) | Reviews a branch or a PR with blind seats and a verifying moderator |
| [`hk-deliver`](core/skills/hk-deliver/SKILL.md) | Takes a ticket from intake to a reviewed draft PR |

## The seven principles

1. **One source of instructions.** Copied rules drift.
2. **Declared invariants with proof.** Name what must never break, and tag the test that shows it.
3. **Guardrail ladder.** Each rule lives on the cheapest rung that can enforce it.
4. **Consent gates.** Approval to do the work is not approval to publish it.
5. **Evidence.** "How do you know?" has an answer you can open.
6. **Independent review.** The author cannot see its own blind spots.
7. **Working memory and learning loop.** Corrections go back where they will be read again.

Each one, with its limits stated honestly, is in [`core/PRINCIPLES.md`](core/PRINCIPLES.md). Read that first.

## What's inside

| Folder | Holds | How a project receives it |
| --- | --- | --- |
| [`core/`](core/) | Principles, skills, seats, harness spec, adapters | Copied verbatim to `.agents/kit/`, never edited |
| [`starter/`](starter/) | Templates for the files a project owns | Instantiated once, then the project's |
| [`user/`](user/) | Personal working preferences | Installed in the individual's own agent config |

| Start here | For |
| --- | --- |
| [`ADOPT.md`](ADOPT.md) | Putting the kit into a project, one level at a time |
| [`MAINTAIN.md`](MAINTAIN.md) | Changing the kit, and updating a project to a new version |
| [`core/harness/SPEC.md`](core/harness/SPEC.md) | The governance check and the register format |

## Requirements

- git
- An agent tool that reads an instruction file (a [Claude Code adapter](core/adapters/claude-code.md) is included)
- For the review council, a tool that can run subagents

The kit is markdown and data files only. Its one executable piece, the governance check, is [specified here](core/harness/SPEC.md) and implemented by each project in its own language; the spec ends with a prompt to have your agent build it.

## Status

Version **0.1.0**, the first version. See the [changelog](core/CHANGELOG.md). Issues and ideas are welcome.

## License

[MIT](LICENSE)
