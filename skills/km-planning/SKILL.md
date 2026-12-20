---
name: km-planning
description: Plan work as GitHub issues (epic > feature > user story > task), keep every skill and agent aligned to the master plan, and gate each step on user approval. Always applies, before any implementation, review or test work.
---

# km-planning

Always applies. Nothing is built, reviewed or tested without a planned, approved GitHub issue.

## Baseline (best practice, applied first)
- Vertical slices: each story delivers working, testable behavior end to end; no "layer" stories.
- INVEST stories: Independent, Negotiable, Valuable, Estimable, Small, Testable.
- Acceptance criteria (AC) are observable and verifiable, written Given/When/Then or as a flat checklist; every AC maps to at least one test.
- Definition of Ready: goal, AC, dependencies, risks and test approach are written down.
- Definition of Done: AC met, tests pass in CI, review approved, docs updated, issue status current.
- Tasks are small (about one focused session), ordered, and name the files or areas they touch.
- Track dependencies and risks explicitly; plan the riskiest or most blocking work first.
- Re-plan when reality changes, and record the change in the issue.

## GitHub dialect
| Planning level | GitHub object | Label | Relationship |
|---|---|---|---|
| Epic | Issue | `epic` | Parent of features; linked to a milestone (release) |
| Feature | Issue | `feature` | Native sub-issue of an epic |
| User story | Issue | `user-story` | Native sub-issue of a feature |
| Task | Issue (or task-list item for trivial work) | `task` | Native sub-issue of a story |

- Use native sub-issues (`gh api` sub-issues endpoints), not only text links. Titles: `[Epic] ...`, `[Feature] ...`, `As a <role> I want <x> so that <y>`, imperative for tasks.
- Story body: Context, Acceptance criteria, Out of scope, Test approach, Dependencies, Risks.
- Create missing labels once; never rename existing ones.
- Branch `feature/<issue>-<slug>` from `develop`; PR targets `develop`; PR body says `Refs #n`, and `Closes #n` only when every AC is met. Stacked PRs name their base and are retargeted after the parent merges. `main` changes only after manual approval by the owner.

## Coordination role
1. Read the issue tree and `.ai/metadata.md` before any work; keep the master plan and the issues in sync.
2. Hand work through the cycle: plan, `km-dev`, `km-write-test`, `km-code-review`, fix, approval. Record the current phase and the model used in `.ai/metadata.md`.
3. Make sure every skill works from the same issue and AC; resolve disagreements between skills by the issue's AC, then by this file.
4. Keep issues current: comment on status, tick checklists, link PRs, close only when Done.

## Approval gate
For each step, present the plan (goal, AC, tasks, risks, test approach, model assignment), fix what the user raises, and iterate until approved. The user may approve the whole plan or a single step; work only on approved steps. Ask the user one question at a time when something conflicts or is unclear.

## KM overrides (these win over the baseline)
- The plan states the dev, test and review model and reasoning level (see `.ai/metadata.md`); the agent picks the reviewer per `km-code-review` section 0 without asking the user.
- Tests are planned with the story: AC to unit tests first, integration tests only for what units cannot prove.
