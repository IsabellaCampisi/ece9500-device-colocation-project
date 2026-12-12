# RSSI inference for dec11_14ft_20261211-192759

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI graph walking (K=3) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| RSSI Pearson (K=2) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **RSSI graph walking (K=3)** correct pairs: JAKE_IPD–JAKE_PH. False pairs: DAN_LAP–ISA_PH.
- **RSSI Pearson (K=2)** correct pairs: JAKE_IPD–JAKE_PH. False pairs: DAN_PH–ISA_PH.

[Predictions](epoch_1/rssi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_14ft_20261211-192759/windows.json) · [Ground truth](../../../inputs/dec11_14ft_20261211-192759/truth.json)
