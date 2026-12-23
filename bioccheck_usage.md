# BiocCheck Rapid Workflow (`bioccheck.yml`)

The **BiocCheck Rapid Workflow** runs `R CMD check` and `BiocCheck` inside the official `bioconductor/bioconductor_docker` Linux container. Because system libraries and R dependencies are pre-installed in the container, it runs quickly and is ideal for PRs and continuous commits. It tests *only* on Linux and *only* against one version of Bioconductor, chosen from the branch name. This is sufficient for most development and many Bioconductor package maintainers.

## How the Container Is Chosen

The container is chosen from the *target* branch of a pull request, or from the branch that was pushed.

* `RELEASE_X_Y` uses `bioconductor/bioconductor_docker:RELEASE_X_Y`.
* `devel` uses `bioconductor/bioconductor_docker:devel`.
* `main` and `master` also use `devel`, for repositories that have not renamed their default branch. Bioconductor renamed `master` to `devel` in 2023 ([Renaming the Default Branch to Devel](https://blog.bioconductor.org/posts/2023-03-01-transition-to-devel/)), and the [ci.yml](ci.yml) template triggers only on `devel` and `RELEASE_*`, the branches on git.bioconductor.org. To run CI on another branch, add it to the `branches` lists in your copy of `ci.yml`.
* Any other branch name uses `devel` and logs a warning. For a pull request, the branch the PR comes from does not matter: a PR from `my-fix` into `RELEASE_3_20` uses `RELEASE_3_20`. For a push, a feature branch cut from a release branch still gets `devel`.
* To use a different container, set the `bioc_version` input (e.g. `RELEASE_3_20`). It overrides the branch name.

R package dependencies are cached between runs, keyed on the package's dependency list and the R version.

## Usage

### Basic Workflow

To just run `R CMD check` and `BiocCheck` on commits and PRs, you can copy the [ci.yml](ci.yml) template into `.github/workflows/ci.yml` and no additional configuration is needed. 

The template also has a `workflow_dispatch` trigger, so you can start a run from the repository's **Actions** tab (select **Bioconductor CI**, then **Run workflow**). Use it to pick up a change to `bioccheck.yml`: **Re-run jobs** on a past run reuses the `bioccheck.yml` commit that run started with. A manual run on a `RELEASE_*` branch also rebuilds and deploys the pkgdown site when `enable_pkgdown` is on.

To add additional features like `COVR` and `pkgdown`, or change error sensitivity, you can edit the above file, or use our interactive [Workflow Generator](https://bioconductor.github.io/workflows/).

### Failure Policies

`R CMD check` and `BiocCheck` have separate failure policies, because they measure different things. `R CMD check` is about whether the package is correct and installable; `BiocCheck` is about whether it meets Bioconductor submission guidelines, which the Bioconductor build system does not itself enforce after acceptance.

* `rcmdcheck_error_on` (default `warning`): fail the job when `R CMD check` reports this severity or worse. One of `never`, `note`, `warning`, `error`.
* `bioccheck_error_on` (default `error`): `error` fails the job on any `BiocCheck` ERROR; `never` prints the `BiocCheck` report but does not fail the job. `BiocCheck` WARNINGs and NOTEs never fail the job under either setting.

Set `bioccheck_error_on: 'never'` when a `BiocCheck` ERROR is known and unavoidable for now, so that `R CMD check` failures are still visible. The common case is a package under development that depends on a package not yet in Bioconductor or CRAN: `BiocCheck` raises an ERROR for any `Remotes:` or `Additional_repositories:` field in `DESCRIPTION`, and there is no way to silence that one check. Remove the override once the dependency is available from Bioconductor or CRAN.

The `rcmdcheck_error_on` input was named `error_on` before 2026-11; callers must rename it.

### Turning Off BiocCheck

`BiocCheck` runs by default. Set `enable_bioccheck: false` to run only `R CMD check`, for example in a package that is not intended for Bioconductor or that has already been accepted and whose maintainers do not follow `BiocCheck` advice. `BiocCheck` is then not installed and `bioccheck_error_on` is ignored. To keep the `BiocCheck` report without letting it fail the job, use `bioccheck_error_on: 'never'` instead.

### Suggested Packages That Cannot Be Installed

By default `R CMD check` fails at "checking package dependencies" when a package in `Suggests` is not installed, and the tests, examples and `BiocCheck` never run. This happens when a suggested package is temporarily missing from the Bioconductor repository the container uses, typically devel early in a release cycle. The install step then logs `Skipping N packages not available: ...`.

Set `force_suggests: false` to let the check run without such packages, as the Bioconductor build system does for a package whose `.BBSoptions` has `CHECKprepend: _R_CHECK_FORCE_SUGGESTS_=0`. The workflow sets `_R_CHECK_FORCE_SUGGESTS_=false` for `R CMD check` and adds a warning annotation to the run listing the suggested packages that were not installed. Code that uses those packages must be conditional, for example on `requireNamespace()`, or the tests, examples or vignettes that use them still fail. Remove the setting once the packages are available again.

### Repository Configuration for Optional Features

Even if you use the Workflow Generator, you must perform these one-time repository settings to use optional features:

**For Codecov** (coverage is uploaded on pushes and PRs to non-release branches only; test results on all branches):
1. **Obtain Codecov Token**: Log in to [Codecov](https://about.codecov.io/), link your repository, and copy the repository upload token. Alternatively, an organization admin can copy the organization's global upload token (organization settings in Codecov), which works for every repository in the organization; store it once as a GitHub organization secret named `CODECOV_TOKEN`. Paste only the token itself, not `CODECOV_TOKEN=...`.
2. **Set Repository Secret**: In your GitHub repository, navigate to **Settings** &rarr; **Secrets and variables** &rarr; **Actions** &rarr; **New repository secret**. Create a secret named `CODECOV_TOKEN` containing your token.

**For `pkgdown`:**
1. **Configure GitHub Pages Source**: In your package repository on GitHub, navigate to **Settings** &rarr; **Pages**. Under **Build and deployment** &rarr; **Source**, select **GitHub Actions** (do NOT select "Deploy from a branch").
2. **Allow Deployment Branches**: Navigate to **Settings** &rarr; **Environments** &rarr; **github-pages**. Under **Deployment branches**, change the rule to **All branches** (or add `RELEASE_*` to the allowed branch pattern) so that GitHub allows deployments from Bioconductor release branches.

### Test Coverage

Two independent options, which can be used together. Both skip release branches, and coverage problems never fail the check.

- **Codecov upload**: pass a `CODECOV_TOKEN` secret (see above). Coverage is uploaded to Codecov, which provides a badge, history and pull request comments.
- **Coverage report without Codecov**: set `enable_coverage_report: true`. No account or token is needed, and it works on pull requests from forks. The run's summary page shows the total and per-file coverage, and the line-by-line HTML report is saved as the `coverage-report` artifact: download it from the **Artifacts** section at the bottom of the run page and open `index.html`.

By default coverage runs the test suite a second time with instrumentation, so either option adds roughly the time of one more test run.

Set `coverage_type` to choose what `covr` runs, for both options: `tests` (the default), `examples`, `vignettes`, or `all` for the three together. With `all`, code that is only exercised by examples or vignettes counts as covered, so the percentage is usually higher, but it says less about what the unit tests check. Consider these costs before using it:

- The examples and vignettes are run again as well as the tests, so the job takes longer.
- `covr` stops at the first failure, so one failing example or vignette means that no coverage is uploaded or reported for that run. The check itself still passes; the error is in the log of the **Test Coverage** step.
- Changing the setting shifts the percentage without any change to the code, so Codecov's comparison with earlier commits is misleading until the default branch has been measured with the new setting.

### Codecov Test Analytics

When `CODECOV_TOKEN` is set, packages tested with `testthat` also upload their test results to [Codecov Test Analytics](https://docs.codecov.com/docs/test-analytics), which lists failing, slow and flaky tests. The results come from the `R CMD check` run itself, so the tests are not run again, and they are uploaded on every branch, including release branches, and also when `R CMD check` fails. Packages that use `RUnit` or plain `tests/*.R` scripts upload no test results. An upload problem never fails the check.

This only works when `tests/testthat.R` calls `test_check()` without its own `reporter` argument, as the file written by `usethis::use_testthat()` does.

### Using the Cyclocomp Artifact

When `enable_cyclocomp` is true, the workflow uploads a `cyclocomp-results` CSV artifact.
- **How to download:** Navigate to the workflow run in the GitHub Actions UI &rarr; **Artifacts** section at the bottom &rarr; download `cyclocomp-results`.
- **What the CSV contains:** Two columns &mdash; `name` (function name) and `cyclocomp` (integer cyclomatic complexity score).
- **How to interpret scores:** Standard thresholds &mdash; scores of **1-10** are considered simple and low-risk; **11-20** indicate moderate complexity that warrants attention; **21+** indicates high complexity that should be a refactoring priority.
- **What to do with high scores:** Functions with scores > 10 are candidates for decomposition into smaller, single-purpose helpers. This is a code quality metric, not a pass/fail check &mdash; the workflow will not fail regardless of scores.
- **R snippet to inspect locally:**
  ```r
  library(cyclocomp)
  result <- cyclocomp_package("MyPackage")
  result[order(-result$cyclocomp), ]  # sort by complexity descending
  ```

### Adding Status Badges to `README.md`

Here's a full set of badges for the top of your package's `README.md`. Replace `<OWNER>` with your GitHub organization or username and `<PKGNAME>` with your package name. Note, the "Bioconductor Release" and "Bioconductor Devel" badges are not related to this workflow. Only use the codecov and pkgdown badges if you have enabled those features.

**GitHub Actions:**

```markdown
[![R CMD check](https://github.com/<OWNER>/<PKGNAME>/actions/workflows/ci.yml/badge.svg)](https://github.com/<OWNER>/<PKGNAME>/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/<OWNER>/<PKGNAME>/graph/badge.svg)](https://codecov.io/gh/<OWNER>/<PKGNAME>)
[![pkgdown](https://img.shields.io/badge/pkgdown-site-blue.svg)](https://<OWNER>.github.io/<PKGNAME>/)
```

**Bioconductor Release:**

```markdown
[![Bioconductor Release Build Status](https://www.bioconductor.org/shields/build/release/bioc/<PKGNAME>.svg)](https://bioconductor.org/checkResults/release/bioc-LATEST/<PKGNAME>/)
[![Bioconductor Release Availability](https://www.bioconductor.org/shields/availability/release/<PKGNAME>.svg)](https://bioconductor.org/packages/release/bioc/html/<PKGNAME>.html#archives)
[![Bioconductor Release Downloads](https://www.bioconductor.org/shields/downloads/release/<PKGNAME>.svg)](https://bioconductor.org/packages/stats/bioc/<PKGNAME>/)
[![Bioconductor Support Activity](https://www.bioconductor.org/shields/posts/<PKGNAME>.svg)](https://support.bioconductor.org/tag/<PKGNAME>)
[![Bioconductor Years in BioC](https://www.bioconductor.org/shields/years-in-bioc/<PKGNAME>.svg)](https://bioconductor.org/packages/release/bioc/html/<PKGNAME>.html#since)
[![Bioconductor Release Last Commit](https://www.bioconductor.org/shields/lastcommit/release/bioc/<PKGNAME>.svg)](https://bioconductor.org/checkResults/release/bioc-LATEST/<PKGNAME>/)
[![Bioconductor Release Dependencies](https://www.bioconductor.org/shields/dependencies/release/<PKGNAME>.svg)](https://bioconductor.org/packages/release/bioc/html/<PKGNAME>.html#since)
```

**Bioconductor Devel:**

```markdown
[![Bioconductor Devel Build Status](https://www.bioconductor.org/shields/build/devel/bioc/<PKGNAME>.svg)](https://bioconductor.org/checkResults/devel/bioc-LATEST/<PKGNAME>/)
[![Bioconductor Devel Availability](https://www.bioconductor.org/shields/availability/devel/<PKGNAME>.svg)](https://bioconductor.org/packages/devel/bioc/html/<PKGNAME>.html#archives)
[![Bioconductor Devel Downloads](https://www.bioconductor.org/shields/downloads/devel/<PKGNAME>.svg)](https://bioconductor.org/packages/stats/bioc/<PKGNAME>/)
[![Bioconductor Support Activity](https://www.bioconductor.org/shields/posts/<PKGNAME>.svg)](https://support.bioconductor.org/tag/<PKGNAME>)
[![Bioconductor Years in BioC](https://www.bioconductor.org/shields/years-in-bioc/<PKGNAME>.svg)](https://bioconductor.org/packages/devel/bioc/html/<PKGNAME>.html#since)
[![Bioconductor Devel Last Commit](https://www.bioconductor.org/shields/lastcommit/devel/bioc/<PKGNAME>.svg)](https://bioconductor.org/checkResults/devel/bioc-LATEST/<PKGNAME>/)
[![Bioconductor Devel Dependencies](https://www.bioconductor.org/shields/dependencies/devel/<PKGNAME>.svg)](https://bioconductor.org/packages/devel/bioc/html/<PKGNAME>.html#since)
```

> **Note for Experiment Data Packages**: The Bioconductor badge templates above are formatted for standard **Software** (`bioc`) packages. For **Experiment Data** packages (e.g., [`curatedMetagenomicData`](https://www.bioconductor.org/packages/release/data/experiment/html/curatedMetagenomicData.html)), perform the following search-and-replace updates:
> - In shield SVG URLs (`shields/build/...`, `shields/lastcommit/...`), replace `/bioc/` with `/data-experiment/`; in check result URLs, replace `bioc-LATEST` with `data-experiment-LATEST`.
> - Replace `/bioc/html/` with `/data/experiment/html/` in package landing page URLs
> - Replace `stats/bioc/` with `stats/data-experiment/` in download statistics URLs

## Workflow Inputs & Parameters

| Input / Secret | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `enable_bioccheck` | `boolean` | `true` | Run `BiocCheck` after `R CMD check`. When `false`, only `R CMD check` runs and `bioccheck_error_on` is ignored. |
| `enable_pkgdown` | `boolean` | `false` | Enable building and deploying `pkgdown` site on release branch pushes. |
| `enable_cyclocomp` | `boolean` | `false` | Enable cyclomatic complexity analysis via cyclocomp. |
| `enable_coverage_report` | `boolean` | `false` | Compute test coverage with covr and save an HTML report as the `coverage-report` artifact, without Codecov. |
| `coverage_type` | `string` | `"tests"` | What `covr` runs to measure coverage (`"tests"`, `"examples"`, `"vignettes"`, `"all"`). Only used when coverage is computed. See [Test Coverage](#test-coverage). |
| `rcmdcheck_error_on` | `string` | `"warning"` | `R CMD check` failure policy (`"never"`, `"note"`, `"warning"`, `"error"`). |
| `bioccheck_error_on` | `string` | `"error"` | `BiocCheck` failure policy (`"error"`, `"never"`). |
| `force_suggests` | `boolean` | `true` | Require every package in `Suggests` to be installed for `R CMD check`. When `false`, the check runs without suggested packages that cannot be installed and lists them in a warning annotation. See [Suggested Packages That Cannot Be Installed](#suggested-packages-that-cannot-be-installed). |
| `bioc_version` | `string` | `""` | Optional override for container tag (e.g. `devel`, `RELEASE_3_20`). |
| `secrets.CODECOV_TOKEN` | secret | `""` | Optional Codecov token (repository or organization global upload token). Uploads coverage, and `testthat` test results for [Test Analytics](#codecov-test-analytics), to Codecov when set. |

## Which Version to Use

Use `@main` for now, as in the `ci.yml` template. A floating `@v1` tag will be introduced with the first stable release. See [Versioning Strategy](technical_notes.md#versioning-strategy).
