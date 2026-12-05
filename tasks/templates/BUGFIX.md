# Bugfix Task Template (`BUGFIX.md`)

- **Task ID:** `BUG-XXX`
- **Owner:** Antigravity (Fix) | Codex (Review)
- **Branch:** `fix/<short-name>`

## 1. Symptom & Reproduction
Describe the exact failure, log output, or failing fixture (e.g., `stairs_up_016`).

## 2. Root Cause
Explain the underlying defect after inspecting the code.

## 3. Fix Plan & Regression Guard
- Minimal scoped fix:
- Regression test to add in `tests/`:

## 4. Acceptance Criteria
- [ ] Root cause fixed without breaking unrelated modules
- [ ] Regression test fails before fix and passes after fix
- [ ] Full `pytest tests/` passes
