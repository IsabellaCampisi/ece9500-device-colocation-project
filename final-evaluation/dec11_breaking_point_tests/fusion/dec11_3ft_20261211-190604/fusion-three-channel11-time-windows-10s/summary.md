# FUSION inference for dec11_3ft_20261211-190604

7 occupied fixed 10-second receiver-time windows. The capture has no verified stops, so treat these metrics as exploratory.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Three-device fusion AND | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| Three-device fusion OR | 0 | 0 | 5 | — | 0.000 | 0.000 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **AND** proposed 1 links (0 correct) and withheld 0 devices. Conflicting component sizes: none.
- **OR** proposed 11 links (5 correct) and withheld 7 devices. Conflicting component sizes: [7].

- **Three-device fusion AND** correct pairs: none. False pairs: DAN_LAP–ISA_LAP.
- **Three-device fusion OR** correct pairs: none. False pairs: none.

[Predictions](epoch_1/fusion_three.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_3ft_20261211-190604/windows.json) · [Ground truth](../../../inputs/dec11_3ft_20261211-190604/truth.json)
