# Audit of Olitha's Repositories (`Final-Year-Project` & `EMG-Data-Recorder-Via-NiDAQ-card`)

Observed on Dec 29, 2026 to align Phase 2 hardware, acquisition software, and GitHub conventions across all three teammates.

---

## 1. Key Discoveries That Accelerate Phase 2

### A. Hardware Is Already at `v5.0` (4-Channel Hierarchical PCB + Shared DRL!)
In `olithainduvara/Final-Year-Project/01-Hardware/AFE-Analog-Front-End/v5.0-2026-09-26-EMG-AFE-4Channel-FINAL/`:
- **Architecture**: Hierarchical KiCad 10.0.4 project (`EMG_AFE_4CH.kicad_sch` + `channel1..4.kicad_sch`).
- **Per-Channel Signal Chain**:
  - Input RFI + Schottky protection → `AD620` (DIP-8, `Rg = 5.6 kΩ`, `G = 10.8`) → `20 Hz` Sallen-Key HPF (`Q = 0.7`) → `500 Hz` Sallen-Key LPF (`Q = 0.727`) → `TL074` (SOIC-14) AC-coupled main amplifier (`AC gain = 138`, `DC gain = 1`) → **Total AC Gain = `1490`**, **Passband = `20–500 Hz`**.
- **Shared DRL Already Solved**: Common-mode summation & IEC 60601-1 Driven Right Leg (`DRL`) is already shared across channels via Channel 1 (`J1` 3-pin JST-XH; `J2–J4` 2-pin JST-XH).
- **Fabrication Ready**: 2-layer `61.59 × 97.47 mm` FR4 PCB (`0.2 mm` min track/clearance) with full 12-file Gerber package and `EMG_AFE_4CH_BOM_v5.0.csv`.
- **Direct Path to Phase 2 (`v6.0` 6-Channel Wearable)**:
  - Replicate 2 additional hierarchical channel sheets (`channel5.kicad_sch`, `channel6.kicad_sch`) tying their common-mode taps into the existing shared DRL bus!
  - **NI USB-6009 Channel Mode Fix**: USB-6009 supports only 4 differential channels, **but supports 8 single-ended (`RSE`) channels (`ai0..ai7`)** at `48 kS/s` aggregate. Since each AFE channel already outputs a ground-referenced single-ended signal (`±5 V` relative to `GND`), `6 channels × 2000 Hz = 12 kS/s` works natively on a single NI USB-6009 in `RSE` mode!

### B. `EMG-Recorder-GUI` (`Data collect2.py`) Is Production-Ready for 6-Ch Upgrade
In `olithainduvara/EMG-Data-Recorder-Via-NiDAQ-card` (`Data collect2.py`, 1,623 lines):
- **Stack**: Python + `PySide6` + `pyqtgraph` + `NumPy` + `nidaqmx` (zero `scipy` runtime overhead).
- **Existing Strengths**:
  - Dedicated threads (`AcquisitionWorker`, `CsvRecorder` queue, `DeviceMonitor` USB disconnect safety) + `Simulation Mode`.
  - Exact Direct-Form-II transposed IIR `NotchFilter` (`50 Hz`, `Q = 30`, configurable harmonics) with persistent state across sample blocks.
  - High-FPS `PeakRing` + `RmsRing` display buffers.
- **Exact Upgrades Needed for Phase 2**:
  1. **3 → 6 Channels**: Expand `ai0..ai2` to `ai0..ai5` (defaulting to `RSE` mode @ `2000 Hz/ch`).
  2. **Guided Protocol & Label Columns**: Add timed gesture-cue prompts (`Rest` ↔ `Gesture k`, `>= 4–6` repetitions) writing `stimulus` and `repetition` columns directly into the CSV so recordings plug straight into Kaweesha's & Sithum's training pipelines without manual slicing.
  3. **Real-Time Inference Mode**: Add causal `20–450 Hz` bandpass + `200 ms / 100 ms` sliding window worker → per-user classical ML / `1D-CNN` predictor → `3–5` window majority vote / rest-rejection → live UI badge + `live_sim_viewer.py` bridge.

---

## 2. Repo Conventions Adopted from Olitha's Structure

From Olitha's Dec 8 reorganization (`fe24631`):
1. **`.gitattributes` Added**: Enforces `eol=lf` on all KiCad (`*.kicad_pcb`, `*.kicad_sch`, `*.kicad_pro`) and Jupyter (`*.ipynb`) files so Windows/Linux/Colab edits never create fake 10,000-line CRLF diffs, and marks Gerbers/PDFs/images as `binary`.
2. **Dated Hardware Version Folders**: Hardware iterations inside `hardware/afe_6ch/` follow Olitha's `vMAJOR.MINOR-YYYY-MM-DD-Description` naming (starting from `v5.0-2026-09-26-EMG-AFE-4Channel-FINAL` → `v6.0-YYYY-MM-DD-EMG-AFE-6Channel`).
3. **Self-Documenting Folder `README.md`s**: Every major folder includes a short `README.md` stating provenance, active version, and how to reproduce or download gitignored assets.
4. **Valid Python Package Names at Top Level**: We keep lowercase importable names (`ml/`, `realtime/`) for Python modules while preserving Olitha's clean topic separation (`hardware/`, `ml/`, `realtime/`, `data/`, `results/`, `report/`, `docs/`).
