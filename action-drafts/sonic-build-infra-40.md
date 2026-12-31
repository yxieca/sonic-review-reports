## Current coverage note — 2026-12-18 UTC

The full required independent static source assessment is now qualified at `3de43dee008bd617206f304321c95cbe9d068ca9`. N1 is nonblocking; N2 is optional. No target feedback submitted. Generated-lock record-level, runtime and downstream integration limits remain; use the existing self-contained drafts below after freshness checks.

# Action Drafts: sonic-net/sonic-build-infra#40

- **Target PR:** https://github.com/sonic-net/sonic-build-infra/pull/40
- **Reviewed HEAD:** `3de43dee008bd617206f304321c95cbe9d068ca9`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/163

## Comment without approval (`#comment`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `3de43dee008bd617206f304321c95cbe9d068ca9`.

Looks solid overall -- the Debian snapshot timestamps (`20261128T000915Z` / `20261128T000928Z`), `apt/apt.lock.json` inputs/package counts, cross-file Trixie/Bookworm sysroot and GCC runtime pins, and the `//toolchains:apt.bzl` extension namespace isolation are all internally consistent.

Two small non-blocking nits:
1. N1 -- Document the new `//toolchains:apt.bzl` namespace in `apt/README.md` (`apt/README.md:3-12`, `MODULE.bazel:87-97`): `apt/README.md` currently documents the shared `apt` extension and the historical `//toolchains/bookworm:apt.bzl` namespace, but does not mention `//toolchains:apt.bzl` or the boundary between root-overridable image collections and infrastructure-pinned version-named toolchain/sysroot archives. Adding a brief note will help downstream consumers.
2. N2 -- Optional trimming on `toolchain_apt` (`MODULE.bazel:90-97`): `toolchain_apt.import_lock(...)` already passes `sources = "//apt:sources.json"`, and `toolchain_apt` is only used for raw version-named package repositories plus `"bookworm_toolchains"` (`MODULE.bazel:613`). Compared to `bookworm_apt` immediately below (`MODULE.bazel:101-108`), omitting the extra `sources_file` call or scoping `libraries`/`dependency_sets` could avoid generating unused library views if evaluation time ever matters.

Static source review only (no local Bazel builds or mirror downloads executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/163
```

## Approve with comment (`#approve`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `3de43dee008bd617206f304321c95cbe9d068ca9`.

LGTM -- approving. The Debian snapshot update (`20261128T000915Z` / `20261128T000928Z`), regenerated `apt/apt.lock.json`, cross-file Trixie/Bookworm sysroot and GCC runtime version pins (`MODULE.bazel`, `apt/requests.json`, `toolchains/sysroot/packages.bzl`), and `//toolchains:apt.bzl` extension namespace isolation are internally consistent and all 10 CI checks pass.

Optional non-blocking follow-ups:
- N1 (`apt/README.md:3-12`, `MODULE.bazel:87-97`): Add a brief note in `apt/README.md` documenting the new `//toolchains:apt.bzl` namespace and the downstream lock-override boundary.
- N2 (`MODULE.bazel:90-97`): `toolchain_apt` currently repeats `sources_file` and `libraries = True`; trimming unused library-view generation (similar to `bookworm_apt` at lines 101-108) is optional if evaluation overhead ever matters.

Static source review only (no local Bazel builds or mirror downloads executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/163
```
