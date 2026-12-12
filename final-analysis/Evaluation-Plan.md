# Final report evaluation plan

**Goal.** Show what the robot could measure, how accurately the software recovered known device groups, and where it failed. Use the existing recordings and saved outputs under final-evaluation.

## What changes from Progress Report 2

Progress Report 2 scored RSSI on the early T2 and T3 recordings. Its physical CSI check demonstrated fingerprint extraction on the reference transmitter, with too little personal-device CSI to evaluate colocation. The final presentation added the four December 7 recordings for an RSSI, CSI, and fusion comparison, and used Danielle’s December 6 pair as a CSI example. The revised report should retain that comparison, add the December 11 results, and quantify the December 6 example with its labeling caveat. [FINAL Progress Report 2 tab](https://docs.google.com/document/d/1DtmwRCx4mRsTSO_NPItWDMtXttGa1MPLf-Sqk7OCiPY/edit?tab=t.mqqpy87bwtou) · [Final presentation, results slides 18–29](https://docs.google.com/presentation/d/1-TNSazd_WyA-0Hej8Gjp7Qd4Ch2wK6S5/edit)

## Proposed evaluation section

### 1. Find where collection works and where it breaks

Start with the question the team posed when designing the December 11 breaking-point trials: **Under which tested conditions does the robot collect enough usable data to compare devices?** For the original settings, count a stop as usable for a device when it contributes at least **three valid packets** for the signal being evaluated. For pair coverage, report how many pairs have at least **three shared usable stops**. Include the 1-, 4-, and 14-ft recordings in the coverage table. Show each recording’s distance label, verified stops, devices passing coverage, and eligible CSI pairs out of 21. Keep total packet count as context.

- **1, 4, and 14 ft:** All three runs logged nine verified stops. All **21 of 21 CSI pairs** qualified in each run. The available runs show that collection supported comparisons at all three tested labels. They leave the physical breaking point unresolved.
- **Exclude 3 ft and 7 ft from the final report analysis.** The team reviewed the raw receiver files for these trials. Both robot logs were empty, leaving stop times and positions unverified. Mention these trials only when explaining the exclusion. Keep the exploratory 10-second window results in the repository and omit them from the report’s tables, figures, and appendix.
- **Cross-check with the U patrols:** Both phones went from **2 of 6 to 6 of 6 qualifying stops** in the later, longer-stop recording. This shows an observed coverage improvement on the same logged route. The recordings leave the effect of dwell time alone unresolved, and the longer-stop run lacks confirmed group labels.

Keep the capture labels as recorded. Confirm what the distance measured before interpreting it as device spacing. [Breaking-point coverage](../final-evaluation/dec11_breaking_point_tests/Findings-and-Analysis.md#setup-and-coverage) · [U-patrol comparison](../final-evaluation/u_patrol04_dec11/longer_stops_u_patrol04_dec11/Findings-and-Analysis.md)

### 2. Measure grouping accuracy where labels and stops are verified

Use the **eight labeled recordings with verified stops** across December 7 and 11. Compare RSSI Pearson, RSSI graph walking, direct CSI, CSI graph walking, and three-device fusion AND and OR with the same stop map and device population within each run. Use recorded placements as ground truth. Exclude infrastructure transmitters from the personal-device comparison.

Report **correct, false, and missed pairs (TP, FP, FN)**, **pairwise precision, recall, and F1**, and **exact trio recovery**. Count withheld true pairs as missed. Put per-trial results in the detailed table and report pooled metrics within comparable cohorts.

- **December 7:** Four labeled personal-device replays and 16 true pair occurrences. Default Pearson led at pooled F1 **0.364**. Its K=3 replay reached **0.417** on the same recordings. [Labeled December 7 results](../final-evaluation/results-analysis/Findings-and-Analysis.md)
- **December 11:** Report the 17:44 patrol separately because it had shorter stops. Pool the 1-, 4-, and 14-ft verified-stop runs separately, with 15 true pair occurrences. RSSI graph walking reached **0.750** on 4 ft. Default Pearson led across those three at pooled **0.381**. [17:44 patrol](../final-evaluation/u_patrol04_dec11/Findings-and-Analysis.md) · [Verified-stop accuracy](../final-evaluation/dec11_breaking_point_tests/Findings-and-Analysis.md#verified-stop-trials)

### 3. Trace where correct pairs were lost

Use **4 ft** to show how adequate coverage can still lead to poor grouping. All 21 CSI pairs qualified, but fusion OR withheld every device after false candidate links joined the groups. For RSSI, the fixed-score nomination replay at 4 ft shows that the same measurements could recover more pairs under a different grouping setting. Keep this replay and the earlier patrol’s **0.889** Pearson replay in a short sensitivity paragraph, with their settings stated. [4-ft ranking and grouping diagnostic](../final-evaluation/dec11_breaking_point_tests/Findings-and-Analysis.md#diagnostic-replay-of-similarity-ranking-and-grouping) · [Patrol sensitivity results](../final-evaluation/u_patrol04_dec11/Findings-and-Analysis.md#rssi-replay-with-two-packets-per-stop-and-k3)

### 4. Add the December 6 case study and close with limits

Show that CSI graph walking matched Danielle’s devices at 16:35 and missed the same pair at 16:40, even with eight shared usable stops in both. Mark the device-sheet-based F1 scores provisional and list the 16:14 raw-only recording in the inventory. Close with what the saved recordings support: coverage succeeded in the three verified breaking-point runs, accuracy varied, and the trials leave any causal effect of receiver height or distance unresolved. [December 6 case study](../final-evaluation/csi-eval/Findings-and-Analysis.md)

**Make the response to the feedback visible.** Open with: “We first tested whether data collection supported comparisons across devices, then evaluated grouping on eight labeled recordings with verified stops. We report comparison coverage, pairwise precision, recall and F1, and exact trio recovery, and trace representative failures from collection through final grouping.”
