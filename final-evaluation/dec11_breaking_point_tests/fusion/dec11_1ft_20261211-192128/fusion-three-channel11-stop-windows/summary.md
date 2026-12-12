# FUSION inference for dec11_1ft_20261211-192128

9 verified receiver stops.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| Three-device fusion AND | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| Three-device fusion OR | 1 | 2 | 4 | 0.333 | 0.200 | 0.250 |

TP, FP and FN count unordered pairs implied by final groups. Precision is undefined when the method reports zero pairs.

- **AND** proposed 2 links (0 correct) and withheld 0 devices. Conflicting component sizes: none.
- **OR** proposed 7 links (1 correct) and withheld 4 devices. Conflicting component sizes: [4].

- **Three-device fusion AND** correct pairs: none. False pairs: DAN_LAP–ISA_PH, DAN_PH–JAKE_IPD.
- **Three-device fusion OR** correct pairs: JAKE_IPD–JAKE_PH. False pairs: DAN_PH–JAKE_IPD, DAN_PH–JAKE_PH.

[Predictions](epoch_1/fusion_three.json) · [Full-trial metrics](epoch_1/full_trial_metrics.json) · [Shared window map](../../../inputs/dec11_1ft_20261211-192128/windows.json) · [Ground truth](../../../inputs/dec11_1ft_20261211-192128/truth.json)
