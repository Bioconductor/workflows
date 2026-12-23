# 0017. Configurable Coverage Type

- **Status:** Proposed
- **Date:** 2026-12-23
- **Deciders:** Marcel Ramos

## Context and Problem Statement

`bioccheck.yml` called `covr::package_coverage()` with no arguments, which measures only the code run by the unit tests. Some packages also rely on examples and vignettes to exercise their code, and the older waldronlab workflow measured all three with `type = "all"`. Moving such a package to `bioccheck.yml` makes its coverage appear to drop: TCGAutils went from 78.67% to 32.70% on Codecov (waldronlab/TCGAutils#49). The caller could not change this, because the type is set in the `covr` call and not in Codecov's configuration.

## Decision

Add a string input `coverage_type`, default `tests`, with the allowed values `tests`, `examples`, `vignettes` and `all`. It is passed to the coverage step through an environment variable and given to `covr::package_coverage()` as `type`. `tests` is `covr`'s own default, so existing callers' numbers do not change.

Coverage is still computed once per run, so the input applies to both the Codecov upload (ADR 0011) and the HTML report (ADR 0012). Coverage problems still never fail the check (ADR 0011). This includes an invalid `coverage_type`, which fails only the coverage step.

## Alternatives Considered

- **Default to `all`**: rejected. It changes every caller's percentage and lengthens every run with coverage, and examples and vignettes run code without necessarily checking its results.
- **A boolean such as `coverage_all`**: simpler, but cannot select examples or vignettes alone, and does not match `covr`'s argument.
- **Let `covr` continue after a failure (`allow_failures`)**: rejected for now. A failing example would then lower the percentage instead of leaving the run without coverage, which is harder to notice.

## Consequences

- A package can keep a coverage figure comparable with the older workflow by setting `coverage_type: 'all'`.
- With `examples`, `vignettes` or `all`, that code is run again after `R CMD check`, and one failure means no coverage is uploaded or reported for the run.
- Percentages are comparable only between runs, and packages, that use the same type.
- The new input is mirrored in the Workflow Generator and the usage guide, per ADR 0007. It is left out of the `ci.yml` template, since most callers keep the default.
