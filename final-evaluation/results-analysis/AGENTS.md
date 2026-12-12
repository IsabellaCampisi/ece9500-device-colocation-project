# Final-report results guide

Start with [Findings and Analysis](Findings-and-Analysis.md) for the experiment map, metric conventions, and trial-level evidence. Use [Analysis.md](Analysis.md) for the detailed replay methodology and [Results-Brief.md](Results-Brief.md) for the presentation summary. Confirm report claims against the saved configurations, truth labels, predictions, and evaluation tables.

## Priorities for the final report

1. **Lead with December 11.** Cover all seven December 11 recordings. The [original U patrol](../u_patrol04_dec11/Findings-and-Analysis.md) shows how sparse phone coverage limited inference and how a channel-11 profile enabled CSI. The [longer-stop U patrol](../u_patrol04_dec11/longer_stops_u_patrol04_dec11/Findings-and-Analysis.md) addresses coverage. Both phones went from two to six qualifying stops. Use it as a coverage result until the placements for that recording are confirmed. The [five breaking-point trials](../dec11_breaking_point_tests/Findings-and-Analysis.md) show which misses came from ranking, nomination, or grouping. Use the 1-ft, 4-ft, and 14-ft recordings for the verified-stop comparison. Treat 3 ft and 7 ft as exploratory 10-second receiver-time analyses because the robot stop logs are missing. The distance labels alone do not establish a physical breaking point. [Raw trial collection](../../wisniff/src/trials/)
2. **Use the labeled results here as the cross-method benchmark.** The [per-trial scores](trial-results.csv) under cohort `dec7_people` compare RSSI, CSI, and fusion on the same four recordings. The [personal-device exports](people-only/) contain the truth and predictions. TX1 and TX2 were excluded before ranking. The [original exports guide](../final_trials_dec8/Findings-and-Analysis.md) describes the different candidate population. Cite the shipped settings and exploratory Pearson K=3 replay as separate results. [Sensitivity replays](dec7-sensitivity.csv)
3. **Include December 6 as the CSI case study.** Graph walking found Danielle’s pair at 16:35 and missed it at 16:40. Both devices shared eight usable stops in both runs. Treat the device-sheet-based F1 scores as provisional and discuss height as a hypothesis. The earlier 16:14 recording has raw evidence and no saved inference in the archive. [December 6 guide](../csi-eval/Findings-and-Analysis.md)

December 2–3 RSSI results are supporting historical context. The fixed, refactored, and unrefactored folders repeat the same five captures. Use the fixed replay for current plots, and count each recording once. [Fixed RSSI archive](../rssi_experiments_fixed_dec8/Findings-and-Analysis.md)

## Reporting checks

- Identify the capture, window type, device population, inference method, and settings for every comparison. Use independent ground truth and distinguish verified, provisional, and unlabeled results.
- Use full-trial pairwise scores for cross-method comparison. Count withheld true links as misses. Report assessed-device CSI scores only with their narrower population stated.
- Distinguish similarity ranks, mutual candidates, and final groups. Report exact-trio recovery separately from pairwise F1.
- State whether a summary is mean trial F1 or pooled F1. For pooled F1, sum TP, FP, and FN before calculating the score.
- Present gains from replayed settings as findings on the tested recordings. Reserve claims about deployment settings, height, dwell time, or distance thresholds for independently labeled or controlled follow-up runs.
