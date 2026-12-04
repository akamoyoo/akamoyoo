# akamoyoo

PhD candidate at Penn State University.

I work on compilers, static analysis and reverse engineering, and on applications of LLMs and agents.
Most of what I build is systems code where performance and correctness both matter.

## Projects

- [**hotpath-cost**](https://github.com/akamoyoo/hotpath-cost) — an analysis tool for C++ hot paths. It
  counts exactly what one call allocates, locks and executes, replays a library's git history and open
  pull requests to find the commit that changed it, and matches a whole-program static analysis on LLVM IR
  against what the tests actually run. Applied to 43 open-source libraries used in trading, messaging and
  numerics.
- [**tenon**](https://github.com/akamoyoo/tenon) — a small verified language for performance-critical
  computation kernels. A function that passes the check cannot fail at run time; the check's soundness is
  proved in Lean 4, programs compile to C, and proofs of the example kernels are one line each. Research
  prototype, with a list of what is not claimed.
- [**stillpath**](https://github.com/akamoyoo/stillpath) — a static checker for Rust hot paths: it checks
  that a function and everything it calls cannot allocate, panic or block, and reports a witness call
  chain and the assumptions behind each verdict. Research prototype, with an evaluation on six crates.
- [**paged-rolling-quantile**](https://github.com/akamoyoo/paged-rolling-quantile) — exact sliding-window
  quantiles in C++17, kept in sorted pages. Header-only, tested bit for bit against pandas, and measured
  against the simple baselines, including where they win.
- [**fastcoint**](https://github.com/akamoyoo/fastcoint) — Engle-Granger cointegration tests for all pairs
  of N series, and batched ADF tests, from a few N x N matrix products. Reproduces statsmodels to rounding,
  thousands of times faster on one core.
- [**fastnearcorr**](https://github.com/akamoyoo/fastnearcorr) — nearest correlation matrix by the
  semismooth Newton method, NumPy only, with a duality-gap certificate for every result.
- [**fpsplit**](https://github.com/akamoyoo/fpsplit) — lossless compression for columns of computed
  doubles. Header-only C++20 with a byte-level format specification and an independent reference decoder;
  smaller than pco on the measured factor columns and three times faster to compress, half as fast to read.
- [**talo**](https://github.com/akamoyoo/talo) — Jupyter-style resident Python sessions for the terminal and
  for coding agents.

## Contributions

Found with hotpath-cost, fixed upstream:

- **[Liquibook](https://github.com/enewhuis/liquibook/pull/45)** (order book): an out-of-bounds write in
  the depth book during ordinary order flow, reduced from a random order flow to a ten-order
  reproduction, fixed with regression tests.
- **[MPMCQueue](https://github.com/rigtorp/MPMCQueue/pull/58)** (lock-free queue): a 64-bit division done
  twice per operation, which made the queue 1.7x slower with GCC than with clang; a four-line fix, faster
  with both compilers.

## Research interests

- LLM and agent applications
- Static analysis
- Compilers
- Reverse engineering

## Contact

xsdai@psu.edu
