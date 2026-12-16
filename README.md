# Output Range, Not Recurrence — code and result files

Code and result files for the article

> A. K. Algogandi, M. M. Monowar, R. H. Mosli and K. Alharbi, "Output Range, Not Recurrence:
> What Training-Data Poisoning Takes from a Hybrid Anomaly Detector for Water Treatment,"
> submitted to *Sensors* (MDPI), 2026.

The article evaluates a hybrid anomaly detector for a water-treatment plant: a layer of physics
rules calibrated on normal operation, combined with an autoencoder. It asks what contamination of
the autoencoder's training data (attack recordings labelled as normal) costs the combined detector,
counted per attack and corrected for chance, and what contamination of the rules' own calibration
data costs.

Corresponding author: Ahmed Khalid Algogandi, aalgogandi0002@stu.kau.edu.sa
(Department of Information Technology, Faculty of Computing and Information Technology,
King Abdulaziz University, Jeddah, Saudi Arabia).

## What is here

| Folder | Contents | Needs the data sets? |
|---|---|---|
| `code/` | The scripts that produced every result of the article, and two scripts for checks listed as open in its Limitations | yes (SWaT, WADI) |
| `results/` | The result files of the runs reported in the article (JSON) | no |
| `paper_numbers/` | Every number of the article in one module, the generator of its tables and figures, and the uncertainty analysis | no |
| `tests/` | Tests of the analysis code on synthetic data shaped like WADI and like SWaT | no |

The SWaT and WADI data sets are **not** included; they are distributed by iTrust (see
[`DATA.md`](DATA.md)).

## Quick check without any data

Every table and figure of the article, and its uncertainty analysis, can be regenerated from the
result files:

```
pip install numpy matplotlib
cd paper_numbers
python make_tables_and_figures.py     # the tables (LaTeX) and the 4 figures
python verify_sources.py              # compares every number with the original result files
python uncertainty.py                 # 95% intervals and sign tests (Supplementary Table S2)
```

`data.py` holds every number the article uses. `data.check()` tests that these numbers are
consistent with each other (for example, that the per-attack detection strings add up to the
reported counts), and `verify_sources.py` compares them, value by value, with the files in
`results/`.

## Which script produced which result

All scripts are in `code/` and are run from that folder (they import each other by name and
read the data files from the current folder). [`REPRODUCE.md`](REPRODUCE.md) gives the order,
the commands and the run times. Section, table and figure numbers below are those of the
*Sensors* version of the article.

| Result in the article | Script | Result file in `results/` |
|---|---|---|
| Physics layer: Sections 3.3 and 4.1, Tables 3 and 4, Table A1 | `paper1_physics_layer.py` | `paper1_physics_layer.json` |
| Checks of the physics count (Supplementary Table S1 and Text S1), the model-free out-of-range floor (Sections 3.2, 4.3 and 5.1) | `paper1_sanity_checks.py` | `paper1_sanity_1004-132629_UPLOAD.json` |
| The 80 models (4 models x 5 seeds x 4 training conditions) and their per-second errors | `paper1_fusion.py` | `paper1_fusion_s42-43-44-45-46_UPLOAD.json` |
| Tests A and B, the stuck alarm, point-adjusted F1: Sections 4.2 to 4.5 and 4.8, Tables 5 to 8 and 12, Figures 2 to 4 | `paper1_fusion_matched.py` | `paper1_matched_s42-43-44-45-46_1004-012550_UPLOAD.json` |
| Checks of the ML count (Supplementary Text S1), data remarks (Section 3.2) | `paper1_audit_checks.py` | `paper1_auditchecks_1016-111131_UPLOAD.json` |
| Smaller contamination budgets: Section 4.6, Table 9 | `paper1_dose_response.py` | `paper1_dose_1004-194700_UPLOAD.json` |
| Contamination of the rules' reference period: Section 4.7, Tables 10 and 11 | `paper1_reference_poison.py` | `paper1_refpoison_1004-225906_UPLOAD.json` |
| WADI, attack level: Section 4.9, Table 13 | `paper1_wadi_attack_level.py` | `paper1_wadi_al_s42-43-44-45-46_1018-163059_UPLOAD.json` |
| WADI, window-averaged recall (end of Section 4.9) and the reference models of the WADI gate | `paper1_arch_control_wadi.py` | `paper1_arch_control_wadi_all_s42-43-44-45-46_UPLOAD.json` |
| Table 2 (configuration) and Figure 1 (schematic) | constants of the scripts; `paper_numbers/figs.py` | |
| 95% intervals and exact sign tests (Sections 4.1, 4.4, 4.5; Supplementary Table S2) | `paper_numbers/uncertainty.py` | computed from the files above |

Two further scripts run checks that the Limitations section (Section 5.7) lists as open. Their
results are not part of the submitted article:

| Check | Script | Trains | Output |
|---|---|---|---|
| The rules' reference period contaminated with five further random seeds and seven further placements of the targeted copies; the attack windows moved or extended by up to 60 s | `paper1_limits_physics.py` | nothing (CPU) | `paper1_limits_physics_<time>_UPLOAD.json` |
| The standardization constants recomputed from the contaminated training data (`--mode refit`); another random draw of the contamination set (`--mode redraw`) | `paper1_refit_scaling.py` | 20 to 40 models (GPU) | `paper1_refit_<time>_UPLOAD.json` or `paper1_redraw<seed>_<time>_UPLOAD.json` |

Shared modules, imported by the scripts above and not modified by them:

| Module | Used for |
|---|---|
| `paper2_e1_arch_comparison.py` | SWaT loader and attack list; the LSTM and Dense autoencoders; training, validation split, p95 threshold; construction of the injected sequences |
| `crossover_v2.py` | SWaT loader and attack windows used by the physics scripts; a legacy rule set (see below) |
| `paper1_arch_control.py` | The two control models (LSTM with linear output, Dense autoencoder with tanh output) |
| `paper2_wadi_adapter.py`, `paper2_wadi_physics.py` | WADI loader, attack windows, training |

The prefixes `paper1_` and `paper2_` are historical file names from a larger project; every file
in this repository belongs to this article.

## Numbering in the comments of the scripts

The comments of the scripts in `code/` (other than the two new ones) were written for an earlier
version of the manuscript, whose title was "When Does Physics Bound Poisoning? An Attack-Level
Evaluation of a Hybrid ICS Anomaly Detector on SWaT" and whose sections and tables were numbered
differently. The content is the same. In that numbering:

| In the comments | In the *Sensors* version |
|---|---|
| Section IV-A (physics layer) | Section 3.3 |
| Section V-A (data), V-C (detection measures), V-D (contamination) | Sections 3.2, 3.7, 3.6 |
| Section VI-A, VI-B, VI-C, VI-D, VI-E | Sections 4.1, 4.2, 4.3, 4.4, 4.5 |
| Section VI-F, VI-G, VI-H, VI-I | Sections 4.6, 4.7, 4.8, 4.9 |
| Tables 2, 3 / 4 / 5 to 8 / 9 / 10, 11 / 12 / 13 / 14 | Tables 3, 4 / S1 / 5 to 8 / 9 / 10, 11 / 12 / 13 / A1 |

`paper_numbers/make_tables_and_figures.py` writes the tables in that earlier order and class
(`out/tables/table_NN_<name>.tex`); the names give the table: `strength` is Supplementary Table S1,
`rules` is Table A1, and the others follow the mapping above.

## Things a reader should know

**Naming in the code and in the result files.** The code grew over the project and some labels
are historical. They do not affect any computation.

| Label in code, messages or result files | Meaning |
|---|---|
| `core` | The physics layer of the article: the 21 mass-balance, actuator-state and rate rules that pass the stability screen, q = 99.9 |
| `stable` | All 30 rules that pass the stability screen ("All 30" in Table 4) |
| "stand out", `stand_out` | An attack counts as detected (its flagged share is above the 99th percentile of the reference) |
| `matched`, "test A"; `local`, "test B" | The two attack-level tests of Section 3.7 |
| "attack week", "normal week" | The attack recording and the normal recording of SWaT |
| `clean`, `split`, `all`, `synth` | Training conditions: no contamination; recordings of 18 attacks; of all 36 attacks; synthetic patterns |
| `LSTM_linout`, `Dense_tanh` | LSTM with linear output; Dense autoencoder with tanh output |
| `_UPLOAD.json` | The compact copy of a result file (no per-seed arrays) |
| `k12`, `k20`, "published layer", `published_layer`, `as_published` | The legacy rule set of `crossover_v2.py` (next paragraph). It was never published; the word is a historical label |
| "Table VII", "Table VIII", "Table X", "published cells", `PUBLISHED`, `PROBE` | Reference values of earlier internal runs, stored in the scripts as regression gates. They are not tables or results of the article |

**The legacy rule set.** `crossover_v2.py` contains an older, hand-written set of SWaT
constraints from an early stage of the project. Some of its constraints test actuator states
as if they were coded 0/1, whereas SWaT records 1 (off / closed) and 2 (on / open); with its
20-constraint configuration the alarm is on for almost all normal seconds. The article does not
use it: the physics layer of the article is built by `paper1_physics_layer.py`, which reads the
actuator coding as recorded (check 1 of `paper1_sanity_checks.py` verifies the coding against
the flow meters). The legacy set is still scored by `paper1_physics_layer.py` and
`paper1_fusion.py`, for comparison only, and `crossover_v2.py` is kept whole because the scripts
import its data loader and attack list.

**Gates.** Scripts that depend on earlier runs first reproduce a stored value of that run and
stop if they cannot (for example, `paper1_dose_response.py` retrains one model of the main run
and compares it with the saved one before training anything else; `paper1_wadi_attack_level.py`
must reproduce the 40 models of `paper1_arch_control_wadi.py`; `paper1_limits_physics.py` first
reruns the article's random seed and placement and requires the article's numbers). On the
machine used for the article these gates reproduced exactly. On other hardware or library
versions, GPU arithmetic can differ in the last digits; the gates have tolerances and report
what they find.

**Randomness.** Seeds 42 to 46 set the initialization of a model, its validation split and the
order of its training data. Each contamination set is drawn once with a fixed seed and is the
same for all five seeds (Section 3.6 of the article); `paper1_refit_scaling.py --mode redraw`
draws it again with another seed.

**Saved models.** The per-second errors of the 80 + 80 SWaT models and of the 60 WADI models
(about 300 MB) are not in this repository. They are regenerated by the scripts and are available
from the corresponding author on request.

**Changes made for the release.** Comments, docstrings and console messages of the scripts that
produced the results were rewritten for readers outside the project. The executable code is the
code that produced the results; see [`RELEASE_NOTES.md`](RELEASE_NOTES.md) for how this was
checked.

**Use of AI.** As stated in Section 3.9 and the Acknowledgments of the article, the authors used
Claude (Anthropic) to write and debug the analysis and plotting scripts. The authors ran all
experiments, checked the code and the results, and take full responsibility for the content.

## License and citation

The code is released under the MIT License ([`LICENSE`](LICENSE)). If you use it, please cite
the article ([`CITATION.cff`](CITATION.cff)).
