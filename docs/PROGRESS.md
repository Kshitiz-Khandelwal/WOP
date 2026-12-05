# Project Progress (`PROGRESS.md`)

## Current Milestone: AI Workspace v1 Setup & Baseline Sync
- [x] **Sync `WOP` with `Spatial-Vector-Tragic-Bytes-`** (`3331099`) — Imported `docs/MATHEMATICAL_SPECIFICATION.md`, `README.md` reference, `.gitignore` updates, and `run_camera_prediction_viewer.py` fixes.
- [x] **Scaffold AI Workspace v1** — Added `AGENTS.md`, `.agents/rules/`, `docs/DECISIONS.md`, `docs/PROGRESS.md`, `tasks/` templates, `.github/workflows/ci.yml`, and PR template.
- [ ] **Connect GitHub MCP & Codex Review** — Configure Antigravity GitHub MCP and Codex CLI/Action for automated PR review.
- [ ] **Select Next Engineering Extension** — Choose from `tasks/BACKLOG.md`.

## Baseline System Metrics (from `FINAL_STATUS.md`)
- **Human-Verified Labels:** 0 / 375 (HOLDOUT), 0 / 360 (TUNE)
- **Hazard False WALKABLE (Any Corridor):** 2.29% (4/175) — Target: 0.00%
- **Hazard False WALKABLE (Centre Corridor):** 0.57% (1/175) — Target: 0.00%
- **Clear Corridor Recall (Centre / Any):** 25.00% / 33.00% — Target: >= 80.0%
- **Pothole Recall on Positives:** 28.00% (7/25) — Target: >= 60.0%
- **Pothole FPR on Negatives:** 3.43% (12/350) — Target: <= 5.0% (PASS)
