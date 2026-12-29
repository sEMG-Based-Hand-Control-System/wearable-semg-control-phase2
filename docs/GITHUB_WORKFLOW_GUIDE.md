# Team Git & GitHub Workflow Guide — FYP Group 24

A simple, professional workflow designed for a 3-person engineering team. Follow these 5 rules and you will never overwrite each other's work or lose an experiment.

---

## 1. Branch Strategy (Simple & Safe)

- **`main`** — Always clean, working, demo-ready code & docs. **Never push experimental work directly to `main`.**
- **Feature branches** — One branch per task, named `<member>/<short-topic>`:
  - `kaweesha/svm-rest-fa-tuning`
  - `kaweesha/62-subset-channel-reduction`
  - `sithum/lightweight-1d-cnn`
  - `sithum/afe-6ch-schematic`
  - `olitha/daq-6ch-recorder`

---

## 2. Daily Workflow (5 Commands)

```bash
# 1. Start from the latest main
git checkout main
git pull origin main

# 2. Create your task branch
git checkout -b sithum/lightweight-1d-cnn

# 3. Make edits, then check what changed
git status

# 4. Stage and commit with a clear message
git add ml/neural_net/
git commit -m "feat(nn): add leakage-safe 1D-CNN baseline for 6-ch DB2"

# 5. Push branch and open a Pull Request (PR) on GitHub
git push -u origin sithum/lightweight-1d-cnn
```

Then on GitHub, open a **Pull Request** into `main`, tag a teammate to glance over it (1-minute sanity check), and click **Squash and merge**!

---

## 3. Clean Commit Message Prefixes

Use short prefixes so the Git history reads like a clean project log:
- `feat:` — new model, script, or hardware module (`feat(ml): add 62-subset search`)
- `fix:` — bug fix (`fix(filter): make 50 Hz notch strictly causal`)
- `hw:` — KiCad schematic/PCB/BOM updates (`hw(afe): add shared DRL to 6-ch board`)
- `exp:` — experiment results/tables (`exp(svm): log step 8.3 tuning results`)
- `docs:` — README, progress logs, report drafts (`docs: add week 2 progress log`)

---

## 4. Handling Notebooks (`.ipynb`) & Large Files

1. **Never commit raw datasets (`.mat`, `.csv` recordings, `.zip`)** — `.gitignore` already blocks `data/raw/`, `data/processed/`, and `data/own_band/`. Keep raw datasets on Kaggle/Google Drive and document exact download paths in `data/README.md`.
2. **Keep notebooks clean**: Before committing a `.ipynb`, clear huge inline outputs if not needed, and save summary tables/plots to `results/tables/` and `results/figures/` so PR diffs are readable.
3. **Never commit two people's edits to the same `.ipynb` at once** — keep Kaweesha's classical experiments in `ml/classical/` and Sithum's NN experiments in `ml/neural_net/`, sharing common Python `.py` helpers in `ml/shared/`.

---

## 5. GitHub Organization Tools to Use

- **Issues**: Create one Issue per milestone task (e.g., `[ML] Run Step 8.3 SVM tuning with rest_FA <= 5%`, `[HW] Finalize 6-ch shared DRL schematic`).
- **Labels**: `hardware`, `ml-classical`, `ml-nn`, `realtime`, `report`, `blocked`.
- **GitHub Projects (Kanban Board)**: 4 columns — `Backlog` → `In Progress` → `Review / Testing` → `Done`. Review every week during your supervisor meeting!
- **Releases / Tags**: Tag major milestones (`v2.0-gesture-lock`, `v2.1-afe-pcb-rev1`, `v2.2-live-demo`) so supervisors can inspect exact snapshots.
