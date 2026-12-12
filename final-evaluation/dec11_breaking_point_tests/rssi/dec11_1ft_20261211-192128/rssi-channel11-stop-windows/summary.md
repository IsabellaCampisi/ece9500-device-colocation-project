# RSSI inference for dec11_1ft_20261211-192128

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI graph walking (K=3) | 0 | 3 | 5 | 0.000 | 0.000 | 0.000 |
| RSSI Pearson (K=2) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **RSSI graph walking (K=3)** correct pairs: none. False pairs: DAN_LAP–ISA_PH, DAN_PH–JAKE_IPD, ISA_LAP–JAKE_LAP.
- **RSSI Pearson (K=2)** correct pairs: JAKE_LAP–JAKE_PH. False pairs: DAN_LAP–JAKE_IPD.

[Predictions](epoch_1/rssi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_1ft_20261211-192128/windows.json) · [Ground truth](../../../inputs/dec11_1ft_20261211-192128/truth.json)
