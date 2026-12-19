# Developing this repository (agents-rules-and-skills)

This repo is the `km-agents` plugin. Changing it changes how every project behaves, so it follows its own rules. **These rules apply only when editing files in this repository**, not in projects that merely have it open as a workspace folder.

## Every change must
1. **Bump `version` in [plugin.json](../plugin.json)** (semver) in the same PR as the change. No change is pushed without a bump.
   - patch: wording, typo, clarification with no behavior change
   - minor: new or changed rule, skill, template or section
   - major: renamed or removed skill, or an incompatible change to the cycle or metadata format
2. Add a line to [CHANGELOG.md](../CHANGELOG.md) with the new version, date and a one-line summary.
3. Keep skill folder names equal to the `name` in each `SKILL.md`; names have no namespace prefix.
4. Apply the same best-practice-first, then KM-override structure in every skill.
5. Go through the normal cycle: issue, branch `feature/<issue>-<slug>`, PR to `main`, review by a different model (see `km-code-review` section 0), merge only after approval.
6. Keep [README.md](../README.md) and [templates/](../templates) in sync with the skills.

## Consumers
Projects consume this repo through `chat.pluginLocations` (local clone) and keep their own `.github/copilot-instructions.md` and `.ai/metadata.md`. After a version bump, pull the clone on each machine and reload the window.
