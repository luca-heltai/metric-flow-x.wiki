[Wiki home](https://github.com/luca-heltai/metric-flow-x/wiki)

## PETSc–MUMPS factorization reuse

IDA can use one Jacobian `J = dF/dy + alpha dF/dydot` for multiple right-hand sides. The historical PETSc wrapper reused its KSP and factors when the solver object was kept alive. Its preconditioner reuse could also retain stale factors if the matrix changed without a new solver. The upstream explicit API gives each matrix generation a clear lifetime. [Original API analysis #26](https://github.com/luca-heltai/metric-flow-x/issues/26) · [Merged deal.II PR #20312](https://github.com/dealii/dealii/pull/20312)

| API in the dependency | Matrix setup and repeated RHS solves |
| --- | --- |
| Legacy wrapper discussed in #26 | The repeated three-argument call can reuse factors on the same solver object under the default legacy KSP settings. |
| Explicit factorization API | Use `initialize(A)` once for the current matrix and `solve(x,b)` for further right-hand sides. The convenience call `solve(A,x,b)` initializes/factorizes the supplied matrix each time. |

At MetricFlowX `5f347e7` the PETSc-with-MUMPS IDA setup still constructs a fresh `PETScWrappers::SparseDirectMUMPS` per Jacobian generation, and the RHS callback still calls `solve(A,x,b)`. Thus the newer deal.II contract can cause per-RHS refactorization on this branch of the application. Native deal.II MUMPS, serial UMFPACK and Trilinos use their own paths. There is no published factorization count in #26. [MetricFlowX IDA callbacks](https://github.com/luca-heltai/metric-flow-x/blob/92bba444593887d62e3796d90d5a1e740ab91c34/apps/blood_flow.cc#L503-L628) · [Open adoption issue #26](https://github.com/luca-heltai/metric-flow-x/issues/26)

Validation for the migration should count numeric factors and solves on a MUMPS-enabled build, with several RHSs for an unchanged matrix and a forced Jacobian update. Check solution correctness after changing entries or IDA's `alpha`, and exercise serial and MPI against the supported legacy and explicit APIs. Symbolic-analysis reuse across matrices is a separate investigation. Keep trace-initialization timings separate, since a Newton update can change that matrix. [Validation plan #26](https://github.com/luca-heltai/metric-flow-x/issues/26) · [Native initialization timings](https://github.com/luca-heltai/metric-flow-x/wiki/Initialization-and-startup-benchmarks)

## SUNDIALS 7 error-handler compilation

A deal.II 9.7.1 user hit `IDASetErrHandlerFn was not declared in this scope` in `ida_error_guard.h` with both backend selections. SUNDIALS 7 removed that callback API. The fix attaches the error handler to `SUNContext` on SUNDIALS 7 and later and retains the legacy callback on older versions. It also avoids stacking handlers during IDA resets. [Compilation report #66](https://github.com/luca-heltai/metric-flow-x/issues/66) · [Merged fix #68](https://github.com/luca-heltai/metric-flow-x/pull/68)

The fix was tested in a complete PETSc DebugRelease application build with deal.II 9.8.0 and SUNDIALS 6.7.0. With separately built SUNDIALS 7.0.0, the native error-capture regression ran at one and two ranks, and both backend application translation units passed compilation checks against 7.0.0 headers. The PR did not have a complete application build using deal.II itself built against SUNDIALS 7. [Validation scope in PR #68](https://github.com/luca-heltai/metric-flow-x/pull/68)
