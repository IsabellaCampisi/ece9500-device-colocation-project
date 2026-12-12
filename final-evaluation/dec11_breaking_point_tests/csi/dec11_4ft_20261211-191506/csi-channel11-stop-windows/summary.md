# CSI inference for dec11_4ft_20261211-191506

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Direct CSI | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **Direct CSI** correct pairs: JAKE_LAP–JAKE_PH. False pairs: DAN_LAP–JAKE_IPD.
- **CSI graph walking** correct pairs: none. False pairs: DAN_PH–JAKE_LAP, ISA_LAP–JAKE_PH.

[Predictions](epoch_1/csi/groups.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_4ft_20261211-191506/windows.json) · [Ground truth](../../../inputs/dec11_4ft_20261211-191506/truth.json)
