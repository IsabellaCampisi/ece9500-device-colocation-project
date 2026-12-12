# Findings and Analysis — Original December 7 trial exports

## Start here for analysis agents

This folder contains the original standalone RSSI, standalone CSI, and three-device fusion outputs. Use it to inspect what the pipelines reported when the transmitters were eligible as devices. Use the personal-device replays for the labeled comparison. Those replays excluded TX1 and TX2 **before** ranking, which can change the winning match. [Personal-device evaluation guide](../results-analysis/Findings-and-Analysis.md)

- Match the same recording and receiver-stop map across modes. The square folder has an embedded trial ID without the word square.
- Keep standalone RSSI K=3 and experimental fusion’s graph inputs distinct. Fusion uses graph evidence and has its own nomination and grouping rules.
- Original summaries show predictions. The comparison below reports output counts and reserves accuracy metrics for the independently labeled replays.

## Original runs and observed outcomes

The original generated summaries are local artifacts under the RSSI, CSI, and three-fusion subfolders. The table links to the source recordings available in Git.

| Recording | Stops | Devices including infrastructure | Standalone RSSI graph pairs | Standalone CSI graph pairs | Fusion AND pairs | Fusion OR candidates → reported pairs | OR withheld devices |
|---|---:|---:|---:|---:|---:|---:|---:|
| [20:41 square](../../wisniff/src/trials/finalt1_square_20261207-204133/) | 11 | 7 | 2 | 2 | 1 | 9 → 0 | 7 |
| [20:56 square](../../wisniff/src/trials/finalt1_20261207-205637/) | 11 | 7 | 3 | 3 | 2 | 7 → 0 | 7 |
| [21:08 square](../../wisniff/src/trials/finalt1_20261207-210820/) | 11 | 8 | 3 | 2 | 1 | 10 → 0 | 8 |
| [21:15 ten-stop](../../wisniff/src/trials/finalt1_10pose_20261207-211539/) | 10 | 8 | 3 | 2 | 1 | 8 → 0 | 8 |

The three square-plan runs recorded 11 stops each. The separate ten-stop run recorded 10. The raw CSI graph walking output linked JAKE_LAP and WILL_LAP in all four. The placement labels later confirmed that this was a cross-group match. Original AND reported five pairs across the four runs, and original OR withheld every device in each run. These counts apply to the original candidate population.

## Comparing with the role-corrected replays

Across the four labeled personal-device replays, OR still lost most candidates to conflicts but reported one false pair in the ten-stop run. The role-corrected three-device AND reported two correct and two false pairs. Treat these as a second analysis of the same recordings. [Replay decisions and truth](../results-analysis/people-only/) · [Per-trial counts](../results-analysis/trial-results.csv)

The square recording’s embedded ID is finalt1_20261207-204133. The ten-stop and 21:08 observations use DM_IPD. Read the observed ID and the labeled device manifest together before constructing any merge across modes.
