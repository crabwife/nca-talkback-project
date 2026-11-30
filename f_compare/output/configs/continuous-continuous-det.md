# Continuous neighbors · control · deterministic

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](continuous-continuous-det.png)

**Figure. Clean evaluation on the joint held-out split.** The control reads all 16 FP32 state channels (4 RGBA and 12 hidden) from each neighbor. That costs 512 bits per neighbor, or 4,096 incoming bits per interior cell per update. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `continuous__w032__b1__continuous__det__width` | updates | 1× | 64 | 0.1938 | 0.7314 | 1.4894 | 0.0000 |
| `continuous__w032__b1__continuous__det__width` | updates | 2× | 128 | 0.2004 | 0.7319 | 1.5161 | 0.0000 |
| `continuous__w064__b1__continuous__det__width` | updates | 1× | 64 | 0.2034 | 0.7451 | 1.6864 | 0.0000 |
| `continuous__w064__b1__continuous__det__width` | updates | 2× | 128 | 0.2057 | 0.7463 | 1.6715 | 0.0000 |
| `continuous__w128__b1__continuous__det__width` | updates | 1× | 64 | 0.2018 | 0.7493 | 1.7684 | 0.0000 |
| `continuous__w128__b1__continuous__det__width` | updates | 2× | 128 | 0.2015 | 0.7499 | 1.7406 | 0.0000 |
