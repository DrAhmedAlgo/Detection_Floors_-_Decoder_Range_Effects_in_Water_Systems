# Release notes

## What was changed for the public release (version 1.0)

The scripts in `code/` were written as working scripts of the project. For this release their
**comments, docstrings and console messages** were rewritten for readers outside the project
(for example, references to internal drafts and to the authors' own work flow were removed,
and each script now states which section and table of the article it serves).

**No executable code was changed.** This was checked mechanically. For each script, the syntax
tree of the released file was compared with the syntax tree of the file that produced the
results, after removing only

1. comments,
2. docstrings,
3. the literal text of console messages (string constants passed directly to `print()` or to
   the scripts' own `say()` logger),
4. the `help=` and `description=` texts of the command-line parser, and
5. the text of the messages of raised exceptions.

The two trees must then be identical: every expression, name, number, default value, file
name, and every string that is stored, compared or written to a result file. All fourteen
scripts passed; in the four shared modules only comments and docstrings differ. Result files written by the released scripts therefore have exactly the format and
content of those in `results/`.

| Script | What was reworded | SHA-256 of the file that produced the results (first 16 hex digits) | SHA-256 of the released file |
|---|---|---|---|
| `crossover_v2.py` | comments and docstrings | `f4c9da863390e264` | `2cabd3711e18d592` |
| `paper1_arch_control.py` | comments, docstrings and messages | `70fcef7c01df3dba` | `92fb61e6a7bf7069` |
| `paper1_arch_control_wadi.py` | comments, docstrings and messages | `47be9d81976631b1` | `dfe1f7a303facc30` |
| `paper1_audit_checks.py` | comments, docstrings and messages | `83c06756f90b6220` | `3b49be8b468cc778` |
| `paper1_dose_response.py` | comments, docstrings and messages | `abf9eab62f1c163c` | `280fe72b8d276a38` |
| `paper1_fusion.py` | comments, docstrings and messages | `0c5c3eacec6ce7d3` | `733e479f29a5af70` |
| `paper1_fusion_matched.py` | comments, docstrings and messages | `c49f125434866861` | `a8f2d2897f4d3878` |
| `paper1_physics_layer.py` | comments, docstrings and messages | `3a8d79c586b894ff` | `e48f9756fcbe7ad9` |
| `paper1_reference_poison.py` | comments, docstrings and messages | `0dbb2fd4122c5515` | `f8fb6dd5f33b5bfd` |
| `paper1_sanity_checks.py` | comments, docstrings and messages | `51c30993bbf4a043` | `193368566f03db4c` |
| `paper1_wadi_attack_level.py` | comments, docstrings and messages | `414f3cb1d20f1f58` | `c1b621326d6cbfe9` |
| `paper2_e1_arch_comparison.py` | comments and docstrings | `0fcdeab241fb104d` | `c5c3a697a7f8d7f2` |
| `paper2_wadi_adapter.py` | comments and docstrings | `f8edec41053b95c7` | `2c8c0d4b0351aaa8` |
| `paper2_wadi_physics.py` | comments and docstrings | `bc73cb5410660376` | `a83d7f3b5c4098d4` |

The files in the third column are the files on the machine that ran the experiments, read
from it on 16 November 2026. The original files are available from the corresponding author on request.

The files in `paper_numbers/` (`data.py`, `tables.py`, `figs.py`) had a few comments edited.
After the edit, `make_tables_and_figures.py` reproduces the 14 tables of the submitted
manuscript character for character.

## Versions

**Version 2.0 (3 December 2026)** accompanies the manuscript submitted to *Sensors*, "Output Range,
Not Recurrence: What Training-Data Poisoning Takes from a Hybrid Anomaly Detector for Water
Treatment". The results and the scripts that produced them are those of version 1.0; the fourteen
scripts above are byte for byte the files of version 1.0 (same SHA-256). What changed:

- `README.md`, `REPRODUCE.md`, `DATA.md` and `CITATION.cff` refer to the *Sensors* version, its
  title and its numbering of sections and tables (the README maps the old numbering in the comments
  of the scripts to the new one); `.zenodo.json` holds the metadata for an archived copy.
- `paper_numbers/uncertainty.py` (new) computes the 95% Wilson interval of the physics count and
  the exact sign tests over attacks of Supplementary Table S2 from the result files already here.
- `code/paper1_limits_physics.py` and `code/paper1_refit_scaling.py` (new) run checks that the
  Limitations section of the article lists as open. They had not been run on the SWaT files when
  this version was made; their results are not part of the submitted article.
- `tests/swat_synthetic/` (new) runs the two new scripts end to end on synthetic SWaT-shaped data
  (`run_smoke.py`) and checks that `paper1_limits_physics.py` reproduces the result file of
  `paper1_reference_poison.py` exactly before it reports anything new (`run_gate.py`).

SHA-256 of the new files (first 16 hex digits):

| File | SHA-256 |
|---|---|
| `code/paper1_limits_physics.py` | `944ed8950f553d21` |
| `code/paper1_refit_scaling.py` | `4e668943f8c7ae7b` |
| `paper_numbers/uncertainty.py` | `0ef0639d35fdeb94` |
| `tests/swat_synthetic/swat_like.py` | `749f53041cd1008e` |
| `tests/swat_synthetic/run_smoke.py` | `c255786a6a721d3c` |
| `tests/swat_synthetic/run_gate.py` | `49dda32d8e4e1884` |

**Version 1.0 (16 November 2026)** corresponds to the manuscript submitted to IEEE Access in
October 2026, under the title "When Does Physics Bound Poisoning? An Attack-Level Evaluation of a
Hybrid ICS Anomaly Detector on SWaT".
