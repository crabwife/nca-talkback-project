# Query–reply · binary · 20% training flips on query

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qflip200.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qflip200__width` | bits | 1× | 32 | 0.3798 | 0.1052 | 1.5213 | 0.0000 |
| `query_answer__w032__b1__binary__qflip200__width` | bits | 2× | 64 | 0.3846 | 0.0690 | 1.5318 | 0.0000 |
| `query_answer__w032__b1__binary__qflip200__width` | updates | 1× | 64 | 0.3736 | 0.2045 | 1.5310 | 0.0000 |
| `query_answer__w032__b1__binary__qflip200__width` | updates | 2× | 128 | 0.3770 | 0.0639 | 1.5408 | 0.0000 |
| `query_answer__w032__b2__binary__qflip200__width` | bits | 1× | 16 | 0.2826 | 0.2086 | 1.4989 | 0.0000 |
| `query_answer__w032__b2__binary__qflip200__width` | bits | 2× | 32 | 0.3143 | 0.1061 | 1.5322 | 0.0000 |
| `query_answer__w032__b2__binary__qflip200__width` | updates | 1× | 64 | 0.2080 | 0.2346 | 1.5205 | 0.0000 |
| `query_answer__w032__b2__binary__qflip200__width` | updates | 2× | 128 | 0.2227 | 0.1243 | 1.5349 | 0.0000 |
| `query_answer__w032__b4__binary__qflip200__width` | bits | 1× | 8 | 0.2696 | 0.6200 | 1.4617 | 0.0000 |
| `query_answer__w032__b4__binary__qflip200__width` | bits | 2× | 16 | 0.2379 | 0.2147 | 1.5475 | 0.0000 |
| `query_answer__w032__b4__binary__qflip200__width` | updates | 1× | 64 | 0.2013 | 0.2912 | 1.5007 | 0.0000 |
| `query_answer__w032__b4__binary__qflip200__width` | updates | 2× | 128 | 0.2088 | 0.2176 | 1.5368 | 0.0000 |
| `query_answer__w064__b1__binary__qflip200__width` | bits | 1× | 32 | 0.1980 | 0.4202 | 1.4883 | 0.0000 |
| `query_answer__w064__b1__binary__qflip200__width` | bits | 2× | 64 | 0.2212 | 0.1339 | 1.5401 | 0.0000 |
| `query_answer__w064__b1__binary__qflip200__width` | updates | 1× | 64 | 0.3649 | 0.2269 | 1.5122 | 0.0000 |
| `query_answer__w064__b1__binary__qflip200__width` | updates | 2× | 128 | 0.4151 | 0.0839 | 1.5578 | 0.0000 |
| `query_answer__w064__b2__binary__qflip200__width` | bits | 1× | 16 | 0.2094 | 0.2032 | 1.4994 | 0.0000 |
| `query_answer__w064__b2__binary__qflip200__width` | bits | 2× | 32 | 0.2226 | 0.1047 | 1.5419 | 0.0000 |
| `query_answer__w064__b2__binary__qflip200__width` | updates | 1× | 64 | 0.4862 | 0.1684 | 1.5496 | 0.0000 |
| `query_answer__w064__b2__binary__qflip200__width` | updates | 2× | 128 | 0.4732 | 0.1041 | 1.5653 | 0.0000 |
| `query_answer__w064__b4__binary__qflip200__width` | bits | 1× | 8 | 0.2413 | 0.6312 | 1.4418 | 0.0000 |
| `query_answer__w064__b4__binary__qflip200__width` | bits | 2× | 16 | 0.2119 | 0.1987 | 1.5050 | 0.0000 |
| `query_answer__w064__b4__binary__qflip200__width` | updates | 1× | 64 | 0.3760 | 0.2535 | 1.6632 | 0.0000 |
| `query_answer__w064__b4__binary__qflip200__width` | updates | 2× | 128 | 0.3687 | 0.1410 | 1.6937 | 0.0000 |
| `query_answer__w128__b1__binary__qflip200__width` | bits | 1× | 32 | 0.2249 | 0.2100 | 1.5111 | 0.0000 |
| `query_answer__w128__b1__binary__qflip200__width` | bits | 2× | 64 | 0.2459 | 0.0938 | 1.5373 | 0.0000 |
| `query_answer__w128__b1__binary__qflip200__width` | updates | 1× | 64 | 0.1997 | 0.3726 | 1.4989 | 0.0000 |
| `query_answer__w128__b1__binary__qflip200__width` | updates | 2× | 128 | 0.2188 | 0.1106 | 1.5520 | 0.0000 |
| `query_answer__w128__b2__binary__qflip200__width` | bits | 1× | 16 | 0.2074 | 0.2837 | 1.4848 | 0.0000 |
| `query_answer__w128__b2__binary__qflip200__width` | bits | 2× | 32 | 0.2238 | 0.1044 | 1.5296 | 0.0000 |
| `query_answer__w128__b2__binary__qflip200__width` | updates | 1× | 64 | 0.2130 | 0.3557 | 1.5933 | 0.0000 |
| `query_answer__w128__b2__binary__qflip200__width` | updates | 2× | 128 | 0.2262 | 0.1401 | 1.6242 | 0.0000 |
| `query_answer__w128__b4__binary__qflip200__width` | bits | 1× | 8 | 0.2026 | 0.6982 | 1.4195 | 0.0000 |
| `query_answer__w128__b4__binary__qflip200__width` | bits | 2× | 16 | 0.2290 | 0.1495 | 1.5485 | 0.0000 |
| `query_answer__w128__b4__binary__qflip200__width` | updates | 1× | 64 | 0.3253 | 0.2829 | 1.5981 | 0.0000 |
| `query_answer__w128__b4__binary__qflip200__width` | updates | 2× | 128 | 0.3214 | 0.2154 | 1.6039 | 0.0000 |
