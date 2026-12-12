# Findings and Analysis — December 11 longer-stop U patrol

## Start here for analysis agents

Use this follow-up to evaluate **packet and stop coverage**. The 19:37 run has saved RSSI and CSI predictions. The earlier 17:44 patrol has separate, confirmed truth. Ask for physical group labels for the 19:37 recording before computing its accuracy or copying ground truth across captures. [Earlier patrol and labeled analysis](../Findings-and-Analysis.md)

- Match RSSI and CSI by recording and receiver window map. Both saved runs here have identical window maps.
- The unfinished CSI directory contains a window map from the channel-6 profile attempt. Use the completed channel-11 replay for predictions.
- The availability of enough packets tests eligibility. Correct group membership requires an independent placement label.

## Coverage comparison

The robot logs show the same sequence of six drive segments and two turns, with six capture stops in each recording. The logged dwell increased from roughly 3 to 10 seconds. Changes in device traffic or placement were not independently controlled in the logs. [19:37 robot log](../../../wisniff/src/trials/dec11_upose_20261211-193713/raw_UNO.log) · [17:44 robot log](../../../wisniff/src/trials/u_patrol04_dec11_20261211-174423/raw_UNO.log)

| Run | Time per stop | Valid CSI packets inside stops | Isabella’s phone qualifying stops | Jake’s phone qualifying stops |
|---|---:|---:|---:|---:|
| 17:44 earlier patrol | ~3 s | 1,162 | 2 / 6 | 2 / 6 |
| 19:37 follow-up | ~10 s | 3,971 | 6 / 6 | 6 / 6 |

A qualifying stop has at least three packets for the device. At 19:37 all seven devices qualified at every stop for both RSSI and CSI. Both CSI methods returned decisions without insufficient-coverage abstentions. [Saved CSI coverage](csi/dec11_upose_20261211-193713/csi-channel11-replay/epoch_1/csi/coverage.json) · [Saved RSSI coverage](rssi/dec11_upose_20261211-193713/rssi_20261212-145307-328607/epoch_1/rssi/observations_summary.json)

## Saved predictions

| Method | Reported pairs |
|---|---|
| RSSI graph walking | DAN_PH–JAKE_IPD and ISA_LAP–JAKE_PH |
| RSSI Pearson | DAN_PH–JAKE_IPD and JAKE_LAP–JAKE_PH |
| Direct CSI | DAN_LAP–ISA_LAP and JAKE_IPD–JAKE_LAP |
| CSI graph walking | JAKE_LAP–JAKE_PH |

Unpaired devices appear as singletons in the saved groups. There is no saved fusion result for this follow-up. The results support using longer dwell to address the observed coverage gap. Compare pairwise accuracy after confirming the physical groups for this specific run. [RSSI predictions](rssi/dec11_upose_20261211-193713/rssi_20261212-145307-328607/epoch_1/rssi/groups.json) · [CSI predictions](csi/dec11_upose_20261211-193713/csi-channel11-replay/epoch_1/csi/groups.json)
