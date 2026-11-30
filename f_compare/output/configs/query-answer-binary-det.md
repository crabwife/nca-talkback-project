# Query–reply · binary · deterministic

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-det.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__det__width` | bits | 1× | 32 | 0.2930 | 0.4144 | 1.5194 | 0.0000 |
| `query_answer__w032__b1__binary__det__width` | bits | 2× | 64 | 0.2822 | 0.3638 | 1.5175 | 0.0000 |
| `query_answer__w032__b1__binary__det__width` | updates | 1× | 64 | 0.2343 | 0.5036 | 1.4786 | 0.0000 |
| `query_answer__w032__b1__binary__det__width` | updates | 2× | 128 | 0.2456 | 0.5092 | 1.5571 | 0.0000 |
| `query_answer__w032__b2__binary__det__width` | bits | 1× | 16 | 0.3077 | 0.2989 | 1.5145 | 0.0000 |
| `query_answer__w032__b2__binary__det__width` | bits | 2× | 32 | 0.2499 | 0.4932 | 1.4860 | 0.0000 |
| `query_answer__w032__b2__binary__det__width` | updates | 1× | 64 | 0.1930 | 0.6765 | 1.4213 | 0.0000 |
| `query_answer__w032__b2__binary__det__width` | updates | 2× | 128 | 0.2022 | 0.6645 | 1.4226 | 0.0000 |
| `query_answer__w032__b4__binary__det__width` | bits | 1× | 8 | 0.2526 | 0.6032 | 1.5089 | 0.0000 |
| `query_answer__w032__b4__binary__det__width` | bits | 2× | 16 | 0.2231 | 0.4705 | 1.5240 | 0.0000 |
| `query_answer__w032__b4__binary__det__width` | updates | 1× | 64 | 0.1836 | 0.6630 | 1.5006 | 0.0000 |
| `query_answer__w032__b4__binary__det__width` | updates | 2× | 128 | 0.2001 | 0.6784 | 1.4988 | 0.0000 |
| `query_answer__w064__b1__binary__det__width` | bits | 1× | 32 | 0.1956 | 0.6815 | 1.4327 | 0.0000 |
| `query_answer__w064__b1__binary__det__width` | bits | 2× | 64 | 0.2067 | 0.6190 | 1.4333 | 0.0000 |
| `query_answer__w064__b1__binary__det__width` | updates | 1× | 64 | 0.2690 | 0.5311 | 1.4998 | 0.0000 |
| `query_answer__w064__b1__binary__det__width` | updates | 2× | 128 | 0.2361 | 0.4718 | 1.4794 | 0.0000 |
| `query_answer__w064__b2__binary__det__width` | bits | 1× | 16 | 0.1830 | 0.6439 | 1.4264 | 0.0000 |
| `query_answer__w064__b2__binary__det__width` | bits | 2× | 32 | 0.1810 | 0.6482 | 1.4077 | 0.0000 |
| `query_answer__w064__b2__binary__det__width` | updates | 1× | 64 | 0.1701 | 0.6753 | 1.4234 | 0.0000 |
| `query_answer__w064__b2__binary__det__width` | updates | 2× | 128 | 0.1710 | 0.6721 | 1.4254 | 0.0000 |
| `query_answer__w064__b4__binary__det__width` | bits | 1× | 8 | 0.2292 | 0.6741 | 1.5273 | 0.0000 |
| `query_answer__w064__b4__binary__det__width` | bits | 2× | 16 | 0.2146 | 0.4463 | 1.5703 | 0.0000 |
| `query_answer__w064__b4__binary__det__width` | updates | 1× | 64 | 0.1753 | 0.7080 | 1.4430 | 0.0000 |
| `query_answer__w064__b4__binary__det__width` | updates | 2× | 128 | 0.1751 | 0.7038 | 1.4398 | 0.0000 |
| `query_answer__w128__b1__binary__det__width` | bits | 1× | 32 | 0.1862 | 0.6160 | 1.4372 | 0.0000 |
| `query_answer__w128__b1__binary__det__width` | bits | 2× | 64 | 0.1856 | 0.5396 | 1.4425 | 0.0000 |
| `query_answer__w128__b1__binary__det__width` | updates | 1× | 64 | 0.2351 | 0.6097 | 1.4327 | 0.0000 |
| `query_answer__w128__b1__binary__det__width` | updates | 2× | 128 | 0.2225 | 0.5586 | 1.4618 | 0.0000 |
| `query_answer__w128__b2__binary__det__width` | bits | 1× | 16 | 0.1822 | 0.6540 | 1.4296 | 0.0000 |
| `query_answer__w128__b2__binary__det__width` | bits | 2× | 32 | 0.1957 | 0.6678 | 1.4135 | 0.0000 |
| `query_answer__w128__b2__binary__det__width` | updates | 1× | 64 | 0.2061 | 0.5150 | 1.4827 | 0.0000 |
| `query_answer__w128__b2__binary__det__width` | updates | 2× | 128 | 0.2715 | 0.4350 | 1.5200 | 0.0000 |
| `query_answer__w128__b4__binary__det__width` | bits | 1× | 8 | 0.2453 | 0.6159 | 1.5929 | 0.0000 |
| `query_answer__w128__b4__binary__det__width` | bits | 2× | 16 | 0.1950 | 0.5047 | 1.4852 | 0.0000 |
| `query_answer__w128__b4__binary__det__width` | updates | 1× | 64 | 0.1804 | 0.7153 | 1.4534 | 0.0000 |
| `query_answer__w128__b4__binary__det__width` | updates | 2× | 128 | 0.2044 | 0.6325 | 1.4934 | 0.0000 |
