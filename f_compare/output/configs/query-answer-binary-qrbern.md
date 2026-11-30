# Query–reply · binary · learned Bernoulli sampling on query and reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qrbern.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qrbern__width` | bits | 1× | 32 | 0.3318 | 0.2806 | 1.5433 | 0.0000 |
| `query_answer__w032__b1__binary__qrbern__width` | bits | 2× | 64 | 0.3183 | 0.3255 | 1.5301 | 0.0000 |
| `query_answer__w032__b1__binary__qrbern__width` | updates | 1× | 64 | 0.2243 | 0.6194 | 1.4394 | 0.0000 |
| `query_answer__w032__b1__binary__qrbern__width` | updates | 2× | 128 | 0.2288 | 0.5629 | 1.4495 | 0.0000 |
| `query_answer__w032__b2__binary__qrbern__width` | bits | 1× | 16 | 0.2889 | 0.3480 | 1.5187 | 0.0000 |
| `query_answer__w032__b2__binary__qrbern__width` | bits | 2× | 32 | 0.2500 | 0.3631 | 1.5120 | 0.0000 |
| `query_answer__w032__b2__binary__qrbern__width` | updates | 1× | 64 | 0.2252 | 0.5912 | 1.4073 | 0.0000 |
| `query_answer__w032__b2__binary__qrbern__width` | updates | 2× | 128 | 0.2259 | 0.5057 | 1.4358 | 0.0000 |
| `query_answer__w032__b4__binary__qrbern__width` | bits | 1× | 8 | 0.2567 | 0.6255 | 1.5236 | 0.0000 |
| `query_answer__w032__b4__binary__qrbern__width` | bits | 2× | 16 | 0.2150 | 0.3462 | 1.5627 | 0.0000 |
| `query_answer__w032__b4__binary__qrbern__width` | updates | 1× | 64 | 0.2751 | 0.4509 | 1.4730 | 0.0000 |
| `query_answer__w032__b4__binary__qrbern__width` | updates | 2× | 128 | 0.2732 | 0.4998 | 1.4686 | 0.0000 |
| `query_answer__w064__b1__binary__qrbern__width` | bits | 1× | 32 | 0.2365 | 0.5642 | 1.4819 | 0.0000 |
| `query_answer__w064__b1__binary__qrbern__width` | bits | 2× | 64 | 0.2664 | 0.4297 | 1.5126 | 0.0000 |
| `query_answer__w064__b1__binary__qrbern__width` | updates | 1× | 64 | 0.1913 | 0.6863 | 1.4049 | 0.0000 |
| `query_answer__w064__b1__binary__qrbern__width` | updates | 2× | 128 | 0.1865 | 0.6964 | 1.3920 | 0.0000 |
| `query_answer__w064__b2__binary__qrbern__width` | bits | 1× | 16 | 0.3024 | 0.4320 | 1.5298 | 0.0000 |
| `query_answer__w064__b2__binary__qrbern__width` | bits | 2× | 32 | 0.2442 | 0.4587 | 1.5203 | 0.0000 |
| `query_answer__w064__b2__binary__qrbern__width` | updates | 1× | 64 | 0.1704 | 0.7244 | 1.3682 | 0.0000 |
| `query_answer__w064__b2__binary__qrbern__width` | updates | 2× | 128 | 0.1622 | 0.7188 | 1.3729 | 0.0000 |
| `query_answer__w064__b4__binary__qrbern__width` | bits | 1× | 8 | 0.2586 | 0.5920 | 1.5812 | 0.0000 |
| `query_answer__w064__b4__binary__qrbern__width` | bits | 2× | 16 | 0.2355 | 0.4134 | 1.6081 | 0.0000 |
| `query_answer__w064__b4__binary__qrbern__width` | updates | 1× | 64 | 0.1749 | 0.7551 | 1.3889 | 0.0000 |
| `query_answer__w064__b4__binary__qrbern__width` | updates | 2× | 128 | 0.1730 | 0.7533 | 1.4020 | 0.0000 |
| `query_answer__w128__b1__binary__qrbern__width` | bits | 1× | 32 | 0.2140 | 0.5617 | 1.4841 | 0.0000 |
| `query_answer__w128__b1__binary__qrbern__width` | bits | 2× | 64 | 0.1977 | 0.4360 | 1.4985 | 0.0000 |
| `query_answer__w128__b1__binary__qrbern__width` | updates | 1× | 64 | 0.1848 | 0.6906 | 1.4088 | 0.0000 |
| `query_answer__w128__b1__binary__qrbern__width` | updates | 2× | 128 | 0.1942 | 0.6821 | 1.4147 | 0.0000 |
| `query_answer__w128__b2__binary__qrbern__width` | bits | 1× | 16 | 0.2769 | 0.3708 | 1.5124 | 0.0000 |
| `query_answer__w128__b2__binary__qrbern__width` | bits | 2× | 32 | 0.2611 | 0.5279 | 1.5026 | 0.0000 |
| `query_answer__w128__b2__binary__qrbern__width` | updates | 1× | 64 | 0.1752 | 0.7368 | 1.4057 | 0.0000 |
| `query_answer__w128__b2__binary__qrbern__width` | updates | 2× | 128 | 0.1780 | 0.7228 | 1.4075 | 0.0000 |
| `query_answer__w128__b4__binary__qrbern__width` | bits | 1× | 8 | 0.2771 | 0.5393 | 1.6085 | 0.0000 |
| `query_answer__w128__b4__binary__qrbern__width` | bits | 2× | 16 | 0.2332 | 0.3646 | 1.5742 | 0.0000 |
| `query_answer__w128__b4__binary__qrbern__width` | updates | 1× | 64 | 0.1768 | 0.7344 | 1.4720 | 0.0000 |
| `query_answer__w128__b4__binary__qrbern__width` | updates | 2× | 128 | 0.1830 | 0.7236 | 1.5359 | 0.0000 |
