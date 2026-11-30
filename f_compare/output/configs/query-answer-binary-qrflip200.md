# Query–reply · binary · 20% training flips on query and reply

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](query-answer-binary-qrflip200.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 2, 4, 8 payload bits per query–reply exchange, respectively. The size shown applies to each of the query and the reply. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `query_answer__w032__b1__binary__qrflip200__width` | bits | 1× | 32 | 0.6101 | 0.0000 | 1.5413 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip200__width` | bits | 2× | 64 | 0.5806 | 0.0381 | 1.5607 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip200__width` | updates | 1× | 64 | 0.6115 | 0.0000 | 1.5552 | 0.0000 |
| `query_answer__w032__b1__binary__qrflip200__width` | updates | 2× | 128 | 0.6118 | 0.0016 | 1.5720 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip200__width` | bits | 1× | 16 | 0.6093 | 0.0000 | 1.5477 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip200__width` | bits | 2× | 32 | 0.6110 | 0.0020 | 1.5566 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip200__width` | updates | 1× | 64 | 0.6075 | 0.0059 | 1.5750 | 0.0000 |
| `query_answer__w032__b2__binary__qrflip200__width` | updates | 2× | 128 | 0.5438 | 0.0316 | 1.5996 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip200__width` | bits | 1× | 8 | 0.6118 | 0.0000 | 1.5403 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip200__width` | bits | 2× | 16 | 0.6124 | 0.0014 | 1.5359 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip200__width` | updates | 1× | 64 | 0.6129 | 0.0000 | 1.5356 | 0.0000 |
| `query_answer__w032__b4__binary__qrflip200__width` | updates | 2× | 128 | 0.6114 | 0.0014 | 1.5452 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip200__width` | bits | 1× | 32 | 0.6101 | 0.0020 | 1.5440 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip200__width` | bits | 2× | 64 | 0.6098 | 0.0020 | 1.5474 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip200__width` | updates | 1× | 64 | 0.6075 | 0.0000 | 1.5597 | 0.0000 |
| `query_answer__w064__b1__binary__qrflip200__width` | updates | 2× | 128 | 0.6066 | 0.0035 | 1.6005 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip200__width` | bits | 1× | 16 | 0.6104 | 0.0000 | 1.5382 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip200__width` | bits | 2× | 32 | 0.6075 | 0.0000 | 1.5408 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip200__width` | updates | 1× | 64 | 0.6119 | 0.0001 | 1.5457 | 0.0000 |
| `query_answer__w064__b2__binary__qrflip200__width` | updates | 2× | 128 | 0.6121 | 0.0016 | 1.5529 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip200__width` | bits | 1× | 8 | 0.6080 | 0.0000 | 1.5559 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip200__width` | bits | 2× | 16 | 0.6124 | 0.0000 | 1.5370 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip200__width` | updates | 1× | 64 | 0.3829 | 0.3409 | 1.4919 | 0.0000 |
| `query_answer__w064__b4__binary__qrflip200__width` | updates | 2× | 128 | 0.4378 | 0.1671 | 1.5388 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip200__width` | bits | 1× | 32 | 0.6075 | 0.0059 | 1.5611 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip200__width` | bits | 2× | 64 | 0.5988 | 0.0139 | 1.6357 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip200__width` | updates | 1× | 64 | 0.6068 | 0.0020 | 1.5597 | 0.0000 |
| `query_answer__w128__b1__binary__qrflip200__width` | updates | 2× | 128 | 0.6029 | 0.0052 | 1.5712 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip200__width` | bits | 1× | 16 | 0.6094 | 0.0016 | 1.5458 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip200__width` | bits | 2× | 32 | 0.6090 | 0.0059 | 1.5493 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip200__width` | updates | 1× | 64 | 0.6094 | 0.0000 | 1.5582 | 0.0000 |
| `query_answer__w128__b2__binary__qrflip200__width` | updates | 2× | 128 | 0.6097 | 0.0000 | 1.5677 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip200__width` | bits | 1× | 8 | 0.6115 | 0.0000 | 1.5406 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip200__width` | bits | 2× | 16 | 0.6121 | 0.0000 | 1.5370 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip200__width` | updates | 1× | 64 | 0.5013 | 0.1968 | 1.6055 | 0.0000 |
| `query_answer__w128__b4__binary__qrflip200__width` | updates | 2× | 128 | 0.5111 | 0.0751 | 1.7085 | 0.0000 |
