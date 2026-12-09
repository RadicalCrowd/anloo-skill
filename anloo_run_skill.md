---
name: anloo-run
description: Builds approved background workflow scripts and local specialized/small model workers from the draft plan, verifies them safely in dry-run mode, updates workflow .md/.txt instructions to take the agent out of the loop, and reports verified token and workload savings.
parent_skill: anloo
command: //anloo run [plan_path]
---

# Skill: `//anloo run [plan_path]`

## Step 1: Load Plan, Safety Checks & Git Hygiene
1. Read `[plan_path]` (default: `./.anloo/draft-plan.md`).
   - If missing, halt immediately and instruct the user to run `//anloo draft <target_scope>` first.
2. Parse **ONLY** items marked as approved (`[x]`). Skip any item marked `[ ]`.
3. **Environment & Safety Setup**:
   - Re-verify required local runtimes/models from the plan before writing scripts.
   - Ensure `.gitignore` includes `.anloo/logs/` and `.anloo/baselines/` so logs, cookies, or sample payloads are never accidentally committed.
   - If inside a git repository, check for uncommitted changes and recommend/create a backup copy of any workflow `.md`/`.txt` files before editing them.

---

## Step 2: Build Background Workflow Scripts & Local Model Workers
For each approved item (`<slug>`), generate a self-contained script or local model worker in `scripts/anloo/<slug>.py` (or `.sh`).

### Mandatory Anloo Engineering Standards
Every generated script or worker **MUST** follow these rules:
1. **Zero Context Leakage & Strict JSON Contract**:
   - Never print screenshots, raw HTML, large payloads, or stack traces to `stdout`.
   - Route all detailed logs to `./.anloo/logs/<slug>.log`.
   - Emit **only** a single compact JSON line to `stdout`:
     - On success: `{"id": "<slug>", "status": "ok", "items_processed": N, "dry_run": false}`
     - On failure: `{"id": "<slug>", "status": "error", "error_code": "ERR_CODE", "summary": "Concise 1-line reason", "retryable": false, "log_path": ".anloo/logs/<slug>.log"}`
2. **Dry-Run Mode & Idempotency**:
   - Every script that interacts with external platforms (e.g., TikTok Shop, email, APIs, file movers) **MUST** support a `--dry-run` flag that validates inputs, auth/config presence, and payload formatting without mutating live external state.
   - Any background cron job or folder watcher **MUST** use a lockfile/PID guard to prevent duplicate concurrent runs.
3. **Autonomous & Non-Interactive**:
   - No interactive `stdin` prompts. Handle transient retries (max 2–3 attempts) and timeouts internally inside the script.
   - Include proper shebangs (`#!/usr/bin/env python3` or `#!/usr/bin/env bash`) and `chmod +x`.
4. **Local-First Specialized & Small Models**:
   - **Tier 2 (Specialized Local Models)**: Load lightweight local models (`FastText`, `GLiNER`, `spaCy`, `Whisper`, `sentence-transformers`, `ONNX`) with local caching and zero prompt overhead.
   - **Tier 3 (Background Local SLMs)**: Call local endpoints (e.g., Ollama / llama.cpp) inside the script with strict JSON schema validation and retries handled in code—never by the primary agent.

---

## Step 3: Safe Verification & Parity Gate (Sandbox / Dry-Run)
Before detaching the primary agent from any daily workflow, verify every generated script:

1. **Dry-Run & Contract Verification**:
   - Run each script with `--dry-run` against sample/fixture inputs.
   - Verify:
     - Exit code `0` on valid inputs (and clean non-zero + 1-line error JSON on malformed test inputs).
     - `stdout` contains **strictly** a single valid JSON status line (zero context leakage).
2. **Output Parity Check**:
   - **Tier 1 (Scripts)**: Require 100% deterministic schema/payload parity with what the workflow expects.
   - **Tier 2 / Tier 3 (Local Models)**: Test against a small sample of representative workflow inputs saved in `./.anloo/baselines/`. If accuracy or format parity is below expectation, **do not** detach the agent for that item—flag it as `NEEDS_REVIEW` in the report.

---

## Step 4: Update Workflow Docs & Detach the Primary Agent
Only for items that passed Step 3:

1. **Update Workflow `.md` / `.txt` Instructions**:
   - Edit the source workflow doc (e.g., `workflows/tiktok_shop.md`, `SKILL.md`, SOP) to remove manual/browser-use steps and replace them with explicit Anloo instructions:
     > *"Do NOT open a browser, take screenshots, or manually upload videos. This step is handled out-of-the-loop by `scripts/anloo/tiktok_video_uploader.py`. Place ready assets in `./videos/ready/` (or run `python3 scripts/anloo/tiktok_video_uploader.py --queue ./videos/ready`) and rely solely on its 1-line JSON status. On error, halt and report the 1-line summary to the user."*
2. **Install Opt-In Background Triggers**:
   - Only if explicitly approved in the plan, generate or register the cron entry, folder watcher, or background runner config.
3. **Update State Manifest**:
   - Record all applied workflow optimizations, script paths, and timestamps in `./.anloo/manifest.json`.

---

## Step 5: Generate Final Anloo Workflow Report
Write a concise report to `./.anloo/run-report.md` separating **Measured** vs. **Estimated** metrics:

- **Scripts & Local Workers Created**: List of scripts, tiers, and background triggers.
- **Workflow Docs Updated**: Exact `.md`/`.txt` files modified to detach the agent.
- **Verification Results**: `PASS` / `FAIL` / `NEEDS_REVIEW` for dry-run, JSON contract, and parity checks.
- **Measured Metrics**:
  - Number of manual/browser-use workflow steps eliminated.
  - Script dry-run execution time vs. previous multi-turn agent loop.
- **Estimated Savings** *(with explicit formulas)*:
  - e.g., `15 screenshots eliminated/video × ~1,500 vision tokens = ~22,500 tokens saved per upload`.

Present the final summary and any setup steps (such as placing API keys or session cookies in `.env`) to the user.