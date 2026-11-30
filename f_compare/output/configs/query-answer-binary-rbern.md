# Query–reply · binary · learned Bernoulli sampling on reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-rbern.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__rbern__width` | bits | 1× | 32 | 0.2274 | 0.5629 | 1.4428 | 0.0000 |
| `query_answer__w032__b1__binary__rbern__width` | bits | 2× | 64 | 0.2278 | 0.5496 | 1.4687 | 0.0000 |
| `query_answer__w032__b1__binary__rbern__width` | updates | 1× | 64 | 0.2012 | 0.6362 | 1.4236 | 0.0000 |
| `query_answer__w032__b1__binary__rbern__width` | updates | 2× | 128 | 0.1782 | 0.5685 | 1.4357 | 0.0000 |
| `query_answer__w032__b2__binary__rbern__width` | bits | 1× | 16 | 0.2125 | 0.5450 | 1.4592 | 0.0000 |
| `query_answer__w032__b2__binary__rbern__width` | bits | 2× | 32 | 0.2124 | 0.5188 | 1.4391 | 0.0000 |
| `query_answer__w032__b2__binary__rbern__width` | updates | 1× | 64 | 0.1838 | 0.6808 | 1.3916 | 0.0000 |
| `query_answer__w032__b2__binary__rbern__width` | updates | 2× | 128 | 0.1840 | 0.7106 | 1.4018 | 0.0000 |
| `query_answer__w032__b4__binary__rbern__width` | bits | 1× | 8 | 0.2404 | 0.6531 | 1.4911 | 0.0000 |
| `query_answer__w032__b4__binary__rbern__width` | bits | 2× | 16 | 0.2166 | 0.5037 | 1.5202 | 0.0000 |
| `query_answer__w032__b4__binary__rbern__width` | updates | 1× | 64 | 0.1672 | 0.7343 | 1.3745 | 0.0000 |
| `query_answer__w032__b4__binary__rbern__width` | updates | 2× | 128 | 0.1681 | 0.7192 | 1.3858 | 0.0000 |
| `query_answer__w064__b1__binary__rbern__width` | bits | 1× | 32 | 0.2249 | 0.5741 | 1.4737 | 0.0000 |
| `query_answer__w064__b1__binary__rbern__width` | bits | 2× | 64 | 0.2129 | 0.5307 | 1.4557 | 0.0000 |
| `query_answer__w064__b1__binary__rbern__width` | updates | 1× | 64 | 0.1832 | 0.6530 | 1.4097 | 0.0000 |
| `query_answer__w064__b1__binary__rbern__width` | updates | 2× | 128 | 0.1987 | 0.6415 | 1.4172 | 0.0000 |
| `query_answer__w064__b2__binary__rbern__width` | bits | 1× | 16 | 0.2166 | 0.6145 | 1.4598 | 0.0000 |
| `query_answer__w064__b2__binary__rbern__width` | bits | 2× | 32 | 0.1976 | 0.5809 | 1.4324 | 0.0000 |
| `query_answer__w064__b2__binary__rbern__width` | updates | 1× | 64 | 0.1683 | 0.6858 | 1.4170 | 0.0000 |
| `query_answer__w064__b2__binary__rbern__width` | updates | 2× | 128 | 0.1822 | 0.6934 | 1.4197 | 0.0000 |
| `query_answer__w064__b4__binary__rbern__width` | bits | 1× | 8 | 0.2571 | 0.6020 | 1.5592 | 0.0000 |
| `query_answer__w064__b4__binary__rbern__width` | bits | 2× | 16 | 0.2127 | 0.5676 | 1.5188 | 0.0000 |
| `query_answer__w064__b4__binary__rbern__width` | updates | 1× | 64 | 0.1770 | 0.7325 | 1.4569 | 0.0000 |
| `query_answer__w064__b4__binary__rbern__width` | updates | 2× | 128 | 0.1783 | 0.7289 | 1.4672 | 0.0000 |
| `query_answer__w128__b1__binary__rbern__width` | bits | 1× | 32 | 0.2155 | 0.6647 | 1.4409 | 0.0000 |
| `query_answer__w128__b1__binary__rbern__width` | bits | 2× | 64 | 0.2069 | 0.5532 | 1.4649 | 0.0000 |
| `query_answer__w128__b1__binary__rbern__width` | updates | 1× | 64 | 0.1772 | 0.6612 | 1.4158 | 0.0000 |
| `query_answer__w128__b1__binary__rbern__width` | updates | 2× | 128 | 0.1725 | 0.6020 | 1.4175 | 0.0000 |
| `query_answer__w128__b2__binary__rbern__width` | bits | 1× | 16 | 0.1813 | 0.7027 | 1.4301 | 0.0000 |
| `query_answer__w128__b2__binary__rbern__width` | bits | 2× | 32 | 0.1795 | 0.6857 | 1.4096 | 0.0000 |
| `query_answer__w128__b2__binary__rbern__width` | updates | 1× | 64 | 0.1809 | 0.7102 | 1.4727 | 0.0000 |
| `query_answer__w128__b2__binary__rbern__width` | updates | 2× | 128 | 0.1859 | 0.7092 | 1.4701 | 0.0000 |
| `query_answer__w128__b4__binary__rbern__width` | bits | 1× | 8 | 0.2528 | 0.6343 | 1.5844 | 0.0000 |
| `query_answer__w128__b4__binary__rbern__width` | bits | 2× | 16 | 0.1852 | 0.4595 | 1.5067 | 0.0000 |
| `query_answer__w128__b4__binary__rbern__width` | updates | 1× | 64 | 0.1942 | 0.7283 | 1.6166 | 0.0000 |
| `query_answer__w128__b4__binary__rbern__width` | updates | 2× | 128 | 0.1919 | 0.7196 | 1.6255 | 0.0000 |
