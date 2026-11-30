# Full cat sweep results

[Results index](../../docs/results.md) · [Experiment design](../../docs/experiments.md#cat-sweeps)

**[Find a configuration and browse its captioned figures](configs/README.md#find-a-configuration)** · [Per-configuration summary CSV](configs/config_summary.csv)

`vacc-cat-full-001` ran the `study-full` profile on the cat, with **282 model–budget configurations** and **five training replicates each**. The full tables cover all 1,410 runs. Each large table has GitHub-browsable CSV parts with headers and a single gzip-compressed download.

[Job matrix](job_matrix.csv) · [Original completion record](comparison_complete.json)

## Figures

| Figure | What it shows |
|---|---|
| [Bandwidth and hidden width](bandwidth_width.png) | Pass fraction for deterministic binary models across packet sizes, widths, and budget regimes |
| [Noise robustness](noise_robustness.png) | Foreground RMSE against external flip rate for the width-32, 1-bit subset |
| [Transformation examples](transform_examples.png) | Fixed target/output pairs for composition, angle, color, and translation at width 64 and 1 bit per packet |

## Tables

| Table | Coverage | Rows |
|---|---|---:|
| [Comparison](tables/comparison/README.md) | Mean reconstruction metrics and replicate intervals across all splits, horizons, and noise conditions | 102,528 |
| [Paired contrast summary](tables/paired_contrast_summary/README.md) | Average differences for matched comparisons | 45,684 |
| [Paired contrasts](tables/paired_contrasts/README.md) | Differences within replicate and comparison pair | 114,210 |
| [Query/reply noise asymmetry](tables/query_reply_noise_asymmetry/README.md) | Query-only versus reply-only corruption | 32,400 |
| [Reachability](tables/reachability/README.md) | Target mass outside the seed's causal cone and the clean-channel error bound | 128,160 |
| [Replicate scores](tables/replicate_scores/README.md) | Case and channel-trial averages within each training replicate | 128,160 |
| [Training history](tables/training_history/README.md) | Logged losses and costs through optimizer step 6,000 | 42,300 |

[Budget checks](budget_checks.csv) · [Interpretation](interpretation.csv) · [Validation reach by run](validation_reach.csv) · [Validation reach summary](validation_reach_summary.csv)

## Provenance

Replicate scores, training history, paired contrast summaries, budget checks, and the three figures above came from the original run exports. The comparison, individual paired contrasts, query/reply asymmetry, reachability, validation reach, and interpretation tables were regenerated using the [comparison notebook](../src/f_compare.ipynb). The regenerated paired contrast summary and budget checks agreed with the original exports.

The [raw VACC archive](https://drive.google.com/file/d/1WTdLxN4oGWtHn1gwgxx19uRclo0HoOqN/view) (3.35 GB ZIP) contains per-case evaluations, job manifests, and best and last checkpoints. Its inventory matches all 1,410 job IDs.
