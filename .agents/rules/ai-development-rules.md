# AI Development Rules (Antigravity Workspace)

## 1. Before Implementation
- Read `AGENTS.md`, `FINAL_STATUS.md`, and `tasks/CURRENT_TASK.md`.
- Inspect the relevant modules in `spatialvector/` and existing tests in `tests/`.
- Do not assume missing requirements; ask or document assumptions clearly.
- Identify safety risks (especially around `WALKABLE` false positives, `dist: unknown`, and sensor fallbacks).

## 2. During Implementation
- Follow the existing `M01–M15` architecture and conventions.
- Keep changes strictly scoped to the approved task in `tasks/CURRENT_TASK.md`.
- Do not rewrite unrelated components or introduce unnecessary dependencies.
- Never hardcode or fabricate evaluation metrics, confidence constants, or sensor statuses.

## 3. Testing & Verification
- Run `python -m pytest tests/` (or targeted `pytest` files first, then full suite).
- Never claim a test passed without running it after the final edit.
- Report any skipped, blocked, or failing checks honestly.

## 4. Approval Boundaries
- Do **not** merge pull requests without explicit human approval.
- Do **not** deploy to hardware/production or delete datasets/checkpoints without approval.
- Ask before changing core safety thresholds, state-machine intervals, or security policies.

## 5. Completion Report
After completing a task, update `tasks/REVIEW_REPORT.md` with:
- Summary of changes
- Files modified
- Implementation decisions
- Tests executed and exact results
- Known limitations / remaining tasks
- Commit or PR reference
