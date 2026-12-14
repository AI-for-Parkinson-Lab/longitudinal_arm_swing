# Where the published results come from

The published paper (npj Parkinson's Disease 2026, doi 10.1038/s41531-026-01609-z) was assembled from two analysis runs:

- **September 2026**, the notebooks in `notebooks/`: all longitudinal results.
- **October 2025** (commit `9f5002d`), the notebooks in this folder: the cross-sectional results, the Table 3 statistics and Fig. 7.

Every cell that produces a paper item has a line above it starting with **"Paper:"**. Search a notebook for `Paper:` to find them.

## Paper item → notebook

| Paper item | Notebook | Matches the paper |
|:--|:--|:--|
| Table 1 | `paper_oct2025/1.descriptives` | Exactly, except two values (see below) |
| Table 1 gait quantity and the between-group tests in the text | `paper_oct2025/1.descriptives` | Exactly |
| Table 2, long gait segments | `paper_oct2025/2.cross-sectional` | Exactly |
| Table 2, short gait segments | `2.cross-sectional` | Approximately (current cohort) |
| Table 3 statistics | `paper_oct2025/1.descriptives` | Exactly |
| Table 3 Ns (187 / 114 / 17 / 5 / 29) | `5.srm` (week-100 SRM Ns), also printed in `1.descriptives` | Exactly |
| Fig. 1 | `2.cross-sectional` | Approximately (current cohort; one comparison differs) |
| Fig. 2 | `2.cross-sectional` | Approximately (current cohort; N = 75 / 19 vs 66 / 18) |
| Correlations between digital measures (text, Suppl. Fig. 10) | `paper_oct2025/2.cross-sectional` | Exactly |
| Fig. 3 | `1.descriptives` | Same figure; the published image was saved in October 2025 |
| Fig. 4 | `3.l1tf_results` | Same figure (illustrative examples) |
| Fig. 5, Fig. 6, SRMs in abstract and text | `5.srm` | Exactly |
| Fig. 7 | `paper_oct2025/6.regression` | Exactly; `6.regression` reruns it on current inputs (292 vs 275 participants) |
| Suppl. Figs. 5, 6–7, 8, 9 | `2.cross-sectional` | Current cohort |
| Suppl. Fig. 13 | `1.descriptives` | Current run |
| Suppl. Figs. 16–22, Suppl. Table 2 | `5.srm` | Same run as Figs. 5–6 (not checked one by one) |

Several cells produce more than one figure depending on a setting (for example `med_status`, `comparison_method`, `filter_type`); the "Paper:" line says which setting gives which figure.

## Why the cross-sectional cohort differs (264 vs 294)

The paper's cross-sectional cohort is 264 PD most affected side / 156 PD least affected side / 44 controls; rerunning `0.data_preparation` today gives 294 / 165 / 45. The whole difference comes from one exclusion step, "Less than 2 valid arm swing days":

| Excluded by that step | PPP | PPP De Novo | Controls |
|:--|--:|--:|--:|
| October 2025 run | 35 | 10 | 1 |
| Today | 5 | 2 | 0 |

That is 38 more PD participants and 1 more control today. One more PD participant is now kept because the "no long gait segments" step excludes 5 instead of 6. Together: 39 PD participants (30 most affected side + 9 least affected side) and 1 control, exactly the difference.

What is not known is **which** participants that step excluded in October 2025, or why it excluded more. The code of the step and the aggregation files it reads are the same in both runs, so something else it depended on must have differed, and the October 2025 exclusion list was not saved. A search over plausible variants of the rule found none that reproduces the 264 / 156 / 44 cohort. So the October 2025 results can be shown (this folder) but not regenerated.

## About this folder

The notebooks here are copied from commit `9f5002d` with their saved outputs. Two things were changed: the "Paper:" lines were added, and one output was cleared (`2.cross-sectional`, a display of the controls' clinical table with participant IDs; no paper result depends on it). The notebooks import `longitudinal_arm_swing.constants` from the current `src/`; the version they ran with is `git show 9f5002d:src/longitudinal_arm_swing/constants.py`.

## Differences between the paper text and the code

- Table 1, PD most affected side, MDS-UPDRS Part I and II: the paper reports 6.4 ± 3.6 and 5.1 ± 4.0, which are the ProPark PD values. The October 2025 output gives 6.9 ± 3.6 and 6.2 ± 4.9.
- Table 3: the statistics come from the October 2025 longitudinal set (189 / 118 medicated participants); the Ns and percentages use the week-100 SRM Ns (187 / 114).
- Table 2: the long-segment ICCs are pingouin `ICC1` (one-way random effects) with pingouin's F-test CIs; the short-segment ICCs in `2.cross-sectional` are `ICC2`. Methods describe a two-way random-effects, absolute-agreement ICC with BCa bootstrap CIs. In the `ICC1` output, use the `median_cov` row for CoV RoM.
- Fig. 1: on the current cohort, median RoM in short segments, PD least affected side vs controls, gives p = 0.047; the paper shows ns.
- Fig. 3: the p-values appear only in the plot image.
- Fig. 7: the CIs are OLS t-based CIs, not BCa bootstrap CIs as stated in the caption. Years since diagnosis enters the model without its interaction with watch side.
- The "Less than 2 valid arm swing days" exclusion compares with `min_valid_days_per_week_sufficient_sensor_data` (3), not `min_valid_days_per_week_arm_swing` (2).
- One-year SRMs use the trends fitted on data up to week 50 (`phased`); two-year SRMs use the trends fitted on all data (`full`). Methods do not describe this distinction.
