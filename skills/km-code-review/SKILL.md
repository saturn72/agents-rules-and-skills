---
name: km-code-review
description: Review code against the issue and acceptance criteria using the upstream awesome-skills code-review-skill as baseline plus KM overrides (SOLID, clean code, minimal non-overlapping tests, non-defensive code). Must run on a different model than the one that developed the change. Always applies before a PR is approved.
---

# km-code-review

Always applies to every change before approval.

## 0. Gate: model and context
1. Read `.ai/metadata.md`. The reviewer model must differ from the dev model and have the same or higher reasoning level. If it does not, stop and hand the review to a qualifying model (when delegating to a sub-agent, set its model explicitly from the metadata). Record the reviewer model and reasoning level in the metadata.
2. Read the PR, the linked issue and its acceptance criteria (AC). The AC are the review contract.

## 1. Baseline (inject first)
Use https://github.com/awesome-skills/code-review-skill (MIT) as the baseline: its four phases (context, high-level, line-by-line, decision) and severity labels (`[blocking]`, `[important]`, `[nit]`, `[suggestion]`, `[learning]`, `[praise]`). Load from `https://raw.githubusercontent.com/awesome-skills/code-review-skill/main/` the files that fit the change: `SKILL.md`, `reference/typescript.md`, `reference/csharp.md`, `reference/architecture-review-guide.md`, `reference/code-quality-universal.md`, `reference/security-review-guide.md`, `reference/cross-cutting/error-handling-principles.md`. Where this file and upstream disagree, this file wins (see the override log).

## 2. KM rules (add/override)
Review in this order; each failure is `[blocking]` unless stated.
1. **AC**: every AC is met and covered by a test; nothing outside the issue's scope.
2. **SOLID**: single responsibility, dependencies point inward and are injected, no leaky abstractions.
3. **Clean code**: intention-revealing names, small cohesive units, no dead code, no commented-out code, comments only where the code cannot say it.
4. **Layering and testability**: n-tier separation (transport/API, domain logic, data/IO); business logic is pure or injectable so it is unit-testable without HTTP or a database.
5. **Small and DRY**: no duplication, reuse existing helpers first. Do not create one-line wrapper functions or methods that only rename or forward a call.
6. **Senior level**: simple designs, no speculative generality, correct complexity, clear failure behavior.
7. **Not defensive**: validate only at trust boundaries (MCP tool inputs, HTTP endpoints, external responses). Inside, trust types and fail fast; flag null-guards on typed values, catch-and-continue, silent fallbacks and redundant checks.
8. **Schema**: input/output schemas (zod, models, DTOs) match the documented contract and the API; no drift between layers; breaking changes are called out.
9. **Tests**:
   - none skipped, disabled, focused (`.only`) or commented out;
   - minimal: each behavior is proven once, at the cheapest level that can prove it;
   - unit for logic, integration only for what a unit cannot prove (wiring, transport, persistence); nothing tested in integration that a unit covers, and vice versa;
   - tests do not overlap; names and structure explain the behavior (tests are the executable documentation);
   - tests assert behavior, not implementation.
10. **Security, performance, errors**: per the upstream guides; secrets never logged; destructive actions are explicit.

## 3. Output
Post one review: decision (approve / comment / request changes), findings with severity and file reference, AC checklist, test-overlap notes, and praise where earned. Update `.ai/metadata.md` and the issue. Approve only when there are no `[blocking]` findings.

## Override log (KM vs upstream)
| Upstream | KM |
|---|---|
| Review null checks, input validation, error handling generally | Boundary-only validation; internal defensiveness is a finding |
| Prefer small extracted functions | No trivial one-line wrappers |
| Any reviewer | Different model, same or higher reasoning level than the developer |
| Test coverage "present" | Minimal, non-overlapping, none skipped, unit-first |
| Review against PR description | Review against the issue's AC |
