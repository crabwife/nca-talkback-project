# Query–reply · binary · learned Bernoulli sampling on query

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qbern.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qbern__width` | bits | 1× | 32 | 0.2727 | 0.3665 | 1.4959 | 0.0000 |
| `query_answer__w032__b1__binary__qbern__width` | bits | 2× | 64 | 0.2496 | 0.5660 | 1.4658 | 0.0000 |
| `query_answer__w032__b1__binary__qbern__width` | updates | 1× | 64 | 0.1812 | 0.6790 | 1.3980 | 0.0000 |
| `query_answer__w032__b1__binary__qbern__width` | updates | 2× | 128 | 0.1820 | 0.6701 | 1.4032 | 0.0000 |
| `query_answer__w032__b2__binary__qbern__width` | bits | 1× | 16 | 0.3154 | 0.3205 | 1.5526 | 0.0000 |
| `query_answer__w032__b2__binary__qbern__width` | bits | 2× | 32 | 0.2725 | 0.4413 | 1.5203 | 0.0000 |
| `query_answer__w032__b2__binary__qbern__width` | updates | 1× | 64 | 0.1720 | 0.7317 | 1.3911 | 0.0000 |
| `query_answer__w032__b2__binary__qbern__width` | updates | 2× | 128 | 0.1829 | 0.7185 | 1.4044 | 0.0000 |
| `query_answer__w032__b4__binary__qbern__width` | bits | 1× | 8 | 0.2853 | 0.4799 | 1.5137 | 0.0000 |
| `query_answer__w032__b4__binary__qbern__width` | bits | 2× | 16 | 0.2295 | 0.4360 | 1.5712 | 0.0000 |
| `query_answer__w032__b4__binary__qbern__width` | updates | 1× | 64 | 0.1655 | 0.7128 | 1.3868 | 0.0000 |
| `query_answer__w032__b4__binary__qbern__width` | updates | 2× | 128 | 0.1668 | 0.7099 | 1.3991 | 0.0000 |
| `query_answer__w064__b1__binary__qbern__width` | bits | 1× | 32 | 0.2619 | 0.4963 | 1.5083 | 0.0000 |
| `query_answer__w064__b1__binary__qbern__width` | bits | 2× | 64 | 0.2388 | 0.3804 | 1.4861 | 0.0000 |
| `query_answer__w064__b1__binary__qbern__width` | updates | 1× | 64 | 0.1903 | 0.6754 | 1.4485 | 0.0000 |
| `query_answer__w064__b1__binary__qbern__width` | updates | 2× | 128 | 0.1806 | 0.6247 | 1.4625 | 0.0000 |
| `query_answer__w064__b2__binary__qbern__width` | bits | 1× | 16 | 0.2668 | 0.5416 | 1.4937 | 0.0000 |
| `query_answer__w064__b2__binary__qbern__width` | bits | 2× | 32 | 0.2349 | 0.4857 | 1.4841 | 0.0000 |
| `query_answer__w064__b2__binary__qbern__width` | updates | 1× | 64 | 0.1955 | 0.6851 | 1.4976 | 0.0000 |
| `query_answer__w064__b2__binary__qbern__width` | updates | 2× | 128 | 0.1911 | 0.6864 | 1.4799 | 0.0000 |
| `query_answer__w064__b4__binary__qbern__width` | bits | 1× | 8 | 0.2536 | 0.6201 | 1.5612 | 0.0000 |
| `query_answer__w064__b4__binary__qbern__width` | bits | 2× | 16 | 0.2068 | 0.5672 | 1.5165 | 0.0000 |
| `query_answer__w064__b4__binary__qbern__width` | updates | 1× | 64 | 0.1735 | 0.7311 | 1.4256 | 0.0000 |
| `query_answer__w064__b4__binary__qbern__width` | updates | 2× | 128 | 0.1762 | 0.7120 | 1.4384 | 0.0000 |
| `query_answer__w128__b1__binary__qbern__width` | bits | 1× | 32 | 0.2138 | 0.6132 | 1.4499 | 0.0000 |
| `query_answer__w128__b1__binary__qbern__width` | bits | 2× | 64 | 0.1949 | 0.5946 | 1.4495 | 0.0000 |
| `query_answer__w128__b1__binary__qbern__width` | updates | 1× | 64 | 0.1949 | 0.6173 | 1.4189 | 0.0000 |
| `query_answer__w128__b1__binary__qbern__width` | updates | 2× | 128 | 0.1929 | 0.5279 | 1.4379 | 0.0000 |
| `query_answer__w128__b2__binary__qbern__width` | bits | 1× | 16 | 0.1949 | 0.5918 | 1.4493 | 0.0000 |
| `query_answer__w128__b2__binary__qbern__width` | bits | 2× | 32 | 0.1819 | 0.4894 | 1.4670 | 0.0000 |
| `query_answer__w128__b2__binary__qbern__width` | updates | 1× | 64 | 0.1850 | 0.7332 | 1.4357 | 0.0000 |
| `query_answer__w128__b2__binary__qbern__width` | updates | 2× | 128 | 0.1833 | 0.7457 | 1.4255 | 0.0000 |
| `query_answer__w128__b4__binary__qbern__width` | bits | 1× | 8 | 0.2957 | 0.5213 | 1.6164 | 0.0000 |
| `query_answer__w128__b4__binary__qbern__width` | bits | 2× | 16 | 0.2266 | 0.3728 | 1.5736 | 0.0000 |
| `query_answer__w128__b4__binary__qbern__width` | updates | 1× | 64 | 0.1871 | 0.7147 | 1.5377 | 0.0000 |
| `query_answer__w128__b4__binary__qbern__width` | updates | 2× | 128 | 0.2164 | 0.6244 | 1.5261 | 0.0000 |
