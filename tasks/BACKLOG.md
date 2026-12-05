# Product & Engineering Backlog (`BACKLOG.md`)

Prioritized extensions and fixes grounded in `FINAL_STATUS.md` and the `M01–M15` architecture:

## P0 — Safety & Evaluation Credibility
1. **Human Label Verification Sprint (`scripts/label_live.py`)**
   - Verify the 375 HOLDOUT and 360 TUNE images (`tests/review_sheets/`), import via `scripts/import_label_corrections.py`, and re-run `scripts/compute_metrics.py`.
2. **Eliminate Hazard False `WALKABLE` (2.29% -> 0.00%)**
   - Fix the 4 failure cases documented in `FINAL_STATUS.md`: `stairs_up_016` (centre corridor), `blank_wall_019`, `blank_wall_023`, `table_edge_009`.
   - Investigate SegFormer-B0 + vertical edge / wall / stair-riser veto in `spatialvector/freespace/`.

## P1 — Core Perception & Recall Extensions
3. **Improve Clear Corridor Recall (25% -> >= 80%)**
   - Relax/re-tune overly conservative classical surface vetoes in `spatialvector/freespace/corridor_estimator.py` without regressing Hazard False `WALKABLE`.
4. **Improve Pothole & Ground Hazard Recall (28% -> >= 60%)**
   - Expand training/fine-tuning data for `pothole_yolov8.pt` and evaluate two-stage ground verification thresholds in `spatialvector/hazards/ground_hazard.py`.
5. **Re-calibrate `WALKABLE` Confidence (ECE 36.22% -> <= 10%)**
   - Replace weak logistic regression features (AUC 0.551) with better geometric + SegFormer margin features and validate on TUNE before freezing HOLDOUT.

## P2 — Real-World Hardware & Field Validation
6. **Real Walking Session Recording & Replay Benchmark**
   - Capture >= 500 real walking frames via `--record-session` (`M12`) and benchmark temporal smoothing + frame-skip safety on real sequences.
7. **Physical IMU (MPU-6050) & Arduino Haptic Belt Integration**
   - Validate live serial telemetry, gait compensation (`M05`), and tactile pattern latency (`M10`) on hardware.

## P3 — Workflow & Automation Extensions
8. **Codex PR Review Workflow (`.github/workflows/codex-review.yml`)**
   - Add automated Codex diff review on pull requests once CI is green.
9. **Lightweight Unit-Test CI Profile**
   - Split `requirements-ci.txt` (CPU/mocked tests) vs full GPU/model weights so GitHub Actions runs in < 2 minutes.
