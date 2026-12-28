# SemiSL_Cls_LadderNetwork

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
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
| Data | Crop36 R18 features, 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | test top-1 (36 classes, R18 features) = **0.7155** (reference: chance / trivial baseline = 0.7026) |
| Training loss, first 10 % → last 10 % | 85.69681 → 47.68771 |
| Compute | 0.003 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Ladder Network (Rasmus et al. 2015) on R18 features (PCA 50): MLP 50-256-128-36 with Gaussian noise 0.3 in the corrupted path, simplified vanilla combinator (sigmoid + linear mean, sigmoid gate), denoising costs (1000, 10, 0.1, 0.1) on all crops + CE on the labelled; 2671 labelled / 26716 crops (R18 features, PCA 50), 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model ladder
python - <<'EOF'
import json; print(json.load(open("runs/semib_ladder/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
