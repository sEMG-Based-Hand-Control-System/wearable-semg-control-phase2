# Archived Handover Notes — Kaweesha (Dec 24–28, 2026)

## Part 1: Gesture Selection & Per-User Model Handover

- **Source Notebook**: Copied into `ml/notebooks/semg_gesture_and_model_selection.ipynb` (Colab copy: `https://colab.research.google.com/drive/1Q_zahwvPkFFJaer6uVXPf9EZQ0iudBdX`).
- **Dataset**: NinaPro DB2 Exercise B (`S{s}_E1_A1.mat`, 17 movements: 1–8 hand postures, 9–17 wrist) via Kaggle `pasanjayaweera/ninapro-db2-mat` (initial run: subjects 1–10).
- **Pipeline**:
  - Labels: `restimulus` / `rerepetition`; rest windows inherit repetition of following gesture.
  - Split: train `{1, 3, 4, 6}`, test `{2, 5}` (test used once in Step F).
  - Filter: causal `20–450 Hz` Butterworth bandpass + `50 Hz` notch.
  - Windows: `200 ms` (400 samples @ 2 kHz), `100 ms` stride, `>=90%` purity, single-rep, `100 ms` guard band.
  - Features: `TD4` (`MAV, WL, ZC, SSC`), `logTD4`, `logTD4+AR4`.
  - Validation: leave-one-training-repetition-out per subject (`cv_bal`).
  - Metrics: `bal6`, `sd`, `worst subject`, `rest_FA`.
- **Last Run Highlights (10 DB2 Subjects, 5 Gestures + Rest)**:
  - Best validation model×feature: `SVM (RBF, C=10)` + `logTD4` = `83.2%` `bal6`, `9.2%` `rest_FA` (vs. `RF 77.9% / 1.3%`, `MLP 77.9% / 1.7%`, `kNN 78.1% / 2.5%`, `LDA 76.3% / 2.0%`).
  - Chosen set `(3, 4, 10, 13, 17)` final test: `88.8% ± 3.6%` (worst `81.4%`, `rest_FA 9.7%`) vs. Phase 1 pick `(1, 3, 5, 6, 7)`: `85.8% ± 9.6%` (worst `65.4%`, `rest_FA 18.2%`).
  - Learning curve (1→2→3 train reps): `SVM 70.4→82.2→85.7%`, `sLDA 70.4→77.5→79.3%`, `MLP 61.2→75.2→81.3%` → record **>= 4–6 reps/gesture** on own band.
- **Step 8.3 Added (Pending Full Colab Run)**: 18-config SVM grid (`C ∈ {1,10,100}`, `gamma ∈ {'scale',0.01,0.1}`, `class_weight ∈ {'balanced', None}`) selecting max `bal6` subject to `rest_FA <= 5%`, then re-ranking top 10 gesture sets with tuned SVM.

---

## Part 2: Channel Reduction Research Brief

- **Working Title**: *How many channels are enough? Channel count, placement and classifier choice for per-user low-cost sEMG control.*
- **Core Claim**: On a low-cost 6-channel band, quantify how classical models (`LDA, SVM, RF, kNN/LightGBM`) and a neural network (`1D-CNN`) lose accuracy and gain rest false-activations (`rest_FA`) as channels drop from **6 → 1**, comparing all **62 channel subsets** per user vs. greedy selection and universal vs. per-user channel placement.
- **Data**: NinaPro DB2 (all 40 subjects, 6 selected electrodes) + own 6-channel band (3–4 subjects).
- **Statistics & Validation**: Friedman + Wilcoxon tests across subjects; inference time & model size; live test (citing Pelaez Murciego 2022 & Simon 2024).
- **Open Action**: IEEE Xplore & Google Scholar novelty check (`"channel reduction" EMG classifier comparison`, `"number of channels" sEMG CNN LDA SVM`, `electrode subset myoelectric deep learning`) + supervisor ethics check.
