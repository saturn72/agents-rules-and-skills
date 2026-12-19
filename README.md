# agents-rules-and-skills

Reusable AI working agreements packaged as an [Agent Plugin](https://code.visualstudio.com/docs/agent-customization/agent-plugins) with [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills). Works in VS Code, Copilot CLI and other skills-compatible agents.

## Skills (all always apply)
| Skill | Purpose |
|---|---|
| [km-planning](skills/km-planning/SKILL.md) | Epic > feature > user story > task in GitHub issues; coordinates the other skills; approval gate per step |
| [km-dev](skills/km-dev/SKILL.md) | Senior-level implementation that passes review by construction |
| [km-write-test](skills/km-write-test/SKILL.md) | Minimal, non-overlapping, unit-first tests that document behavior |
| [km-code-review](skills/km-code-review/SKILL.md) | Review against the AC with the upstream baseline plus KM overrides; different, equal-or-stronger model |

Every skill applies best practices first, then the KM overrides.

## Cycle
plan (approve) > `km-dev` > `km-write-test` > `km-code-review` (different model) > fix > approval > merge to `develop`; `main` only after manual testing and approval.

## Layout
```
plugin.json          Agent Plugins 1.0 manifest (name: km-agents)
skills/<name>/       One folder per skill; folder name equals the `name` in SKILL.md
templates/           Files each consuming project copies and owns
```

## Use in a project
1. Install the plugin. The skills appear as `/km-agents:km-dev` and so on.
   - Local clone (private repo): add the clone folder to `chat.pluginLocations` in user or workspace settings:
     `"chat.pluginLocations": { "C:/dev/agents-rules-and-skills": true }`
   - Or run **Chat: Install Plugin from Source** with the repo URL.
   - For Copilot CLI: `copilot plugin install saturn72/agents-rules-and-skills`.
2. Copy [templates/copilot-instructions.md](templates/copilot-instructions.md) to the project's `.github/copilot-instructions.md`. Skills load on demand by description, so this file is what makes them apply to every request.
3. Copy [templates/metadata.md](templates/metadata.md) to the project's `.ai/metadata.md`. It is per PR and is overwritten for each implementation; it records the issue, branch, PR, phase and the model and reasoning level per role.
4. Add the project's hard limits (for example paths that must not change) to its `copilot-instructions.md`.

Skill names must not carry namespace prefixes; the plugin name is added automatically.
