# v6.0 — 6-Channel Single-PCB Wearable sEMG AFE (Active Work-in-Progress)

Duplicated from the DRC-clean `v5.0-2026-09-26-AFE-4Ch-Baseline` (`0` DRC violations, `0` unconnected tracks, `0` schematic parity issues).

## Open in KiCad 10
Double-click **`EMG_AFE.kicad_pro`** in this folder to open both the hierarchical schematic (`EMG_AFE.kicad_sch` + `channel1..4.kicad_sch`) and PCB layout (`EMG_AFE.kicad_pcb`).

## Planned Modifications for `v6.0` (4 → 6 Channels on One PCB)
1. **Expand Hierarchical Channels (`4 → 6`)**:
   - Add `channel5.kicad_sch` and `channel6.kicad_sch` (cloned from `channel2.kicad_sch`), wiring their `DRL_SUM` pins into the existing shared DRL bus driven by Channel 1.
   - Add two 2-pin JST-XH electrode connectors (`J_CH5`, `J_CH6`) matching `J2–J4`.
2. **Expand NI USB-6009 Output Header (`J5`)**:
   - Upgrade from `1×5` (`Ch1..Ch4 + GND`) to **`1×7` (`Ch1..Ch6 + GND`)** for NI USB-6009 **`RSE` (Referenced Single-Ended)** inputs `ai0..ai5` (`6 × 2000 Hz = 12 kS/s`).
3. **Circuit Refinements Under Discussion**:
   - Check/adjust main stage gain (`R111` / `R112`) so strong contractions (`Fist`) never clip against `TL074`'s `±3.5 V` swing on `±5 V` rails.
   - Optional: scale `R112 = 10 kΩ` (with `R111 = 680 kΩ` for `G ≈ 680`) to replace the tall polarized THT `100 µF` electrolytic (`C_AC`) with a flat non-polarized `10 µF` 0805 SMD ceramic capacitor.
