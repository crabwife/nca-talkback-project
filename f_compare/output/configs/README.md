# Cat sweep results by configuration

[Results index](../../../docs/results.md) · [All sweep figures and tables](../README.md) · [Summary CSV](config_summary.csv)

The figures cover **282 model × budget configurations** from `vacc-cat-full-001`, each trained five times. Each page shows clean joint held-out reconstruction at both rollout horizons. The highest mean pass fraction on this split across configurations and horizons was **0**.

## Find a configuration

Start with [one-way messages](#one-way-messages), [query and reply](#query-and-reply), or [controls](#controls), then choose the packet type and training channel. The plot's row labels give the MLP hidden width (32, 64, or 128) and packet size where applicable. Each FP32 value is 32 bits. The exchange cost adds the query and reply payloads. Config counts include the budget regimes shown in the figure.

### One-way messages

| Figure and training channel | Size per packet | Bits per directed send | Configs |
|---|---|---|---:|
| [deterministic](message-binary-det.md) | 1, 2, 4, 8 hard bits | 1, 2, 4, 8 | 24 |
| [learned Bernoulli sampling on message](message-binary-mbern.md) | 1, 2, 4 hard bits | 1, 2, 4 | 18 |
| [5% training flips on message](message-binary-mflip050.md) | 1, 2, 4 hard bits | 1, 2, 4 | 18 |
| [20% training flips on message](message-binary-mflip200.md) | 1, 2, 4 hard bits | 1, 2, 4 | 18 |
| [Deterministic FP32](message-float-det.md) | 1, 2, 4 FP32 values | 32, 64, 128 | 9 |

### Query and reply

| Figure and training channel | Size in each packet | Bits per exchange | Configs |
|---|---|---|---:|
| [deterministic](query-answer-binary-det.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [learned Bernoulli sampling on query](query-answer-binary-qbern.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [5% training flips on query](query-answer-binary-qflip050.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [20% training flips on query](query-answer-binary-qflip200.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [learned Bernoulli sampling on query and reply](query-answer-binary-qrbern.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [5% training flips on query and reply](query-answer-binary-qrflip050.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [20% training flips on query and reply](query-answer-binary-qrflip200.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [learned Bernoulli sampling on reply](query-answer-binary-rbern.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [5% training flips on reply](query-answer-binary-rflip050.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [20% training flips on reply](query-answer-binary-rflip200.md) | 1, 2, 4 hard bits | 2, 4, 8 | 18 |
| [Deterministic FP32](query-answer-float-det.md) | 1, 2, 4 FP32 values | 64, 128, 256 | 9 |

### Controls

| Figure and training channel | Neighbor access | Payload bits | Configs |
|---|---|---|---:|
| [Continuous-neighbor control](continuous-continuous-det.md) | 16 FP32 values per neighbor | 512 per neighbor | 3 |
| [No-message control](message-none-det.md) | No payload | 0 | 3 |

## More results

- [All evaluation conditions](../tables/comparison/README.md) includes train, composition, angle, color, translation, and joint splits. Filter by model ID and budget to find all test scopes, flip rates, and horizons.
- [Per-configuration summary CSV](config_summary.csv) has one row per model, budget, and horizon, with means and bootstrap intervals, rollout steps, parameter counts, communication costs, training-time corruption, and validation outcomes. Final validation values are means from the last logged optimizer step of each replicate. `n_val_target_reached` counts replicates whose logged validation pass fraction reached 0.8.
- [Replicate scores](../tables/replicate_scores/README.md), [training history](../tables/training_history/README.md), and [paired contrast summaries](../tables/paired_contrast_summary/README.md) retain the finer-grained results.
- [Transformation examples](../transform_examples.png) shows the target at left and the generated image at right for the deterministic 1-bit one-way and query–reply models. The sheet uses width 64, matched updates, and replicate zero. Rows show fixed composition, angle, color, and translation examples.
- [Reporting notebook](../../src/config_results.ipynb) regenerates the pages, figures, and CSV from the archived outputs.
