# December 11 breaking-point tests

## Start here for analysis agents

Use the verified-stop tables for the main comparison. The 3-ft and 7-ft recordings lack verified stop events and are exploratory time-window runs. The setup table links to the per-trial RSSI, CSI, and fusion summaries. The diagnostic section at the end traces ranking, nomination, and grouping on the 1-ft and 4-ft recordings.

- Use the supplied per-trial truth under inputs and score final pairs against all seven labeled devices. Check the recorded window type before pooling results.
- Keep the shipped settings in the primary table distinct from the later diagnostic sweeps. A higher F1 in the diagnostic describes the same recordings used to choose those settings.
- Treat the distance labels as capture labels until the experimenters confirm the physical measurement and placement controls.

We ran RSSI, CSI, and three-device fusion on all five recordings. **Among the three recordings with verified stops, RSSI performed best.** Graph walking at 4 ft gave the highest individual F1 (**0.750**, three correct pairs and zero false matches). Pearson gave the highest pooled F1 across those three runs (**0.381**). No method recovered Jake’s full trio or all three physical groups.

## Setup and coverage

The ground truth supplied for every run was **A** DAN_LAP + DAN_PH, **B** ISA_LAP + ISA_PH, and **C** JAKE_IPD + JAKE_LAP + JAKE_PH. This gives five true pairs out of 21 possible pairs per recording. The distance labels below come from the trial names. The logs do not establish what those distances measured or whether other placement variables stayed fixed.

All captures used **channel 11**. Within each recording, every mode used the same window assignments. The completed 1-ft, 4-ft, and 14-ft runs each had nine verified stops of about 10 seconds. The 3-ft and 7-ft captures were marked incomplete and had empty robot logs. We processed their RF data in occupied 10-second receiver-time windows as an exploratory fallback. Those windows do not establish the receiver’s position or whether it was stopped.

| Trial | Windows used | CSI packets in windows | CSI pairs eligible | RSSI notes | CSI notes | Fusion notes |
|---|---|---:|---:|---|---|---|
| 1 ft | [9 verified stops](inputs/dec11_1ft_20261211-192128/windows.json) | 4,116 | 21 / 21 | [RSSI](rssi/dec11_1ft_20261211-192128/rssi-channel11-stop-windows/summary.md) | [CSI](csi/dec11_1ft_20261211-192128/csi-channel11-stop-windows/summary.md) | [Fusion](fusion/dec11_1ft_20261211-192128/fusion-three-channel11-stop-windows/summary.md) |
| 3 ft | [7 fixed time windows](inputs/dec11_3ft_20261211-190604/windows.json) | 2,112 | 21 / 21 | [RSSI](rssi/dec11_3ft_20261211-190604/rssi-channel11-time-windows-10s/summary.md) | [CSI](csi/dec11_3ft_20261211-190604/csi-channel11-time-windows-10s/summary.md) | [Fusion](fusion/dec11_3ft_20261211-190604/fusion-three-channel11-time-windows-10s/summary.md) |
| 4 ft | [9 verified stops](inputs/dec11_4ft_20261211-191506/windows.json) | 3,661 | 21 / 21 | [RSSI](rssi/dec11_4ft_20261211-191506/rssi-channel11-stop-windows/summary.md) | [CSI](csi/dec11_4ft_20261211-191506/csi-channel11-stop-windows/summary.md) | [Fusion](fusion/dec11_4ft_20261211-191506/fusion-three-channel11-stop-windows/summary.md) |
| 7 ft | [17 fixed time windows](inputs/dec11_7ft_real_20261211-185550/windows.json) | 10,201 | 21 / 21 | [RSSI](rssi/dec11_7ft_real_20261211-185550/rssi-channel11-time-windows-10s/summary.md) | [CSI](csi/dec11_7ft_real_20261211-185550/csi-channel11-time-windows-10s/summary.md) | [Fusion](fusion/dec11_7ft_real_20261211-185550/fusion-three-channel11-time-windows-10s/summary.md) |
| 14 ft | [9 verified stops](inputs/dec11_14ft_20261211-192759/windows.json) | 2,987 | 21 / 21 | [RSSI](rssi/dec11_14ft_20261211-192759/rssi-channel11-stop-windows/summary.md) | [CSI](csi/dec11_14ft_20261211-192759/csi-channel11-stop-windows/summary.md) | [Fusion](fusion/dec11_14ft_20261211-192759/fusion-three-channel11-stop-windows/summary.md) |

The CSI minimum was three valid packets per device per window, with three usable windows per device and three shared windows per pair. Standalone RSSI also required three packets per device per window and three usable windows per device. It used K=3 for graph walking and K=2 for the shipped Pearson baseline. Fusion used the experimental three-device policy with the project’s K=2 RSSI evidence export and CSI graph evidence. It accepts an isolated pair or a closed three-device component. [RSSI settings](inputs/rssi-config.json) · [CSI settings](inputs/csi-config.json) · [Channel-11 profile](inputs/csi-profile-channel11.json) · [Fusion RSSI settings](inputs/fusion-rssi-config.json)

## Pairwise precision, recall, and F1

We score the pairs implied by each method’s final groups against all five true pairs per trial. TP counts correct reported pairs, FP counts false reported pairs, and FN counts missed true pairs, including withheld links. Precision is **TP / (TP + FP)**, recall is **TP / (TP + FN)**, and F1 is **2TP / (2TP + FP + FN)**. A dash indicates undefined precision when no pairs were reported. Standalone CSI’s assessed-device evaluation is available in its run folder. The tables below use the full trial for every method.

### Verified-stop trials

| Trial | Method | TP | FP | FN | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|
| 1 ft | RSSI Pearson (K=2) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 1 ft | RSSI graph walking (K=3) | 0 | 3 | 5 | 0.000 | 0.000 | 0.000 |
| 1 ft | Direct CSI | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| 1 ft | CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 1 ft | Fusion AND | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 1 ft | Fusion OR | 1 | 2 | 4 | 0.333 | 0.200 | 0.250 |
| 4 ft | RSSI Pearson (K=2) | 2 | 0 | 3 | 1.000 | 0.400 | 0.571 |
| 4 ft | RSSI graph walking (K=3) | 3 | 0 | 2 | 1.000 | 0.600 | 0.750 |
| 4 ft | Direct CSI | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 4 ft | CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 4 ft | Fusion AND | 0 | 0 | 5 | — | 0.000 | 0.000 |
| 4 ft | Fusion OR | 0 | 0 | 5 | — | 0.000 | 0.000 |
| 14 ft | RSSI Pearson (K=2) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 14 ft | RSSI graph walking (K=3) | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 14 ft | Direct CSI | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 14 ft | CSI graph walking | 0 | 3 | 5 | 0.000 | 0.000 | 0.000 |
| 14 ft | Fusion AND | 0 | 0 | 5 | — | 0.000 | 0.000 |
| 14 ft | Fusion OR | 0 | 0 | 5 | — | 0.000 | 0.000 |

### Pooled scores for the three verified-stop trials

Pooled metrics sum TP, FP, and FN across the three recordings before calculating precision, recall, and F1.

| Method | TP | FP | FN | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|
| RSSI Pearson (K=2) | 4 | 2 | 11 | 0.667 | 0.267 | 0.381 |
| RSSI graph walking (K=3) | 4 | 4 | 11 | 0.500 | 0.267 | 0.348 |
| Direct CSI | 2 | 3 | 13 | 0.400 | 0.133 | 0.200 |
| CSI graph walking | 0 | 7 | 15 | 0.000 | 0.000 | 0.000 |
| Fusion AND | 0 | 2 | 15 | 0.000 | 0.000 | 0.000 |
| Fusion OR | 1 | 2 | 14 | 0.333 | 0.067 | 0.111 |

### Exploratory time-window trials

These results use receiver-time bins and are excluded from the pooled verified-stop comparison.

| Trial | Method | TP | FP | FN | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|---:|
| 3 ft | RSSI Pearson (K=2) | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 3 ft | RSSI graph walking (K=3) | 1 | 2 | 4 | 0.333 | 0.200 | 0.250 |
| 3 ft | Direct CSI | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 3 ft | CSI graph walking | 1 | 1 | 4 | 0.500 | 0.200 | 0.286 |
| 3 ft | Fusion AND | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| 3 ft | Fusion OR | 0 | 0 | 5 | — | 0.000 | 0.000 |
| 7 ft | RSSI Pearson (K=2) | 2 | 1 | 3 | 0.667 | 0.400 | 0.500 |
| 7 ft | RSSI graph walking (K=3) | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 7 ft | Direct CSI | 0 | 1 | 5 | 0.000 | 0.000 | 0.000 |
| 7 ft | CSI graph walking | 0 | 2 | 5 | 0.000 | 0.000 | 0.000 |
| 7 ft | Fusion AND | 0 | 0 | 5 | — | 0.000 | 0.000 |
| 7 ft | Fusion OR | 0 | 0 | 5 | — | 0.000 | 0.000 |

## Trends and trial notes

- **1 ft.** All seven devices had at least three CSI packets at all nine stops. Both standalone CSI methods and RSSI graph walking recovered zero true pairs. Pearson and fusion OR each recovered one true link. OR’s reported trio included Danielle’s phone and two of Jake’s devices, so it also reported two false pairs. Full coverage by itself did not produce correct groups.
- **4 ft.** RSSI graph walking correctly grouped Danielle’s two devices, Isabella’s two devices, and Jake’s iPad–laptop pair. Jake’s phone remained separate even though it had usable data at eight stops. Direct CSI found Jake’s laptop–phone pair and made one cross-group match.
- **14 ft.** RSSI Pearson, RSSI graph walking, and direct CSI each found one true pair and made one false match (F1 0.286). The RSSI methods found Jake’s iPad–phone pair, while direct CSI found Jake’s iPad–laptop pair. Danielle’s and Isabella’s phones still had usable CSI at seven of nine stops.
- **3 ft and 7 ft, exploratory.** RSSI graph walking and CSI graph walking each found one true pair at 3 ft. At 7 ft, Pearson found Danielle’s pair and Jake’s iPad–laptop pair, plus one false match. The missing robot logs prevent a like-for-like comparison with the verified-stop results.
- **Fusion.** On the three verified-stop runs, OR proposed 25 links, nine of them correct. It ultimately reported only the mixed trio at 1 ft, which contained one correct pair. At 4 ft and 14 ft, OR proposed four correct links each, but false links connected all seven devices and the grouping rule withheld the entire component. AND reported two pairs across the verified-stop runs, both false. Agreement between the two signals did not guarantee a correct match.

**What this says about a breaking point.** All 21 CSI pairs qualified in every verified-stop trial, so the main limitation here was which devices looked similar. The 4-ft run outperformed both 1 ft and 14 ft on RSSI graph walking. With one verified run per labeled condition and no confirmed placement record, these results do not establish a distance threshold. Repeated runs with documented placements would help separate a distance effect from run-to-run variation.

[Machine-readable per-trial metrics and pair memberships](trial-metrics.json)

## Diagnostic replay of similarity ranking and grouping

**Scope.** This diagnostic reuses the 1-ft and 4-ft recordings. Both have nine verified receiver stops, channel 11, the same seven device IDs, and five labeled true pairs per recording. The original run settings and outputs remain the reference for the tables above. The diagnostic configurations were chosen after inspecting these recordings, so their results describe these two captures. [1-ft stop map and labels](inputs/dec11_1ft_20261211-192128/) · [4-ft stop map and labels](inputs/dec11_4ft_20261211-191506/)

### Methodology

| Variable | Values tested | What it changes |
|---|---|---|
| Minimum packets per device per stop | 3 and 5 | Changes which device–stop measurements contribute to the similarity scores. For each threshold, recompute RSSI and CSI features and scores. |
| Positive nominations per device | 1, 2, and 3 for Pearson. 2 and 3 for RSSI graph walking. | Changes which pairs enter the mutual-candidate graph. Within a packet-threshold setting, reuse the exact same scores. A pair becomes a candidate when both devices nominate each other. |
| Maximum final group size | 2 for the shipped Pearson baseline. 3 for the trio experiments and RSSI graph walking. | Changes the largest group that can be reported. With the cap fixed at 3, compare two versus three nominations to isolate the nomination limit. |
| Selection among competing groups | Current greedy clique selection versus maximum summed edge weight over disjoint, size-limited cliques | Tests whether choosing a different partition helps after nominations are fixed. The maximum-weight test uses similarity scores alone. |

Keep the window maps, truth labels, CSI channel and layout, similarity formulas, and score normalization fixed. Keep the minimum at three usable stops per device and three shared stops where the scorer requires shared coverage. Standalone CSI keeps its original mutual-first-choice pairing rule in this diagnostic. The observed OR candidates come from the original fusion run.

1. **Rank scores.** List all 21 unordered pairs by descending score. For graph walking, average the two directional scores for this diagnostic ranking only. Keep both directional scores when ranking each device’s nominees. Count how many of the five highest-ranked pairs are true and inspect the endpoint nominations for missed pairs. The top-five list can contain overlapping pairs and is a ranking check.
2. **Trace candidates.** Count true and false links in the mutual-candidate graph and record which true links are rejected at nomination. For fusion OR, use links marked `yes` before the connected-component rule.
3. **Score final groups.** Expand each reported group into unordered pairs and compute TP, FP, FN, precision, recall, and F1 against all five true pairs. Count omitted true links as misses. Track Jake’s exact trio separately.

To reproduce the RSSI nomination ablation with the existing functions, pass `nomination_limit + 1` as the `max_devices` argument to `mutual_topk` when forming the candidate graph. Then pass the actual final group-size cap separately to `clique_constellations`. For the three-nomination, three-device test these arguments are 4 and 3, respectively. This was an in-memory diagnostic. A future independent nomination setting would need to expose those controls separately. [RSSI scoring pipeline](../../implementation/colocation/pipeline.py) · [Mutual nominations and clique selection](../../implementation/colocation/grouping.py) · [CSI similarity and pair decisions](../../implementation/colocation/csi.py)

### Findings

| Pearson replay | Packets per stop | Nominations / final group cap | 1-ft TP / FP / FN | 1-ft F1 | 4-ft TP / FP / FN | 4-ft F1 |
|---|---:|---:|---:|---:|---:|---:|
| Shipped baseline | 3 | 1 / 2 | 1 / 1 / 4 | 0.286 | 2 / 0 / 3 | 0.571 |
| Trio cap | 3 | 2 / 3 | 1 / 1 / 4 | 0.286 | 2 / 1 / 3 | 0.500 |
| Three nominations | 3 | 3 / 3 | 2 / 1 / 3 | 0.500 | 5 / 0 / 0 | **1.000** |
| Three nominations | 5 | 3 / 3 | 5 / 0 / 0 | **1.000** | 5 / 0 / 0 | **1.000** |

- **4-ft RSSI isolated a nomination bottleneck.** Four of Pearson’s five highest scores were true pairs. Jake’s iPad ranked his laptop first (0.756), Danielle’s phone second (0.741), and his own phone third (0.714). With two nominations, the iPad–phone pair never entered the graph and the trio was missing its third edge. With three nominations and the same scores, all five true links became candidates. Both Pearson and RSSI graph walking recovered all three exact groups. Graph walking rose from F1 0.750 to 1.000 at the three-packet threshold. Maximum-weight selection on the original candidates did not improve either RSSI result at 4 ft. [Saved 4-ft RSSI scores](rssi/dec11_4ft_20261211-191506/rssi-channel11-stop-windows/epoch_1/rssi/device_similarity.csv)
- **1-ft Pearson depended on the packet filter as well.** With three nominations and a cap of three, increasing the minimum from three to five packets excluded one stop for Jake’s iPad and changed the ranking of its partners. The mutual-candidate graph went from four to five true links and the final groups recovered all five. With five packets and the shipped one-nomination rule, Pearson still recovered only two true links (F1 0.571). [Saved 1-ft RSSI scores](rssi/dec11_1ft_20261211-192128/rssi-channel11-stop-windows/epoch_1/rssi/device_similarity.csv)
- **1-ft direct CSI showed a ranking problem.** All 21 pairs were eligible at both thresholds. At three packets, zero of the top five scores were true links, and the final output contained one false pair. At five packets, one true link entered the top five and was reported alongside one false match (F1 0.286). CSI graph walking recovered zero true pairs at both thresholds. Changing the packet filter helped direct CSI slightly on this run. The CSI rankings still favored cross-group links. [Saved 1-ft CSI pair evidence](csi/dec11_1ft_20261211-192128/csi-channel11-stop-windows/epoch_1/csi/groups.json)
- **4-ft fusion OR lost correct links during final grouping.** Four of its eight candidate links were true. The four false links connected all seven devices, so the component rule withheld all seven. This is a separate failure after nomination. [Saved 4-ft fusion candidates and decisions](fusion/dec11_4ft_20261211-191506/fusion-three-channel11-stop-windows/epoch_1/fusion_three.json)

### Recommendations

- **Test nomination limits of two and three separately from group size.** Keep the final cap at three and the scorer fixed when comparing them.
- **Compare three and five packets per stop on fresh labeled runs.** Cross both thresholds with both nomination limits. Keep the shipped settings as a reference and choose the settings before scoring the new labels.
- **Report three stages for each method.** Show true pairs in the top five, correct and false mutual candidates, then final pairwise F1 and exact trio recovery.
- **Prioritize CSI feature quality when false pairs dominate the ranking.** Keep the CSI grouping rule fixed while testing whether the measurements separate true pairs more reliably.
- **Keep fusion’s candidate and final results visible.** Track correct links withheld because of cross-group conflicts before changing how fusion handles them.
