# Scratchpad layout

One folder per task under the scratchpad path, gitignored. It is working memory: what survives a lost context. Update it in the same turn as the work. Anything another person needs is copied into the PR body or a decision record, never linked from here.

```text
<scratchpad>/<task-slug>/
  spec.md           inputs and acceptance criteria
  map.md            decisions, stack, fog
  findings.md       out-of-scope problems
  evidence/         baseline/ and after/: outputs, screenshots, logs
  pr/NN-<slug>.md   PR body drafts
  qa.md             QA brief draft
<scratchpad>/reviews/<target>/<UTC>/   council run folders (written by hk-council)
```

Create only the files the task needs.

## spec.md

```markdown
# <task>
Source: <ticket link or stated goal>

| # | Acceptance criterion | Today | Plan |
| --- | --- | --- | --- |

Out of scope: <what this task will not do, and who handles it if known>
```

## map.md

```markdown
# Map

## Decisions
Numbered. Rewritten in place when revisited, never appended as a second version.
1. <decision> — <reason>. (user call) when the user decided.

## By design
Things that look wrong and are intended. The council reads this list.
- <...>

## Stack
| Layer | Branch | Base | Commits | PR | Council |
| --- | --- | --- | --- | --- | --- |

## Feedback passes
| PR | Last comment seen | UTC |
| --- | --- | --- |

## Fog
What is still unknown, and what would resolve it.
- <...>
```

## findings.md

A finding is a problem met during the task that the task will not fix. The bar: would a senior engineer open a ticket for it? If it can be fixed in scope in a few minutes, fix it. Nits are not findings.

```markdown
- **<module or path>** — <what is wrong and why it matters>. Severity: low | medium | high.
```
