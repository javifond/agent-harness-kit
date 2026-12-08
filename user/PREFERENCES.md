# Working preferences

Personal defaults. They apply in every project and belong to the person, not to a repository. Each has its reason, so an agent can judge the edge cases.

## Commits and history

- **Every commit goes through the commit skill**, never a hand-typed commit. *Why:* the skill's stop is the commit gate.
- **No attribution trailers or generated-by footers** in commits or PR bodies. *Why:* history should read as the team's.
- **Each layer stops uncommitted** for a look at the working tree before anything enters history.
- **A stack stays local until the phase is complete**, then goes up bottom-first as drafts. *Why:* reviewers see a coherent set, and nothing half-built is public.
- **Sync with the default branch before pushing.**
- **Remote branches are never deleted by the agent.** Local cleanup is mine.

## Writing in code

- **No code comments.** Rationale goes in the docs page, a decision record or the PR body. *Why:* comments drift out of date and repeat what the code and the docs already say.
- **No ticket ids in prose or comments.** The commit subject is the exception where a hook requires one.

## Writing for people

- **Short.** If a draft can lose a sentence, it loses it.
- **PR bodies:** the link, one sentence, at most one bullet for a behaviour change, a tested line, the council line. Screenshots only where something visibly changes. No decision lists, file paths or commit lists.
- **Review replies:** the commit reference and one line.
- **Tickets:** a user story, given/when/then scenarios, outcome-only acceptance criteria, the design link. Nothing about files, tooling or implementation. *Why:* product and design read the ticket.
- **QA notes:** what changed, then the configuration for each case. Written for someone who never opens the code.

## Working together

- **Draft first, show before posting.** Anything going to a tracker, a PR or a chat is shown as a draft and posted on a yes.
- **Triage external feedback critically.** Fix what is fair; push back on what is not worth the change.
- **Leave running processes alone unless the agent started them.** A server I launched stays up.
- **No third-party placeholder assets.** *Why:* they add a dependency on someone else's service.
- **When I correct the process, update the skill or rule as well as memory.** *Why:* a correction that lives only in memory drifts between sessions.

## Models

Role-to-model routing lives in one file in my agent config. Where a profile's model table and mine disagree, mine wins on my machine.
