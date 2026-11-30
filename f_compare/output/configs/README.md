# Cat sweep results by configuration

These figures and tables cover **282 model × budget configurations** from `vacc-cat-full-001`, each trained five times. Each page shows the same clean joint held-out reconstruction metrics at both evaluation horizons.

The highest mean pass fraction across configurations and horizons on this split is **0**. Foreground error, silhouette overlap and detail error describe partial reconstruction. The [transformation example sheet](../transform_examples.png) shows targets on the left and generated images on the right. Its columns are the deterministic 1-bit one-way and query–reply models at width 64 in the update-matched regime, using replicate 0. Rows show the fixed composition, angle, color and translation examples, in that order.

- [Per-configuration summary CSV](config_summary.csv) gives the four means and bootstrap intervals, actual rollout steps, parameter and communication costs, training-time corruption rates, and validation outcomes. It has one row per model, budget and horizon. Final validation loss and pass fraction are means from the last logged optimizer step for each replicate. `n_val_target_reached` counts training replicates whose logged validation pass fraction reached 0.8.
- [All evaluation conditions](../tables/comparison/README.md) includes train, composition, angle, color, translation, and joint splits, with every evaluated corruption scope, flip rate and horizon. Filter by the model ID and budget shown in the tables below. [Replicate scores](../tables/replicate_scores/README.md), [training history](../tables/training_history/README.md), and [paired contrasts](../tables/paired_contrast_summary/README.md) retain the finer-grained results.
- [Reporting notebook](../../src/config_results.ipynb) regenerates the pages, figures and CSV from the archived comparison outputs in this checkout.

| Protocol and training reliability | Models | Model × budget configs |
|---|---:|---:|
| [Continuous neighbors · control · deterministic](continuous-continuous-det.md) | 3 | 3 |
| [One-way message · binary · deterministic](message-binary-det.md) | 12 | 24 |
| [One-way message · binary · learned Bernoulli sampling on message](message-binary-mbern.md) | 9 | 18 |
| [One-way message · binary · 5% training flips on message](message-binary-mflip050.md) | 9 | 18 |
| [One-way message · binary · 20% training flips on message](message-binary-mflip200.md) | 9 | 18 |
| [One-way message · float packet · deterministic](message-float-det.md) | 9 | 9 |
| [One-way message · no-message control · deterministic](message-none-det.md) | 3 | 3 |
| [Query–reply · binary · deterministic](query-answer-binary-det.md) | 9 | 18 |
| [Query–reply · binary · learned Bernoulli sampling on query](query-answer-binary-qbern.md) | 9 | 18 |
| [Query–reply · binary · 5% training flips on query](query-answer-binary-qflip050.md) | 9 | 18 |
| [Query–reply · binary · 20% training flips on query](query-answer-binary-qflip200.md) | 9 | 18 |
| [Query–reply · binary · learned Bernoulli sampling on query and reply](query-answer-binary-qrbern.md) | 9 | 18 |
| [Query–reply · binary · 5% training flips on query and reply](query-answer-binary-qrflip050.md) | 9 | 18 |
| [Query–reply · binary · 20% training flips on query and reply](query-answer-binary-qrflip200.md) | 9 | 18 |
| [Query–reply · binary · learned Bernoulli sampling on reply](query-answer-binary-rbern.md) | 9 | 18 |
| [Query–reply · binary · 5% training flips on reply](query-answer-binary-rflip050.md) | 9 | 18 |
| [Query–reply · binary · 20% training flips on reply](query-answer-binary-rflip200.md) | 9 | 18 |
| [Query–reply · float packet · deterministic](query-answer-float-det.md) | 9 | 9 |
