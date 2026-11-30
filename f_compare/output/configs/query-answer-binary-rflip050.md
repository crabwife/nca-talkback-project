# Query–reply · binary · 5% training flips on reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-rflip050.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__rflip050__width` | bits | 1× | 32 | 0.2083 | 0.3454 | 1.4601 | 0.0000 |
| `query_answer__w032__b1__binary__rflip050__width` | bits | 2× | 64 | 0.2315 | 0.2140 | 1.5065 | 0.0000 |
| `query_answer__w032__b1__binary__rflip050__width` | updates | 1× | 64 | 0.2116 | 0.2731 | 1.4912 | 0.0000 |
| `query_answer__w032__b1__binary__rflip050__width` | updates | 2× | 128 | 0.2222 | 0.1377 | 1.5097 | 0.0000 |
| `query_answer__w032__b2__binary__rflip050__width` | bits | 1× | 16 | 0.2629 | 0.1999 | 1.5150 | 0.0000 |
| `query_answer__w032__b2__binary__rflip050__width` | bits | 2× | 32 | 0.2645 | 0.1067 | 1.5719 | 0.0000 |
| `query_answer__w032__b2__binary__rflip050__width` | updates | 1× | 64 | 0.2411 | 0.2015 | 1.5173 | 0.0000 |
| `query_answer__w032__b2__binary__rflip050__width` | updates | 2× | 128 | 0.2279 | 0.1400 | 1.5296 | 0.0000 |
| `query_answer__w032__b4__binary__rflip050__width` | bits | 1× | 8 | 0.1970 | 0.6786 | 1.4502 | 0.0000 |
| `query_answer__w032__b4__binary__rflip050__width` | bits | 2× | 16 | 0.2552 | 0.2096 | 1.5365 | 0.0000 |
| `query_answer__w032__b4__binary__rflip050__width` | updates | 1× | 64 | 0.2005 | 0.4941 | 1.4926 | 0.0000 |
| `query_answer__w032__b4__binary__rflip050__width` | updates | 2× | 128 | 0.2057 | 0.4075 | 1.5117 | 0.0000 |
| `query_answer__w064__b1__binary__rflip050__width` | bits | 1× | 32 | 0.2178 | 0.2827 | 1.4860 | 0.0000 |
| `query_answer__w064__b1__binary__rflip050__width` | bits | 2× | 64 | 0.2231 | 0.1286 | 1.5405 | 0.0000 |
| `query_answer__w064__b1__binary__rflip050__width` | updates | 1× | 64 | 0.3132 | 0.2840 | 1.5394 | 0.0000 |
| `query_answer__w064__b1__binary__rflip050__width` | updates | 2× | 128 | 0.3138 | 0.2741 | 1.5545 | 0.0000 |
| `query_answer__w064__b2__binary__rflip050__width` | bits | 1× | 16 | 0.2233 | 0.2364 | 1.5217 | 0.0000 |
| `query_answer__w064__b2__binary__rflip050__width` | bits | 2× | 32 | 0.2300 | 0.1110 | 1.5479 | 0.0000 |
| `query_answer__w064__b2__binary__rflip050__width` | updates | 1× | 64 | 0.2062 | 0.2336 | 1.5337 | 0.0000 |
| `query_answer__w064__b2__binary__rflip050__width` | updates | 2× | 128 | 0.2189 | 0.1773 | 1.5523 | 0.0000 |
| `query_answer__w064__b4__binary__rflip050__width` | bits | 1× | 8 | 0.1739 | 0.7110 | 1.3959 | 0.0000 |
| `query_answer__w064__b4__binary__rflip050__width` | bits | 2× | 16 | 0.2353 | 0.1416 | 1.5396 | 0.0000 |
| `query_answer__w064__b4__binary__rflip050__width` | updates | 1× | 64 | 0.2232 | 0.5436 | 1.5515 | 0.0000 |
| `query_answer__w064__b4__binary__rflip050__width` | updates | 2× | 128 | 0.2179 | 0.3579 | 1.5907 | 0.0000 |
| `query_answer__w128__b1__binary__rflip050__width` | bits | 1× | 32 | 0.2182 | 0.3924 | 1.4808 | 0.0000 |
| `query_answer__w128__b1__binary__rflip050__width` | bits | 2× | 64 | 0.1968 | 0.2521 | 1.5023 | 0.0000 |
| `query_answer__w128__b1__binary__rflip050__width` | updates | 1× | 64 | 0.1955 | 0.4145 | 1.4982 | 0.0000 |
| `query_answer__w128__b1__binary__rflip050__width` | updates | 2× | 128 | 0.2040 | 0.3183 | 1.5117 | 0.0000 |
| `query_answer__w128__b2__binary__rflip050__width` | bits | 1× | 16 | 0.2122 | 0.2021 | 1.5285 | 0.0000 |
| `query_answer__w128__b2__binary__rflip050__width` | bits | 2× | 32 | 0.2227 | 0.1020 | 1.5473 | 0.0000 |
| `query_answer__w128__b2__binary__rflip050__width` | updates | 1× | 64 | 0.1912 | 0.4905 | 1.5420 | 0.0000 |
| `query_answer__w128__b2__binary__rflip050__width` | updates | 2× | 128 | 0.1997 | 0.2799 | 1.5517 | 0.0000 |
| `query_answer__w128__b4__binary__rflip050__width` | bits | 1× | 8 | 0.1765 | 0.7081 | 1.4034 | 0.0000 |
| `query_answer__w128__b4__binary__rflip050__width` | bits | 2× | 16 | 0.2398 | 0.1441 | 1.5505 | 0.0000 |
| `query_answer__w128__b4__binary__rflip050__width` | updates | 1× | 64 | 0.1995 | 0.4751 | 1.5628 | 0.0000 |
| `query_answer__w128__b4__binary__rflip050__width` | updates | 2× | 128 | 0.2113 | 0.2740 | 1.5800 | 0.0000 |
