[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## Workloads and initial baseline

The original ADAN56 profile put cell and ordinary face residual assembly first and interior trace equations second. It identified field extraction, face reinitialization, HLL flux evaluation, trace indexing, and ghost preparation as candidates. The report estimated roughly 1,500 instructions per `canonical_face_key()` call and about 10% of runtime in output for that run. Its exact revision and profiling configuration were not recorded. These figures are historical observations. [Original profiling report #9](https://github.com/luca-heltai/metric-flow-x/issues/9)

| Assembly fixture | Mesh | Degree / refinements | Unknowns in the original benchmark |
| --- | ---: | ---: | ---: |
| ADAN56 | 2,464 cells | 2 / 5 | 24,671 |
| SI svVascularize 10k | 20,001 cells | 1 / 0 | 170,009 |

The first constant-access experiment compared `b3046ba` with `37708a1` on a shared CPU host, using GCC 13.2, deal.II 9.8.0, Release and one thread per rank. ADAN56 residual medians changed from 26.60 to 24.05 ms at MPI1 and 12.83 to 11.76 ms at MPI2. The SI 10k serial median changed from 240.71 to 197.30 ms across three process runs, with an earlier pair going from 246.02 to 309.69 ms. Corresponding residual norms and checksums agreed exactly. [Benchmark guide](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance.md) · [PR #24](https://github.com/luca-heltai/metric-flow-x/pull/24)

## Three measured assembly campaigns

Each row is a direct baseline-to-final comparison on one CPU node with Release/PETSc, core-bound MPI ranks 1, 2, 4 and 8, alternating before/after processes, and warmed kernel calls. The ratios are ranges of median paired speedups across the four rank counts. The campaign baselines, timing protocols and build hashes are recorded in the linked artifacts. Multiplying ratios across campaigns would combine different run baselines.

| Interventions | Measured source pair | ADAN56 residual / state Jacobian | SI 10k residual / state Jacobian | Evidence |
| --- | --- | --- | --- | --- |
| 1–5 | `b5d1b62` → `27e1ef4` | 1.27–1.32× / 1.20–1.24× | 1.20–1.33× / 1.13–1.26× | [#36](https://github.com/luca-heltai/metric-flow-x/issues/36) · [PR #44](https://github.com/luca-heltai/metric-flow-x/pull/44) · [JSON](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/results.json) · [Figure](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/assembly.svg) |
| 6–10 | `7cd16b3` → `ead94c7` (measurement archive) | 1.43–1.49× / 1.52–1.62× | 1.13–1.17× / 1.29–1.43× | [#45](https://github.com/luca-heltai/metric-flow-x/issues/45) · [JSON](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/06_10_overall/results.json) · [Figure](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/06_10_overall/comparison.svg) |
| 11–15 | `d22b1bf` → `4b77600` | 1.052–1.078× / 1.024–1.120× | 1.196–1.223× / 1.161–1.199× | [#53](https://github.com/luca-heltai/metric-flow-x/issues/53) · [PR #60](https://github.com/luca-heltai/metric-flow-x/pull/60) · [JSON](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/11_15_overall/results.json) · [Figure](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/11_15_overall/comparison.svg) |

| Interventions | Changes | Numerical checks |
| --- | --- | --- |
| 1–5 | Reuse cell state, use native bulk vector transfers, reuse the derivative Jacobian until invalidated, insert cell matrices in bulk, and gather/scatter residual cells in bulk. | 270 exact residual and split-Jacobian snapshot pairs. All 32 physical CSVs, containing 2,372 rows, matched exactly. [Final #36 report](https://github.com/luca-heltai/metric-flow-x/issues/36#issuecomment-6373481209) |
| 6–10 | Cache interior-face topology, reuse face-local state, skip inactive FE supports, cache material stiffness, and reuse cell-Jacobian scratch. A separately tested wave-speed derivative correction was integrated with the consolidation. | 270 bit-exact snapshot pairs, comprising 109,327,968 entries. The maximum physical trajectory difference was 0.365 of the unchanged solver-weight bound. [Final #45 report](https://github.com/luca-heltai/metric-flow-x/issues/45#issuecomment-6373497172) |
| 11–15 | Remove unused face-Jacobian evaluations, reuse junction scratch, cache physical-boundary traversal, batch nonzero cell-to-trace rows, and reuse junction reference-face values. | 270 bit-exact snapshot pairs and 32 exact physical CSVs. The candidate retained all 48 timing records and passed 29 Release regressions and MPI2/MPI4 cache and rebuild tests. [Final #53 report](https://github.com/luca-heltai/metric-flow-x/issues/53#issuecomment-6386599173) |

The first interior-face cache changed fused-multiply-add ordering enough to fail its predeclared entrywise gate. The accepted implementation kept that ordering. Two junction bulk-insertion candidates in the final campaign passed numerical checks but were rejected on timing. The accepted final junction-reference optimization left the ADAN56 state Jacobian 1.3–2.0% slower at MPI1/2 in eight of ten pairs. The consolidated results retain this trade-off. [Interior-face evidence](https://github.com/luca-heltai/metric-flow-x/issues/45#issuecomment-6369669145) · [Rejected junction trials](https://github.com/luca-heltai/metric-flow-x/issues/53#issuecomment-6385539966) · [Final junction trade-off](https://github.com/luca-heltai/metric-flow-x/issues/53#issuecomment-6386357828)

At MPI1 in the final run, ADAN56 residual and state-Jacobian medians were 11.717 and 29.832 ms. SI 10k medians were 125.295 and 251.423 ms. At MPI8 the corresponding values were 1.934/4.380 ms and 20.124/37.288 ms. Cell and interior-face work dominate the ADAN56 assembly scopes at MPI1. Cell and junction work dominate the 10k scopes. The assembly executable uses a synthetic state and excludes time integration, factorization, and physical output. [Final timing rows](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_data/11_15_overall/results.json)

## Startup and production-scale comparisons

- Reusing one VTK reader per rank changed SI 10k setup from 3.697 to 1.340 s in one paired measurement. Whole-process peak RSS was 657,904 versus 656,936 KiB, including subsequent assembly. [PR #22](https://github.com/luca-heltai/metric-flow-x/pull/22)
- See the [startup benchmarks](https://github.com/luca-heltai/metric-flow-x/wiki/Initialization-and-startup-benchmarks) for explicitly timed initialization and IDA phases.

## Reproduction and remaining questions

Prepare the two inputs with `tools/prepare_assembly_benchmarks.py`. Archive each executable with its matching library and source revision, then use `tools/compare_assembly.py` and `tools/plot_assembly_results.py`. Record effective compiler flags, input hashes, rank placement, warmup, samples and unchanged-kernel controls. Set numerical thresholds before timing and compare full residuals, both Jacobian blocks, and short physical trajectories. [Commands and comparison protocol](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/doc/performance_campaign.md#reuse-the-measurement-tools)

The measured campaign ended after 15 accepted changes. Geometry reuse, SIMD or matrix-free assembly, rank-zero VTK reading, and compact versus distributed coefficient storage remain candidate investigations. A fair storage study would compare a replicated per-vessel table, a compact table with local caches, and a separate distributed coefficient FE space with local caches. Include import/setup and peak memory per rank plus nonzero-state assembly and MPI cache-invalidation checks. Preserve branch discontinuities and evaluate linear radius before squaring it. A cellwise coefficient space may duplicate vessel constants on refined meshes. [Original coefficient-storage comparison](https://github.com/luca-heltai/metric-flow-x/issues/9#issuecomment-6301511074) · [Network schema discussion #27](https://github.com/luca-heltai/metric-flow-x/issues/27)
