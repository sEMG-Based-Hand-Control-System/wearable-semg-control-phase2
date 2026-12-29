## What Changed
- 

## Track
- [ ] Hardware / KiCad (`hardware/`)
- [ ] Classical ML & Channel Reduction (`ml/classical/`, `ml/notebooks/`)
- [ ] Lightweight Neural Network (`ml/neural_net/`)
- [ ] Real-Time DAQ & Inference (`realtime/`)
- [ ] Documentation / Weekly Report (`docs/`, `report/`)

## Quick Checklist Before Merging
- [ ] No raw dataset files (`.mat`, large `.csv`, `.zip`) added
- [ ] If ML results changed: reported `bal`, `sd`, `worst subject`, and `rest_FA` (leakage-safe split `{1,3,4,6}` train / `{2,5}` test)
- [ ] If KiCad PCB changed: ran KiCad DRC/ERC check
- [ ] Updated `docs/PROGRESS_LOG.md` or `docs/PROJECT_PLAN.md` if a milestone finished
