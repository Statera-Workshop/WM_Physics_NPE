# WM_Physics_NPE

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | simulated physics / synthetic video generated in code (seed 777) |
| Verdict | **pass** - converged, better than the reference |
| Metric | 20-step roll-out position RMSE (box 1 x 1) = **0.1176** (reference: chance / trivial baseline = 0.2547) |
| Training loss, first 10 % → last 10 % | 0.85694 → 0.28139 |
| Compute | 0.001 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Neural Physics Engine (Chang et al. 2017): pairwise encoder applied only to neighbours within 4 radii, summed, decoder with the focus object's state -> next velocity; one-step training; 300 train / 50 test trajectories, 6 balls; 5000 max steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b9.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b9.py --model npe
python - <<'EOF'
import json; print(json.load(open("runs/wmb_npe/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
