# sEMG-Based Real-Time Wearable Hand Gesture Control (FYP Group 24 — Phase 2)

**Department of Electrical and Electronic Engineering, University of Peradeniya**  
**Team**: S.S. Vitharana (`E/21/420`) · R.M.K.T. Ratnayake (`E/21/334`) · H.A.O.I.A. Hettiarachchi (`E/21/182`)  
**Supervisors**: Dr. Ruwan Ranaweera · Dr. Nalin Harischandra · Prof. Vajira Weerasinghe

---

## Project Goal (Phase 2)

Build and validate a **practical, low-cost, 6-channel wearable sEMG gesture control system** with **per-user real-time prediction** on custom-built Analog Front-End (AFE) hardware.

In parallel with hardware development, we conduct a rigorous leakage-safe benchmark on **NinaPro DB2** (and then confirm on our own 6-channel band across 3–4 subjects) answering:

> *"How many channels are enough? Channel count, placement, and classifier choice for per-user low-cost sEMG control."*

---

## Repository Structure

```text
Phase 2/
├── docs/                 # Master plan, GitHub team workflow, weekly progress log, handovers
├── hardware/
│   ├── afe_6ch/          # 6-channel wearable SMD AFE (KiCad schematics, PCB, BOM, Gerbers)
│   ├── power_and_daq/    # Bipolar ±5V supply, shared DRL, 6-ch DAQ/ADC interface
│   └── mechanical/       # Forearm band/cuff, enclosures, reproducible electrode grid
├── ml/
│   ├── notebooks/        # Exploratory & Colab notebooks (e.g., gesture & model selection)
│   ├── classical/        # Kaweesha: gesture selection, classical ML (LDA/SVM/RF/kNN/LGBM), 62-subset reduction
│   ├── neural_net/       # Sithum: lightweight 1D-CNN / tiny NN under identical split & metrics
│   └── shared/           # Shared leakage-safe causal filtering, windowing, metrics & Friedman/Wilcoxon stats
├── realtime/
│   ├── acquisition/      # 6-channel live recording protocol (≥4–6 reps/gesture + rest)
│   └── inference/        # Live PC real-time classifier + smoothing/rejection + hand simulator/robot bridge
├── data/                 # Local-only datasets (gitignored; see data/README.md)
├── results/
│   ├── tables/           # Exported CSV/JSON metrics (selection.json, svm_tuning.csv, channel reduction)
│   └── figures/          # Report & paper figures
└── report/
    ├── weekly_logs/      # Semester 7 weekly portfolio drafts
    └── thesis_draft/     # Final year thesis & IEEE paper sections
```

---

## Team Ownership

| Track | Lead(s) | Key Deliverables |
| :--- | :--- | :--- |
| **Gesture Selection & Classical ML** | Kaweesha (`E/21/334`) | Best gesture subset, tuned classical ML (`rest_FA <= 5%`), 62-subset channel reduction & statistical tests |
| **Lightweight Neural Network** | Sithum (`E/21/420`) | Compact `1D-CNN` / tiny NN matching classical split & metrics, latency/footprint profiling |
| **6-Ch Wearable AFE & Live System** | Sithum (`E/21/420`) & Olitha (`E/21/182`) | 6-ch wearable SMD PCB + shared DRL + DAQ interface, 3–4 subject own-band dataset, real-time demo |

---

## Core Experimental Conventions (Strict Rules)

1. **Per-user models only** (no universal cross-subject model in Phase 2).
2. **Leakage-safe split**: Training/validation on repetitions `{1, 3, 4, 6}` (leave-one-training-rep-out CV); final test **once** on `{2, 5}`.
3. **Causal filtering only** (`20–450 Hz` Butterworth bandpass + `50 Hz` notch) so offline and real-time match.
4. **Always report 4 metrics together**: Balanced Accuracy (`bal`), Subject SD, Worst Subject, and Rest False-Activation (`rest_FA`).

See [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) and [docs/GITHUB_WORKFLOW_GUIDE.md](docs/GITHUB_WORKFLOW_GUIDE.md) to get started.
