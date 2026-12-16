# Reproducing the results

## Environment

Python 3 with PyTorch, NumPy, pandas, scikit-learn, matplotlib and openpyxl
(`requirements.txt` lists the versions used; install PyTorch for your GPU as described on
pytorch.org). The runs of the article were made with Python 3.11.15 and PyTorch 2.5.1+cu121 on
Windows, on one NVIDIA GeForce RTX 4070 Laptop GPU (8 GB). The scripts that train nothing run on a
CPU.

All commands are run in `code/`, with the data files in the same folder (see `DATA.md`). Every
script that trains saves each finished model and can be stopped and started again. Every result
file gets a new name (date and time) at every run, so nothing is overwritten.

Section and table numbers are those of the *Sensors* version of the article.

## SWaT

| Step | Command | Trains | Time on the machine of the article | Output |
|---|---|---|---|---|
| 1 | `python paper1_physics_layer.py --swat-only` | nothing | minutes (reading the two Excel files) | `paper1_physics_layer.json` |
| 2 | `python paper1_sanity_checks.py` | nothing | about 5 min | `paper1_sanity_<time>_UPLOAD.json`, `.txt`, `.png` |
| 3 | `python paper1_fusion.py --quick` (optional wiring check: two models) | 2 models | minutes | |
| 4 | `python paper1_fusion.py` | 80 models | most of a night | folder `paper1_fusion_cells/`, `paper1_fusion_s42-43-44-45-46_UPLOAD.json` |
| 5 | `python paper1_fusion_matched.py` | nothing | 10 to 20 min | `paper1_matched_s42-43-44-45-46_<time>_UPLOAD.json` |
| 6 | `python paper1_audit_checks.py` | nothing | about 10 min | `paper1_auditchecks_<time>_UPLOAD.json` |
| 7 | `python paper1_dose_response.py` | 80 models | about 3 h | `paper1_dose_<time>_UPLOAD.json`, `.png` |
| 8 | `python paper1_reference_poison.py` | nothing | about 20 min | `paper1_refpoison_<time>_UPLOAD.json`, `.png` |

Steps 5 to 7 need the folder `paper1_fusion_cells/` written by step 4. Steps 1, 2 and 8 need
only the two recordings.

What each step must show before its numbers are used:

- Step 1 prints `reproduces the stored reference values` (its self-check).
- Step 2 prints `PASS` for each of its checks and the number of checks passed.
- Step 4 prints that the physics layers reproduce step 1, that the models reproduce the pilot
  run of the control experiment (the gate), and that the attack windows are identical to those
  of `crossover_v2`.
- Step 5 checks itself against the result file of step 4, model by model.
- Step 6 first recomputes tests A and B for every saved model and for the rules and compares
  them, attack by attack, with the reported detections; it stops if anything differs.
- Step 7 first retrains one model of step 4 and compares it with the saved one; it stops if
  they differ.
- Step 8 first rebuilds the layer with nothing put in and requires the same 21 rules, the same
  thresholds and the same 21 detected attacks.

## WADI

| Step | Command | Trains | Time | Output |
|---|---|---|---|---|
| 9 | `python paper1_arch_control_wadi.py` | 40 models | a few hours | `paper1_arch_control_wadi_all_s42-43-44-45-46_UPLOAD.json` |
| 10 | `python paper1_wadi_attack_level.py` | 60 models | about 3.5 h | folders `paper1_wadi_al_cells/` and `paper1_wadi_al_models/`, `paper1_wadi_al_s42-43-44-45-46_<time>_UPLOAD.json` |

Step 10 does not read the output of step 9: the 40 reference models of step 9 are stored in the
script, and step 10 must reproduce them (threshold and window recall, seed by seed) before its
attack-level numbers are used. Its pre-registered reading (fixed before the run) is in the header
of the script. `python paper1_wadi_attack_level.py --analyse-only` repeats the analysis from the
saved models without training.

## Checks listed as open in the Limitations (Section 5.7)

These two scripts were added after submission. Their results are not part of the submitted
article.

| Step | Command | Trains | Time (estimate) | Output |
|---|---|---|---|---|
| 11 | `python paper1_limits_physics.py` | nothing | 1 to 2 h on a CPU | `paper1_limits_physics_<time>_UPLOAD.json`, `.txt` |
| 12 | `python paper1_refit_scaling.py` | 20 models (the two bounded models; `--archs` for all four) | 2 to 3 h on the GPU of the article | `paper1_refit_<time>_UPLOAD.json`, `.txt`, a `paper1_matched_..._UPLOAD.json`, folder `paper1_refit_cells/` |
| 12b | `python paper1_refit_scaling.py --mode redraw --archs LSTM Dense_tanh LSTM_linout Dense_AE` | 40 models | about 5 h | `paper1_redraw7_<time>_UPLOAD.json`, folder `paper1_redraw7_cells/` |

Step 11 needs the two recordings and, for its gates, the result file of step 8 of the article
(`paper1_refpoison_1004-225906_UPLOAD.json`, in `results/`; copy it into `code/`): it reruns the
article's random seed and the article's placement of the copies and requires the article's numbers
before it reports the new seeds and placements. Step 12 needs the folder `paper1_fusion_cells/`
of step 4 (it copies the clean models from there) and scores its models with the code of step 5;
that check must pass for the clean models. Both scripts have a `--quick` option for a short wiring
check.

## From result files to the article

Copy the new result files into `results/` (or keep the ones provided) and run, in
`paper_numbers/`:

```
python verify_sources.py              # the numbers of the article against the result files
python make_tables_and_figures.py     # the tables and the 4 figures
python uncertainty.py                 # Supplementary Table S2 and the intervals of Section 4
```

`paper_numbers/data.py` was written for the result files provided here (their names are fixed
in `verify_sources.py`); with result files of a new run, `verify_sources.py` lists every value
that differs.

## Tests without data

`tests/wadi_synthetic/` checks the analysis code of step 10 on synthetic data shaped like the
WADI files, and `tests/swat_synthetic/` runs steps 11 and 12 end to end on synthetic data shaped
like the SWaT files (no real data, CPU only, one training epoch). See the `README.md` in each
folder.
