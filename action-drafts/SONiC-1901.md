# Action Drafts: sonic-net/SONiC#1901

- **Target PR:** https://github.com/sonic-net/SONiC/pull/1901
- **Reviewed HEAD:** `97b00d33d7ebe538ae8cfc66ac9b078878e7c375`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/164

## Comment as questions without a verdict (`#questions`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `97b00d33d7ebe538ae8cfc66ac9b078878e7c375`.

A few things to flag before this moves forward, without taking a formal verdict:

1. R1 -- The "Entire file after migration" Makefile example (lines 160-192) references an undefined `init` target and `$(GO_DEPS)` variable, duplicates `--verbose_failures`, hardcodes a legacy WORKSPACE-era `bazel-bin/external/...` path, and only builds/installs 4 of 9 `sonic-gnmi` binaries (missing `gnmi_get`, `gnmi_set`, `gnmi_dump`, `gnoi_openconfig_client`, `gnoi_sonic_client`). Could this be refreshed to match the actual `//dist:*` packaging targets documented in `sonic-gnmi/BAZEL.md`?
2. R2 -- The HLD describes a legacy `WORKSPACE` file and `gazelle-update-repos` workflow (lines 25, 35, 59-61), but `sonic-gnmi` actually ships Bzlmod (`MODULE.bazel`, `go.bazel.work`, `bazel run //:gazelle`). It also proposes replacing the Makefile directly with `bazel build` without describing the phased Make/Bazel coexistence that `doc/bazel/bazel_migration_hld.md` establishes. Should this be updated to match, or superseded by that doc?
3. R3 -- Three inline review comments from `hdwhdw` (2025-02-27, on cross-repo `sonic-mgmt-common` dependency handling, dev test workflow, and sandbox resource overhead) appear unanswered. Could these be addressed or explicitly deferred?
4. R4 -- The Testing Requirements/Design section is a single sentence with no platform scope or acceptance matrix; could this be expanded to match `sonic-gnmi/BAZEL.md`'s actual test coverage (native Linux AMD64 only, ASan/cross-arch excluded, etc.)?

Non-blocking: dangling "and" in the Scope sentence (line 16), stale `_Rev v0.1_` banner vs v0.2 in the revision table, empty Table of Contents, and a few typos ("appropiate", "less issues").

Given `doc/bazel/bazel_migration_hld.md` is now merged with the real architecture, and `sonic-gnmi/BAZEL.md` documents the live implementation, it may also be worth considering whether this PR should simply be closed as superseded.

Static source review only (no builds or test execution performed). Full report: https://github.com/yxieca/sonic-review-reports/pull/164
```

## Request changes with comments (`#request-changes`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `97b00d33d7ebe538ae8cfc66ac9b078878e7c375`.

Requesting changes before this can merge:

Must-fix (blocking):
1. R1 -- Broken "Entire file after migration" Makefile example and lost packaging/binary contract (lines 160-192): References an undefined `init` prerequisite and `$(GO_DEPS)` variable, duplicates `--verbose_failures`, hardcodes a legacy WORKSPACE-era `bazel-bin/external/com_github_openconfig_gnmi/...` path, drops `ENABLE_DIALOUT`/`ENABLE_TRANSLIB_WRITE`/`ENABLE_NATIVE_WRITE` toggles, and only builds/installs 4 of `sonic-gnmi`'s 9 binaries (missing `gnmi_get`, `gnmi_set`, `gnmi_dump`, `gnoi_openconfig_client`, `gnoi_sonic_client`, even though the HLD's own "before" example builds `gnmi_dump`/`gnmi_get`/`gnmi_set`). Replace with the actual `//dist:runtime`, `//dist:runtime.debug_symbols`, `//dist:runtime_packages.json`, `//dist:sources` packaging invocations and `--//tools/bazel:enable_dialout=false` toggle, with the complete 9-binary inventory.
2. R2 -- Contradicts the merged SONiC Bazel coexistence architecture and Bzlmod dependency model (lines 25, 33-35, 59-66): The HLD describes a legacy `WORKSPACE` file and `go mod tidy && gazelle fix && bazel run :gazelle-update-repos` workflow, and proposes replacing the Makefile directly with `bazel build` with no coexistence/fallback plan. The actual shipped `sonic-gnmi` build is Bzlmod-only (`MODULE.bazel`, `go.bazel.work`, `bazel run //:gazelle`), and `doc/bazel/bazel_migration_hld.md` establishes phased Make/Bazel coexistence via `BUILD_WITH_BAZEL_WHEN_AVAILABLE`. Please align with the shipped architecture and that HLD, or close this PR as superseded.
3. R3 -- Unresolved maintainer review comments from `hdwhdw` (2025-02-27, review `2648485402`): three unanswered inline comments on cross-repo `sonic-mgmt-common` dependency handling (line 63), developer test workflow specifics (line 39), and Bazel sandbox disk/memory overhead (line 193). Please address or explicitly defer these in the doc.
4. R4 -- Placeholder Testing section with no acceptance criteria (lines 194-196): `"All Currently supported tests shall be covered when migration is complete."` is the entire section. Please add a supported-platform/exclusion matrix and concrete test/CI mapping, matching `sonic-gnmi/BAZEL.md`'s actual scope (native Linux AMD64 only; ASan/cross-arch excluded).

Non-blocking follow-ups / questions:
- N1 -- Dangling "and" in the Scope sentence (line 16: "Migrate the build system for sonic-gnmi and to Bazel."), stale `_Rev v0.1_` banner vs v0.2 in the revision table (lines 3, 12), empty Table of Contents (line 5), and typos ("appropiate" at line 65, "less issues" at line 46, "All Currently supported" at line 196).
- N2 -- Overbroad claim "Protobuf files built from source instead of precompiled" (line 51); actual `sonic-gnmi` only regenerates 3 native protocol bindings and keeps others checked-in via `gazelle:proto disable_global`.
- N3 -- Unqualified performance claims (30% CI improvement, 20->5 minute local builds, lines 41-43) lack benchmark configuration/baseline; please label as preliminary or add context.

Given `doc/bazel/bazel_migration_hld.md` is now merged with the real architecture and `sonic-gnmi/BAZEL.md` documents the live implementation, please also consider whether this PR should be closed as superseded rather than updated.

Static source review only (no builds or test execution performed). Full report: https://github.com/yxieca/sonic-review-reports/pull/164
```
