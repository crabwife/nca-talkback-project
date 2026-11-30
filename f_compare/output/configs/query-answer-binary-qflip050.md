# Query–reply · binary · 5% training flips on query

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qflip050.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qflip050__width` | bits | 1× | 32 | 0.2374 | 0.3263 | 1.4915 | 0.0000 |
| `query_answer__w032__b1__binary__qflip050__width` | bits | 2× | 64 | 0.2452 | 0.1513 | 1.5323 | 0.0000 |
| `query_answer__w032__b1__binary__qflip050__width` | updates | 1× | 64 | 0.2087 | 0.2608 | 1.4975 | 0.0000 |
| `query_answer__w032__b1__binary__qflip050__width` | updates | 2× | 128 | 0.2124 | 0.1348 | 1.5165 | 0.0000 |
| `query_answer__w032__b2__binary__qflip050__width` | bits | 1× | 16 | 0.2031 | 0.2249 | 1.5282 | 0.0000 |
| `query_answer__w032__b2__binary__qflip050__width` | bits | 2× | 32 | 0.2121 | 0.1077 | 1.5395 | 0.0000 |
| `query_answer__w032__b2__binary__qflip050__width` | updates | 1× | 64 | 0.2087 | 0.4143 | 1.5363 | 0.0000 |
| `query_answer__w032__b2__binary__qflip050__width` | updates | 2× | 128 | 0.2159 | 0.2421 | 1.5616 | 0.0000 |
| `query_answer__w032__b4__binary__qflip050__width` | bits | 1× | 8 | 0.2068 | 0.6757 | 1.4140 | 0.0000 |
| `query_answer__w032__b4__binary__qflip050__width` | bits | 2× | 16 | 0.2242 | 0.2010 | 1.4965 | 0.0000 |
| `query_answer__w032__b4__binary__qflip050__width` | updates | 1× | 64 | 0.2030 | 0.5349 | 1.5430 | 0.0000 |
| `query_answer__w032__b4__binary__qflip050__width` | updates | 2× | 128 | 0.2138 | 0.2866 | 1.5674 | 0.0000 |
| `query_answer__w064__b1__binary__qflip050__width` | bits | 1× | 32 | 0.1990 | 0.2669 | 1.4800 | 0.0000 |
| `query_answer__w064__b1__binary__qflip050__width` | bits | 2× | 64 | 0.2065 | 0.1569 | 1.5063 | 0.0000 |
| `query_answer__w064__b1__binary__qflip050__width` | updates | 1× | 64 | 0.2799 | 0.1987 | 1.5565 | 0.0000 |
| `query_answer__w064__b1__binary__qflip050__width` | updates | 2× | 128 | 0.2901 | 0.1063 | 1.5640 | 0.0000 |
| `query_answer__w064__b2__binary__qflip050__width` | bits | 1× | 16 | 0.2260 | 0.1917 | 1.5171 | 0.0000 |
| `query_answer__w064__b2__binary__qflip050__width` | bits | 2× | 32 | 0.2428 | 0.1025 | 1.5452 | 0.0000 |
| `query_answer__w064__b2__binary__qflip050__width` | updates | 1× | 64 | 0.2199 | 0.5448 | 1.5335 | 0.0000 |
| `query_answer__w064__b2__binary__qflip050__width` | updates | 2× | 128 | 0.2199 | 0.5140 | 1.5437 | 0.0000 |
| `query_answer__w064__b4__binary__qflip050__width` | bits | 1× | 8 | 0.1882 | 0.6900 | 1.4007 | 0.0000 |
| `query_answer__w064__b4__binary__qflip050__width` | bits | 2× | 16 | 0.2580 | 0.1564 | 1.5496 | 0.0000 |
| `query_answer__w064__b4__binary__qflip050__width` | updates | 1× | 64 | 0.2022 | 0.4333 | 1.5625 | 0.0000 |
| `query_answer__w064__b4__binary__qflip050__width` | updates | 2× | 128 | 0.2069 | 0.2404 | 1.5914 | 0.0000 |
| `query_answer__w128__b1__binary__qflip050__width` | bits | 1× | 32 | 0.1982 | 0.3520 | 1.4734 | 0.0000 |
| `query_answer__w128__b1__binary__qflip050__width` | bits | 2× | 64 | 0.2210 | 0.1400 | 1.5433 | 0.0000 |
| `query_answer__w128__b1__binary__qflip050__width` | updates | 1× | 64 | 0.1880 | 0.4604 | 1.4615 | 0.0000 |
| `query_answer__w128__b1__binary__qflip050__width` | updates | 2× | 128 | 0.2103 | 0.2263 | 1.5276 | 0.0000 |
| `query_answer__w128__b2__binary__qflip050__width` | bits | 1× | 16 | 0.2248 | 0.2130 | 1.5190 | 0.0000 |
| `query_answer__w128__b2__binary__qflip050__width` | bits | 2× | 32 | 0.2261 | 0.1038 | 1.5374 | 0.0000 |
| `query_answer__w128__b2__binary__qflip050__width` | updates | 1× | 64 | 0.2002 | 0.3257 | 1.5384 | 0.0000 |
| `query_answer__w128__b2__binary__qflip050__width` | updates | 2× | 128 | 0.2045 | 0.1853 | 1.5498 | 0.0000 |
| `query_answer__w128__b4__binary__qflip050__width` | bits | 1× | 8 | 0.1775 | 0.7077 | 1.4110 | 0.0000 |
| `query_answer__w128__b4__binary__qflip050__width` | bits | 2× | 16 | 0.2229 | 0.1391 | 1.5496 | 0.0000 |
| `query_answer__w128__b4__binary__qflip050__width` | updates | 1× | 64 | 0.1969 | 0.3913 | 1.5572 | 0.0000 |
| `query_answer__w128__b4__binary__qflip050__width` | updates | 2× | 128 | 0.2077 | 0.1812 | 1.5813 | 0.0000 |
