# PR96 OMP SIMD pfupdate benchmark

This note records the performance and numerical validation for
[PR #96](https://github.com/issp-center-dev/mVMC/pull/96),
which adds OpenMP SIMD annotations to the `pfupdate*` and `pfupdate_two*`
kernels.

## Scope

- Add `#pragma omp simd` to verified hot loops in one-site pfupdate kernels:
  `pfupdate.c`, `pfupdate_real.c`, `pfupdate_fsz.c`,
  `pfupdate_fsz_real.c`.
- Add SIMD annotations and reduction clauses to two-site kernels:
  `pfupdate_two_fcmp.c`, `pfupdate_two_real.c`,
  `pfupdate_two_fsz.c`, `pfupdate_two_fsz_real.c`.
- Keep the existing Fujitsu `#pragma loop noalias` hints.
- Refactor two-site `vecP` / `vecQ` accumulation into scalar reductions so
  GCC can vectorize the inner matvec loops.

The algorithm is unchanged, but SIMD reductions may change floating-point
summation order. Comparisons should therefore be tolerance-based.

## ohtaka benchmark

Benchmark environment:

- System: ohtaka `F1cpu`
- Model: Heisenberg chain, `L = 16, 24, 32`
- `NSROptItrStep = 300`
- Slurm: `-N 1`, `-n 1`, `-c 1`, node-exclusive jobs
- Threads: `OMP_NUM_THREADS=1`, `OPENBLAS_NUM_THREADS=1`,
  `MKL_NUM_THREADS=1`
- 10 repeats for each executable and size
- Metric: median external elapsed time

Compared executables:

- Preinstalled C-mVMC: MateriApps oneAPI classic preinstalled `vmc.out`
- GCC SIMD C-mVMC: PR #96 commit `73a9662`, GCC 10.1.0 + OpenMPI 4.0.4
- Julia-mVMC: https://github.com/tmisawa/Julia-mVMC, Julia 1.12.1,
  `MVMC_C_TIMER=1`

| L | Preinstalled C-mVMC [s] | GCC SIMD C-mVMC [s] | Julia-mVMC [s] | GCC SIMD / Julia | GCC SIMD speedup vs preinstalled C |
|---:|---:|---:|---:|---:|---:|
| 16 | 53.442354202 | 36.763131141 | 37.176492558 | 0.988881108 | 31.21% |
| 24 | 118.296686888 | 75.452697992 | 76.107620810 | 0.991394780 | 36.22% |
| 32 | 229.985637903 | 133.498359441 | 135.329235763 | 0.986470948 | 41.95% |

Summary:

- The GCC SIMD build is slightly faster than Julia-mVMC in this benchmark.
- It is substantially faster than the preinstalled C-mVMC binary, with
  31-42% speedup for `L = 16-32`.

## Numerical validation

For run 01, `zvo_out` was compared against Julia-mVMC.

| L | GCC SIMD C-mVMC vs Julia-mVMC max abs diff | Preinstalled C-mVMC vs Julia-mVMC max abs diff |
|---:|---:|---:|
| 16 | 5.77529135626e-11 | 1.78739355761e-07 |
| 24 | 4.46220838057e-12 | 1.32556493782e-07 |
| 32 | 5.00222085975e-12 | 6.02813386763e-07 |

The GCC SIMD results match Julia-mVMC to about `1e-11` in this benchmark.
