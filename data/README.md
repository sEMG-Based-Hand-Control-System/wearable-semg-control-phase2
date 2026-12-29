# Data Directory (Local Only — Gitignored)

Do **not** commit raw or processed sEMG datasets to Git. Place files locally in the following folders:

- `data/raw/` — Downloaded public datasets (e.g., NinaPro DB2 Exercise B `S{s}_E1_A1.mat` from Kaggle `pasanjayaweera/ninapro-db2-mat`).
- `data/processed/` — Cached windowed feature arrays or preprocessed tensors.
- `data/own_band/` — Custom 6-channel wearable AFE recordings (naming convention: `sub{id}_{name}_sess{n}_{YYYYMMDD}.csv`, `>= 4–6` repetitions per gesture + rest).
