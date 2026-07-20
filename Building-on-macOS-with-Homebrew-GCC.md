# Building on macOS with Homebrew GCC

mVMC provides `config/mac_gcc.cmake` for building with Homebrew GCC without a
separate BLIS installation. The configuration automatically selects the
highest installed versioned Homebrew GCC binaries and disables `USE_GEMMT`, so
the reference `dskr2k` and `zskr2k` implementations are used.

## Prerequisites

```bash
brew install gcc cmake open-mpi
```

## Configure and build

From an mVMC checkout with its submodules initialized:

```bash
git submodule update --init --recursive
cmake -S . -B build -DCONFIG=mac_gcc
cmake --build build -j "$(sysctl -n hw.logicalcpu)"
```

The mVMC executables are created under `build/src/mVMC/`.

## Notes

- The configuration avoids `/usr/bin/gcc`, which is Apple Clang, and selects
  versioned Homebrew binaries such as `gcc-15` and `g++-15`.
- `USE_GEMMT` is disabled because the GEMMT path requires BLIS.
- `PFAFFIAN_BLOCKED` is not enabled by this configuration. Blocked Pfaffian
  updates require the BLIS/GEMMT path.
- CMake selects the available BLAS/LAPACK implementation. On macOS this is
  commonly Apple's Accelerate framework.

Implementation history is recorded in
[PR #80](https://github.com/issp-center-dev/mVMC/pull/80) and
[Issue #82](https://github.com/issp-center-dev/mVMC/issues/82). The current
configuration is available at
[`config/mac_gcc.cmake`](https://github.com/issp-center-dev/mVMC/blob/develop/config/mac_gcc.cmake).
