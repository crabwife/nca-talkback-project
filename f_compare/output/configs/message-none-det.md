# One-way message · no-message control · deterministic

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](message-none-det.png)

**Figure. Clean evaluation on the joint held-out split.** The no-message control mutes outbound communication. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `message__w032__b1__none__det__width` | updates | 1× | 64 | 0.6107 | 0.0099 | 1.5483 | 0.0000 |
| `message__w032__b1__none__det__width` | updates | 2× | 128 | 0.6107 | 0.0099 | 1.5484 | 0.0000 |
| `message__w064__b1__none__det__width` | updates | 1× | 64 | 0.6107 | 0.0099 | 1.5482 | 0.0000 |
| `message__w064__b1__none__det__width` | updates | 2× | 128 | 0.6107 | 0.0099 | 1.5484 | 0.0000 |
| `message__w128__b1__none__det__width` | updates | 1× | 64 | 0.6107 | 0.0099 | 1.5482 | 0.0000 |
| `message__w128__b1__none__det__width` | updates | 2× | 128 | 0.6107 | 0.0099 | 1.5482 | 0.0000 |
