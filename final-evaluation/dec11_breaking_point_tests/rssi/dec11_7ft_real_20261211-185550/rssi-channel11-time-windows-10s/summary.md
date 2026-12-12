# RSSI inference for dec11_7ft_real_20261211-185550

17 occupied fixed 10-second receiver-time windows. The capture has no verified stops, so treat these metrics as exploratory.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI graph walking (K=3) | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| RSSI Pearson (K=2) | 2 | 1 | 3 | 0.667 | 0.400 | 0.500 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **RSSI graph walking (K=3)** correct pairs: none. False pairs: DAN_PH–JAKE_IPD, ISA_LAP–JAKE_PH.
- **RSSI Pearson (K=2)** correct pairs: DAN_LAP–DAN_PH, JAKE_IPD–JAKE_LAP. False pairs: ISA_LAP–JAKE_PH.

[Predictions](epoch_1/rssi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_7ft_real_20261211-185550/windows.json) · [Ground truth](../../../inputs/dec11_7ft_real_20261211-185550/truth.json)
