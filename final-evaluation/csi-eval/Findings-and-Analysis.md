# Findings and Analysis — December 6 CSI case study

## Start here for analysis agents

Read the archived CSI groups and metrics below with their device populations in mind. The archived predictions include TX1 and TX2. The provisional accuracy table uses a separate replay of the seven personal devices, with both transmitters excluded before inference. Confirm the physical placements for each recording before treating the device sheet as verified ground truth.

- For a missed match, inspect the pair’s shared stops, directional ranks, and decision in the CSI groups JSON.
- Use the 16:35 and 16:40 runs as a case study in repeatability. The 16:14 folder contains raw captures and a live coverage log.
- Use the December 7 personal-device evaluation for the primary labeled CSI comparison. [December 7 guide](../final_trials_dec8/Findings-and-Analysis.md)

## Trial inventory

| Capture | Saved evidence | Interpretation |
|---|---|---|
| 16:14 · dec6_t1_9poses | [Raw logs and live coverage](dec6_t1_9poses_20261206-161451/) | A scratch canonicalization recovered 10 timed stop windows and 43,703 observations on channel 6. This archive has no saved inference or trial-specific truth. |
| 16:35 · dec6_t1_9poses | [CSI groups](dec6_t1_9poses_20261206-163525/csi_20261206-173911-443057/epoch_1/csi/groups.json) | Eight windows. Danielle’s laptop and phone shared all eight and ranked each other first under graph walking. Direct CSI ranks were 2 and 1, so it declined the pair. |
| 16:40 · dec6_t1_Lposes | [CSI groups](dec6_t1_Lposes_20261206-164052/csi_20261206-174121-526272/epoch_1/csi/groups.json) | Eight windows. Danielle’s devices again shared all eight. Graph ranks were 1 and 3, and direct ranks were 8 and 8. Both methods declined the pair. |

## Provisional pairwise evaluation

I reproduced the personal-device replay with the archived window maps and CSI settings, excluding TX1 and TX2 before scoring. The calculation assumes the December 6 device sheet applies to both runs. It lists Danielle’s pair, Isabella’s pair, and Jake’s trio, for five true pairs per run. The archived matching settings allow groups of up to two devices. [Device sheet](../../wisniff/src/devices_dec6.csv) · [Previously rendered provisional F1 table](../../docs/uml-output/csi-f1-case-study.png)

| Run | Method | TP | FP | FN | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|
| 16:35 | Direct CSI | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| 16:35 | CSI graph walking | 1 | 2 | 4 | 0.333 | 0.200 | 0.250 |
| 16:40 | Direct CSI | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| 16:40 | CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |

The equal-trial mean F1 is 0.000 for direct CSI and 0.125 for graph walking. Graph walking recovered Danielle’s pair in the 16:35 replay and also reported two cross-group pairs. In the 16:40 replay it recovered none of the listed true pairs. [16:35 personal-device graph](../results-analysis/csi-slide-figures/csi-device-similarity-case-study-163525.png)

## What remains to verify

- Confirm the device sheet applies to each run and document the positions and heights before comparing layouts. Both saved inference runs reference Lposer.csv in metadata, and their canonical stops lack coordinates. Height is a hypothesis rather than an isolated experimental variable.
- Use the 16:14 recording as an additional replay once its placement labels are confirmed. Keep the capture recorded once in any aggregate.
