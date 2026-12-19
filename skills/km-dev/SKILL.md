---
name: km-dev
description: Senior-level implementation workflow that follows the issue's acceptance criteria and the KM code-review rules from the start. Always applies when writing or changing production code.
---

# km-dev

Always applies when changing production code.

## Baseline (best practice, applied first)
- Work from an approved issue and its acceptance criteria (AC); if there is none, stop and use `km-planning`.
- Smallest change that fully meets the AC; no unrelated edits; keep the repo building and tests green at every commit.
- Follow the repo's existing conventions, linters and structure; prefer existing tooling and helpers over new ones.
- Small, focused commits with clear messages; reference the issue.

## Before coding
Read `.ai/metadata.md`, record your model and reasoning level as the dev model, confirm the branch is `feature/<issue>-<slug>` from `develop`.

## Rules (translated from km-code-review, write code that passes review)
- **SOLID**: one responsibility per unit; depend on abstractions and inject them; no leaky abstractions.
- **Clean code**: reveal intent with names; no dead or commented-out code; comment only what code cannot say.
- **Layers**: keep transport/API, domain logic and IO separate; put logic in pure or injectable units so it can be unit-tested without HTTP or a database.
- **Small and DRY**: search for an existing helper before writing one; remove duplication; never add one-line wrappers that only forward or rename.
- **Senior level**: the simplest design that works; no speculative features or abstractions; clear, fail-fast behavior.
- **Not defensive**: validate only at trust boundaries (MCP tool inputs, HTTP endpoints, external responses). Inside, trust types; no null-guards on typed values, no catch-and-continue, no silent fallbacks.
- **Schema**: change schemas, DTOs, tool inputs and API contracts together and keep them consistent; call out breaking changes.
- **Security**: secrets only from configuration, never logged; destructive operations stay explicit.
- **Tests**: add tests with the change following `km-write-test`; never skip, disable or delete a test to get green.

## Finish
Run build, typecheck and tests; update docs the change affects; update the issue and `.ai/metadata.md` (phase = `dev-done`); hand off to `km-write-test` / `km-code-review`. Fix review findings on the same branch.
