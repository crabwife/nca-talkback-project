# One-way message · binary · 5% training flips on message

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](message-binary-mflip050.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 1, 2, 4 payload bits per directed outbound send, respectively. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `message__w032__b1__binary__mflip050__width` | bits | 1× | 64 | 0.3129 | 0.4402 | 1.4782 | 0.0000 |
| `message__w032__b1__binary__mflip050__width` | bits | 2× | 128 | 0.3213 | 0.1137 | 1.5458 | 0.0000 |
| `message__w032__b1__binary__mflip050__width` | updates | 1× | 64 | 0.2756 | 0.4961 | 1.4995 | 0.0000 |
| `message__w032__b1__binary__mflip050__width` | updates | 2× | 128 | 0.2819 | 0.1351 | 1.5781 | 0.0000 |
| `message__w032__b2__binary__mflip050__width` | bits | 1× | 32 | 0.4928 | 0.1111 | 1.5687 | 0.0000 |
| `message__w032__b2__binary__mflip050__width` | bits | 2× | 64 | 0.4839 | 0.0467 | 1.6054 | 0.0000 |
| `message__w032__b2__binary__mflip050__width` | updates | 1× | 64 | 0.3977 | 0.1975 | 1.5211 | 0.0000 |
| `message__w032__b2__binary__mflip050__width` | updates | 2× | 128 | 0.3683 | 0.1683 | 1.5469 | 0.0000 |
| `message__w032__b4__binary__mflip050__width` | bits | 1× | 16 | 0.4692 | 0.1186 | 1.5255 | 0.0000 |
| `message__w032__b4__binary__mflip050__width` | bits | 2× | 32 | 0.4318 | 0.0914 | 1.6248 | 0.0000 |
| `message__w032__b4__binary__mflip050__width` | updates | 1× | 64 | 0.4160 | 0.2468 | 1.5219 | 0.0000 |
| `message__w032__b4__binary__mflip050__width` | updates | 2× | 128 | 0.3983 | 0.1392 | 1.5503 | 0.0000 |
| `message__w064__b1__binary__mflip050__width` | bits | 1× | 64 | 0.3133 | 0.3071 | 1.5589 | 0.0000 |
| `message__w064__b1__binary__mflip050__width` | bits | 2× | 128 | 0.3062 | 0.0947 | 1.6452 | 0.0000 |
| `message__w064__b1__binary__mflip050__width` | updates | 1× | 64 | 0.3992 | 0.2272 | 1.5851 | 0.0000 |
| `message__w064__b1__binary__mflip050__width` | updates | 2× | 128 | 0.3832 | 0.0746 | 1.6464 | 0.0000 |
| `message__w064__b2__binary__mflip050__width` | bits | 1× | 32 | 0.2035 | 0.2967 | 1.4742 | 0.0000 |
| `message__w064__b2__binary__mflip050__width` | bits | 2× | 64 | 0.2159 | 0.1444 | 1.5052 | 0.0000 |
| `message__w064__b2__binary__mflip050__width` | updates | 1× | 64 | 0.2216 | 0.2344 | 1.4795 | 0.0000 |
| `message__w064__b2__binary__mflip050__width` | updates | 2× | 128 | 0.2134 | 0.1542 | 1.5017 | 0.0000 |
| `message__w064__b4__binary__mflip050__width` | bits | 1× | 16 | 0.4454 | 0.2521 | 1.5037 | 0.0000 |
| `message__w064__b4__binary__mflip050__width` | bits | 2× | 32 | 0.4440 | 0.0754 | 1.5796 | 0.0000 |
| `message__w064__b4__binary__mflip050__width` | updates | 1× | 64 | 0.2108 | 0.4187 | 1.4625 | 0.0000 |
| `message__w064__b4__binary__mflip050__width` | updates | 2× | 128 | 0.2116 | 0.3717 | 1.4777 | 0.0000 |
| `message__w128__b1__binary__mflip050__width` | bits | 1× | 64 | 0.3275 | 0.2035 | 1.5460 | 0.0000 |
| `message__w128__b1__binary__mflip050__width` | bits | 2× | 128 | 0.3047 | 0.0925 | 1.5777 | 0.0000 |
| `message__w128__b1__binary__mflip050__width` | updates | 1× | 64 | 0.4073 | 0.1367 | 1.5797 | 0.0000 |
| `message__w128__b1__binary__mflip050__width` | updates | 2× | 128 | 0.3969 | 0.0684 | 1.6156 | 0.0000 |
| `message__w128__b2__binary__mflip050__width` | bits | 1× | 32 | 0.2894 | 0.2728 | 1.4775 | 0.0000 |
| `message__w128__b2__binary__mflip050__width` | bits | 2× | 64 | 0.2965 | 0.1185 | 1.5175 | 0.0000 |
| `message__w128__b2__binary__mflip050__width` | updates | 1× | 64 | 0.2339 | 0.2045 | 1.5044 | 0.0000 |
| `message__w128__b2__binary__mflip050__width` | updates | 2× | 128 | 0.2257 | 0.1466 | 1.5276 | 0.0000 |
| `message__w128__b4__binary__mflip050__width` | bits | 1× | 16 | 0.4195 | 0.2479 | 1.5457 | 0.0000 |
| `message__w128__b4__binary__mflip050__width` | bits | 2× | 32 | 0.3964 | 0.0963 | 1.5981 | 0.0000 |
| `message__w128__b4__binary__mflip050__width` | updates | 1× | 64 | 0.2248 | 0.4155 | 1.5492 | 0.0000 |
| `message__w128__b4__binary__mflip050__width` | updates | 2× | 128 | 0.2285 | 0.1656 | 1.5897 | 0.0000 |
