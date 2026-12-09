# Anloo Skill (`//anloo`)

> **Notice:** This skill is **only for workflow optimization and workflow review** (Agent-Out-of-the-Loop). It audits `.md`, `.txt`, SOPs, and workflow documentation to replace repetitive, visual, or token-heavy agent steps with background scripts and local models. It is **not** intended for general application codebase refactoring or raw source code auditing.

## Quick Setup Prompt (For Any AI Agent)

Copy and paste this prompt to any AI coding agent to install the Anloo skill directly:

```text
Install the Anloo skill from https://github.com/RadicalCrowd/anloo-skill into my agent skills directory:
1. Clone or download https://github.com/RadicalCrowd/anloo-skill (temporary dir is fine).
2. Detect the appropriate skills directory for this environment (e.g. ~/.agents/skills/, ~/.claude/skills/, ~/.gemini/skills/, or project-level skills/).
3. Create the `anloo` skill folder with this layout:
   - `anloo/SKILL.md` <- `anloo_root_skill.md`
   - `anloo/draft/SKILL.md` <- `anloo_draft_skill.md`
   - `anloo/run/SKILL.md` <- `anloo_run_skill.md`
4. Verify `anloo/SKILL.md` references `draft/SKILL.md` and `run/SKILL.md` properly for your skills path, clean up any temporary clone, and confirm the `//anloo draft <target_scope>` and `//anloo run [plan_path]` commands are ready.
```

## Included Files

- `anloo_root_skill.md` — Core Anloo (`//anloo`) philosophy, laws, weakness taxonomy, and command router
- `anloo_draft_skill.md` — `//anloo draft <target_scope>` (docs-only workflow review & optimization plan)
- `anloo_run_skill.md` — `//anloo run [plan_path]` (builds & verifies background scripts/local workers and updates workflow docs)
