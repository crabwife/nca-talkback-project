# Query–reply · binary · 20% training flips on reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-rflip200.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__rflip200__width` | bits | 1× | 32 | 0.3808 | 0.1766 | 1.4994 | 0.0000 |
| `query_answer__w032__b1__binary__rflip200__width` | bits | 2× | 64 | 0.3832 | 0.0844 | 1.5332 | 0.0000 |
| `query_answer__w032__b1__binary__rflip200__width` | updates | 1× | 64 | 0.2316 | 0.3339 | 1.4766 | 0.0000 |
| `query_answer__w032__b1__binary__rflip200__width` | updates | 2× | 128 | 0.2462 | 0.1676 | 1.5428 | 0.0000 |
| `query_answer__w032__b2__binary__rflip200__width` | bits | 1× | 16 | 0.3050 | 0.2261 | 1.5279 | 0.0000 |
| `query_answer__w032__b2__binary__rflip200__width` | bits | 2× | 32 | 0.2576 | 0.1584 | 1.5568 | 0.0000 |
| `query_answer__w032__b2__binary__rflip200__width` | updates | 1× | 64 | 0.3738 | 0.1934 | 1.4954 | 0.0000 |
| `query_answer__w032__b2__binary__rflip200__width` | updates | 2× | 128 | 0.3868 | 0.0920 | 1.5209 | 0.0000 |
| `query_answer__w032__b4__binary__rflip200__width` | bits | 1× | 8 | 0.2832 | 0.5298 | 1.4579 | 0.0000 |
| `query_answer__w032__b4__binary__rflip200__width` | bits | 2× | 16 | 0.3267 | 0.1251 | 1.5497 | 0.0000 |
| `query_answer__w032__b4__binary__rflip200__width` | updates | 1× | 64 | 0.4495 | 0.0689 | 1.5783 | 0.0000 |
| `query_answer__w032__b4__binary__rflip200__width` | updates | 2× | 128 | 0.4597 | 0.0746 | 1.6100 | 0.0000 |
| `query_answer__w064__b1__binary__rflip200__width` | bits | 1× | 32 | 0.3813 | 0.1015 | 1.5474 | 0.0000 |
| `query_answer__w064__b1__binary__rflip200__width` | bits | 2× | 64 | 0.3823 | 0.0709 | 1.5633 | 0.0000 |
| `query_answer__w064__b1__binary__rflip200__width` | updates | 1× | 64 | 0.2298 | 0.1555 | 1.5358 | 0.0000 |
| `query_answer__w064__b1__binary__rflip200__width` | updates | 2× | 128 | 0.2475 | 0.1145 | 1.5919 | 0.0000 |
| `query_answer__w064__b2__binary__rflip200__width` | bits | 1× | 16 | 0.2733 | 0.1353 | 1.5692 | 0.0000 |
| `query_answer__w064__b2__binary__rflip200__width` | bits | 2× | 32 | 0.2648 | 0.1296 | 1.5932 | 0.0000 |
| `query_answer__w064__b2__binary__rflip200__width` | updates | 1× | 64 | 0.2027 | 0.4443 | 1.4908 | 0.0000 |
| `query_answer__w064__b2__binary__rflip200__width` | updates | 2× | 128 | 0.2059 | 0.3805 | 1.4959 | 0.0000 |
| `query_answer__w064__b4__binary__rflip200__width` | bits | 1× | 8 | 0.2030 | 0.6373 | 1.4188 | 0.0000 |
| `query_answer__w064__b4__binary__rflip200__width` | bits | 2× | 16 | 0.2413 | 0.1568 | 1.5551 | 0.0000 |
| `query_answer__w064__b4__binary__rflip200__width` | updates | 1× | 64 | 0.2294 | 0.2095 | 1.5720 | 0.0000 |
| `query_answer__w064__b4__binary__rflip200__width` | updates | 2× | 128 | 0.2341 | 0.1763 | 1.6381 | 0.0000 |
| `query_answer__w128__b1__binary__rflip200__width` | bits | 1× | 32 | 0.3522 | 0.0972 | 1.5400 | 0.0000 |
| `query_answer__w128__b1__binary__rflip200__width` | bits | 2× | 64 | 0.3651 | 0.0729 | 1.5475 | 0.0000 |
| `query_answer__w128__b1__binary__rflip200__width` | updates | 1× | 64 | 0.2250 | 0.1890 | 1.5341 | 0.0000 |
| `query_answer__w128__b1__binary__rflip200__width` | updates | 2× | 128 | 0.2487 | 0.1566 | 1.5411 | 0.0000 |
| `query_answer__w128__b2__binary__rflip200__width` | bits | 1× | 16 | 0.2172 | 0.1718 | 1.5659 | 0.0000 |
| `query_answer__w128__b2__binary__rflip200__width` | bits | 2× | 32 | 0.2157 | 0.1020 | 1.5751 | 0.0000 |
| `query_answer__w128__b2__binary__rflip200__width` | updates | 1× | 64 | 0.2144 | 0.2864 | 1.6019 | 0.0000 |
| `query_answer__w128__b2__binary__rflip200__width` | updates | 2× | 128 | 0.2204 | 0.2268 | 1.6495 | 0.0000 |
| `query_answer__w128__b4__binary__rflip200__width` | bits | 1× | 8 | 0.2521 | 0.5596 | 1.4918 | 0.0000 |
| `query_answer__w128__b4__binary__rflip200__width` | bits | 2× | 16 | 0.2939 | 0.1360 | 1.5588 | 0.0000 |
| `query_answer__w128__b4__binary__rflip200__width` | updates | 1× | 64 | 0.2148 | 0.4861 | 1.6482 | 0.0000 |
| `query_answer__w128__b4__binary__rflip200__width` | updates | 2× | 128 | 0.2292 | 0.4084 | 1.6948 | 0.0000 |
