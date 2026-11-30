# One-way message · binary · deterministic

[Find another configuration](README.md#find-a-configuration) · [Summary CSV](config_summary.csv) · [All test and train conditions](../tables/comparison/README.md)

![Four quality metrics by model, budget and horizon](message-binary-det.png)

**Figure. Clean evaluation on the joint held-out split.** Packet sizes are 1, 2, 4, 8 hard bits per packet, for 1, 2, 4, 8 payload bits per directed outbound send, respectively. Row labels show MLP hidden width and packet size where applicable. The split combines unseen angles, positions and saturation values. Each symbol is the mean of five independently trained replicates. Within a replicate, the evaluation averages across cases and channel trials. Horizontal bars show the archived 95% percentile bootstrap intervals across training replicates (1,000 resamples). With five replicates, use these intervals descriptively. Circles and squares mark update-matched evaluation at 64 and 128 rollout steps. Triangles and diamonds mark bit-matched evaluation at the base and doubled rollout horizons. The number of steps varies with payload cost in the bit-matched regime. The table gives the actual steps. Clean evaluation means zero externally injected test flips. Learned Bernoulli sampling remains part of the corresponding models. Dashed vertical lines show the per-case reconstruction cutoffs for the first three metrics. A case passes only if foreground RGBA RMSE is ≤ 0.10, silhouette intersection-over-union is ≥ 0.85, and detail RMSE is ≤ 0.75 times that of the oracle-mask flat-color baseline. The pass fraction comes from applying all three criteria to each case before averaging. An interval with equal endpoints appears as a marker.

| Model ID | Budget | Horizon | Steps | Foreground RMSE | Silhouette IoU | Detail ratio | Pass fraction |
|---|---|---:|---:|---:|---:|---:|---:|
| `message__w032__b1__binary__det__width` | bits | 1× | 64 | 0.2869 | 0.3944 | 1.4937 | 0.0000 |
| `message__w032__b1__binary__det__width` | bits | 2× | 128 | 0.2278 | 0.4352 | 1.5369 | 0.0000 |
| `message__w032__b1__binary__det__width` | updates | 1× | 64 | 0.2713 | 0.3736 | 1.4844 | 0.0000 |
| `message__w032__b1__binary__det__width` | updates | 2× | 128 | 0.2193 | 0.4710 | 1.5249 | 0.0000 |
| `message__w032__b2__binary__det__width` | bits | 1× | 32 | 0.2600 | 0.5333 | 1.4657 | 0.0000 |
| `message__w032__b2__binary__det__width` | bits | 2× | 64 | 0.2284 | 0.3958 | 1.4928 | 0.0000 |
| `message__w032__b2__binary__det__width` | updates | 1× | 64 | 0.2276 | 0.5294 | 1.4601 | 0.0000 |
| `message__w032__b2__binary__det__width` | updates | 2× | 128 | 0.1977 | 0.5158 | 1.4514 | 0.0000 |
| `message__w032__b4__binary__det__width` | bits | 1× | 16 | 0.3165 | 0.3569 | 1.5746 | 0.0000 |
| `message__w032__b4__binary__det__width` | bits | 2× | 32 | 0.2663 | 0.4014 | 1.5382 | 0.0000 |
| `message__w032__b4__binary__det__width` | updates | 1× | 64 | 0.2535 | 0.4478 | 1.4649 | 0.0000 |
| `message__w032__b4__binary__det__width` | updates | 2× | 128 | 0.2490 | 0.4055 | 1.4608 | 0.0000 |
| `message__w032__b8__binary__det__width` | bits | 1× | 8 | 0.2637 | 0.5933 | 1.5146 | 0.0000 |
| `message__w032__b8__binary__det__width` | bits | 2× | 16 | 0.2263 | 0.4073 | 1.5551 | 0.0000 |
| `message__w032__b8__binary__det__width` | updates | 1× | 64 | 0.1780 | 0.7336 | 1.3955 | 0.0000 |
| `message__w032__b8__binary__det__width` | updates | 2× | 128 | 0.1823 | 0.7283 | 1.3809 | 0.0000 |
| `message__w064__b1__binary__det__width` | bits | 1× | 64 | 0.2710 | 0.5102 | 1.4861 | 0.0000 |
| `message__w064__b1__binary__det__width` | bits | 2× | 128 | 0.2379 | 0.4865 | 1.4627 | 0.0000 |
| `message__w064__b1__binary__det__width` | updates | 1× | 64 | 0.2937 | 0.4524 | 1.4793 | 0.0000 |
| `message__w064__b1__binary__det__width` | updates | 2× | 128 | 0.2442 | 0.4833 | 1.4671 | 0.0000 |
| `message__w064__b2__binary__det__width` | bits | 1× | 32 | 0.2414 | 0.5504 | 1.4888 | 0.0000 |
| `message__w064__b2__binary__det__width` | bits | 2× | 64 | 0.2075 | 0.4416 | 1.4855 | 0.0000 |
| `message__w064__b2__binary__det__width` | updates | 1× | 64 | 0.2635 | 0.5313 | 1.4625 | 0.0000 |
| `message__w064__b2__binary__det__width` | updates | 2× | 128 | 0.2012 | 0.4509 | 1.4790 | 0.0000 |
| `message__w064__b4__binary__det__width` | bits | 1× | 16 | 0.1806 | 0.6955 | 1.3873 | 0.0000 |
| `message__w064__b4__binary__det__width` | bits | 2× | 32 | 0.1931 | 0.6139 | 1.4012 | 0.0000 |
| `message__w064__b4__binary__det__width` | updates | 1× | 64 | 0.2606 | 0.6005 | 1.4409 | 0.0000 |
| `message__w064__b4__binary__det__width` | updates | 2× | 128 | 0.2131 | 0.5418 | 1.4511 | 0.0000 |
| `message__w064__b8__binary__det__width` | bits | 1× | 8 | 0.2382 | 0.6322 | 1.5035 | 0.0000 |
| `message__w064__b8__binary__det__width` | bits | 2× | 16 | 0.2039 | 0.5161 | 1.5205 | 0.0000 |
| `message__w064__b8__binary__det__width` | updates | 1× | 64 | 0.2358 | 0.6087 | 1.4857 | 0.0000 |
| `message__w064__b8__binary__det__width` | updates | 2× | 128 | 0.1949 | 0.6110 | 1.4421 | 0.0000 |
| `message__w128__b1__binary__det__width` | bits | 1× | 64 | 0.2881 | 0.4224 | 1.4910 | 0.0000 |
| `message__w128__b1__binary__det__width` | bits | 2× | 128 | 0.2409 | 0.3739 | 1.4967 | 0.0000 |
| `message__w128__b1__binary__det__width` | updates | 1× | 64 | 0.2881 | 0.4224 | 1.4910 | 0.0000 |
| `message__w128__b1__binary__det__width` | updates | 2× | 128 | 0.2409 | 0.3739 | 1.4967 | 0.0000 |
| `message__w128__b2__binary__det__width` | bits | 1× | 32 | 0.2319 | 0.5366 | 1.4552 | 0.0000 |
| `message__w128__b2__binary__det__width` | bits | 2× | 64 | 0.2303 | 0.5447 | 1.4375 | 0.0000 |
| `message__w128__b2__binary__det__width` | updates | 1× | 64 | 0.2104 | 0.6812 | 1.4429 | 0.0000 |
| `message__w128__b2__binary__det__width` | updates | 2× | 128 | 0.2003 | 0.6643 | 1.4364 | 0.0000 |
| `message__w128__b4__binary__det__width` | bits | 1× | 16 | 0.1887 | 0.6788 | 1.4239 | 0.0000 |
| `message__w128__b4__binary__det__width` | bits | 2× | 32 | 0.1812 | 0.6680 | 1.4118 | 0.0000 |
| `message__w128__b4__binary__det__width` | updates | 1× | 64 | 0.1956 | 0.6924 | 1.4424 | 0.0000 |
| `message__w128__b4__binary__det__width` | updates | 2× | 128 | 0.1855 | 0.6869 | 1.4182 | 0.0000 |
| `message__w128__b8__binary__det__width` | bits | 1× | 8 | 0.2469 | 0.6106 | 1.5903 | 0.0000 |
| `message__w128__b8__binary__det__width` | bits | 2× | 16 | 0.2003 | 0.4669 | 1.5117 | 0.0000 |
| `message__w128__b8__binary__det__width` | updates | 1× | 64 | 0.1852 | 0.6908 | 1.5253 | 0.0000 |
| `message__w128__b8__binary__det__width` | updates | 2× | 128 | 0.1880 | 0.6839 | 1.5528 | 0.0000 |
