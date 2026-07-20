# Input and sampling FAQ

This page consolidates answers from resolved support issues. It was last
checked against the `develop` branch on 2026-07-20.

## How do I use twisted or antiperiodic boundary conditions in Standard mode?

Set `phase0` and, for two-dimensional lattices, `phase1` in degrees. For
example, `phase0 = 180` applies an antiperiodic boundary condition in the
`a0` direction. Standard mode applies the phase to hopping terms that cross
the corresponding cell boundary; do not apply the same sign or phase a second
time to generated hopping definitions.

For antiperiodic boundaries, translated pair-orbital amplitudes also acquire a
minus sign whenever one endpoint crosses that boundary. Standard mode emits
the corresponding antiperiodic sign information in its generated orbital and
translation indices. Expert-mode inputs must preserve the same convention.

See the [`phase0` and `phase1` section of the Standard-mode manual](https://issp-center-dev.github.io/mVMC/docs/standard.html)
and the original discussion in
[Issue #21](https://github.com/issp-center-dev/mVMC/issues/21).

## Should Standard mode use `ncond` or `nelec`?

Use `ncond` for mVMC Standard-mode inputs. It is the documented name for the
total number of itinerant electrons, including both spin species. The current
parser accepts `nelec` as an alias, but `ncond` matches the manual and the
generated mVMC files.

This clarifies [Issue #28](https://github.com/issp-center-dev/mVMC/issues/28).

## What does `NDoublonHolon4siteIdx` mean in a DH4 file?

`NDoublonHolon4siteIdx` is the number of DH4 neighborhood types `t`; it is not
the total number of scalar DH4 variational parameters. Each mapping line has
the form

```text
i  j1  j2  j3  j4  t
```

where `i` is the center site, `j1` through `j4` are its four selected
neighbors, and `t` is a type index in the range
`0 <= t < NDoublonHolon4siteIdx`.

For each type `t`, mVMC has ten scalar parameters: five values for a doublon
center and five for a holon center, corresponding to `n = 0, ..., 4`. The
total number of scalar DH4 parameters is therefore
`10 * NDoublonHolon4siteIdx`.

For example, if nearest-neighbor and next-nearest-neighbor environments are
optimized independently, use `NDoublonHolon4siteIdx = 2`, assign type `0` to
the first environment and type `1` to the second, and provide one mapping line
per site and type. Do not repeat the same mapping ten times with parameter
indices `0` through `9`.

See the [DH4 section of the Expert-mode manual](https://issp-center-dev.github.io/mVMC/docs/expert.html#dh4-file)
and the worked explanation in
[Issue #72](https://github.com/issp-center-dev/mVMC/issues/72).

## Which parameters are stored in `zqp_opt.dat`?

`zqp_opt.dat` contains parameters averaged over the last
`NSROptItrSmp` optimization steps. It is therefore not necessarily identical
to the parameters at the final SR iteration. When diagnosing a restart that
becomes unstable, compare a continuation from `zqp_opt.dat` with one from the
last parameter record in `zvo_var_001.dat`.

Setting `NSROptItrSmp = 1` is allowed, but it uses only the final, noisy SR
sample. After optimization has converged, averaging several final steps can
give more stable parameters for physical-quantity calculations.

Agreement between runs with different sample counts is useful evidence, but
does not prove that the variational optimization found the global optimum.
Compare several initial conditions and independent runs when accuracy matters.
Likewise, test stability against `NVMCWarmUp`, `NVMCInterval`, and
`NVMCSample`. An acceptance ratio of at least a few percent is a practical
heuristic, not a convergence guarantee.

These points come from the restart and convergence discussion in
[Issue #79](https://github.com/issp-center-dev/mVMC/issues/79).
