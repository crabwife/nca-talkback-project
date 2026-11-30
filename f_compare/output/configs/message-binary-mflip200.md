# One-way message · binary · 20% training flips on message

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](message-binary-mflip200.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4 hard bits per packet, for 1, 2, 4 payload bits per directed outbound send, respectively. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `message__w032__b1__binary__mflip200__width` | bits | 1× | 64 | 0.6070 | 0.0069 | 1.5416 | 0.0000 |
| `message__w032__b1__binary__mflip200__width` | bits | 2× | 128 | 0.6063 | 0.0032 | 1.5419 | 0.0000 |
| `message__w032__b1__binary__mflip200__width` | updates | 1× | 64 | 0.6072 | 0.0040 | 1.5418 | 0.0000 |
| `message__w032__b1__binary__mflip200__width` | updates | 2× | 128 | 0.6064 | 0.0059 | 1.5446 | 0.0000 |
| `message__w032__b2__binary__mflip200__width` | bits | 1× | 32 | 0.6108 | 0.0000 | 1.5478 | 0.0000 |
| `message__w032__b2__binary__mflip200__width` | bits | 2× | 64 | 0.6107 | 0.0000 | 1.5542 | 0.0000 |
| `message__w032__b2__binary__mflip200__width` | updates | 1× | 64 | 0.4634 | 0.1182 | 1.5584 | 0.0000 |
| `message__w032__b2__binary__mflip200__width` | updates | 2× | 128 | 0.5354 | 0.1095 | 1.5296 | 0.0000 |
| `message__w032__b4__binary__mflip200__width` | bits | 1× | 16 | 0.6111 | 0.0000 | 1.5385 | 0.0000 |
| `message__w032__b4__binary__mflip200__width` | bits | 2× | 32 | 0.6121 | 0.0000 | 1.5372 | 0.0000 |
| `message__w032__b4__binary__mflip200__width` | updates | 1× | 64 | 0.6115 | 0.0000 | 1.5392 | 0.0000 |
| `message__w032__b4__binary__mflip200__width` | updates | 2× | 128 | 0.6116 | 0.0000 | 1.5391 | 0.0000 |
| `message__w064__b1__binary__mflip200__width` | bits | 1× | 64 | 0.6084 | 0.0028 | 1.5404 | 0.0000 |
| `message__w064__b1__binary__mflip200__width` | bits | 2× | 128 | 0.6080 | 0.0025 | 1.5410 | 0.0000 |
| `message__w064__b1__binary__mflip200__width` | updates | 1× | 64 | 0.6084 | 0.0028 | 1.5404 | 0.0000 |
| `message__w064__b1__binary__mflip200__width` | updates | 2× | 128 | 0.6080 | 0.0025 | 1.5410 | 0.0000 |
| `message__w064__b2__binary__mflip200__width` | bits | 1× | 32 | 0.6124 | 0.0009 | 1.5399 | 0.0000 |
| `message__w064__b2__binary__mflip200__width` | bits | 2× | 64 | 0.6122 | 0.0012 | 1.5428 | 0.0000 |
| `message__w064__b2__binary__mflip200__width` | updates | 1× | 64 | 0.6087 | 0.0023 | 1.5580 | 0.0000 |
| `message__w064__b2__binary__mflip200__width` | updates | 2× | 128 | 0.6129 | 0.0000 | 1.5370 | 0.0000 |
| `message__w064__b4__binary__mflip200__width` | bits | 1× | 16 | 0.6056 | 0.0004 | 1.5457 | 0.0000 |
| `message__w064__b4__binary__mflip200__width` | bits | 2× | 32 | 0.6103 | 0.0000 | 1.5421 | 0.0000 |
| `message__w064__b4__binary__mflip200__width` | updates | 1× | 64 | 0.5372 | 0.0351 | 1.5257 | 0.0000 |
| `message__w064__b4__binary__mflip200__width` | updates | 2× | 128 | 0.5226 | 0.1014 | 1.5403 | 0.0000 |
| `message__w128__b1__binary__mflip200__width` | bits | 1× | 64 | 0.6085 | 0.0027 | 1.5400 | 0.0000 |
| `message__w128__b1__binary__mflip200__width` | bits | 2× | 128 | 0.6086 | 0.0027 | 1.5444 | 0.0000 |
| `message__w128__b1__binary__mflip200__width` | updates | 1× | 64 | 0.6085 | 0.0027 | 1.5400 | 0.0000 |
| `message__w128__b1__binary__mflip200__width` | updates | 2× | 128 | 0.6086 | 0.0027 | 1.5444 | 0.0000 |
| `message__w128__b2__binary__mflip200__width` | bits | 1× | 32 | 0.6108 | 0.0020 | 1.5444 | 0.0000 |
| `message__w128__b2__binary__mflip200__width` | bits | 2× | 64 | 0.6112 | 0.0020 | 1.5476 | 0.0000 |
| `message__w128__b2__binary__mflip200__width` | updates | 1× | 64 | 0.6097 | 0.0000 | 1.5690 | 0.0000 |
| `message__w128__b2__binary__mflip200__width` | updates | 2× | 128 | 0.5638 | 0.0864 | 1.6608 | 0.0000 |
| `message__w128__b4__binary__mflip200__width` | bits | 1× | 16 | 0.6087 | 0.0003 | 1.5516 | 0.0000 |
| `message__w128__b4__binary__mflip200__width` | bits | 2× | 32 | 0.6095 | 0.0003 | 1.5477 | 0.0000 |
| `message__w128__b4__binary__mflip200__width` | updates | 1× | 64 | 0.5287 | 0.0602 | 1.5291 | 0.0000 |
| `message__w128__b4__binary__mflip200__width` | updates | 2× | 128 | 0.5440 | 0.0971 | 1.5310 | 0.0000 |
