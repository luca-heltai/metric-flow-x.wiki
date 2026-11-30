[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## Initialization choices

| Method | What it computes |
| --- | --- |
| Native rest | Starts from rest, corrects the algebraic trace equations, reconstructs differential derivatives and verifies the native residual before time integration. |
| Native steady network | Uses a resistive 0D graph for the differential seed, then applies the native consistency machinery. It uses forcing at the initial time and the configured terminal model. |
| IDA correction | Explicit alternative using the configured IDA correction mode. |
| Native checkpoint | Restores the stored state and derivative, resolved network physics and forcing at the saved time. A new IDA run starts with fresh BDF history. |

The 0D graph uses fixed reference geometry. For the standard friction profile with `xi = 2` its resistance is the Poiseuille integral of `8 mu / (pi r(s)^4)`. At steady RCR outlets, `P = P_out + (R1 + R2) Q` and `Pc = P_out + R2 Q` when `C > 0`. The graph seed provides a pressure-continuity warm start for the compliant model. The trace correction and full native residual check are still required. For complete stationary HDG output, `Run mode = steady HDG` solves the native residual with zero derivatives; `steady network` exports the graph solution. [Native initialization PR #61](https://github.com/luca-heltai/metric-flow-x/pull/61) · [Stationary modes PR #62](https://github.com/luca-heltai/metric-flow-x/pull/62) · [Prepared meshes PR #105](https://github.com/luca-heltai/metric-flow-x/pull/105) · [Initialization guide](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md)

The original path used a full-size trace Newton solve with pinned differential rows followed by IDA's initial correction. For elastic walls the native path solves small face/junction systems with safeguarded updates, reconstructs cell and capacitor derivatives and verifies component-scaled defects. The verified native path can start IDA without repeating `CalcIC`. Scaling uses each component's final solver weights. [Original analysis #25](https://github.com/luca-heltai/metric-flow-x/issues/25) · [Consistency algorithm](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md#native-consistency-and-the-first-step)

## Recorded initialization times

The paired comparison used matching compiler flags, inputs and linear solver fixes per host. Initialization includes native preparation and IDA setup/IC. Complete-process times also include mesh input, setup, integration, output and teardown. The tracked data contain 27 initialization runs. [Reproduction commands, inputs and limits](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md#measured-startup-and-complete-run-costs) · [Samples](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/initialization/results.json) · [Figure](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/initialization/comparison.svg)

| Case and horizon | MPI | Initialization, legacy / native rest / native 0D [s] | Complete process, same order [s] | IDA steps, same order |
| --- | ---: | --- | --- | --- |
| ADAN56, 20 ms | 1 | 1.5457 / 0.3467 / 0.2442 | 20.520 / 19.165 / 16.559 | 475 / 475 / 288 |
| ADAN56, 20 ms | 2 | 0.5067 / 0.2853 / 0.1990 | 10.644 / 10.392 / 6.833 | 475 / 475 / 288 |
| SI 10k, 2 ms | 1 | 7.2786 / 1.1991 / 1.3527 | 45.584 / 43.880 / 137.377 | 59 / 60 / 353 |

On SI 10k, native rest gave a 6.07× initialization gain and a 1.019× median paired whole-process gain. The 0D seed changed the physical initial state. It helped ADAN56 at both rank counts and made the tested serial 10k run 2.97× slower than legacy by the paired measure. The SI 10k two-rank iterative solve did not converge and has no accepted timing samples. Native rest remained the default for the benchmark. [PR #61](https://github.com/luca-heltai/metric-flow-x/pull/61) · [Measurement notes](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md#measured-startup-and-complete-run-costs)

Network output comparisons covered midpoint area, velocity and flow, with worst normalized difference 0.216 for the tested native-rest cases. The single-vessel comparison also recorded different initial outlet traces with the same initial cell state. This evidence has a narrower scope than complete-field or conservation equivalence. [Validation details](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md#measured-startup-and-complete-run-costs)

## Tolerance-ramp comparison

The separate one-cell sinusoidal test ran for 10 s and compared the same seed and forcing with uniform and ramped error weights. The ramp restores final tolerances at a configured callback-grid time without resetting IDA. Four paired runs gave median paired gains of 1.054× for the complete process and 1.097× for IDA solve wall time, including callbacks. All 13 sampled observables stayed within one final solver-weight budget over 9–10 s in every pair. The tighter-reference diagnostics still failed, with a worst normalized difference of 24.42. The measured agreement applies to the ramp versus its uniform baseline on this test. [Ramp protocol and evidence](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/initialization.md#reproducing-the-long-run-comparison)

## Visualization warm starts

Native restart is available for a compatible mesh and MPI layout. Importing arbitrary VTK/VTU/PVTU/PVD snapshots as warm starts remains open. A future importer needs time selection for PVD, stable geometric/field matching across layouts, and an explicit rule for reconstructing missing traces, capacitor pressures and derivatives. Separate an admissible initial guess from a verified consistent pair and a steady solution. [Open initialization issue #25](https://github.com/luca-heltai/metric-flow-x/issues/25) · [Native checkpoint implementation #94](https://github.com/luca-heltai/metric-flow-x/pull/94) · [Checkpoint formats](https://github.com/luca-heltai/metric-flow-x/wiki/Checkpoints-and-one-way-coupling)
