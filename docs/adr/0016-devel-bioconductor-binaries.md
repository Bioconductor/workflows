# 0016. Bioconductor Binaries in the `devel` Container Only

- **Status:** Accepted
- **Date:** 2026-12-05
- **Deciders:** Marcel Ramos

## Context and Problem Statement

Most of the check job's time goes to installing dependencies, and Bioconductor packages with compiled code are installed from source. As of 2026-12-04, bioconductor.org serves Linux binaries of Bioconductor 3.25 (devel) software packages built by r-universe for Ubuntu 26.04 and R 4.7 ([bioc-infrastructure#271](https://github.com/seandavi/bioc-infrastructure/issues/271), [bioc-infrastructure ADR 0018](https://seandavi.github.io/bioc-infrastructure/adr/0018-linux-binaries-live-under-a-distro-arch-r-path-container-names-are-aliases.html)). A compiled package is listed only after it loads in `bioconductor/bioconductor_docker:devel`; packages without compiled code are listed right away.

BiocManager in the Bioconductor container already finds this repository through `containerRepository()`, using `BIOCONDUCTOR_NAME` (`bioconductor_docker_devel-amd64`), and puts it first in `BiocManager::repositories()`. Both install steps build their repositories from `BiocManager::repositories()`, so `devel` runs would use the binaries without any change here. Release containers are different: `RELEASE_3_24` has no binary repository yet, while some older releases still have binaries from the previous build system, which this workflow has never relied on.

Should the workflow use Bioconductor binaries, and in which containers?

## Decision

Use the container binary repository in the `devel` container only. The `check` job sets `BIOCONDUCTOR_USE_CONTAINER_REPOSITORY` to `true` when the resolved container tag is `devel` and to `false` otherwise, which is BiocManager's documented switch. This applies equally when the tag comes from the `bioc_version` input.

The *Query R and System Dependencies* step logs the binary repository in use, or that there is none, so a maintainer comparing runs can see whether binaries were installed.

No input is added. A maintainer who suspects a binary is the cause of a failure can reproduce with a source install locally by setting `BIOCONDUCTOR_USE_CONTAINER_REPOSITORY=FALSE`, and should report the package to bioc-infrastructure.

## Alternatives Considered

- **Do nothing**: `devel` would get binaries anyway, but so would any release container whose binary repository happens to exist, with binaries of a different provenance and no load check. The behaviour would change for callers whenever bioconductor.org publishes a repository, and nothing in this repository would say so.
- **Set the binary URL as a site repository** (`bioc/bin/linux/resolute-<arch>/4.7/`): this is the route for Ubuntu 26.04 outside the container. Inside the container it duplicates what BiocManager already does, and it hardcodes the Ubuntu codename and R version that the container determines.
- **An `enable_bioc_binaries` input**: would let callers opt out, but there is no known case that needs it, and ADR 0005 keeps inputs for features callers choose. It can be added if binaries turn out to differ from source builds in practice.

## Consequences

- `devel` runs install compiled Bioconductor dependencies in seconds instead of minutes on a cache miss. Cache hits are unaffected, and the cache key is unchanged: a library built from source and one installed from binaries are interchangeable.
- Packages not yet listed, and those whose r-universe check ended in ERROR, install from source as before.
- The load check does not catch a binary built without an optional feature because r-universe's build image lacked a library. A test that depends on such a feature can fail in `devel` CI but not in a source install.
- R 4.7 is unreleased and its binaries are built against daily R-devel, so binaries can go stale during the cycle until they are rebuilt.
- `RELEASE_X_Y` runs install Bioconductor packages from source, including releases that have a legacy binary repository. When the release container gets r-universe binaries, revisit the condition.
