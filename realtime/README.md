# Real-Time Acquisition & Inference Software

## Baseline (`olithainduvara/EMG-Data-Recorder-Via-NiDAQ-card`)
- `Data collect2.py` (1,623 LOC): `PySide6` + `pyqtgraph` + `NumPy` + `nidaqmx` desktop app with 3-channel (`ai0..ai2`) live plotting, zero-`scipy` Direct-Form-II transposed IIR `NotchFilter` (`50 Hz`, harmonics), `PeakRing`/`RmsRing` buffers, USB disconnect safety (`DeviceMonitor`), `Simulation Mode`, and threaded CSV logging.

## Phase 2 Modules to Build Here
1. **`acquisition/` — 6-Channel Guided Protocol Recorder**:
   - Upgrade `ai0..ai2` → **`ai0..ai5` (6 channels, `RSE` mode, `2000 Hz/ch`)**.
   - Add automated visual cue timer (`Rest` → `Gesture` → `Rest`, `>= 4–6` repetitions per gesture) writing `time_s, ch1_V..ch6_V, stimulus, repetition` directly to `data/own_band/` so files load straight into `ml/` without manual segmentation.
2. **`inference/` — Live Per-User Gesture Predictor**:
   - Causal `20–450 Hz` Butterworth bandpass + `50 Hz` IIR notch on streaming `200 ms` windows (`100 ms` stride).
   - Pluggable per-user model runner (supports both Kaweesha's tuned `SVM`/`classical` model and Sithum's lightweight `1D-CNN`).
   - Post-processing: `3–5` window causal majority vote + rest confidence gate (`rest_FA <= 5%`) → drives live UI + `live_sim_viewer.py` / robotic hand.
