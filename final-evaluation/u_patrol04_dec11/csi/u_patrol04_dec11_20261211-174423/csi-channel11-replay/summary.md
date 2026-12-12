# CSI channel-11 replay

The replay uses the original six receiver-stop windows and CSI thresholds. The channel-11 profile matches the recorded channel.

| Method | Correct pairs | False pairs | Missed pairs | Full-trial F1 |
|---|---:|---:|---:|---:|
| Direct CSI | 2 | 0 | 3 | 0.571 |
| CSI graph walking | 1 | 1 | 4 | 0.286 |

Both methods withheld Isabella’s phone and Jake’s phone for insufficient stop coverage. The full-trial table counts their missing true links. The JSON evaluation reports scores on assessed devices.

[Groups](epoch_1/csi/groups.json) · [Coverage](epoch_1/csi/coverage.json) · [Assessed-device evaluation](epoch_1/evaluation.json) · [Profile](csi-profile-channel11.json)
