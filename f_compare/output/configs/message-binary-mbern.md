# One-way message · binary · learned Bernoulli sampling on message

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](message-binary-mbern.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 1, 2, 4 payload bits per directed outbound send, respectively. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `message__w032__b1__binary__mbern__width` | bits | 1× | 64 | 0.2785 | 0.3547 | 1.5039 | 0.0000 |
| `message__w032__b1__binary__mbern__width` | bits | 2× | 128 | 0.2157 | 0.5309 | 1.4792 | 0.0000 |
| `message__w032__b1__binary__mbern__width` | updates | 1× | 64 | 0.2675 | 0.3717 | 1.5120 | 0.0000 |
| `message__w032__b1__binary__mbern__width` | updates | 2× | 128 | 0.2122 | 0.5110 | 1.4729 | 0.0000 |
| `message__w032__b2__binary__mbern__width` | bits | 1× | 32 | 0.2884 | 0.3910 | 1.5335 | 0.0000 |
| `message__w032__b2__binary__mbern__width` | bits | 2× | 64 | 0.2813 | 0.3386 | 1.5157 | 0.0000 |
| `message__w032__b2__binary__mbern__width` | updates | 1× | 64 | 0.3037 | 0.3114 | 1.5309 | 0.0000 |
| `message__w032__b2__binary__mbern__width` | updates | 2× | 128 | 0.2566 | 0.4195 | 1.5027 | 0.0000 |
| `message__w032__b4__binary__mbern__width` | bits | 1× | 16 | 0.3247 | 0.2783 | 1.5319 | 0.0000 |
| `message__w032__b4__binary__mbern__width` | bits | 2× | 32 | 0.3194 | 0.1829 | 1.5407 | 0.0000 |
| `message__w032__b4__binary__mbern__width` | updates | 1× | 64 | 0.2092 | 0.5851 | 1.4247 | 0.0000 |
| `message__w032__b4__binary__mbern__width` | updates | 2× | 128 | 0.2201 | 0.5399 | 1.4438 | 0.0000 |
| `message__w064__b1__binary__mbern__width` | bits | 1× | 64 | 0.2471 | 0.5308 | 1.4731 | 0.0000 |
| `message__w064__b1__binary__mbern__width` | bits | 2× | 128 | 0.2278 | 0.4608 | 1.4839 | 0.0000 |
| `message__w064__b1__binary__mbern__width` | updates | 1× | 64 | 0.2426 | 0.4892 | 1.4865 | 0.0000 |
| `message__w064__b1__binary__mbern__width` | updates | 2× | 128 | 0.2217 | 0.4654 | 1.4800 | 0.0000 |
| `message__w064__b2__binary__mbern__width` | bits | 1× | 32 | 0.2921 | 0.3420 | 1.5353 | 0.0000 |
| `message__w064__b2__binary__mbern__width` | bits | 2× | 64 | 0.2885 | 0.4130 | 1.5198 | 0.0000 |
| `message__w064__b2__binary__mbern__width` | updates | 1× | 64 | 0.2740 | 0.4245 | 1.5026 | 0.0000 |
| `message__w064__b2__binary__mbern__width` | updates | 2× | 128 | 0.2435 | 0.5097 | 1.4777 | 0.0000 |
| `message__w064__b4__binary__mbern__width` | bits | 1× | 16 | 0.3057 | 0.3577 | 1.5322 | 0.0000 |
| `message__w064__b4__binary__mbern__width` | bits | 2× | 32 | 0.2952 | 0.3341 | 1.5349 | 0.0000 |
| `message__w064__b4__binary__mbern__width` | updates | 1× | 64 | 0.1715 | 0.7329 | 1.3783 | 0.0000 |
| `message__w064__b4__binary__mbern__width` | updates | 2× | 128 | 0.1630 | 0.6945 | 1.3756 | 0.0000 |
| `message__w128__b1__binary__mbern__width` | bits | 1× | 64 | 0.2695 | 0.4944 | 1.4995 | 0.0000 |
| `message__w128__b1__binary__mbern__width` | bits | 2× | 128 | 0.2236 | 0.4470 | 1.4921 | 0.0000 |
| `message__w128__b1__binary__mbern__width` | updates | 1× | 64 | 0.2837 | 0.4814 | 1.5062 | 0.0000 |
| `message__w128__b1__binary__mbern__width` | updates | 2× | 128 | 0.2199 | 0.4587 | 1.4915 | 0.0000 |
| `message__w128__b2__binary__mbern__width` | bits | 1× | 32 | 0.2705 | 0.4387 | 1.5104 | 0.0000 |
| `message__w128__b2__binary__mbern__width` | bits | 2× | 64 | 0.2713 | 0.3319 | 1.5286 | 0.0000 |
| `message__w128__b2__binary__mbern__width` | updates | 1× | 64 | 0.1840 | 0.6570 | 1.4298 | 0.0000 |
| `message__w128__b2__binary__mbern__width` | updates | 2× | 128 | 0.1908 | 0.6308 | 1.4381 | 0.0000 |
| `message__w128__b4__binary__mbern__width` | bits | 1× | 16 | 0.3039 | 0.3814 | 1.5509 | 0.0000 |
| `message__w128__b4__binary__mbern__width` | bits | 2× | 32 | 0.2750 | 0.4837 | 1.5231 | 0.0000 |
| `message__w128__b4__binary__mbern__width` | updates | 1× | 64 | 0.1658 | 0.7286 | 1.3850 | 0.0000 |
| `message__w128__b4__binary__mbern__width` | updates | 2× | 128 | 0.1687 | 0.7103 | 1.4086 | 0.0000 |
