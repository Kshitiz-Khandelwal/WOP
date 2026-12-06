# AGENTS.md — SpatialVector-HMI (`WOP`) AI Workspace Contract

This repository is the **single source of truth** for **SpatialVector-HMI (`WOP`)**, an assistive spatial navigation, hazard-detection, and directional haptic feedback pipeline (`M01–M15`).

## 1. Multi-Agent Roles & Ownership

| Tool / Agent | Primary Role | Produces | Must NOT Do |
| :--- | :--- | :--- | :--- |
| **Human (Kshitiz)** | Decision maker & approver | Objectives, task approvals, PR merges, hardware/deploy sign-off | — |
| **ChatGPT** | Product manager & architect | Requirements, plans, acceptance criteria, milestone reviews | Edit files directly without GitHub tracking |
| **Google Antigravity** | Primary implementation agent | Code changes, tests, local verification, PRs, `tasks/REVIEW_REPORT.md` | Merge PRs, invent metrics, rewrite unrelated modules |
| **Codex** | Independent code reviewer | Diff audits, bug/regression checks, edge-case tests | Simultaneously edit the same files as Antigravity |
| **Gemini** | Research & multimodal analyst | Literature/model research, diagram/image analysis in `docs/RESEARCH.md` | Bypass repo verification rules |
| **GitHub Actions** | Deterministic automation | Automated lint/test/CI checks on push and PR | — |

> **Single-Owner Rule:** Only one implementation agent modifies a given task's files at a time.

## 2. Repository Map

- `spatialvector/` — Core `M01–M15` pipeline:
  - `perception/` (`M01` frame source, `M02` YOLOv8 detector, VDO.Ninja stream)
  - `motion/` (`M03` ByteTrack, `M04` optical flow, `M05` IMU ego-motion compensation)
  - `decision/` (`M06` geometry, `M07` CPA/TTC prediction, `M08` risk engine, `M09` corridor policy)
  - `freespace/` (`M14` SegFormer-B0 + classical walkable ground estimator)
  - `hazards/` (`M13` pothole/ground hazard detector)
  - `guidance/` (`M15` voice/safety guidance engine)
  - `hmi/` (`M10` Arduino haptic serial, `M11` FastAPI/WebSocket telemetry, `M12` session logger)
  - `config/` — System & calibration configuration
- `tests/` — Pytest unit & integration suite (`test_m01_*` through `test_m15_*`, honesty/API/viewer tests)
- `scripts/` — Evaluation (`evaluate.py`, `compute_metrics.py`), labelling (`label_live.py`, `import_label_corrections.py`), benchmarking
- `web/` — Dashboard & 3D haptic visualizer
- `firmware/` — Arduino haptic belt firmware
- `docs/` — Architecture, `MATHEMATICAL_SPECIFICATION.md`, `DECISIONS.md`, `PROGRESS.md`
- `tasks/` — `BACKLOG.md`, `CURRENT_TASK.md`, `REVIEW_REPORT.md`, and `templates/`

## 3. Authoritative Reference Documents

Read these before planning or editing:
1. `FINAL_STATUS.md` — Measured benchmarks, honesty audit, and known failure modes.
2. `ARCHITECTURE_AND_CODEBASE_MAP.md` — Full `M01–M15` module map.
3. `docs/MATHEMATICAL_SPECIFICATION.md` — Formal equations, TTC/CPA solvers, risk state machine.
4. `tasks/CURRENT_TASK.md` — Active approved scope and acceptance criteria.

## 4. Standard Verification Commands

```bash
# Run unit & integration test suite
python -m pytest tests/

# Recompute evaluation metrics from frozen holdout CSV
python scripts/compute_metrics.py --csv eval_holdout_results.csv

# Run live camera prediction viewer
python run_camera_prediction_viewer.py
```

## 5. Non-Negotiable Engineering Rules

- **No fabricated metrics or confidence values:** Every reported number must come from measured tool/script output (see `FINAL_STATUS.md`).
- **Honest hardware/sensor states:** Never mask `SimulatedIMUReader` (`SIMULATED`) or missing distances (`dist: unknown`) as live/calibrated.
- **Safety-first regressions:** Any change touching `freespace/`, `hazards/`, or `decision/` must be checked against `tests/` and must not increase Hazard False `WALKABLE` rate.
- **No secrets in git:** Never commit `.env`, API keys, tokens, or credentials.
