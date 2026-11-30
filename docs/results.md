# Results index

[Repository overview](../README.md) · [Experiment guide](experiments.md) · [Find outputs for a VACC run](vacc.md#find-run-outputs)

## Full cat sweep

| Experiment | Target and scope | Training replicates | Figures and data |
|---|---|---:|---|
| `vacc-cat-full-001` (`study-full`) | Cat, Phase 1 rotation, translation, and color reproduction. One-way, query–reply, and controls across widths, payloads, reliability conditions, and budgets. | 5 per configuration · 1,410 runs total | [Find a configuration](../f_compare/output/configs/README.md#find-a-configuration) · [Sweep figures and all tables](../f_compare/output/README.md) · [Summary CSV](../f_compare/output/configs/config_summary.csv) |

The per-configuration figures show the **clean joint held-out split** at both rollout horizons. Use the [full comparison tables](../f_compare/output/tables/comparison/README.md) for individual transforms, training cases, and test-time corruption. For comparisons between protocols, check actual rollout steps and communication costs under the two [budget regimes](experiments.md#communication-and-budgets).

## Historical runs

| Run | Target and scope | Training replicates | Outputs |
|---|---|---:|---|
| `vacc-full-001` (`full`) | Original cat/smiley workflow with Phase 1 reconstruction followed by Phase 2 switching and damage experiments. | 3 per model and budget | VACC run directory `.local/experiments/vacc-full-001/h_compare/output/`. [Find run outputs](vacc.md#find-run-outputs). |
| Original CPU smoke (`smoke`) | Short execution check of the original two-phase workflow. | 1 per model and budget | [Archived Phase 1 examples](https://github.com/crabwife/nca-talkback-project/blob/49983e999f8a2f192c4c25bca49c72d7dc030023/h_compare/output/phase1_examples.png) · [Phase 2 examples](https://github.com/crabwife/nca-talkback-project/blob/49983e999f8a2f192c4c25bca49c72d7dc030023/h_compare/output/phase2_examples.png) · [Comparison table](https://github.com/crabwife/nca-talkback-project/blob/49983e999f8a2f192c4c25bca49c72d7dc030023/h_compare/output/comparison.csv) |
| Fixed-template CPU probe | One upright, centered cat with the continuous-neighbor control. | 1 | [Recorded reconstruction metrics](https://github.com/crabwife/nca-talkback-project/blob/49983e999f8a2f192c4c25bca49c72d7dc030023/README.md#validation-performed) |

For other named experiments, use the [profile catalog](experiments.md) to identify the task and [look in that experiment’s output directory](vacc.md#find-run-outputs).
