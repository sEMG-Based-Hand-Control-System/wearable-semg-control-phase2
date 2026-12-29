# Phase 2 Weekly Progress Log — FYP Group 24

> Updated weekly. Feeds directly into Semester 7 portfolio pages and the final year project report.

---

## Week 1 (Started ~Dec 21–28, 2026) — Phase 2 Kickoff & Pivot

### Completed
- **Strategic Pivot Locked**: Shifted from Phase 1's offline 8-channel cross-subject study to a practical **6-channel, user-specific, real-time wearable sEMG system** with a compact set of distinct gestures.
- **Kaweesha (`ml/notebooks/semg_gesture_and_model_selection.ipynb`)**:
  - Built leakage-safe per-user gesture & model selection pipeline on NinaPro DB2 (10 subjects, causal 20–450 Hz + 50 Hz notch, 200 ms / 100 ms windows, train reps `{1,3,4,6}`, test reps `{2,5}`).
  - First full run showed systematic gesture selection outperformed Phase 1's manual pick (`88.8% ± 3.6%`, worst subject `81.4%` vs. `85.8% ± 9.6%`, worst subject `65.4%`).
  - Identified high SVM `rest_FA` (`~9.2%`) and added **Step 8.3** (18-config SVM grid search constrained by `rest_FA <= 5%`, synthetic-tested, ready for full Colab run).
  - Formulated the **Channel Reduction (6 → 1)** research claim (5 classifiers including 1D-CNN, exhaustive 62-subset search, `rest_FA` vs. channel count, Friedman/Wilcoxon tests).
- **Sithum & Olitha (Hardware & Architecture)**:
  - Audited Phase 1 final deliverables (67-page report, `20 mm × 50 mm` SMD single-channel AFE design) and initialized organized Phase 2 workspace + GitHub engineering workflow.

### Open Decisions / Blockers for Week 2
1. Confirm exact gesture count (`3–4` vs. `5` active gestures + `Rest`) and **hand-only (`1..8`) vs. hand+wrist (`1..17`)**.
2. Run Step 8.3 in Colab and check tuned SVM `rest_FA`.
3. Lock 6-channel DAQ/ADC interface (`NI USB-6009` vs. MCU/external ADC) and shared DRL topology for the 6-channel AFE PCB.
4. Complete IEEE Xplore / Google Scholar novelty check on channel reduction + classifier comparison.
5. Confirm ethics approval requirements with supervisors for recording 3–4 team subjects.
