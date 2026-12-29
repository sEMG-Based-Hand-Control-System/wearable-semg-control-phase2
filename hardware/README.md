# Hardware Directory — 6-Channel Wearable sEMG AFE & Power

Follows the versioned folder convention established in `olithainduvara/Final-Year-Project` (`vMAJOR.MINOR-YYYY-MM-DD-Description`).

## Baseline From Phase 1 (`v5.0-2026-09-26-EMG-AFE-4Channel-FINAL`)
- **Topology**: Hierarchical KiCad 10.0.4 schematic (`AD620` `G = 10.8` + `TL074` `20–500 Hz` Sallen-Key HPF/LPF + AC-coupled `G = 138` main stage → **Total AC Gain = `1490`**, DC Gain = `1`, input RFI + Schottky protection, shared common-mode sum & IEC 60601-1 **DRL** on Channel 1).
- **Power**: Single `12 V` battery → `LM7805` (`+5 V`) + `ICL7660` inverter + `LM7905` (`-5 V`).

## Phase 2 Target (`afe_6ch/v6.0-YYYY-MM-DD-EMG-AFE-6Channel/`)
1. **Scale 4 → 6 Hierarchical Channels**: Add `channel5.kicad_sch` and `channel6.kicad_sch` sharing the common-mode DRL bus and `±5 V / GND` rails.
2. **DAQ Interface (`power_and_daq/`)**: Connect all 6 single-ended ground-referenced outputs (`Ch1..Ch6` + `GND`) to **NI USB-6009 in `RSE` mode (`ai0..ai5`, `2000 Hz/ch` = `12 kS/s` of `48 kS/s` capacity)** (or target MCU ADC with `0–3.3 V` level shift if untethered).
3. **MVC Clipping Check**: Verify `G = 1490` output swing stays within `±3.5 V` linear `TL074` headroom across all 3–4 subjects during maximum voluntary `Fist` contraction; adjust `R_main` if needed before PCB fab.
4. **Wearable Form Factor (`mechanical/`)**: 6-node forearm band/cuff aligned to the reproducible circumferential coordinate grid ($60^\circ$ spacing).
