# CSI inference for dec11_7ft_real_20261211-185550

17 occupied fixed 10-second receiver-time windows. The capture has no verified stops, so treat these metrics as exploratory.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Direct CSI | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **Direct CSI** correct pairs: none. False pairs: ISA_PH–JAKE_LAP.
- **CSI graph walking** correct pairs: none. False pairs: DAN_LAP–JAKE_LAP, ISA_LAP–JAKE_IPD.

[Predictions](epoch_1/csi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_7ft_real_20261211-185550/windows.json) · [Ground truth](../../../inputs/dec11_7ft_real_20261211-185550/truth.json)
