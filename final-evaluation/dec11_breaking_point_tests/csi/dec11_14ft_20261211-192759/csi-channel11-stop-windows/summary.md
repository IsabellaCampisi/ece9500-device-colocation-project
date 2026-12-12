# CSI inference for dec11_14ft_20261211-192759

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Direct CSI | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| CSI graph walking | 0 | 3 | 5 | 0.000 | 0.000 | 0.000 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **Direct CSI** correct pairs: JAKE_IPD–JAKE_LAP. False pairs: DAN_LAP–ISA_LAP.
- **CSI graph walking** correct pairs: none. False pairs: DAN_LAP–ISA_LAP, DAN_PH–JAKE_PH, ISA_PH–JAKE_IPD.

[Predictions](epoch_1/csi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_14ft_20261211-192759/windows.json) · [Ground truth](../../../inputs/dec11_14ft_20261211-192759/truth.json)
