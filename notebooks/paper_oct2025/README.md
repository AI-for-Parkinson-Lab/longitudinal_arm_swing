# Paper results from the October 2025 analysis run

The published paper (npj Parkinson's Disease 2026, doi 10.1038/s41531-026-01609-z) was assembled from two analysis states:

| State | Where in this repository | Paper items |
|:--|:--|:--|
| **October 2025** (commit `9f5002d`) | this folder: `0.data_preparation`, `1.descriptives`, `2.cross-sectional`, `6.regression` | Table 1, Table 2 (long segments), Table 3 statistics, cross-sectional between-group gait-quantity tests, correlations between digital measures (Suppl. Fig. 10), Fig. 7 |
| **September 2026** (commit `3651c17`) | `notebooks/` (parent folder) | Longitudinal SRMs (abstract, Figs. 5–6, Suppl. Figs. 14–22, Suppl. Table 2), Table 3 Ns (week-100 SRM participants), control SRMs |

The notebooks in this folder are copied from commit `9f5002d`, **including their saved outputs**. One output was cleared: `2.cross-sectional` cell 20, a display of the controls' clinical table with participant IDs (no paper result depends on it). They are a record of the run, not a runnable pipeline:

- The cross-sectional cohort of that run (264 PD most affected side / 156 PD least affected side / 44 controls) cannot be regenerated. Its exclusion list was produced by a run of `0.data_preparation` that is not in git, and no rule applied to the current aggregates reproduces it. The "Less than 2 valid arm swing days" step excluded 35 / 10 / 1 participants (PPP / PPP De Novo / controls) in that run, against 5 / 2 / 0 now; one extra participant was excluded for having no long gait segments (6 vs 5).
- Rerunning the current notebooks gives 294 / 165 / 45. The cross-sectional conclusions are the same, but the numbers differ slightly.
- They import `longitudinal_arm_swing.constants` from the current `src/`; the version they ran with is `git show 9f5002d:src/longitudinal_arm_swing/constants.py`.

## Where each paper item is

| Paper item | Notebook (this folder) | Cell |
|:--|:--|:--|
| Table 1 (Ns, sex, age, dominant side, H&Y, MDS-UPDRS) | `1.descriptives` | 11 |
| Table 1 gait quantity; group differences in gait quantity (p = 0.011, p < 0.001, p = 0.034) | `1.descriptives` | 12 |
| Table 3 statistics (age, sex, dominant side, H&Y, MDS-UPDRS) | `1.descriptives` | 24 |
| Table 2, long gait segments (ICCs and 95% CIs) | `2.cross-sectional` | 16 (rows "CoV" = `mean_cov`, then `median_cov`; the paper uses `median_cov`) |
| Correlations between digital measures (rs = 0.91 / 0.85; 0.58–0.62; 0.26–0.41) | `2.cross-sectional` | 18 |
| Suppl. Fig. 2 (unadjusted between-group differences) | `2.cross-sectional` | 14 |
| Fig. 7 (standardized coefficients) | `6.regression` | 12 (printed values), saved as `r_regr_all_models.json` |

## Paper items not recoverable from any saved run

- **Fig. 1** (between-group differences adjusted for age, sex, dominant side and MDS-UPDRS III ON): the adjusted model is not in the October 2025 notebook. `notebooks/2.cross-sectional.ipynb` (section "With covariate adjustments") runs this model on the current 294 / 165 / 45 cohort and reproduces the significance pattern of Fig. 1 except median RoM in short segments, PD least affected side vs controls (p = 0.047; ns in the paper).
- **Fig. 2** (correlations in unmedicated participants, N = 66 / 18): `notebooks/2.cross-sectional.ipynb` (correlation heatmap with `med_status = 'no_med'`) gives this figure on the current cohort (N = 75 / 19).
- **Table 2, short gait segments**: not saved in the October 2025 notebook. `notebooks/2.cross-sectional.ipynb` (section "RQ2 - Reliability", pingouin `ICC2`) gives them on the current cohort (most affected side 0.95 / 0.92 / 0.92; least affected side 0.92 / 0.97 / 0.92).
- **Fig. 3** p-values (amount of filtered gait over two years) appear only in plot images.

## Differences between the paper text and the code

- Table 1, PD most affected side, MDS-UPDRS Part I and II: the paper reports 6.4 ± 3.6 and 5.1 ± 4.0, which are the ProPark PD values. The October 2025 output gives 6.9 ± 3.6 and 6.2 ± 4.9.
- Table 3: the statistics come from the October 2025 longitudinal set (189 / 118 medicated participants); the Ns and percentages use the week-100 SRM Ns (187 / 114).
- Table 2: the ICCs are pingouin `ICC1` (one-way random effects) with pingouin's F-test CIs. Methods describe a two-way random-effects, absolute-agreement ICC with BCa bootstrap CIs.
- Fig. 7: the CIs are OLS t-based CIs, not BCa bootstrap CIs as stated in the caption. Years since diagnosis enters the model without its interaction with watch side.
- The "Less than 2 valid arm swing days" exclusion compares with `min_valid_days_per_week_sufficient_sensor_data` (3), not `min_valid_days_per_week_arm_swing` (2).
- One-year SRMs use the trends fitted on data up to week 50 (`phased`); two-year SRMs use the trends fitted on all data (`full`) (`5.srm.ipynb`, figure cell with `comparison_method`). Methods do not describe this distinction.
