# Findings and Analysis — Labeled evaluation and presentation results

## Start here for analysis agents

For final-report reading order and evidence checks, see [AGENTS.md](AGENTS.md).

Use cohort **dec7_people** in the trial-results CSV for the main RSSI, CSI, and fusion comparison. Open the per-trial truth and group exports before interpreting individual links. The CSV also contains the original candidate population and earlier labeled RSSI cohorts. Keep each population and recording distinct.

- [Analysis](Analysis.md) explains scoring, the replay design, and configuration sensitivity. [Results Brief](Results-Brief.md) is the presentation summary.
- [Per-trial scores](trial-results.csv) preserves pair counts, trial IDs, and epochs. [Sensitivity comparison](dec7-sensitivity.csv) records configuration and population changes. [Personal-device evidence](people-only/) contains the label files and predictions.
- The slide heatmap uses per-recording F1 and a pooled column. Pool TP, FP, and FN before computing pooled F1. Some standalone tables instead give every trial equal weight.

## December 7 personal-device replay

The replay excludes TX1 and TX2 before inference. Each run has four true pairs, yielding 16 true pair occurrences across the four recordings. Jake’s trio and Will’s pair are labeled in all four. DM_IPD is a singleton in the two runs where it appears. The raw and role-corrected runs use the same capture IDs. [Archive comparison](../final_trials_dec8/Findings-and-Analysis.md)

| Method | 20:41 square F1 | 20:56 square F1 | 21:08 square F1 | 21:15 ten-stop F1 | TP / FP / FN pooled | Precision | Recall | Pooled F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| RSSI Pearson (K=2) | 0.333 | 0.000 | 0.667 | 0.400 | 4 / 2 / 12 | 0.667 | 0.250 | 0.364 |
| RSSI Pearson (K=3, exploratory) | 0.333 | 0.333 | 0.667 | 0.333 | 5 / 3 / 11 | 0.625 | 0.312 | 0.417 |
| RSSI graph walking (K=3) | 0.333 | 0.333 | 0.333 | 0.250 | 4 / 6 / 12 | 0.400 | 0.250 | 0.308 |
| Direct CSI | 0.667 | 0.000 | 0.000 | 0.000 | 2 / 3 / 14 | 0.400 | 0.125 | 0.190 |
| CSI graph walking | 0.333 | 0.333 | 0.000 | 0.000 | 2 / 5 / 14 | 0.286 | 0.125 | 0.174 |
| Three-device fusion AND | 0.400 | 0.333 | 0.000 | 0.000 | 2 / 2 / 14 | 0.500 | 0.125 | 0.200 |
| Three-device fusion OR | 0.000 | 0.000 | 0.000 | 0.000 | 0 / 1 / 16 | 0.000 | 0.000 | 0.000 |

- **20:41 square.** Direct CSI returned two correct pairs with no false matches. Fusion OR considered all four true links and two false links. The resulting five-device conflict withheld every device.
- **20:56 square.** Pearson K=2 reported one false link and no true links. Pearson K=3 and three-device AND each reported one true and one false pair.
- **21:08 square.** Pearson reported two correct pairs with no false matches. Neither standalone CSI method recovered a true pair.
- **21:15 ten-stop.** Pearson K=2 found one correct pair with no false matches. Graph-walking RSSI reported one correct and three false pairs.

Pearson K=3 had the highest observed pooled F1 (0.417) in a configuration replay on these same trials. The default Pearson K=2 scored 0.364. None of the listed methods recovered Jake’s complete trio. Direct CSI and CSI graph walking had the same mean trial F1, but direct CSI had fewer false matches and higher pooled F1. [Configuration analysis](Analysis.md#which-configuration-changes-merit-another-test)

## Earlier cohorts in the same CSV

- **dec2_trio.** Five recordings with the same labeled trio and singleton. Use one run per capture, preferably the fixed archive. CSI had zero usable packets from the evaluated devices at the recorded stops. [Fixed RSSI trio cohort](../rssi_experiments_fixed_dec8/Findings-and-Analysis.md) · [Refactored replay](../rssi_experiments_refactored/Findings-and-Analysis.md) · [Historical replay](../rssi_experiments_unrefactored/Findings-and-Analysis.md)
- **dec1_pairs.** Two recordings with two true pairs each. T2 contributes three clock epochs and T3 contributes one. With pair-only RSSI, graph walking scored F1 0.667, 0.667, and 0.000 on the three T2 epochs. Pearson scored 0.000, 0.667, and 0.000. Both scored 0.667 on T3. Keep the T2 epochs together when validating. Those recordings also had no usable CSI from the labeled devices at stops.
- **dec7_original.** Original inference allowed TX1 and TX2 to compete. Its CSV rows record output counts and leave full-manifest accuracy blank. The sensitivity CSV has separate personal-pair-only projections of those outputs. [Original runs](../final_trials_dec8/Findings-and-Analysis.md)

## Next checks

- Validate the Pearson K=3 and CSI tuning results on fresh labeled recordings. These settings were explored on the same data used for the reported comparison.
- Check both the number of correct candidate links and the number that survive grouping before comparing fusion rules.
- Keep the [December 6 CSI case study](../csi-eval/Findings-and-Analysis.md), [December 11 patrol](../u_patrol04_dec11/Findings-and-Analysis.md), and [December 11 breaking-point trials](../dec11_breaking_point_tests/Findings-and-Analysis.md) separate when reporting aggregate accuracy.
