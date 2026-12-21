# 0016. Option to Run `R CMD check` Without Unavailable Suggested Packages

- **Status:** Proposed
- **Date:** 2026-12-15
- **Deciders:** Marcel Ramos, Levi Waldron

## Context and Problem Statement

`R CMD check` stops at "checking package dependencies" with an ERROR when a package in `Suggests` is not installed, so the tests, examples and `BiocCheck` never run. A suggested package can be temporarily missing from the Bioconductor repository the container installs from, typically devel early in a release cycle. In issue #49, `lefser` suggests `phyloseq`, which was not in the Bioconductor 3.25 `PACKAGES` index; the install step logged `Skipping 1 packages not available: phyloseq` and the check failed after two seconds.

The caller cannot relax this: `env:` set in a calling workflow does not reach a reusable workflow, so the only package-side fix is to drop the package from `Suggests`. The Bioconductor build system has a per-package option for the same situation: `CHECKprepend: _R_CHECK_FORCE_SUGGESTS_=0` in `.BBSoptions` (documented in `Bioconductor/BBS`, `Doc/BBSoptions.md`). Its default, like R's, is to require every suggested package.

r-universe goes further and turns the requirement off for every package. The shared [`check.Renviron`](https://github.com/r-universe-org/actions/blob/f2bcdeb07a19d2d92ad1a0524fb197e550753187/check.Renviron) in `r-universe-org/actions` sets `_R_CHECK_FORCE_SUGGESTS_=FALSE` for both `R CMD check` and `BiocCheck`, on all platforms, and packages cannot change it. Its [`getdeps.R`](https://github.com/r-universe-org/actions/blob/f2bcdeb07a19d2d92ad1a0524fb197e550753187/getdeps.R) installs every suggested package it can, falls back to `remotes::install_deps()`, and does not report the ones still missing, so an unavailable suggested package shows up only as INFO in the check output.

## Decision

Add a boolean input `force_suggests`, default `true`. Its value is passed to the `R CMD check` step as `_R_CHECK_FORCE_SUGGESTS_`, which `rcmdcheck` passes on to `R CMD check`. `true` is R's default, so existing callers are unaffected.

When `false`, the step first compares the package names in `Suggests` with the installed packages and adds one `::warning::` annotation to the run listing those that are missing. The "Skipping N packages" message is otherwise buried in the install step's log, and an option meant for a temporary gap is easily left on; the annotation keeps a stale or misspelled `Suggests` entry visible.

Only `R CMD check` is affected. The container sets `_R_CHECK_SUGGESTS_ONLY_=true`, so tests, examples and vignettes that use a missing package without a `requireNamespace()` guard still fail.

## Alternatives Considered

- **Drop the package from `Suggests` in the package**: works today, but changes the package to suit CI and loses the dependency on the Bioconductor builders, where the package may well be installed.
- **A general `rcmdcheck_env` or `rcmdcheck_args` input**: covers this and other cases, but is harder to document and validate, and no other case has been requested.
- **Read `CHECKprepend` from the package's `.BBSoptions`**: matches the build system without a new input, but means parsing and running an arbitrary command prefix, and a package may want to relax CI without changing how the builders check it.
- **Default to `false`, as r-universe does**: no package fails on a missing suggested package, but every caller's check gets more lenient without opting in, and a misspelled or long-gone `Suggests` entry goes unnoticed unless the annotation is read.
- **Set `_R_CHECK_FORCE_SUGGESTS_=false` automatically when the install step skipped packages**: needs no configuration, but silently changes what a passing check means for every caller.

## Consequences

- A package whose suggested dependency is temporarily unavailable can keep running its tests and `BiocCheck` with one line.
- With `force_suggests: false`, `R CMD check` reports the missing packages as INFO ("Package suggested but not available for checking") instead of an ERROR, which no `rcmdcheck_error_on` setting fails on; the annotation is the only visible sign in the run summary.
- The new input is mirrored in the Workflow Generator and the usage guide, per ADR 0007. It is left out of the `ci.yml` template, which lists the settings most callers change; this one is meant for occasional, temporary use.
