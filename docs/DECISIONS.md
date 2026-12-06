# Architecture & Workflow Decisions (`DECISIONS.md`)

## ADR-001: Adopt AI Workspace v1 Multi-Agent Workflow
- **Date:** 2026-12-05
- **Status:** Accepted
- **Context:** Coordinating ChatGPT (planning/architecture), Antigravity (implementation), Codex (independent review), Gemini (research/multimodal), and GitHub Actions (CI) without manual prompt copying.
- **Decision:** Use GitHub (`Kshitiz-Khandelwal/WOP`) as the shared context layer via `AGENTS.md`, `.agents/rules/`, `docs/`, `tasks/`, and `.github/workflows/`. Enforce single implementation owner per task and human approval for merges/architecture changes.
- **Consequences:** All tasks must be tracked in `tasks/CURRENT_TASK.md` and summarized in `tasks/REVIEW_REPORT.md`.

## ADR-002: Sync `Spatial-Vector-Tragic-Bytes-` Updates into `WOP`
- **Date:** 2026-12-05
- **Status:** Accepted (Committed at `3331099`)
- **Context:** `Prajwalv010/Spatial-Vector-Tragic-Bytes-` contained newer documentation (`docs/MATHEMATICAL_SPECIFICATION.md`, `README.md` link) and `run_camera_prediction_viewer.py` null-safety / `all_yolo_bboxes` fixes compared to `Kshitiz-Khandelwal/WOP`.
- **Decision:** Cherry-picked/imported the 4 meaningful file updates (`docs/MATHEMATICAL_SPECIFICATION.md`, `README.md`, `run_camera_prediction_viewer.py`, `.gitignore`) while preserving `WOP`'s evaluation suite, fixtures, and `FINAL_STATUS.md` honesty audit, and excluding the stray `diff_check.txt`.
