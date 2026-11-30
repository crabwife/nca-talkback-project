# Query–reply · binary · 5% training flips on query and reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qrflip050.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qrflip050__width` | bits | 1× | 32 | 0.3338 | 0.2815 | 1.4885 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip050__width` | bits | 2× | 64 | 0.3182 | 0.1245 | 1.5703 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip050__width` | updates | 1× | 64 | 0.2019 | 0.4251 | 1.4545 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip050__width` | updates | 2× | 128 | 0.2222 | 0.1318 | 1.5245 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip050__width` | bits | 1× | 16 | 0.4811 | 0.2088 | 1.5242 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip050__width` | bits | 2× | 32 | 0.4918 | 0.0482 | 1.6134 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip050__width` | updates | 1× | 64 | 0.2393 | 0.3782 | 1.4925 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip050__width` | updates | 2× | 128 | 0.2359 | 0.3046 | 1.5201 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip050__width` | bits | 1× | 8 | 0.2319 | 0.6291 | 1.4243 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip050__width` | bits | 2× | 16 | 0.2714 | 0.2125 | 1.5519 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip050__width` | updates | 1× | 64 | 0.2720 | 0.4398 | 1.6183 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip050__width` | updates | 2× | 128 | 0.2731 | 0.3254 | 1.6700 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip050__width` | bits | 1× | 32 | 0.1803 | 0.4876 | 1.4138 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip050__width` | bits | 2× | 64 | 0.2224 | 0.1369 | 1.5230 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip050__width` | updates | 1× | 64 | 0.1887 | 0.3830 | 1.4266 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip050__width` | updates | 2× | 128 | 0.2169 | 0.1131 | 1.5469 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip050__width` | bits | 1× | 16 | 0.3534 | 0.3789 | 1.4575 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip050__width` | bits | 2× | 32 | 0.3702 | 0.1049 | 1.5555 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip050__width` | updates | 1× | 64 | 0.2150 | 0.4560 | 1.4867 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip050__width` | updates | 2× | 128 | 0.2305 | 0.2692 | 1.5266 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip050__width` | bits | 1× | 8 | 0.1962 | 0.6840 | 1.4058 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip050__width` | bits | 2× | 16 | 0.2540 | 0.1560 | 1.5472 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip050__width` | updates | 1× | 64 | 0.2661 | 0.4704 | 1.5442 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip050__width` | updates | 2× | 128 | 0.2792 | 0.3093 | 1.6250 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip050__width` | bits | 1× | 32 | 0.1987 | 0.4381 | 1.4203 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip050__width` | bits | 2× | 64 | 0.2401 | 0.1273 | 1.5283 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip050__width` | updates | 1× | 64 | 0.2728 | 0.3990 | 1.4702 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip050__width` | updates | 2× | 128 | 0.2817 | 0.1397 | 1.5309 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip050__width` | bits | 1× | 16 | 0.3177 | 0.4034 | 1.4404 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip050__width` | bits | 2× | 32 | 0.3030 | 0.1429 | 1.5377 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip050__width` | updates | 1× | 64 | 0.2522 | 0.5518 | 1.5754 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip050__width` | updates | 2× | 128 | 0.2624 | 0.3362 | 1.6212 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip050__width` | bits | 1× | 8 | 0.1725 | 0.7077 | 1.3990 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip050__width` | bits | 2× | 16 | 0.2501 | 0.1386 | 1.5564 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip050__width` | updates | 1× | 64 | 0.2124 | 0.4430 | 1.5720 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip050__width` | updates | 2× | 128 | 0.2264 | 0.2404 | 1.6111 | 0.0000 |
