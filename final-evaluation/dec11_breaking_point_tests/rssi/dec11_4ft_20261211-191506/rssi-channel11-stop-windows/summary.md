# RSSI inference for dec11_4ft_20261211-191506

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI graph walking (K=3) | 3 | 0 | 2 | 1.000 | 0.600 | 0.750 |
| RSSI Pearson (K=2) | 2 | 0 | 3 | 1.000 | 0.400 | 0.571 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **RSSI graph walking (K=3)** correct pairs: DAN_LAP–DAN_PH, ISA_LAP–ISA_PH, JAKE_IPD–JAKE_LAP. False pairs: none.
- **RSSI Pearson (K=2)** correct pairs: ISA_LAP–ISA_PH, JAKE_LAP–JAKE_PH. False pairs: none.

[Predictions](epoch_1/rssi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_4ft_20261211-191506/windows.json) · [Ground truth](../../../inputs/dec11_4ft_20261211-191506/truth.json)
