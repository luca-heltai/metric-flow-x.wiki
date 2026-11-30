[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## Tabulated inlet and terminal traces

Set `Inflow CSV file` to a table with case-sensitive `time_s` and `flow_m3_s` columns. Samples must be finite and strictly increasing, with at least two points. The solver uses piecewise linear interpolation and requires coverage of the simulation interval. A positive `Inflow CSV period` explicitly repeats one complete cycle with matching endpoint flows. Leaving the file unset selects the analytic inlet. The imposed quantity is flow. [Inflow issue #10](https://github.com/luca-heltai/metric-flow-x/issues/10) · [Merged implementation #23](https://github.com/luca-heltai/metric-flow-x/pull/23) · [Inflow configuration](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/README.md#tabulated-inflow-and-terminal-traces)

Set `Output terminal CSV file = terminals.csv` for consolidated SI records `time_s,pressure_Pa,flow_m3_s,boundary_id,vessel_id,label`. The owning MPI rank evaluates each boundary trace and rank zero writes the consolidated file. Outward-oriented flow is negative at a conventional inlet and positive at an outlet. Demultiplex using `boundary_id` when feeding another model. Vessel probe CSVs sample midpoints. [Consolidated export PR #65](https://github.com/luca-heltai/metric-flow-x/pull/65) · [Output reference](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/outputs.md)

## RCR parameters and the zero-capacitance limit

| Setting | Behavior |
| --- | --- |
| `Terminal parameter source = VTK` | Reads the original per-terminal values from the mesh. |
| `Terminal parameter source = Parameters` | Reads the parameter-file defaults and optionally overrides `R1`, `R2` and `C` by `boundary_id`. Unspecified terminals and blank fields use defaults. `P_out` remains a separate global default in this mode. |
| `C = 0` | A pure series-resistive outlet, `P = P_out + (R1 + R2) Q`, without a capacitor pressure DOF. |
| `C > 0` | A capacitive outlet with one owned `Pc` state per terminal. |

Resistance is in Pa·s/m³, compliance in m³/Pa and `P_out` in Pa. CSV IDs must uniquely identify actual terminal boundaries. A `label` column can supply names, and `network_terminals.csv` reports the effective coefficients. The old zero-capacitance branch omitted `R1`. The fix checks the series-limit residual and its Jacobian against analytic values and finite differences at one and two ranks. The defaults/CSV regression also compares nonzero residuals and both Jacobians with equivalent VTK configurations. [Circuit report #15](https://github.com/luca-heltai/metric-flow-x/issues/15) · [Series-limit fix #18](https://github.com/luca-heltai/metric-flow-x/pull/18) · [Parameter issue #19](https://github.com/luca-heltai/metric-flow-x/issues/19) · [CSV implementation #22](https://github.com/luca-heltai/metric-flow-x/pull/22)

## Synthetic and MOX/ADAN56 evidence

The synthetic triangular inlet test covered 0–0.01 s with peak `1e-8 m³/s`. An early serial run reported maximum outward-inlet waveform error `6.9e-21 m³/s`. An early two-rank legacy path produced essentially zero inlet flow for both analytic and CSV variants. The integrated regression now checks nonzero inlet flow and agreement of analytic/CSV pressure and flow histories at one and two ranks. The six PETSc/Trilinos Debug, Release and DebugRelease configurations passed at historical main `7697603`. [Issue #10 with original measurements](https://github.com/luca-heltai/metric-flow-x/issues/10) · [Closure and regression evidence](https://github.com/luca-heltai/metric-flow-x/issues/10#issuecomment-6345922452) · [Historical CI](https://github.com/luca-heltai/metric-flow-x/actions/runs/39806707043)

For the selected ADAN56 case (77 computational segments, 31 RCR outlets), the integration mapped the MOX aortic-valve flow `QAV` from mL/s via `QAV × 1e-6` to inlet boundary 0. It retained ascending-aorta `pressure_AA` in Pa as a comparison signal. The serial unrefined 0–0.002 s smoke reached the requested final time and exported all 31 outlets after two recoverable work-limit reports. A full cardiac-cycle comparison, sign and pressure datum checks, refinement and RCR compatibility are outside the evidence from that smoke. The source MOX data remain external. [ADAN56 integration record #10](https://github.com/luca-heltai/metric-flow-x/issues/10) · [ADAN56 tutorial](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/tutorials/04_adan56/README.md)
