# Changelog

RouteContract follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) for public version identifiers.

## [Unreleased]

### Added

- `routecontract-shardingsphere-5.4.1-5.5.2`: the same library built against the `SQLExecutionHook`
  API of ShardingSphere-JDBC 5.4.1, 5.5.0, 5.5.1 and 5.5.2. Its preflight accepts exactly those
  versions and names `routecontract-shardingsphere-5.5` for 5.5.3. It compiles against only the
  three ShardingSphere modules its sources use. Not yet published.
- `examples/mysql-5.4.1-5.5.2` runs the shared operation-correlation and failure-boundary MySQL
  tests once on each of the four versions.

### Removed

- CI no longer installs v0.1.2 through `scripts/install-local.py`. The installer pinned to that tag
  stopped on 2026-12-06 UTC, when its embedded MySQL image review expired. CI now checks that it stops.
- Remove the 2026 OSS Developer Contest packaging tools (`submission/`): the report builder,
  package gate and their tests. The submitted state stays at tag `contest-tooling-archive`.
  Runtime code and published artifacts are unchanged.

### Security

- Update the published Jackson streaming core from 3.1.6 to 3.1.10. 3.1.7 fixed two denial-of-service
  advisories ([GHSA-p6pp-m3f8-5c89](https://github.com/advisories/GHSA-p6pp-m3f8-5c89) and
  [GHSA-7hhh-6rmp-j9qf](https://github.com/advisories/GHSA-7hhh-6rmp-j9qf)). The published 0.1.4 still
  declares 3.1.6.

### Changed

- Renew the MySQL test image's license review to 2027-04-09. The pinned image, its embedded license
  files and its attestations are unchanged since the previous review.
- `scripts/install-release-assets.py` accepts the expired review record inside the v0.1.2 to v0.1.4
  Releases only while the renewed review of the same image digest is valid.
- Move the first-project verification scripts from `submission/tools/` to `scripts/`, and move
  `RELEASING.md`, `ORIGIN_AND_PRIOR_WORK.md` and `GOVERNANCE.md` to `docs/`.
- Run `scripts/tests` with the workflow's Python instead of the contest-only locked environment.
  The removed contest gate compared exact workflow text, so some action updates (for example
  `actions/setup-python`) failed it without any code change.
- The 5.5 artifact's version error now names the 5.4.1-5.5.2 artifact. Shared capture code calls
  a per-artifact `RuntimePreflight`; the 5.5 artifact's behavior is unchanged.
- Library packaging, Central staging and signing rules moved to `gradle/routecontract-library.gradle`
  so both artifacts use them; the 5.5 POM is unchanged.
- The SBOM finalizer and the supply-chain policy check accept the two unreleased projects' own
  components in the aggregate SBOM and reject any other first-party project. The unreleased
  artifact's BOM covers only its runtime graph until it becomes a published role.

## [0.1.4] - 2026-09-13

Published as an immutable [GitHub release](https://github.com/ym0506/routecontract/releases/tag/v0.1.4).
Also published on Maven Central with [public file and consumer verification](docs/evidence/release-0.1.4-central.md).
See the [release status and boundaries](docs/release-0.1.4-candidate.md).

### Fixed

- Preserve a valid diagnostic snapshot when a failure callback overlaps capture closure.
  Store the attempt outcome and failure class together so closure cannot combine different
  states and throw an internal validation exception. Failure captures remain ineligible for
  passing contracts. See the [reproduction and verification](docs/atomic-attempt-snapshot.md).
  This correction is not included in the immutable published `0.1.3` artifact.

### Changed

- Update the published Jackson core dependency from 3.1.5 to 3.1.6 and align the
  ShardingSphere compatibility/test graph's Jackson 2.x family to BOM 2.18.10.
- Verify the existing core and MySQL suites with explicit Java 17 and Java 21 test launchers
  while retaining Java 17 library bytecode and exact ShardingSphere-JDBC 5.5.3 support.

## [0.1.3] - 2026-09-07

Published as an immutable [GitHub Release](https://github.com/ym0506/routecontract/releases/tag/v0.1.3)
for exact ShardingSphere-JDBC 5.5.3, and now available as a Maven Central test dependency.
See the [GitHub release verification](docs/evidence/release-0.1.3-github.md) and
[Central publication and consumer evidence](docs/evidence/release-0.1.3-central.md).

### Added

- Add the `ManifestReviewReport` and `ManifestReviewCli` API for
  Markdown/JSON comparison reports and an explicit failing CI exit code.
- Retain exact five-payload Central candidate evidence, including Gradle Module
  Metadata, separately from the established GitHub Release asset set.
- Add an inactive-by-default Gradle Kotlin DSL assisted-pilot lane with exact `v0.1.2` local
  repository provenance, real MySQL verification, missing-baseline failure, and a separate
  synthetic match check.
- Add a separate Java 21 Maven compatibility cell that compiles the checked-in fixture to classfile
  major 65 and runs its full exact ShardingSphere-JDBC 5.5.3/MySQL 8.4.11 candidate workflow.

### Boundaries

- The fixture, CI result, and synthetic match are maintainer-side verification only. They do not
  establish a human-approved external baseline, adoption, production use, or endorsement.
- Java 21 evidence is limited to the checked-in same-checkout Maven fixture. The external assisted
  runner and starter remain Java 17 only. This 5.5.3-specific adapter does not add support for any
  other ShardingSphere version; the audited 5.5.0/5.5.2 variants require separate adapters.

## [0.1.2]

This section records the narrow recovery source delta prepared for stable version `0.1.2`. Its
presence alone does not prove that an annotated tag, public immutable non-prerelease Release,
same-revision release-evidence run, Maven Central publication, or external-user result exists.

### Changed

- Refresh the pinned official Maven OSV database generation after the `v0.1.1` exact-tag evidence
  attempt stopped before Release creation because its pinned official generation returned HTTP 404.
- Advance only the release-target source identity and its corresponding README declarations from
  `0.1.1` / `v0.1.1` to `0.1.2` / `v0.1.2`; runtime and API behavior are unchanged.

### Boundaries

- The annotated `v0.1.1` tag is preserved and unmoved, and no `v0.1.1` GitHub Release was published.
- This recovery refreshes the external OSV evidence input and source identity only; it makes no claim
  of Maven Central availability, external users, adoption, production use, or endorsement.

## [0.1.1]

This section records the source delta prepared for stable version `0.1.1`. Its presence alone does not prove
that an annotated tag, public immutable non-prerelease Release, same-revision release-evidence run,
Maven Central publication, or external-user result exists.

### Added

- Add a neutral stable-feedback form and assisted-pilot onboarding for one representative operation.
- Add isolated Gradle Groovy and Maven 3.9.14 first-integration lanes, provenance verification, and
  checked-in Quarkiverse compatibility-pilot reproduction materials.
- Add local Maven publication metadata, signing/staging checks, and maintainer procedures for a future
  Maven Central deployment.

### Changed

- Harden CI, release-evidence, SBOM, supply-chain, isolated-consumer, and submission-package checks,
  and surface the public demonstration and onboarding paths in both READMEs.

### Boundaries

- Runtime/API behavior and the supported Java 17, ShardingSphere-JDBC 5.5.3, synchronous non-batch
  `PreparedStatement` boundary are unchanged from `0.1.0`.
- The immutable `v0.1.0` GitHub Release remains the verified public installation path until any
  `0.1.1` registry publication passes anonymous postpublication verification.
- Feedback, pilot fixtures, CI success, and maintainer-local reproduction do not by themselves establish
  external adoption, production use, or endorsement.

## [0.1.0]

This section records the source delta for stable version `0.1.0`. Its presence alone does not prove
that an annotated tag, public immutable non-prerelease Release, same-revision release-evidence run,
or final contest package exists.

### Changed

- Finalize the Maven coordinate and generated artifact/SBOM version identity as `0.1.0`.
- Clarify the product, maintainer, and contest-only boundaries and the structural-manifest-diff
  problem statement.
- Pin stable release evidence to Temurin 17.0.20.1+1 and disclose, inventory, and verify the
  OpenJDK `GPL-2.0-only WITH Classpath-exception-2.0` and jQuery MIT assets in the Javadoc
  classifier.
- Make the opt-in built-asset/MySQL acceptance test fail fast unless it is run with that exact
  release toolchain, while keeping ordinary development builds on the documented Java 17 boundary.

### Boundaries

- Runtime/API behavior and the supported Java 17, ShardingSphere-JDBC 5.5.3, synchronous non-batch
  `PreparedStatement` boundary are unchanged from `0.1.0-rc2`.
- RC assets and RC-only participant evidence are not promoted to stable validation or adoption.

## [0.1.0-rc2]

This corrective prerelease candidate follows the preserved `v0.1.0-rc1` tag. RC1's
release-evidence run failed before workflow-artifact upload because a digest-qualified MySQL pull
did not necessarily retain the mutable `mysql:8.4.11` local tag; no RC1 Release was created.

### Fixed

- Resolve the staged MySQL image by its pinned repository digest and require one exact image ID,
  then verify the observed `RepoDigests` field rather than trusting an echoed expected value.

### Added

- Add the reviewed, version-specific `independent-rc2-install.yml` while preserving the RC1 form
  byte-for-byte, and extend the final package allowlist to bind either form to its own reviewed hash.

### Boundaries

- RC2 changes release evidence, version identity, and activation-form provenance only; it does not
  expand the RouteContract runtime or supported ShardingSphere boundary.

## [0.1.0-rc1]

This section defines the source contents of prerelease candidate `0.1.0-rc1`. It does not assert
that its annotated tag, GitHub prerelease, immutable asset set, release-evidence run, or independent
non-author result exists. Those event-dependent facts belong in a validated fixed activation record
created only after publication.

### Added

- Operation-scoped ShardingSphere-JDBC 5.5.3 `SQLExecutionHook` capture.
- Fail-closed runtime/SPI preflight and callback lifecycle diagnostics.
- Attempt and data-source budgets with value-minimized snapshots.
- Canonical approved manifests, deterministic structural manifest/attempt diff with stable RCM
  codes, and CI assertions.
- Real MySQL regression, determinism, concurrency, failure-boundary, and privacy fixtures.
- Standalone generated-Maven-publication consumer, SBOM generation, and release-evidence workflow with a
  strict revision-bound, privacy-minimized full-suite test summary.
- Fail-closed no-registry installation from the exact checksummed public Release assets into an
  explicit file Maven repository, plus a real-MySQL final-asset consumer gate.
- A template-only independent-RC activation record and fail-closed validator that require real
  annotated-tag, immutable-prerelease, release-evidence, checksum, and attestation identities.

### Security

- Raw SQL, parameter values, connection properties, and exception messages are not retained.
- Callback failures, interruptions, unsupported runtimes, excessive attempts, and collector faults
  cannot pass a route contract.

### Boundaries

- Hook-reported physical JDBC execution attempts are not a complete route plan, physical-table
  count, enclosing JDBC completion, transaction commit, or business-success signal.
- v0.1 does not cover batch execution, arbitrary async/reactive propagation, SQL Federation,
  ShardingSphere-Proxy, automatic topology discovery, or ShardingSphere versions other than 5.5.3.
