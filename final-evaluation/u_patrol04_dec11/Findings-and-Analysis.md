# Findings and Analysis

## Start here for analysis agents

Start with the original 17:44 patrol, then compare the two-packet RSSI replay and the channel-11 CSI and fusion replays below. Use the full-trial scores for cross-method comparisons. The CSI evaluation JSON also has an assessed-device score, which can omit true pairs involving withheld phones.

- Keep the packet threshold per stop, usable stops per device, shared stops per pair, and maximum group size distinct.
- The two-stop CSI comparisons include four December 7 recordings as a separate check. Keep the settings and populations explicit when citing a score.
- For the later 19:37 patrol, use the separate [longer-stop follow-up guide](longer_stops_u_patrol04_dec11/Findings-and-Analysis.md). Its verified coverage comparison can be used independently of any accuracy claim.

This document summarizes the labeled December 11 patrol recording and its RSSI, CSI, and fusion replays. It also records the CSI stop-coverage sensitivity check on the four labeled December 7 recordings.

**Main findings.** The December 11 capture contained CSI on channel 11. Once the profile matched, CSI ran successfully. For RSSI, Pearson with two packets per stop and K=3 reached F1 **0.889** on this recording. Lowering the CSI shared-stop requirement to two admitted more pairs but reduced accuracy here and left the December 7 results unchanged.

## RSSI replay with two packets per stop and K=3

This replay uses the existing `u_patrol04_dec11_20261211-174423` recording and its six receiver-stop windows. The new run is named `rssi-replay-min2-k3`. Ground truth for evaluation is Danielle’s laptop and phone, Isabella’s laptop and phone, and Jake’s iPad, laptop, and phone. Those groups contain five true pairs. [Ground truth](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/rssi/rssi-replay-min2-k3/truth.json) · [Stop map](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/windows.json)

### Settings

- **Packet threshold.** `rssi.min_packets_per_device_pose = 2` lets both methods use a device’s measurement at stops with at least two packets.
- **Group-size limit.** `grouping.pearson_max_devices_per_group = 3` opts Pearson into trio grouping. `grouping.max_devices_per_group = 3` sets the same limit for graph walking.
- **Stop coverage.** Each device still needs at least three usable stops. Pearson also requires at least three shared stops for a pair. [Replay configuration](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/rssi/rssi-replay-min2-k3/config.json)

### Results

| Run | Method | Correct pairs | False matches | Missed pairs | Pairwise F1 |
|---|---|---:|---:|---:|---:|
| Original RSSI, 3 packets per stop | Pearson K=2 | 2 | 0 | 3 | 0.571 |
| Original RSSI, 3 packets per stop | Graph walking K=3 | 2 | 0 | 3 | 0.571 |
| Replay, 2 packets per stop | Pearson K=3 | 4 | 0 | 1 | **0.889** |
| Replay, 2 packets per stop | Graph walking K=3 | 2 | 1 | 3 | 0.500 |

The original standalone run reported Danielle’s pair and Jake’s iPad–laptop pair under both methods. In the replay, **Pearson recovered Danielle’s pair and Jake’s complete trio**. Isabella’s pair remained split because her phone was heard at only P4 and P6. Jake’s phone had exactly two packets at P1–P4 and enough packets at P5 and P6. The lower packet threshold made all six stops usable for Jake’s phone. K=3 allowed Pearson to report all three of Jake’s devices together. [Replay decisions](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/rssi/rssi-replay-min2-k3/groups.json) · [Coverage and settings](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/rssi/rssi-replay-min2-k3/observations_summary.json) · [Evaluation metrics](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three_20261211-181540-388488/epoch_1/rssi/rssi-replay-min2-k3/evaluation.json)

Graph walking recovered Danielle’s pair and Jake’s laptop–phone pair. It also incorrectly linked Isabella’s laptop with Jake’s iPad. In the diagnostic sweep on this recording, one packet per stop gave the same output as two because no device–stop cell contained exactly one packet. Pearson K=2 stayed at F1 0.571 at both thresholds. This is a result from one recording.

## Why the CSI run stopped

The recording contains 7,262 channel-11 packets with 52 CSI magnitudes, including 1,162 packets in the six stop windows. The CSI run stopped because its profile expected channel 6. A diagnostic replay with a channel-11 profile completed. Direct CSI recovered two correct pairs and graph walking recovered one correct pair and one false match. Both still withheld Isabella’s and Jake’s phones for insufficient stop coverage under the CSI settings. The original failed attempts were retained alongside the successful channel-11 replays.

## Channel-11 CSI and three-device fusion

| Method | Correct pairs | False matches | Full-trial pairwise F1 |
|---|---:|---:|---:|
| Direct CSI | 2 | 0 | 0.571 |
| CSI graph walking | 1 | 1 | 0.286 |
| Fusion AND | 1 | 0 | 0.333 |
| Fusion OR | 0 | 0 | 0.000 |

AND reported Jake’s iPad–laptop pair. OR proposed six links, two of them correct, but the links formed a five-device conflict and the grouping rule withheld that set. Fusion reused the earlier RSSI settings with three packets per stop. The RSSI replay above used two packets per stop. The full-trial scores count missed links involving withheld devices. The standalone CSI evaluation JSON also includes scores restricted to assessed devices, which use a different denominator. [CSI results](csi/u_patrol04_dec11_20261211-174423/csi-channel11-replay/summary.md) · [Fusion results](three-device-fusion/u_patrol04_dec11_20261211-174423/fusion-three-channel11-replay/summary.md)

## Does requiring two CSI stops help?

CSI has two coverage settings. `min_windows` is the number of usable stops each device needs. `min_shared` is the number of usable stops the two devices need in common. All sensitivity comparisons kept `min_packets = 3` per device per stop and reused the same recordings and stop maps.

| CSI minimum stops per device / shared per pair | December 11 eligible pairs | December 11 direct F1 | December 11 graph-walking F1 | December 7 eligible pair occurrences | December 7 direct pooled F1 | December 7 graph-walking pooled F1 |
|---|---:|---:|---:|---:|---:|---:|
| 3 / 3 (default) | 10 / 21 | **0.571** | 0.286 | 50 / 50 | 0.190 | 0.174 |
| 2 / 3 | 10 / 21 | **0.571** | **0.333** | 50 / 50 | 0.190 | 0.174 |
| 2 / 2 | 20 / 21 | 0.000 | 0.250 | 50 / 50 | 0.190 | 0.174 |

At 2 / 2 on December 11, direct CSI dropped both correct matches and reported two false ones. With more eligible pairs, a device’s highest-ranked match can change. The 2 / 3 setting kept the same eligible pairs and removed one graph-walking false match. Graph walking can change its rankings when newly eligible devices contribute to the graph, even if pair eligibility stays the same. All four December 7 runs already had full pair coverage, and their final predictions were identical across all three settings. The sensitivity replays ran in memory. The saved channel-11 outputs use 3 / 3. [December 7 labeled replays](../results-analysis/people-only/)

**Analysis decision.** Keep three shared CSI stops as the default. Two shared stops increased coverage on this recording but did not improve pair recovery across the checked runs. Treat the RSSI Pearson result at two packets and K=3 as a finding for this recording. A separate set of labeled recordings would be needed to judge whether that gain carries over.
