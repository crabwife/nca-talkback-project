# VACC runbook

[Repository overview](../README.md) · [Experiment guide](experiments.md) · [Results index](results.md)

Run commands from the repository root. Pick the profile in the [experiment guide](experiments.md) before naming an experiment. Each experiment has its own `.local/experiments/EXPERIMENT/` directory.

## Set up

```bash
git clone https://github.com/crabwife/nca-talkback-project.git
cd nca-talkback-project
python -m venv .venv
source .venv/bin/activate
python -m pip install torch -r requirements.txt
export NCA_PYTHON="$(command -v python)"
python -c 'import torch; print(torch.__version__, torch.version.cuda)'
```

Use a CUDA-enabled Linux PyTorch build compatible with the VACC GPU drivers. `torch.version.cuda` should show a CUDA version. CUDA device availability on the login node can differ from availability inside a GPU allocation. Workers check for a GPU inside the allocation.

Keep the checkout and environment on storage visible to the compute nodes. If compute jobs need extra module or environment setup, set `NCA_ENV_SCRIPT` to the absolute path of that setup script before submission. The launcher sources it on the compute node. Pull updates with `git pull --ff-only` between experiments. Keep source, environment, and paths stable while jobs are queued or running.

[VACC Slurm partitions](https://www.uvm.edu/vacc/docs/beyond_basics/slurm_partitions/) · [GPU features](https://www.uvm.edu/vacc/docs/beyond_basics/gpu_features/)

## Smoke test

Run the Phase 1 smoke test on CPU to check the pipeline.

```bash
bash slurm/run.sh local --profile study-smoke --device cpu --experiment study-smoke-local-001
```

[`run_pipeline.ipynb`](../run_pipeline.ipynb) defaults to the same study smoke profile. Set `PROFILE`, `DEVICE`, `EXPERIMENT`, `RESUME`, and `MODE` there to use the notebook entry point.

For a GPU smoke on VACC, inspect the plan and scheduler commands before submitting.

```bash
bash slurm/run.sh plan --profile study-smoke
bash slurm/run.sh submit --profile study-smoke --experiment vacc-study-smoke-001 --max-parallel 2 --time 01:00:00 --dry-run
bash slurm/run.sh submit --profile study-smoke --experiment vacc-study-smoke-001 --max-parallel 2 --time 01:00:00
```

`plan` displays the matrix and row count. `--dry-run` displays and logs the scheduler commands without submitting jobs. The smoke test has 70 training rows of two steps each and checks pipeline execution.

## Submit a cat sweep

Use the short pilot to estimate learning and throughput on all requested widths before launching a larger experiment. For the already completed full cat sweep, see the [published results](results.md#full-cat-sweep).

```bash
bash slurm/run.sh plan --profile study-pilot
bash slurm/run.sh submit --profile study-pilot --experiment vacc-study-pilot-001 --max-parallel 2 --time 04:00:00
bash slurm/run.sh status --experiment vacc-study-pilot-001
```

Use a fresh experiment name for a clean or full sweep.

```bash
bash slurm/run.sh submit --profile study-clean --experiment vacc-study-clean-001 --max-parallel 2 --time 12:00:00
bash slurm/run.sh submit --profile study-full --experiment vacc-study-full-001 --max-parallel 2 --time 12:00:00
```

The launcher requests one GPU in `nvgpu`, two CPUs, and 32G per job by default. Use `--account` if your allocation requires it, and adjust `--time`, `--mem`, or `--cpus` as needed. The walltime applies per job. The study pipeline queues preparation, training arrays, a training collector, evaluation arrays, and the final comparison controller in that order. Training and evaluation arrays split into dependent chunks of 500 by default. `--max-parallel` caps concurrency within an active chunk and `--array-chunk-size` changes its size. The submission log records global row offsets for each local array.

## Diagnostic profiles

Use the same `plan`, `submit`, and `status` commands with the profile and a fresh experiment name. The last two columns give example submission settings and expected counts for the learning runs.

| Profile | Extra argument | Parallel cap · requested walltime | Expected training and evaluation counts |
|---|---|---|---:|
| `study-continuous-width` | — | 2 · 04:00:00 | 10 each |
| `study-controls` | — | 2 · 04:00:00 | 6 each |
| `study-conditioning` | — | 2 · 04:00:00 | 2 each |
| `study-quantization` | — | 2 · 04:00:00 | 39 each |
| `study-reliability` | — | 8 · 04:00:00 | 39 each |
| `study-packet-conditioning` | — | 8 · 04:00:00 | 30 each |
| `study-crab-controls` | `--sprite green_crab` | 6 · 12:00:00 | 6 each |
| `study-horseshoe-controls` | `--sprite horseshoe_crab` | 2 · 12:00:00 | 2 each |
| `study-sprite-smoke` | `--sprite green_crab` or `--sprite horseshoe_crab` | 1 · 01:00:00 | 1 each |

This example submits the packet-conditioning diagnostic.

```bash
bash slurm/run.sh plan --profile study-packet-conditioning
bash slurm/run.sh submit --profile study-packet-conditioning --experiment vacc-packet-conditioning-001 --max-parallel 8 --time 04:00:00
bash slurm/run.sh status --experiment vacc-packet-conditioning-001
```

For native-resolution experiments, [stage the selected PNG](experiments.md#native-resolution-sprites) first and pass its ID to `plan`, `submit`, or `local`. For other diagnostic smoke tests, append `-smoke` to the learning profile and use a new experiment name. Status needs only the experiment name. Study-run status reports expected rows, training checkpoints, rows at the final training step, completed evaluations, and `comparison_ready`.

### Continuous update-width comparison

Run the two-row CPU check before submitting the learning experiment.

```bash
bash slurm/run.sh local --profile study-continuous-width-smoke --device cpu --experiment continuous-width-smoke-001
bash slurm/run.sh plan --profile study-continuous-width
bash slurm/run.sh submit --profile study-continuous-width --experiment vacc-continuous-width-001 --max-parallel 2 --time 04:00:00
bash slurm/run.sh status --experiment vacc-continuous-width-001
```

The learning plan has ten runs. Inspect `width_angle_quality.png`, `width_contrast_summary.csv`, and the usual score tables and learning curves in `.local/experiments/vacc-continuous-width-001/f_compare/output/`.

## Find run outputs

```bash
squeue -u "$USER"
bash slurm/run.sh status --experiment vacc-study-pilot-001
```

Look up array jobs and exact commands in `.local/slurm_logs/EXPERIMENT/submission.json`. Slurm stdout files live beside it. A worker writes progress and history files and atomic `last.pt` / `best.pt` checkpoints to its own run directory. Controllers write shared manifests.

| Location under `.local/experiments/EXPERIMENT/` | Contents |
|---|---|
| `job_matrix.csv` | Run IDs, model/budget assignments, and replicate IDs |
| `c_models/output/architectures.csv` | Model widths, payloads, and parameter counts |
| `d_phase1_train/output/phase1_runs/RUN/` | Per-run training history, progress, and checkpoints |
| `e_phase1_test/output/eval_runs/RUN/` | Per-case evaluation, artifacts, and completion hashes for study runs |
| `f_compare/output/` | Study figures, comparison and replicate tables, contrasts, checks, and `comparison_complete.json` |
| `e_phase1_test/output/` | `reconstruction_*.csv`, example and learning figures, and the diagnostic gate for `reconstruct` |
| `h_compare/output/` | Legacy two-phase plots and tables, including examples, noise robustness, and probability calibration |

Use the original task output, as downstream stages can expose symlinks to the same file. The launcher creates task `src` links back to the notebooks and task `input` links back to upstream outputs. The entire `.local/` tree is gitignored. The [results index](results.md) points to the runs with GitHub artifacts.

## Resume a run

Keep the same experiment name, source, and environment. Inspect the logged errors and cancel any still-queued or active jobs belonging to that submission before repeating it with `--resume`. Local interruption terminates the active notebook subprocess group. On Slurm, use `scancel` with the affected job IDs. Locked, hash-checked outputs are reused when compatible and unfinished work continues from saved state. A source or configuration change requires a new experiment name. If preparation failed, keep that directory for diagnosis and use a fresh name for the new preparation.

### Recover from a Slurm submission limit

Use [`slurm/rolling.sh`](../slurm/rolling.sh) when a large Phase 1 study already has a prepared experiment directory and submission stopped after accepting some jobs. First check `squeue` and clear the original experiment's queued or running jobs. Substitute the exact prepared run name for `EXPERIMENT`.

```bash
bash slurm/rolling.sh --experiment EXPERIMENT --max-parallel 8 --chunk-size 200 --time 12:00:00 --dry-run
bash slurm/rolling.sh --experiment EXPERIMENT --max-parallel 8 --chunk-size 200 --time 12:00:00
```

The dry run shows completed training, remaining work, and the next batch. Rolling recovery queues one bounded array and one dependent dispatch controller at a time. The controller also requests a GPU. It reuses valid training and evaluation results, collects the finished training runs before evaluating, and writes the final comparison after all evaluations complete. Use this path for a submission-limit failure because the ordinary launcher queues the full dependency chain upfront. Supply `--account` when required.

Check `.local/slurm_logs/EXPERIMENT/rolling.json` for accepted job IDs, offsets, attempted commands, and submission failures. The dispatch controller stops if a prior batch is incomplete. If a controller submission fails, its array may still run. Fix the failure, confirm the earlier jobs have ended, and rerun the same command.

## Legacy profiles

For fixed-image reconstruction, run `reconstruct-smoke` before `reconstruct`. Each profile submits preparation, a three-task training array, and the fixed-image evaluation. The learning run's examples show target, growth at 48 steps, and persistence at 96 steps.

```bash
bash slurm/run.sh submit --profile reconstruct-smoke --experiment vacc-reconstruct-smoke-001 --max-parallel 2 --time 01:00:00
bash slurm/run.sh submit --profile reconstruct --experiment vacc-reconstruct-001 --max-parallel 2 --time 04:00:00
```

For the original two-phase workflow, smoke-test both phases and measure full-size throughput on one Phase 1 job before submitting the full profile. Use a fresh name if the sample name already exists.

```bash
bash slurm/run.sh submit --profile smoke --experiment vacc-smoke-001 --max-parallel 2 --time 01:00:00
bash slurm/run.sh submit --profile benchmark --experiment vacc-benchmark-001 --time 02:00:00
bash slurm/run.sh submit --profile full --experiment vacc-full-002 --max-parallel 2 --time 24:00:00
```

The two-phase launch prepares the matrix, runs the Phase 1 array and evaluation, initializes the Phase 2 array from matching Phase 1 best checkpoints, then runs Phase 2 evaluation and comparisons. The benchmark stops at one Phase 1 task. It logs validation and checkpoint work so the timing reflects those costs.

### Import existing checkpoints

For an old CPU checkpoint, keep the original file outside the new run directory. Within a GPU allocation, prepare a fresh run and warm-start the matching row with weights only.

```bash
bash slurm/run.sh worker --action prepare --profile full --experiment vacc-full-import-001
bash slurm/run.sh warm-start --profile full --experiment vacc-full-import-001 \
  --phase 1 --index 0 --checkpoint /absolute/path/to/original/updates__1A_det__r0/best.pt
```

Check the desired index in `job_matrix.csv` and match the architecture, regime, and replicate metadata. Run the warm start before launching any workers for that row. Then submit with `--resume`. The warm start begins with a fresh optimizer, pool, RNG streams, and optimization counter.

A compatible new-format checkpoint can be migrated to a freshly prepared destination on another device with `--allow-device-change --resume`. It preserves model, Adam, pool, data RNG, and counters subject to configuration, data, and runtime checks. The channel RNG restarts at seed 63 across CPU and CUDA, so the resumed trajectory can differ.
