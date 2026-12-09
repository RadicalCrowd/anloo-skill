---
name: anloo
description: Audits daily agent workflow documentation (.md, .txt, project info, SOPs) to pinpoint weaknesses where an LLM agent is doing repetitive, visual, or token-heavy work, then takes the agent out of the loop by replacing those steps with automated background scripts, specialized local models, and local small LLMs.
commands:
  - //anloo draft <target_scope>
  - //anloo run [plan_path]
---

# Skill: Anloo (`//anloo`)

## Core Philosophy: Agent-Out-of-the-Loop (AOOTL) for Daily Workflows
Traditional automation talks about *Human-on-the-Loop* or *Human-out-of-the-Loop*. **Anloo** applies the same principle to AI agents: **Agent-Out-of-the-Loop (AOOTL)**.

Anloo is **strictly for daily agent workflow optimization**—not general application codebase refactoring. It inspects *how your agent operates day-to-day* (by reading workflow docs, `.md` files, `.txt` files, SOPs, and project descriptions) to find where the agent is wasting tokens, taking unnecessary screenshots, or manually babysitting tasks, and replaces those steps with **background automated scripts** or **small local models**.

### Example: TikTok Shop Daily Workflow
- **Before (Agent-in-the-Loop)**: Every day, the agent opens a browser using a browser-use skill, navigates TikTok Shop, takes screenshots at every click, types captions, and uploads videos—burning tens of thousands of vision and reasoning tokens per upload.
- **After (Anloo / Agent-Out-of-the-Loop)**: A standalone Python script (using the TikTok Shop API or headless Playwright) handles the entire video upload automatically on a schedule or single blind trigger, while a tiny local model (if needed) formats tags/captions locally. The primary agent never opens a browser or sees a single screenshot.

---

## Strict Boundaries & The Four Anloo Laws

1. **Workflow Docs Only (Never Read Raw Source Code)**:
   - During `draft`, Anloo **ONLY** reads `.md` files, `.txt` files, project descriptions, SOPs, runbooks, and agent skill/workflow files. It **NEVER** scans or reads raw source code files directly.
2. **The Agent Does Not Manage**:
   - Multi-step browser clicks, retries, polling, scheduling, file watching, and batch processing belong in background scripts or scheduled jobs—never in the agent's reasoning loop.
3. **The Agent Does Not See**:
   - Background scripts and local models must **never** dump screenshots, raw files, HTML, API payloads, or verbose logs into the agent's context window.
4. **Blind Trigger & Circuit-Breaker Escalation**:
   - Whenever possible, tasks run autonomously in the background (cron, watchers, webhooks). When manually triggered, the agent runs one command and reads **only** a 1-line JSON status:
     - **Success**: `{"id": "tiktok-uploader", "status": "ok", "items_processed": 5}`
     - **Failure**: `{"id": "tiktok-uploader", "status": "error", "error_code": "AUTH_EXPIRED", "summary": "TikTok session cookie expired", "retryable": false, "log_path": ".anloo/logs/tiktok-uploader.log"}`
   - **Circuit-Breaker**: Scripts handle transient retries internally (max 2–3 attempts). If a script still fails, the agent **MUST HALT** and relay the 1-line error summary to the user—never reading raw logs to debug.

---

## Agent Workflow Weakness Taxonomy
When auditing daily workflows, always hunt for these five core weaknesses:
- **Visual / Browser-Use Tax**: The agent uses a browser-use skill and takes repeated screenshots to click through web UIs that can be automated with a Python API or headless script.
- **Context Bloat**: The agent reads large files, spreadsheets, transcripts, or logs just to extract or move simple data.
- **Deterministic Fragility**: The agent uses LLM reasoning for rigid steps (uploading files, renaming assets, formatting CSVs, posting to APIs) where a script is 100% reliable and zero-token.
- **Orchestration Tax**: The agent wastes turn-by-turn tool calls looping through daily items, polling statuses, or retrying failed steps.
- **Compute Overkill**: A frontier LLM (or general-purpose local SLM) is used for narrow tasks (comment classification, spam filtering, product tagging, transcription) that a tiny specialized local model can handle silently in the background.

---

## Command Router & Strict Guardrails

### 1. `//anloo draft <target_scope>`
* **Delegate to**: `skills/anloo/draft/SKILL.md`
* **MANDATORY ARGUMENT RULE**: This command **CAN NEVER** be executed without an argument.
  * If the user runs `//anloo draft` with no argument:
    * **STOP IMMEDIATELY.** Do not scan anything. Do not assume `.` as a default.
    * Respond with:
      > **Error:** `//anloo draft` requires a target argument. Please specify a workflow doc, `.md`/`.txt` folder, or project description to audit.
      >
      > **Examples:**
      > - `//anloo draft ./workflows/`
      > - `//anloo draft ./README.md`
      > - `//anloo draft "TikTok Shop daily workflow docs"`

### 2. `//anloo run [plan_path]`
* **Delegate to**: `skills/anloo/run/SKILL.md`
* **Purpose**: Reads the approved items in `./.anloo/draft-plan.md`, builds all background scripts and specialized/small local model workers, tests them safely in dry-run/sandbox mode, updates the workflow `.md`/`.txt` instructions to take the agent out of the loop, and reports the token and workload savings.

---

## Replacement Tier Hierarchy

Always fix workflow weaknesses using the lowest-cost, most autonomous tier possible:

| Tier | Replacement Mechanism | Best Used For (Daily Workflow Examples) | Agent Involvement |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Automated Script** (Python, Bash, Playwright headless, API clients, cron) | Uploading TikTok Shop videos, scraping prices, posting schedules, moving files, syncing spreadsheets, checking order statuses. | **Zero** (Runs in background or via single blind CLI trigger) |
| **Tier 2** | **Specialized Local ML Model** (Non-generative / Task-specific) | Comment sentiment/intent routing (FastText, DeBERTa), product entity extraction (GLiNER, spaCy), video transcription (Whisper), deduplication (sentence-transformers). | **Zero** (Background script invokes model locally; zero prompt tokens) |
| **Tier 3** | **Background Small Language Model (SLM)** (Ollama, llama.cpp) | Lightweight local caption variations, FAQ reply drafts, or short daily digests where deterministic code isn't enough. *(Audit existing local SLMs to see if they can be downgraded to Tier 1 or Tier 2!)* | **Zero** (Script calls local SLM asynchronously in the background) |
| **Tier 4** | **Retain Primary Frontier Agent** | High-stakes strategy, novel creative direction, handling escalated edge-case exceptions. | **In-the-loop** (Reserved strictly for tasks Tiers 1–3 cannot solve) |