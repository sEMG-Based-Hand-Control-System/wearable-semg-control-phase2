# Phase 2 Master Plan & Shared State — FYP Group 24

> **Single Source of Truth**: Every teammate and AI assistant working on Phase 2 should read and update this file as milestones complete and decisions are locked.

---

## 1. Phase 2 Vision & Research Contribution

- **Practical Engineering Goal**: Real-time hand gesture prediction on a PC (driving a hand simulator / robotic hand) using a **custom 6-channel wearable sEMG Analog Front-End (AFE)** with **per-user trained models** for each team member (3–4 subjects).
- **Research / Publication Angle**:
  - *Working Title*: **"How many channels are enough? Channel count, placement and classifier choice for per-user low-cost sEMG control."**
  - *Novelty Pillars*:
    1. Multi-classifier comparison (**LDA, SVM, RF, kNN/LightGBM, and lightweight 1D-CNN**) across channel counts **6 → 1**.
    2. Exhaustive search over **all 62 non-empty channel subsets** per user vs. greedy selection + universal subset vs. per-user placement comparison.
    3. Reporting **Rest False-Activation (`rest_FA`)** alongside balanced accuracy, worst-subject accuracy, inference time, and model size, backed by **Friedman + Wilcoxon** tests and a **live own-band validation**.

---

## 2. Decisions to Lock First (Week 1–2 Gate)

| # | Decision Item | Options / Current State | Owner | Status |
| :---: | :--- | :--- | :--- | :---: |
| **D1** | **Gesture Count** | `3–4 active gestures + Rest` (Sithum's target) vs. `5 active + Rest` (Kaweesha's current DB2 notebook) | All 3 | **Open — Decide ASAP** |
| **D2** | **Wrist vs. Hand-Only Gestures** | Hand-only (`DB2 1..8`) vs. Hand+Wrist (`DB2 1..17`) — depends on robot hand/simulator DoFs | All 3 | **Open — Decide ASAP** |
| **D3** | **DB2 6-Channel Mapping** | Which 6 of NinaPro DB2's 8 forearm-ring electrodes (`Ch 1–8`) map to our 6-channel cuff? | Sithum + Kaweesha | **Open** |
| **D4** | **6-Ch DAQ / ADC Interface** | **NI USB-6009 in `RSE` mode (`ai0..ai5`, `6 × 2 kHz = 12 kS/s` of `48 kS/s` max, `±5V` native!)** vs. MCU (`STM32`/`ESP32` 0–3.3V) | Sithum + Olitha | **RSE Ready — Confirm** |
| **D5** | **AFE Scaling (`v5.0` → `v6.0`)** | Olitha's `v5.0` 4-ch hierarchical KiCad PCB **already has shared DRL + `G=1490` (`20–500 Hz`)**! Scale `4 → 6` sheets & check MVC clipping | Sithum + Olitha | **Ready to Scale** |
| **D6** | **Ethics Approval** | Check with Dr. Ruwan Ranaweera / Prof. Vajira Weerasinghe on ethics clearance for recording 3–4 human subjects | All 3 | **Pending** |

---

## 3. Parallel Workstreams & Milestones

### Track A — Gesture Selection, Classical ML & Channel Reduction (Lead: Kaweesha)
- [ ] **A1**: Run Step 8.3 (SVM hyperparameter tuning with `rest_FA <= 5%` constraint) in `ml/notebooks/semg_gesture_and_model_selection.ipynb` and log `svm_tuning.csv` & `top_sets_svm.csv`.
- [ ] **A2**: Re-run gesture selection with locked `N_SELECT` (3/4/5) and `CANDIDATES` (hand-only vs. wrist) and save `results/tables/selection.json`.
- [ ] **A3**: Expand notebook/scripts to **all 40 DB2 subjects** on the locked **6-channel subset**; run exhaustive **62-subset channel reduction (6 → 1)** across `LDA`, `SVM`, `RF`, `kNN/LightGBM` + greedy comparison + Friedman/Wilcoxon tests.
- [ ] **A4**: Retrain and evaluate classical models per user on our own 6-channel band dataset (Section G).

### Track B — Lightweight Neural Network (Lead: Sithum)
- [ ] **B1**: Mirror exact leakage-safe data pipeline from `ml/shared/` (`train {1,3,4,6}`, `test {2,5}`, causal `20–450 Hz` + `50 Hz` notch, `200 ms / 100 ms` windows, locked gesture set & 6 channels).
- [ ] **B2**: Design & train a lightweight **1D-CNN** (and optional compact MLP/TCN) per user on DB2; track `bal`, `sd`, `worst_subj`, `rest_FA`, inference latency (`ms/window`), and model footprint (`KB/MB`).
- [ ] **B3**: Run the same **6 → 1 channel reduction** evaluation for the 1D-CNN to join Kaweesha's 5-classifier comparison table.
- [ ] **B4**: Retrain/fine-tune per user on our own 6-channel AFE recordings and export for real-time PC inference.

### Track C — 6-Channel Wearable AFE & Live System (Leads: Sithum & Olitha)
- [ ] **C1**: Finalize 6-channel wearable AFE schematic & PCB (building on Phase 1's `20 mm × 50 mm` SMD module + shared DRL + bipolar power + matched ADC output interface).
- [ ] **C2**: Fabricate, assemble, and bench-test all 6 channels (gain matching, SNR, CMRR/50 Hz rejection, no clipping on MVC).
- [ ] **C3**: Build 6-channel acquisition & recording tool (`realtime/acquisition/`) enforcing `>= 4–6 reps/gesture + rest` protocol with synchronized labels.
- [ ] **C4**: Record 3–4 team subjects using the reproducible forearm coordinate grid.
- [ ] **C5**: Build live PC real-time inference loop (`realtime/inference/`) with causal filtering, `3–5` window majority vote / confidence-to-rest rejection, connected to `live_sim_viewer.py` / robotic hand.

### Track D — GitHub Ops, Literature Novelty & Reporting (All + AI Co-Pilot)
- [ ] **D1**: Initialize public/organized GitHub repo with branch protection, Issue templates, and GitHub Projects Kanban board.
- [ ] **D2**: Complete IEEE Xplore / Google Scholar novelty check for the channel-reduction claim.
- [ ] **D3**: Maintain weekly `docs/PROGRESS_LOG.md` + `report/weekly_logs/` (for Semester 7 portfolios) and draft final thesis/paper sections continuously.
