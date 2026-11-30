The MetricFlowX wiki records experimental baselines, dataset provenance, numerical diagnostics, and integration contracts from the issue tracker. For installation and current usage, start with the [MetricFlowX documentation](https://luca-heltai.github.io/metric-flow-x/).

| Topic | What you will find |
| --- | --- |
| [Assembly and scaling benchmarks](https://github.com/luca-heltai/metric-flow-x/wiki/Assembly-and-scaling-benchmarks) | ADAN56 and SI 10k baselines, 15 measured changes and MPI scaling |
| [Network datasets and input schema](https://github.com/luca-heltai/metric-flow-x/wiki/Network-datasets-and-input-schema) | Versioned SI assets, ADAN56 and svVascularize corrections, and open questions about reference fields |
| [IDA convergence near sonic flow](https://github.com/luca-heltai/metric-flow-x/wiki/IDA-convergence-near-sonic-flow) | Historical failure times, a minimal bifurcation reproduction, and flow-regime diagnostics |
| [Initialization and startup benchmarks](https://github.com/luca-heltai/metric-flow-x/wiki/Initialization-and-startup-benchmarks) | Consistent DAE initialization, 0D seeds, stationary modes, and startup versus full-process timings |
| [IDA solver and dependency compatibility](https://github.com/luca-heltai/metric-flow-x/wiki/IDA-solver-and-dependency-compatibility) | PETSc–MUMPS factorization lifecycle and the SUNDIALS 6/7 error-handler difference |
| [Inflow and terminal boundary data](https://github.com/luca-heltai/metric-flow-x/wiki/Inflow-and-terminal-boundary-data) | SI CSV contracts, the zero-capacitance RCR limit, and synthetic and MOX/ADAN56 evidence |
| [Checkpoints and one-way coupling](https://github.com/luca-heltai/metric-flow-x/wiki/Checkpoints-and-one-way-coupling) | Restart, state replay, lightweight field histories, and the tapered wall reference area |

The tables report measurements at the revisions and configurations identified in each page. Each topic links to the source issues, implementation pull requests, and retained artifacts where available. [MetricFlowX issue tracker](https://github.com/luca-heltai/metric-flow-x/issues)
