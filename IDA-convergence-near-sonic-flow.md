[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## Historical failures and interpretation

The early IDA report used SUNDIALS 6.7.0 and found a corrector failure near 0.25983 s at maximum BDF order 3, with a reported step of about `9.8e-17 s`. Reducing the maximum order to 2 allowed that run to finish. Tightening scalar absolute tolerance from `1e-5` to `1e-8` instead produced repeated `mxstep` errors at 0.117219 s. The comparison mesh changed physical and terminal values as well, so this run did not isolate BDF order as the cause. Later analysis separated a swapped ADAN56 area pair and a large-tree unit error from the generic sonic behavior. [Original report #11](https://github.com/luca-heltai/metric-flow-x/issues/11) · [ADAN56 #12](https://github.com/luca-heltai/metric-flow-x/issues/12) · [Legacy 10k #13](https://github.com/luca-heltai/metric-flow-x/issues/13) · [Dataset provenance](https://github.com/luca-heltai/metric-flow-x/wiki/Network-datasets-and-input-schema)

With the outgoing invariant held fixed in the downstream trace equation examined in #14, the derivative of trace flow with respect to trace area is `Û − ĉ`. At `Û = ĉ` the subsonic trace relation can reach a fold. The historical instrumented ADAN56 run showed trace oscillations crossing that threshold.

| Maximum BDF order, original ADAN56 input | Reported outcome |
| --- | --- |
| 2 | Completed, with peak reported vessel-60 Mach around 0.85 near 0.29 s |
| 3 | Failed at 0.2725 s |
| 4 | Failed at 0.2856 s |
| 5 | Failed at 0.2755 s |
| 5, tolerances 10× tighter | Failed at 0.2863 s |

In the instrumented comparison, maximum order 2 ran mostly at first order. Maximum order 3 used orders 2–3 and trace Mach estimates oscillated between 0.82 and 1.09. Median step sizes on the examined interval were `2.9e-4` and `6.4e-5 s`. The reported Jacobian setup counts in the 0.24–0.30 s diagnostic window were 2 and 237, respectively. These observations belong to the original mesh and settings. [Instrumented comparison #14](https://github.com/luca-heltai/metric-flow-x/issues/14)

## Soft-wall bifurcation reproduction

Use the historical `notebooks/bifurcation_network.vtk` with `aortic_bifurcation.prm`. Change only vessel 0 to `a_d = 1.444713e-05 m²`, `E = 225000 Pa` and `h_wall = 4.805459e-4 m`. The reported reference wave speed was about 5.6 m/s. The run failed around 0.1694 s with RCR outlets and 0.1713 s with C = 0. Both BDF2 and BDF5 failed on the softened case. The original stiff wall kept peak Mach below 0.4. The current checkout contains the mesh and parameter files at the links below. The historical timings still need a rerun with current code and effective parameters. [Bifurcation mesh](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/notebooks/bifurcation_network.vtk) · [Parameter file](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/parameters/benchmark_parameters/aortic_bifurcation/aortic_bifurcation.prm) · [Reproduction and open investigation #14](https://github.com/luca-heltai/metric-flow-x/issues/14)

## Diagnostics available in current code

- Enable `Use componentwise absolute tolerances` and set the area fraction, velocity tolerance in m/s and capacitor pressure tolerance in Pa. A scalar `1e-6` is about 7% of an area of `1.4e-5 m²`, which illustrates the scale mismatch. [Componentwise tolerances PR #21](https://github.com/luca-heltai/metric-flow-x/pull/21) · [Transient settings](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/transient_parameters.md)
- Enable `Write flow regime diagnostics` and set `Mach warning threshold`. With a nonempty `Output flow regime CSV file`, the solver writes MPI-reduced sampled per-vessel cell and trace Mach maxima. The same diagnostic setting reports area/radius inconsistencies above 2% on VTK load. [Diagnostic implementation](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/source/blood_flow_system.cc#L1167-L1207) · [Output controls](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/outputs.md#csv-filenames)
- Record actual BDF order, step size, error-test failures, Jacobian setups and nonlinear work alongside the Mach trace. Compare original and corrected coefficients, outlet circuits, and solver controls one at a time. Report the last accepted time and any work-limit termination separately from a completed run. [IDA progress PR #64](https://github.com/luca-heltai/metric-flow-x/pull/64) · [Remaining solver work #14](https://github.com/luca-heltai/metric-flow-x/issues/14)

Componentwise tolerances and sampled diagnostics were exercised at one and two ranks. The minimum softened-wall case and the treatment of a trace with no admissible subsonic solution remain open. [PR #21 validation](https://github.com/luca-heltai/metric-flow-x/pull/21) · [Open issue #14](https://github.com/luca-heltai/metric-flow-x/issues/14)
