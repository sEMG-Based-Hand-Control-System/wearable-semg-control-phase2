# Kaweesha's Onboarding & AI Context Guide — Phase 2

> **Tip for Kaweesha**: You can paste this entire document straight into Claude Code / ChatGPT / Colab AI (or once you `git clone` the repo, just tell Claude Code: *"Read `docs/KAWEESHA_ONBOARDING_AND_AI_PROMPT.md` and `docs/PROJECT_PLAN.md`"*).

---

## 1. Where Everything Lives Now (Official Team GitHub)

We created a shared GitHub Organization for **FYP Group 24 (DEEE, University of Peradeniya)** and sent you (`@kaweesha2002`) an **Admin invitation**:
- **Organization**: https://github.com/sEMG-Based-Hand-Control-System
- **Active Phase 2 Repo (Work Here!)**: https://github.com/sEMG-Based-Hand-Control-System/wearable-semg-control-phase2
- **Frozen Phase 1 Archive**: https://github.com/sEMG-Based-Hand-Control-System/phase1-research-archive *(links back to your Phase 1 repo and Google Sites portfolio)*

---

## 2. Phase 2 Big Picture & Your Exact Role

In Phase 2, we are building a **practical 6-channel real-time wearable sEMG gesture recognition system** using our own custom single-PCB 6-channel Analog Front-End (`v6.0`) and **per-user models** (one model trained per person, no cross-subject universal model).

### How Our Parallel Work Fits Together:
1. **Step 1 — Gesture Selection (Kaweesha — Current Priority)**:
   - Use NinaPro DB2 to systematically identify and lock the **most distinct, easily separable gestures** (e.g., deciding our final compact gesture set — `3–4` or locked distinct active gestures + `Rest`, confirming hand-only vs. wrist movements, and tuning `rest_FA <= 5%`).
   - Your notebook is already placed in the repo at: `ml/notebooks/semg_gesture_and_model_selection.ipynb`.
   - **Handover Milestone**: Once you finalize the selected gesture IDs and names, save the summary outputs (e.g., `selection.json`, `svm_tuning.csv`, `top_sets_svm.csv`) into `results/tables/` and record the **locked gesture list** in `docs/PROJECT_PLAN.md` (and `README.md`) via a Pull Request to `main`.
2. **Step 2 — Parallel Model Training on the Locked Gestures & 6 Channels**:
   - **Kaweesha (`ml/classical/`)**: Train and optimize lightweight **Classical ML models** (`LDA`, tuned `SVM`, `RF`, `kNN/LightGBM`) per user + lead the **6 → 1 Channel Reduction (62-subset)** benchmark & Friedman/Wilcoxon statistical tests.
   - **Sithum (`ml/neural_net/`)**: Train a lightweight **Neural Network (ANN / 1D-CNN)** per user on the **exact same locked gestures, 6 channels, causal filters, and `{1,3,4,6}` train / `{2,5}` test split** so our results compare apples-to-apples!
   - **Sithum & Olitha (`hardware/` & `realtime/`)**: Build & test the 6-channel single-PCB AFE (`v6.0`) and upgrade the NI USB-6009 recorder to 6 channels (`RSE` mode) so we can record our own 3–4 subjects (`>= 4–6` reps/gesture) and run live predictions.

---

## 3. Folder Map Inside `wearable-semg-control-phase2`

```text
wearable-semg-control-phase2/
├── docs/
│   ├── PROJECT_PLAN.md                    # Update locked decisions (D1–D3: gestures & 6-ch mapping) here!
│   ├── PROGRESS_LOG.md                    # Add 3–5 bullet points here each week for reports/portfolios
│   ├── GITHUB_WORKFLOW_GUIDE.md           # Simple 5-command Git cheat sheet
│   └── KAWEESHA_ONBOARDING_AND_AI_PROMPT.md  # This file
├── ml/
│   ├── notebooks/
│   │   └── semg_gesture_and_model_selection.ipynb  # Your gesture & model selection notebook
│   ├── classical/                         # Put your classical ML & channel-reduction Python scripts/notebooks here
│   ├── neural_net/                        # Sithum's lightweight ANN / 1D-CNN models
│   └── shared/                            # Shared causal filter, windowing, split & metric helpers
├── results/
│   ├── tables/                            # Save CSV / JSON result tables here (e.g. selection.json)
│   └── figures/                           # Save plots/confusion matrices here for the thesis & paper
├── data/                                  # Local datasets ONLY (gitignored — NEVER commit .mat/.csv raw data!)
├── hardware/                              # Sithum & Olitha's 6-channel KiCad AFE & power module
└── realtime/                              # NI USB-6009 6-channel recorder & live gesture inference
```

---

## 4. Experimental Rules Everyone Must Keep Identical

So that Classical ML (`ml/classical/`) and Neural Network (`ml/neural_net/`) results match 100%:
1. **Per-user models only** (trained and tested within each subject).
2. **Strict leakage-safe split**: Training & CV choices use repetitions **`{1, 3, 4, 6}`** only; test repetitions **`{2, 5}`** are touched **once** for final evaluation.
3. **Causal filtering only**: `20–450 Hz` causal Butterworth bandpass + `50 Hz` causal notch (`200 ms` window = 400 samples @ 2 kHz, `100 ms` stride, `>= 90%` label purity).
4. **Always report all 4 metrics together**:
   - Balanced Accuracy (`bal`)
   - Standard Deviation across subjects (`sd`)
   - Worst-Subject Balanced Accuracy (`worst_subject`)
   - Rest False-Activation Rate (`rest_FA`, target `<= 5%`)
   *(Plus inference latency `ms/window` and model size `KB/MB` when comparing models for deployment.)*

---

## 5. How to Use Git & GitHub Without Any Conflicts (5 Simple Steps)

1. **Accept the GitHub Admin Invite** (check your email or visit https://github.com/sEMG-Based-Hand-Control-System/wearable-semg-control-phase2/invitations).
2. **Clone the repository once on your laptop**:
   ```bash
   git clone https://github.com/sEMG-Based-Hand-Control-System/wearable-semg-control-phase2.git
   cd wearable-semg-control-phase2
   ```
3. **Before starting a task, pull `main` and create your own branch**:
   ```bash
   git checkout main
   git pull origin main
   git checkout -b kaweesha/gesture-selection
   ```
4. **Do your work** (if running in Google Colab, download the updated `.ipynb` into `ml/notebooks/` or `ml/classical/`, and drop your output CSV/JSONs into `results/tables/`). **Never put raw `.mat` or big dataset files outside `data/`** (`.gitignore` protects `data/` automatically).
5. **Commit, push your branch, and open a Pull Request (PR) on GitHub**:
   ```bash
   git status
   git add ml/ results/ docs/
   git commit -m "exp(ml): finalize distinct gesture selection and tuned SVM rest_FA"
   git push -u origin kaweesha/gesture-selection
   ```
   Then click **"Compare & pull request"** on GitHub and merge into `main` (or ping Sithum to review & merge)! Once merged into `main`, Sithum will pull `main` and immediately train the Neural Network on your locked gesture set.
