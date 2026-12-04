# 0015. Optional `BiocCheck`, On by Default

- **Status:** Accepted (amends [ADR-0010](0010-conditional-tool-installation.md) and [ADR-0013](0013-separate-bioccheck-failure-policy.md))
- **Date:** 2026-12-03
- **Deciders:** Levi Waldron

## Context and Problem Statement

The workflow always runs `BiocCheck` after `R CMD check`. ADR 0013 added `bioccheck_error_on: never` so a `BiocCheck` ERROR need not fail the job, and rejected a `skip_bioccheck` boolean because it loses the report. Some callers do not want the report at all: packages not intended for Bioconductor, or accepted packages whose maintainers do not act on `BiocCheck` advice. For them `BiocCheck` adds install time, run time and noise. ADR 0013's reason for rejecting a skip boolean does not apply to callers who want no report at all.

## Decision

Add a boolean input `enable_bioccheck`, default `true`. When `false`, `BiocCheck` is neither installed nor run, and `bioccheck_error_on` is ignored. `R CMD check` and everything after it run as before.

This makes `BiocCheck` a conditionally installed tool, amending ADR 0010's statement that it is always installed. As with `pkgdown` there, the cache is saved only on a primary-key miss, so runs without `BiocCheck` add `-no-bioccheck` to the cache key; otherwise a cache first saved without `BiocCheck` would make every later run reinstall it. The suffix is empty by default, so existing callers keep their cache keys.

`bioccheck_error_on` stays, since it covers the case ADR 0013 was about: keeping the report while one known ERROR is unavoidable.

The default keeps current behaviour for every caller, so this is not a breaking change.

## Alternatives Considered

- **Separate `R CMD check` and `BiocCheck` jobs**: gives each tool its own status in the PR checks list, but pulls the container and installs dependencies twice unless the tarball is passed as an artifact. Still deferred, as in ADR 0013.
- **A third `bioccheck_error_on` value such as `skip`**: avoids a new input, but mixes "whether to run" with "what fails the job" in one string input. The `enable_*` boolean matches the other optional features (ADR 0005).
- **Off by default**: would treat `BiocCheck` like the opt-in features of ADR 0005, but ADR 0005 names it core functionality, and changing the default would silently stop it for every existing caller.

## Consequences

- Callers can run `R CMD check` alone with one line.
- The new input is mirrored in `ci.yml`, the Workflow Generator and the usage guide, per ADR 0007. The generator disables the `BiocCheck` failure policy selector when `BiocCheck` is off.
- A job that passes with `enable_bioccheck: false` says nothing about Bioconductor guideline conformance.
