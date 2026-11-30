# Experiment guide

[Repository overview](../README.md) · [Results index](results.md) · [VACC runbook](vacc.md)

The Phase 1 studies train one NCA to reconstruct a sprite under rotation, translation, and color changes. Choose a [sweep](#cat-sweeps), a [diagnostic](#phase-1-diagnostics), or a [legacy profile](#legacy-profiles). Status reflects the run or smoke evidence recorded with the repository. The [settings notebook](../a_import/src/a_import.ipynb) defines the full profile matrix.

## Cat sweeps

| Profile | Purpose | Requested hidden widths | Optimizer steps | Replicates per configuration | Training runs | Status |
|---|---|---|---:|---:|---:|---|
| `study-smoke` | Exercise the full Phase 1 pipeline on reduced geometry | 32 | 2 | 1 | 70 | CPU smoke completed |
| `study-pilot` | Check learning and throughput before a large sweep | 32, 64, 128 | 200 | 1 | 210 | Earlier pilot recorded |
| `study-clean` | Sweep clean deterministic channels and controls | 32, 64, 128 | 6,000 | 5 | 330 | Profile available |
| `study-full` | Sweep widths, payloads, reliability, and budgets | 32, 64, 128 | 6,000 | 5 | 1,410 | [Completed cat sweep](results.md#full-cat-sweep) |
| `study-matched` | Adjust widths to match parameter counts across protocols | 32, 64, 128 | 6,000 | 5 | 1,410 | Profile available |

The training-run counts include applicable budget regimes and controls. The full profile trains the deterministic baselines, message/query/reply/both Bernoulli variants, and deterministic channels with independent 5% and 20% training flips. Smoke and pilot use 10% training flips. Bernoulli probabilities on active ports are bounded to [0.05, 0.95]. Each profile starts a separate experiment. Configurations with the same replicate IDs in multiple profiles can be paired and should be treated as overlapping repetitions.

### Communication and budgets

The state has **16 recurrent channels**, including 4 RGBA and 12 hidden channels. Each cell also has 9 cue inputs. The default seed-local cue includes the requested angle as cosine and sine, saturation, and RGB gains. Cells receive the cue through their own inputs at the seed location. The rest of the grid receives transform information through evolving neighbor states. Empty states stay quiet without a local cue or received activity. Binary models receive no neighbor alpha mask.

| Protocol or control | Neighbor input and cost |
|---|---|
| Binary one-way | One packet of 1, 2, or 4 hard bits per directed send. The deterministic 8-bit control matches the 4-bit query plus 4-bit reply total. |
| Binary query–reply | A query and a reply of the same size, with both payloads counted. |
| Same-shape FP32 packets | The deterministic counterpart's MLP dimensions and initial weights, with sigmoid values carried directly. Each value costs 32 bits. Float controls are update-matched. |
| No-message control | Retains the outbound architecture with communication muted. |
| Continuous-neighbor control | Direct reads of all 16 FP32 state values from each neighbor. An interior cell can read 4,096 incoming bits per update across its eight neighbors. |

**Update matching** (`updates`) fixes the rollout length and allows payload cost to vary. **Bit matching** (`bits`) fixes the sum of directed payload bits, including queries, replies, and transmitted zeros. Larger payloads get fewer updates. An additional comparison gives one-way messaging two sequential updates for each query–reply update at equal bit cost. It has twice the state updates and a longer propagation range. The parameter-matched profile records requested and actual hidden widths, parameter counts, and residual matching gaps.

Test-time flips replace the training flip rates. The test scope distinguishes message, query, reply, and both query and reply. A zero test flip rate leaves learned Bernoulli sampling active. External bit flips occur after encoding and can affect zeros from dormant senders. The requester keeps its own emitted query without observing which bits flipped on the wire. Float controls use clean channels.

### Task and evaluation

The default target is an authored cat. Supply `a_import/input/cat.png` to use another cat image. Standard cat learning profiles use a 32×32 grid and a 14-pixel sprite canvas. The splits hold out combinations of familiar factors, angles, saturation levels, translations, and all three novel factors jointly. Training uses angles 0°, 90°, 180°, and 270°. The angle-only split uses 45°, 135°, 225°, and 315° with familiar positions and color settings.

The 6,000-step cat profiles for the sweeps and diagnostics start with 2,000 fresh-seed steps before state pooling. The training loss combines foreground-weighted pixel error, foreground interior RGB-gradient error, and a state penalty. Gradients are normalized per parameter before clipping. Checkpoint selection uses validation, averaging the base and doubled horizons at the training-channel settings. Full cat runs validate every 200 optimizer steps.

| Reconstruction metric | Per-case pass criterion |
|---|---:|
| Foreground RGBA RMSE | ≤ 0.10 |
| Silhouette intersection-over-union | ≥ 0.85 |
| Interior detail RMSE divided by the oracle-mask flat-color baseline error | ≤ 0.75 |

A case passes when it meets all three criteria. Report growth and persistence at both rollout horizons. The matched-bit tables also report target mass outside the seed's causal cone and a foreground-error lower bound when applicable. The smaller update allowance can make some target pixels unreachable at the scored horizon.

Seed 63 generates the training streams. Case and channel-trial scores are averaged within each training replicate before bootstrap intervals are calculated across replicates. One-replicate diagnostics have undefined replicate intervals. Validation time-to-threshold records never-reaching replicates as censored. See the [full cat sweep outputs](../f_compare/output/README.md) for the scores and checks.

## Phase 1 diagnostics

The training counts below refer to the learning profiles. The corresponding `-smoke` variants check short execution at reduced budgets.

| Profile | Question | Training runs | Status |
|---|---|---:|---|
| [`study-continuous-width`](#continuous-update-width) | Does a wider update MLP improve unseen-angle reconstruction with raw neighbor access? | 10 | CPU smoke completed |
| [`study-controls`](#clean-channel-controls) | Can the continuous and FP32 references learn on clean channels? | 6 | CPU smoke completed |
| [`study-conditioning`](#conditioning) | Does the continuous control benefit from directly receiving the transform cue? | 2 | CPU smoke completed |
| [`study-packet-conditioning`](#conditioning) | Does cue access affect the packet-based models as well? | 30 | CPU smoke completed |
| [`study-quantization`](#quantization) | How do hard bits compare with same-shape FP32 packets? | 39 | CPU smoke completed |
| [`study-reliability`](#reliability) | How do learned Bernoulli sampling and external flips affect reconstruction? | 39 | CPU smoke completed |
| [`study-crab-controls`](#native-resolution-sprites) | Can clean float-packet and continuous controls learn the green crab? | 6 | CPU smoke completed with a stand-in sprite |
| [`study-horseshoe-controls`](#native-resolution-sprites) | Can the continuous control learn the horseshoe crab? | 2 | CPU smoke completed with a stand-in sprite |
| [`study-sprite-smoke`](#native-resolution-sprites) | Can a native-resolution sprite pass import, execution, and reporting? | 1 short run per selected sprite | CPU smoke completed with stand-in sprites |

[Submission examples and expected output locations](vacc.md#diagnostic-profiles).

### Continuous update width

`study-continuous-width` compares **128 and 256 hidden units in the update MLP**. Each model uses the continuous-neighbor control with 16 FP32 state channels, eight raw neighbor vectors in the same layout, and the same seed-local transformation cue. This gives an interior cell 4,096 incoming neighbor bits at each update in both variants. The update MLP takes 153 inputs, including the cell's own 16 state channels and 9 cue inputs, and returns a 16-channel update.

Both widths train five times on the same cat splits and curriculum, pairing training streams by replicate ID. They use 6,000 optimizer steps, with 2,000 fresh-seed steps before state pooling, and score the same cases at 64 and 128 rollout steps. The two widths train from fresh initializations of their own shape. Parameter counts and estimated MACs increase with width while rollout and communication costs stay paired.

Use `width_angle_quality.png` for the held-out-angle split at both horizons. Points are training-replicate means and bars are 95% bootstrap intervals. `width_contrasts.csv` retains the individual width-256-minus-width-128 differences and costs. `width_contrast_summary.csv` resamples the five paired differences within each split and horizon. Negative differences favor width 256 for foreground and detail error. Positive differences favor width 256 for silhouette IoU and pass fraction. If widening helps, the effect can reflect either expressive capacity or optimization under this schedule.

`study-continuous-width-smoke` uses both widths, one training replicate each, and two optimizer steps on smaller geometry. [Run the width comparison](vacc.md#continuous-update-width-comparison).

### Clean-channel controls

`study-controls` trains continuous, four-value FP32 outbound, and four-value FP32 query–reply controls at widths 64 and 128. It uses one seed-63 replicate per configuration, clean channels, matched updates, and deterministic validation at 64 and 128 steps. Use `replicate_scores.csv`, `transform_examples.png`, and `learning_curves.png`.

### Conditioning

`study-conditioning` pairs two width-128 continuous models with seed-only and broadcast cues, matching initialization, training settings, and seed positions. `study-packet-conditioning` uses the same pairing for binary outbound, binary query–reply, their four-value FP32 counterparts, and continuous neighbors. There are three training replicates per architecture and cue mode, with matched initial weights for corresponding binary and float variants.

Broadcast copies only the six transform components (angle, saturation, and RGB gains) to every cell at every update. Presence and the legacy probability and latent inputs stay local. The external cue supply is outside the reported neighbor-payload budget, so these variants have undefined seed-cone bounds. Keep broadcast results separate from the seed-only bandwidth and reliability comparisons.

The preparation audits check cue, target, and seed alignment and the training pool tracks provenance. Paired evaluations hold the seed location and other factors fixed and change the angle or saturation. `output_change_mse` measures how much the output changed, and `target_change_mse` measures how much it should change. `cue_match_advantage` is swapped-target MSE minus matched-target MSE. A positive value favors the correct pairing. Check it alongside reconstruction, silhouette, and detail scores.

For the continuous pair, see `conditioning_examples.png`, `conditioning_learning.png`, and `cue_response_summary.csv`. For the packet diagnostic, use `conditioning_contrast_summary.csv`, `cue_response_contrast_summary.csv`, and the `packet_conditioning_*.png` figures. The contrasts are broadcast minus seed within architecture and replicate. Example sheets use replicate zero and fixed pairs. Compare both horizons in the numerical tables. A benefit from broadcasting implicates cue access or dissemination, with the precise mechanism unresolved.

### Quantization

`study-quantization` trains 13 width-128 configurations with three replicates each. It pairs deterministic binary and FP32 outbound and query–reply at dimensions 1, 2, and 4, plus a continuous control. The cue is seed-local, channels are clean, and update counts are matched. The same-shape binary and float models start from matching weights. Parameter and MAC counts remain in the outputs because a same-width cross-protocol contrast can differ in compute cost.

Use `quantization_quality.png`, `quantization_cue_response.png`, `quantization_learning.png`, and `paired_contrast_summary.csv`. Paired angle and saturation results are available at both horizons. The cue contrast tables report binary minus matching float, averaged across pairs within each trained replicate before intervals across the three replicates.

### Reliability

`study-reliability` trains 13 width-128 configurations with four-component packets and three replicates at matched updates. It includes six deterministic/Bernoulli binary variants, four deterministic encoders trained with 10% external flips, two clean FP32 controls, and a continuous control. The test rates are 0%, 5%, 10%, and 20%, with three channel trials per condition. Validation uses three trials under the training channel. The clean reference configurations are retrained within this study so checkpoint selection is comparable.

Paired angle and saturation evaluations replay the same random field for both inputs within a trial. They use zero external flips and keep intrinsic Bernoulli sampling active. Use `reliability_stress.png`, `reliability_cue_response.png`, `reliability_learning.png`, `query_reply_noise_asymmetry.csv`, and the standard scores. The figures emphasize train, held-out composition, and unseen angles. The tables retain all splits and horizons.

### Native-resolution sprites

Stage the source PNG in [`a_import/input/sprites/`](../a_import/input/sprites/manifest.json) using the selected name, `green_crab.png` or `horseshoe_crab.png`. Each experiment takes one sprite. It keeps the 64×64 RGBA pixels on a 112×112 grid with shift 4 and snapshots the input bytes and manifest. The baseline/challenge roles are labels supplied with the inputs. The staged PNGs are local and gitignored.

| Profile | Models | Cue modes | Replicates per configuration |
|---|---|---|---:|
| `study-crab-controls` | FP32 outbound, FP32 query–reply, continuous | Seed and broadcast | 1 |
| `study-horseshoe-controls` | Continuous | Seed and broadcast | 1 |
| `study-sprite-smoke` | Continuous | Seed | 1, execution only |

The learning profiles share width 128, 16 state channels, 6,000 optimizer steps, a batch of 2, pool size 16, and 64/80/96 training rollouts. Validation and evaluation use 96 and 192 updates, with eight cases per split or all cases if fewer. Non-reentrant activation recomputation reduces training memory. Compare the continuous rows across the two crab profiles and keep the different cat settings in mind when comparing with cat runs. Use the target IDs and hashes to disambiguate the shared `packet_conditioning_*.png` and `cue_response_summary.csv` filenames.

## Legacy profiles

| Profile | Purpose | Training runs | Status |
|---|---|---:|---|
| `reconstruct` | Fixed-image diagnostic on one centered, upright cat. Compare `continuous_control`, `1A_det`, and `1B_det` near 6,000 parameters. | 3 | [Fixed-template CPU probe](results.md#historical-runs) |
| `reconstruct-smoke` | Exercise the fixed-image workflow with four optimizer steps per model. | 3 | CPU smoke completed |
| `smoke` | Exercise the original two-phase workflow with four steps per phase. | 12 per phase | [Archived CPU smoke outputs](results.md#historical-runs) |
| `pilot` | Short two-phase run with 600 and 900 optimizer steps. | 12 per phase | Profile available |
| `benchmark` | Time the `updates__1A_det__r0` Phase 1 model at full geometry for 200 steps. | 1 | Profile available |
| `full` | Original six protocols, two budgets, and two phases. Phase 1 uses 4,000 optimizer steps and Phase 2 uses 6,000. | 36 per phase | [Historical VACC run](results.md#historical-runs) |

The fixed-image diagnostic uses a 24×24 grid, a 14-pixel cat, 16 state channels and 6,000 steps with fresh-seed training through step 2,000 before pooling. Checkpoints are selected at 48- and 96-update horizons. Training, validation, and evaluation use the same fixed template with separate rollout-role IDs. The continuous CPU probe tests one training seed on this fixed template. The two-phase workflows additionally support class-switch and damage experiments.

[Run and inspect a legacy profile](vacc.md#legacy-profiles).
