# t-J 4x4 Power Lanczos PL1 validation

This note records an accuracy check of Power Lanczos (`NLanczosMode=1`) for
the t-J model on a 4x4 square cluster with physical `J = 1.0` and `t = 1.0`.
It preserves the benchmark from
[Issue #105](https://github.com/issp-center-dev/mVMC/issues/105).

## Reference and convention

Exact energies are taken from Table I of E. Dagotto et al., *Phys. Rev. B*
**45**, 10741 (1992). Here `Ne = 16 - Nhole`.

For `Ne = 16`, hopping is inactive and the t-J model becomes the spin-1/2
Heisenberg model in the convention
`J sum_<ij> (S_i . S_j - 1/4 n_i n_j)`. The exact energy below includes the
`-J/4` per-bond constant.

## mVMC setup

- Lattice: 4x4 square cluster
- Physical parameters: `t = 1.0`, `J = 1.0`
- mVMC interaction files: `Trans = +t`, and `CoulombInter`, `Hund`, and
  `Exchange` all use `-J/2 = -0.5`
- Pair orbital: 2x2 sublattice
- `2Sz = 0`
- PL1 sample: `NVMCSample = 100000`
- Bins: `NDataQtySmp = 10`
- Parallelization: MPI 64 ranks, one OpenMP thread per rank
- Error bars: standard errors over ten bins

## Spin and K=0 projected PL1

| Ne | holes | Before Lanczos `<H>` | PL1 | exact | PL1 - exact |
|---:|---:|---:|---:|---:|---:|
| 10 | 6 | -19.23322(72) | -19.3540(16) | -19.37238 | +0.01837 |
| 12 | 4 | -18.6135(11) | -18.7975(10) | -18.85263 | +0.05515 |
| 14 | 2 | -18.69917(92) | -18.7956(16) | -18.80614 | +0.01050 |
| 16 | 0 | -19.228227(40) | -19.2284991(96) | -19.22848 | -0.00002 |

The `Ne = 16` result reproduces the exact Heisenberg-limit energy within the
statistical error.

## Projection dependence

| Ne | projection | Before Lanczos `<H>` | PL1 | exact | PL1 - exact |
|---:|---|---:|---:|---:|---:|
| 12 | spin+K=0 | -18.6135(11) | -18.7975(10) | -18.85263 | +0.05515 |
| 12 | spin on / K off | -18.40271(90) | -18.71007(82) | -18.85263 | +0.14256 |
| 12 | spin off / K off | -18.3665(20) | -18.791(86) | -18.85263 | +0.06140 |
| 14 | spin+K=0 | -18.69917(92) | -18.7956(16) | -18.80614 | +0.01050 |
| 14 | spin on / K off | -18.64356(69) | -18.7740(17) | -18.80614 | +0.03215 |
| 14 | spin off / K off | -17.9200(15) | -18.3401(56) | -18.80614 | +0.46603 |
| 16 | spin+K=0 | -19.228227(40) | -19.2284991(96) | -19.22848 | -0.00002 |
| 16 | spin on / K off | -19.21499(27) | -19.227800(85) | -19.22848 | +0.00068 |
| 16 | spin off / K off | -18.61628(78) | -18.850(13) | -19.22848 | +0.37893 |

## Interpretation

- PL1 lowers the variational energy in every tested case.
- Spin and K=0 projected results are the most stable and closest to exact
  values.
- `Ne = 16` is essentially exact within its error bar.
- The large error bar for `Ne = 12` without spin or momentum projection came
  from an outlier bin and is visible in the reported uncertainty.

These checks show no obvious implementation error. Statistical stability of
weakly projected or unprojected high-moment estimators remains a possible
follow-up topic; a concrete reproducible instability should be tracked in a
new focused issue.
