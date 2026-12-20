# Changelog

## 0.3.0 - 2026-12-20
- km-code-review: the orchestrator states dev model and reviewer in the sub-agent prompt; a launched reviewer reviews directly; an unknown dev model is stated as the orchestrator's own model.
- Repo rules: `main` overrides `develop` here; documented per-install update steps.

## 0.2.1 - 2026-12-20
- Clarified that the repo's own development rules apply only when editing this repo.

## 0.2.0 - 2026-12-20
- km-code-review: the agent selects the reviewer model itself (different from dev, same or higher reasoning), never asks the user.
- Added repo development rules: every change bumps `plugin.json` version and adds a changelog entry.

## 0.1.0 - 2026-12-20
- Initial plugin: km-planning, km-dev, km-write-test, km-code-review, templates.
