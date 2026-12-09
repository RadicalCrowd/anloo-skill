---
name: anloo-draft
description: Reads ONLY .md, .txt, and project/workflow description files within a specified scope to diagnose daily agent workflow weaknesses and draft an Anloo optimization plan.
parent_skill: anloo
command: //anloo draft <target_scope>
---

# Skill: `//anloo draft <target_scope>`

## Step 0: Argument Verification (Hard Gate)
Before reading any files, verify that `<target_scope>` was explicitly supplied by the user.
- **If missing or empty**: Stop immediately and output the error message from the root `SKILL.md`. Do **not** proceed.
- **If provided**: Resolve `<target_scope>` (a specific `.md`/`.txt` file, a workflows/skills folder, or a project documentation scope).

---

## Step 1: Docs-Only Discovery & Environment Preflight
Keep `draft` itself lightweight and out of the context-bloat trap:

1. **Strict File Filter (NO SOURCE CODE)**:
   - Locate **ONLY** documentation and workflow description files inside `<target_scope>`:
     - `*.md`, `*.txt`, `SKILL.md`, `README*`, `WORKFLOW*`, `SOP*`, `.cursorrules`, and project info files.
   - **NEVER** read raw source code files (`.py`, `.js`, `.ts`, `.go`, `.java`, etc.).
   - Always ignore `.git/`, `node_modules/`, `.venv/`, `dist/`, `build/`, and `./.anloo/logs/`.
2. **Check Previous State**:
   - If `./.anloo/manifest.json` exists, read it so already-optimized workflows are skipped rather than re-flagged.
3. **Preflight Environment Probe**:
   - Run a single lightweight check to inspect what the local machine supports (`python3`, `bash`, `node`, `playwright`, `ollama`, available RAM/GPU).
   - Only prescribe Tier 2 (Specialized Local Models) or Tier 3 (Local SLMs) that can realistically run in the detected environment.

---

## Step 2: Diagnose Daily Workflow Weaknesses
Read the discovered `.md`/`.txt` workflow files and project descriptions to map out *what the agent does every day*, hunting for:

1. **Visual / Browser-Use Loops**:
   - Example: Agent uses browser-use + screenshots to upload TikTok Shop videos, check analytics dashboards, or fill web forms → **Replace with Tier 1 Python API or headless Playwright script**.
2. **Repetitive File, Data, or API Chores**:
   - Example: Agent reads CSVs, renames media files, checks inventory, or copies data between tools → **Replace with Tier 1 Python/Bash script**.
3. **Over-Provisioned Local SLMs or Frontier LLMs on Narrow Tasks**:
   - Example: Agent uses a frontier LLM or local 8B SLM to classify customer comments, detect spam, or transcribe clips → **Downgrade to Tier 2 Specialized Local Model** (`FastText`, `GLiNER`, `Whisper`, `sentence-transformers`).
4. **High-Frequency Lightweight Generation**:
   - Example: Agent writes routine product tag variations or daily status summaries → **Offload to Tier 3 Background Local SLM** (Ollama / llama.cpp).
5. **Select the Background Execution Mode**:
   - **Autonomous Background** *(requires explicit user opt-in)*: Cron job, file watcher (e.g., watch `videos/ready/` folder and auto-upload), or webhook.
   - **Fire-and-Forget CLI**: Agent runs a single script command and receives only a 1-line JSON status.

---

## Step 3: Generate the Draft Plan
Write the workflow optimization plan to `./.anloo/draft-plan.md`. Do **not** generate scripts or modify workflow files during `draft`.

Use descriptive, deterministic slugs (e.g., `tiktok-video-uploader`) instead of generic `OPT-01` IDs, and include approval checkboxes for every item.

### Output Format (`./.anloo/draft-plan.md`)
~~~~markdown
# Anloo Workflow Draft Plan
- **Target Scope**: `<target_scope>`
- **Docs Inspected**: `<list of .md/.txt files only>`
- **Environment Detected**: `<e.g., Python 3.12, Bash, 16GB RAM, Ollama available>`
- **Workflow Weaknesses Found**: `<count>`

## Workflow Offload Matrix
| Approve | ID | Workflow Doc | Agent Weakness | Current Daily Process | Proposed Anloo Fix | Tier | Execution Mode | Est. Savings (Formula) |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [x] | `tiktok-video-uploader` | `workflows/tiktok_shop.md` | Visual / Browser-Use Tax | Agent clicks UI & takes screenshots to upload videos | Python TikTok API / Playwright script | Tier 1 | Background Watcher *(opt-in)* or CLI | ~15k–30k vision tok/video (~10–20 screenshots × 1.5k tok) |
| [x] | `comment-intent-router` | `workflows/tiktok_shop.md` | Compute Overkill | Frontier LLM / Local 8B SLM sorts buyer comments | Local `FastText` / `GLiNER` classifier | Tier 2 | Cron (every 15m) *(opt-in)* | 100% prompt tokens (~4k tok/batch) |
| [ ] | `daily-caption-drafts` | `workflows/content.md` | Orchestration Tax | Primary agent loops through 10 products writing tags | Background Python + Local SLM (Ollama) | Tier 3 | Fire-and-Forget CLI | 95% primary agent tokens |

## Detailed Workflow Blueprints

### [x] `tiktok-video-uploader` — Automated TikTok Shop Video Uploader
- **Source Workflow**: `workflows/tiktok_shop.md`
- **Weakness Diagnosed**: Primary agent uses browser-use skill and takes screenshots on every step to upload daily videos, burning heavy vision tokens and failing on UI popups.
- **Replacement Script**: `scripts/anloo/tiktok_video_uploader.py`
- **Background & Blind Contract**:
  - **Dry-Run Test**: `python3 scripts/anloo/tiktok_video_uploader.py --queue ./videos/ready --dry-run`
  - **Execution**: Triggered via folder watcher / cron or single CLI call.
  - **Agent Visibility**: Zero screenshots, zero HTML. Emits only 1-line JSON status (`ok` or `error` with `log_path`).
- **Dependencies**: `playwright` (headless) or `requests` (API), standard library.
- **Workflow Doc Update**: Update `workflows/tiktok_shop.md` so the agent drops videos into `./videos/ready` (or triggers the script) instead of opening a browser.
~~~~

---

## Step 4: Handoff to User
Present a concise summary of the workflow weaknesses found in the `.md`/`.txt` files, remind the user they can toggle `[x]` / `[ ]` checkboxes in `./.anloo/draft-plan.md` (especially for background cron/watcher triggers), and invite them to run `//anloo run` when ready.