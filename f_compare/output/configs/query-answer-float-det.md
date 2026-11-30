# Query–reply · float packet · deterministic

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-float-det.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 FP32 values per packet, for 64, 128, 256 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__float__det__width` | updates | 1× | 64 | 0.1580 | 0.7663 | 1.3438 | 0.0000 |
| `query_answer__w032__b1__float__det__width` | updates | 2× | 128 | 0.1631 | 0.7358 | 1.3647 | 0.0000 |
| `query_answer__w032__b2__float__det__width` | updates | 1× | 64 | 0.1877 | 0.7482 | 1.4129 | 0.0000 |
| `query_answer__w032__b2__float__det__width` | updates | 2× | 128 | 0.1781 | 0.7487 | 1.4142 | 0.0000 |
| `query_answer__w032__b4__float__det__width` | updates | 1× | 64 | 0.2341 | 0.5530 | 1.4568 | 0.0000 |
| `query_answer__w032__b4__float__det__width` | updates | 2× | 128 | 0.2302 | 0.5539 | 1.4560 | 0.0000 |
| `query_answer__w064__b1__float__det__width` | updates | 1× | 64 | 0.1748 | 0.7375 | 1.4476 | 0.0000 |
| `query_answer__w064__b1__float__det__width` | updates | 2× | 128 | 0.1739 | 0.7310 | 1.4287 | 0.0000 |
| `query_answer__w064__b2__float__det__width` | updates | 1× | 64 | 0.1751 | 0.7145 | 1.4572 | 0.0000 |
| `query_answer__w064__b2__float__det__width` | updates | 2× | 128 | 0.1790 | 0.7070 | 1.4854 | 0.0000 |
| `query_answer__w064__b4__float__det__width` | updates | 1× | 64 | 0.1843 | 0.7220 | 1.5459 | 0.0000 |
| `query_answer__w064__b4__float__det__width` | updates | 2× | 128 | 0.1849 | 0.7172 | 1.5501 | 0.0000 |
| `query_answer__w128__b1__float__det__width` | updates | 1× | 64 | 0.1831 | 0.7322 | 1.5087 | 0.0000 |
| `query_answer__w128__b1__float__det__width` | updates | 2× | 128 | 0.1868 | 0.7278 | 1.5521 | 0.0000 |
| `query_answer__w128__b2__float__det__width` | updates | 1× | 64 | 0.1840 | 0.7327 | 1.5316 | 0.0000 |
| `query_answer__w128__b2__float__det__width` | updates | 2× | 128 | 0.1857 | 0.7265 | 1.5303 | 0.0000 |
| `query_answer__w128__b4__float__det__width` | updates | 1× | 64 | 0.1858 | 0.7138 | 1.5335 | 0.0000 |
| `query_answer__w128__b4__float__det__width` | updates | 2× | 128 | 0.1888 | 0.7061 | 1.5358 | 0.0000 |
