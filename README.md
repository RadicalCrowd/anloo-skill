# Anloo Skill (`//anloo`)

> **Heads up:** This skill is **strictly for workflow optimization and workflow review** (Agent-Out-of-the-Loop). It reads your `.md`, `.txt`, SOPs, and workflow docs to catch places where your AI agent is wasting tokens on repetetive or visual tasks. It is **not** meant for general app codebase refactoring or scanning raw source code.

---

## Quick Setup Prompt (For Any AI Agent)

Just copy and paste this into any AI coding agent (Claude Code, Cursor, Antigravity, Codex, OpenCode, etc.) and let it set things up for you:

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

---

## Why Anloo?

Most AI agent setups keep the model *in-the-loop* for daily chores—opening browsers, taking screenshots, clicking buttons, or reading huge files just to move a few rows around. Anloo flips that around into **Agent-Out-of-the-Loop (AOOTL)**: your frontier agent only steps in for strategy or real exceptions, while deterministic scripts and tiny local models handle the grunt work silently in the background.

---

## How to Use

Using Anloo is basically a two-step loop:

### 1. Audit your workflow docs (`//anloo draft`)
Point Anloo at a workflow folder, a `.md` / `.txt` file, or a project SOP. **(Note: you must pass a target—it wont guess `.` for you.)**

```bash
//anloo draft ./workflows/
# or
//anloo draft ./README.md
```

Anloo scans **only documentation** (never your actual source code), detects enviroment tools (`python3`, `ollama`, `playwright`, etc.), and writes a reviewable plan to `./.anloo/draft-plan.md`.

### 2. Review & approve what you want offloaded
Open `./.anloo/draft-plan.md` and toggle the checkboxes:
- `[x]` = approve Anloo to build the background script / local worker
- `[ ]` = skip for now

### 3. Build, test & detach the agent (`//anloo run`)
Once you're happy with the plan, run:

```bash
//anloo run
# or pass a custom plan path:
//anloo run ./.anloo/draft-plan.md
```

Anloo will:
1. Generate self-contained scripts in `scripts/anloo/` that output **only** a 1-line JSON status (zero screenshots or log spam in your agent's context).
2. Run `--dry-run` checks to make sure everything works before touching your docs.
3. Update your workflow `.md`/`.txt` instructions so the primary agent stops doing the manual work.
4. Print a report at `./.anloo/run-report.md` showing measured steps removed and estimated token savings.

---

## Before & After Example

Say you have a daily **TikTok Shop Video Upload** workflow documented in `workflows/tiktok_shop.md`.

### Before (Agent-in-the-Loop)
Every single day, your primary agent follows the doc step-by-step:
1. Opens a browser using a browser-use skill.
2. Navigates to TikTok Shop Seller Center.
3. Takes 10–20 screenshots to find buttons, close popups, and verify uploads.
4. Types captions, picks tags, and babysits the upload progress bar.
5. **Cost:** ~15,000–30,000 vision & reasoning tokens *per video*, plus occassional failures whenever a UI popup changes.

### After (Anloo / Agent-Out-of-the-Loop)
After running `//anloo draft ./workflows/` and `//anloo run`:
1. Anloo builds `scripts/anloo/tiktok_video_uploader.py` (headless Playwright / API + optional folder watcher on `./videos/ready/`).
2. Your `workflows/tiktok_shop.md` is updated to tell the agent: *"Do NOT open a browser or take screenshots. Drop ready videos in `./videos/ready/` or run the uploader script and read only the 1-line JSON status."*
3. When triggered, the script handles retries internally and returns **only**:
   ```json
   {"id": "tiktok-uploader", "status": "ok", "items_processed": 5, "dry_run": false}
   ```
4. **Cost:** **0 vision tokens**, 0 browser screenshots, and if something actually breaks (like an expired cookie), the circuit-breaker halts and gives you a clean 1-line error summary with the log path.

---

## Replacement Tiers

Anloo always tries to fix weaknesses at the cheapest, most autonomous tier first:

| Tier | What It Uses | Great For | Agent Tokens |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Automated Scripts** (Python, Bash, headless Playwright, cron) | Uploads, scraping, file sorting, API syncs | **0** |
| **Tier 2** | **Specialized Local ML** (FastText, GLiNER, Whisper, spaCy) | Comment routing, spam filtering, transcription | **0** |
| **Tier 3** | **Background Local SLM** (Ollama / llama.cpp) | Lightweight caption variations, short daily digests | **0** *(primary agent)* |
| **Tier 4** | **Primary Frontier Agent** | High-stakes strategy & escalated edge-case exceptions | **In-the-loop** |

---

## What's in This Repo

- `anloo_root_skill.md` — Core Anloo (`//anloo`) philosophy, the 4 Anloo Laws, weakness taxonomy, and command router
- `anloo_draft_skill.md` — `//anloo draft <target_scope>` (docs-only workflow review & draft plan generator)
- `anloo_run_skill.md` — `//anloo run [plan_path]` (builds & dry-run tests scripts/workers, updates workflow docs)
