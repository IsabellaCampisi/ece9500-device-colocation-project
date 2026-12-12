# CSI inference for dec11_3ft_20261211-190604

7 occupied fixed 10-second receiver-time windows. The capture has no verified stops, so treat these metrics as exploratory.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Direct CSI | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| CSI graph walking | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **Direct CSI** correct pairs: none. False pairs: DAN_LAP–ISA_LAP, ISA_PH–JAKE_IPD.
- **CSI graph walking** correct pairs: JAKE_LAP–JAKE_PH. False pairs: ISA_PH–JAKE_IPD.

[Predictions](epoch_1/csi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_3ft_20261211-190604/windows.json) · [Ground truth](../../../inputs/dec11_3ft_20261211-190604/truth.json)
