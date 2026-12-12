# RSSI inference for dec11_3ft_20261211-190604

7 occupied fixed 10-second receiver-time windows. The capture has no verified stops, so treat these metrics as exploratory.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI graph walking (K=3) | 1 | 2 | 4 | 0.333 | 0.200 | 0.250 |
| RSSI Pearson (K=2) | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **RSSI graph walking (K=3)** correct pairs: JAKE_IPD–JAKE_LAP. False pairs: DAN_LAP–ISA_LAP, DAN_PH–ISA_PH.
- **RSSI Pearson (K=2)** correct pairs: none. False pairs: DAN_LAP–ISA_LAP, ISA_PH–JAKE_IPD.

[Predictions](epoch_1/rssi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_3ft_20261211-190604/windows.json) · [Ground truth](../../../inputs/dec11_3ft_20261211-190604/truth.json)
