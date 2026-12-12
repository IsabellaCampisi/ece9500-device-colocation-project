# Findings and Analysis — Corrected December 2–3 RSSI plots

## Start here for analysis agents

Use this folder as the reference for the five December 2–3 RSSI captures. The refactored and fixed folders are replays of the same recordings. Use the fixed plots for presentations and count each recording once.

- Start with the per-trial groups.json, config_used.json, device_similarity.csv, and truth.jsonl files. Treat the score CSV as similarity evidence and the group file as the reported partition.
- Use the four labeled devices for pairwise evaluation. Record the capture ID, usable epoch, device population, and group-size limit when comparing runs.
- The saved evaluation.json scores graph output on labeled devices. Pearson metrics below were recomputed from baseline_groups against the same labels.

## Setup and scoring

Ground truth is the trio **LAP1–PH2–TB** and the singleton **PH1** in all five recordings. This yields three true pairs per trial. Pairwise precision and recall use the final reported pairs, and pooled F1 sums TP, FP, and FN before calculation.

The configuration and window map match the refactored version. Across all five saves, the score CSVs, groups, and coverage summaries match exactly. The fixed plots use receiver-clock capture order. For the T4 square run the plotted order is 0, 2, 4, 6, 7, 8, 10, 12, 14, 15. Only the plot ordering changed.

## Trial results

| Recording | Usable epoch / stops | Graph reported groups with links | Pearson reported groups with links | Graph F1 | Pearson F1 |
|---|---:|---|---|---:|---:|
| [December 2 T3](dec2t3_20261202-225136/rssi_20261208-031404-791469/epoch_2/rssi/groups.json) | epoch_2 / 11 | PH1–PH2–TB | LAP1–TB | 0.333 | 0.500 |
| [T3 · 3-pose label](dec2t3_3poses_20261202-231304/rssi_20261208-031404-634805/epoch_1/rssi/groups.json) | epoch_1 / 4 | LAP1–TB, PH1–PH2 | LAP1–TB | 0.400 | 0.500 |
| [T3 · 6-pose label](dec2t3_6poses_20261202-230627/rssi_20261208-031404-719265/epoch_1/rssi/groups.json) | epoch_1 / 7 | PH1–PH2–TB | PH1–PH2 | 0.333 | 0.000 |
| [T4 square](dec2t4_square_20261202-234934/rssi_20261208-031406-752791/epoch_1/rssi/groups.json) | epoch_1 / 10 | LAP1–PH2, PH1–TB | PH2–TB | 0.400 | 0.500 |
| [T5 square](dec2t5_square_20261203-000234/rssi_20261208-031407-841035/epoch_1/rssi/groups.json) | epoch_1 / 10 | LAP1–PH1–TB | LAP1–TB | 0.333 | 0.500 |

| Method | TP | FP | FN | Pooled precision | Pooled recall | Pooled F1 |
|---|---:|---:|---:|---:|---:|---:|
| Graph | 5 | 8 | 10 | 0.385 | 0.333 | 0.357 |
| Pearson | 4 | 1 | 11 | 0.800 | 0.267 | 0.400 |

## Findings and next checks

- **December 2 T3.** Epoch 1 lacked labeled stops. Use epoch 2 to score this recording.
- **T3 · 3-pose label.** Four recorded stops include the initial stop.
- **T3 · 6-pose label.** Pearson’s reported PH1–PH2 pair is a cross-group match.
- **T4 square.** Graph walking returned the correct number of groups but one pair was wrong.
- **T5 square.** The group reported as a trio included the singleton PH1.

Graph walking recovered one true pair in every run but reported eight false pairs overall. All three groups it reported as trios included the singleton PH1. Pearson recovered four true pairs with one false match. Every personal device passed the RSSI device-level coverage gate in each of these five runs.

The 4-stop and 7-stop recordings show that extra stops do not guarantee better matches. These are different recordings, so the table cannot isolate the effect of stop count or route shape.

[Refactored December 2–3 RSSI runs](../rssi_experiments_refactored/Findings-and-Analysis.md) · [Historical December 2–3 RSSI runs](../rssi_experiments_unrefactored/Findings-and-Analysis.md)
