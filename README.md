# Limited bandwidth and reliability in neural cellular automata

How much information must neighboring cells exchange to reconstruct an image? This project compares one-way transmission and query–reply under deterministic, stochastic, and noisy channels. The experiments vary packet size and MLP width separately.

**[Results index](docs/results.md)** · [Experiment guide](docs/experiments.md) · [VACC runbook](docs/vacc.md)

## Experiments

| Study | Where to start |
|---|---|
| **Full cat sweep** · 282 configurations, five training replicates each | [Captioned figures by configuration](f_compare/output/configs/README.md#find-a-configuration) · [All figures and tables](f_compare/output/README.md) |
| **Phase 1 diagnostics** · clean controls, cue access, quantization, reliability, and crab sprites | [Diagnostic profiles](docs/experiments.md#phase-1-diagnostics) |
| **Legacy workflows** · fixed-image reconstruction and the original two-phase study | [Legacy profiles](docs/experiments.md#legacy-profiles) · [Historical results](docs/results.md#historical-runs) |

## Pipeline

Run the notebooks in order through [the pipeline launcher](slurm/run.sh). Each run has its own directory under `.local/experiments/`, where task inputs link to upstream outputs.

| Stage | Notebook |
|---|---|
| Import the target and define the experiment | [`a_import`](a_import/src/a_import.ipynb) |
| Render transformations and prepare splits | [`b_prepare`](b_prepare/src/b_prepare.ipynb) |
| Build models and check communication contracts | [`c_models`](c_models/src/c_models.ipynb) |
| Train Phase 1 reconstructions | [`d_phase1_train`](d_phase1_train/src/d_phase1_train.ipynb) |
| Evaluate held-out conditions and channel stress | [`e_phase1_test`](e_phase1_test/src/e_phase1_test.ipynb) |
| Aggregate scores, contrasts, and figures | [`f_compare`](f_compare/src/f_compare.ipynb) |

The `study-*` profiles use this Phase 1 path. The original two-phase profiles continue from Phase 1 through [`f_phase2_train`](f_phase2_train/src/f_phase2_train.ipynb), [`g_phase2_test`](g_phase2_test/src/g_phase2_test.ipynb), and [`h_compare`](h_compare/src/h_compare.ipynb). [Start with the CPU or VACC smoke test](docs/vacc.md#smoke-test).
