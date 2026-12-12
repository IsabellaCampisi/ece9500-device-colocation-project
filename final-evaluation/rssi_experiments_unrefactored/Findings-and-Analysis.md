# Findings and Analysis — Historical December 2–3 RSSI runs

## Start here for analysis agents

Use this archive for provenance and comparison with the historical pipeline. For current metrics and figures, prefer the fixed replay. This archive and the two later folders reuse the same five raw recordings.

- Start with the per-trial groups.json, config_used.json, device_similarity.csv, and truth.jsonl files. Treat the score CSV as similarity evidence and the group file as the reported partition.
- Use the four labeled devices for pairwise evaluation. Record the capture ID, usable epoch, device population, and group-size limit when comparing runs.
- The saved evaluation.json scores graph output on labeled devices. Pearson metrics below were recomputed from baseline_groups against the same labels.

## Setup and scoring

Ground truth is the trio **LAP1–PH2–TB** and the singleton **PH1** in all five recordings. This yields three true pairs per trial. Pairwise precision and recall use the final reported pairs, and pooled F1 sums TP, FP, and FN before calculation.

The saved historical runs used K=2 for graph walking and Pearson. ESP participated in scoring and could take a nomination that otherwise might have gone to a personal device. The table restricts the archived final predictions to the four labeled devices, matching the saved graph evaluation. Removing ESP from final groups cannot recover a match displaced during inference.

## Trial results

| Recording | Usable epoch / stops | Graph reported groups with links | Pearson reported groups with links | Graph F1 | Pearson F1 |
|---|---:|---|---|---:|---:|
| [December 2 T3](dec2t3_20261202-225136/epoch_2/rssi/groups.json) | epoch_2 / 11 | PH1–PH2 | none | 0.000 | 0.000 |
| [T3 · 3-pose label](dec2t3_3poses_20261202-231304/epoch_1/rssi/groups.json) | epoch_1 / 4 | PH1–PH2 | none | 0.000 | 0.000 |
| [T3 · 6-pose label](dec2t3_6poses_20261202-230627/epoch_1/rssi/groups.json) | epoch_1 / 7 | PH2–TB | PH1–PH2 | 0.500 | 0.000 |
| [T4 square](dec2t4_square_20261202-234934/epoch_1/rssi/groups.json) | epoch_1 / 10 | PH1–TB | PH2–TB | 0.000 | 0.500 |
| [T5 square](dec2t5_square_20261203-000234/epoch_1/rssi/groups.json) | epoch_1 / 10 | PH1–TB | LAP1–TB | 0.000 | 0.500 |

| Method | TP | FP | FN | Pooled precision | Pooled recall | Pooled F1 |
|---|---:|---:|---:|---:|---:|---:|
| Graph | 1 | 4 | 14 | 0.200 | 0.067 | 0.100 |
| Pearson | 2 | 1 | 13 | 0.667 | 0.133 | 0.222 |

## Findings and next checks

- **December 2 T3.** Epoch 1 lacked labeled stops. Use epoch 2 to score this recording.
- **T3 · 3-pose label.** Four recorded stops include the initial stop.
- **T3 · 6-pose label.** Pearson’s reported PH1–PH2 pair is a cross-group match.

Pearson found true links in the two square recordings. The graph method’s only true link across the five trials was PH2–TB in the 7-stop recording.

For a controlled comparison, replay identical recordings and hold the candidate population and K fixed. The later archive changes both. The historical graph could report at most one of the trio’s three true links per trial under K=2. [Historical commit ID](git-commit.txt)

[Corrected December 2–3 RSSI plots](../rssi_experiments_fixed_dec8/Findings-and-Analysis.md) · [Refactored December 2–3 RSSI runs](../rssi_experiments_refactored/Findings-and-Analysis.md)
