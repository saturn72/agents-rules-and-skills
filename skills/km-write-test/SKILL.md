---
name: km-write-test
description: Senior-level test design that proves each acceptance criterion once, at the cheapest level, with minimal non-overlapping tests that document behavior. Always applies when adding or changing tests.
---

# km-write-test

Always applies when adding or changing tests.

## Baseline (best practice, applied first)
- Test behavior through public interfaces, not implementation details.
- Arrange / Act / Assert; one reason to fail per test; deterministic, isolated, fast; no order dependence.
- Test pyramid: many unit tests, few integration tests, very few end-to-end.
- Fakes or mocks only at process boundaries (HTTP, database, clock); never mock the unit under test.
- A bug fix starts with a failing test.

## Before writing
Read the issue's acceptance criteria (AC) and `.ai/metadata.md`; record your model as the test-writing model. Map each AC to the cheapest test that proves it.

## Rules (translated from km-code-review)
- **Minimal**: every behavior is proven once. Before adding a test, check existing tests; extend or reuse instead of duplicating.
- **No overlap**: do not test in integration what a unit test covers, and do not unit-test what only wiring can show. Parameterize instead of copying cases.
- **Unit first**: logic lives in pure or injectable units (see `km-dev` layering), so most tests need no HTTP, filesystem or database.
- **Integration only for seams**: transport, serialization, authentication, persistence and real framework behavior.
- **Executable documentation**: test names state the behavior (`rejects a duplicate SKU without updating it`); a reader learns the rules from the tests.
- **Nothing skipped**: no `skip`, `only`, `xit`, disabled or commented-out tests; a flaky test is fixed or deleted with justification, never skipped.
- **Not defensive**: tests do not guard against impossible states; they assert expected outcomes. Test trust-boundary validation (bad input rejected) but not internal null handling.
- **Schema**: assert contracts (tool schemas, DTOs, API shapes) once, at the boundary that owns them.
- **Senior level**: small helpers for setup only when used at least three times; no logic in tests; no one-line wrapper helpers.

## Finish
Run the full suite and confirm the new tests fail without the change; report which AC each test covers; update the issue and `.ai/metadata.md` (phase = `tests-done`).
