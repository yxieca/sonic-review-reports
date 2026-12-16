<!-- monitor156-reconcile-20261216-1030 -->
### Current coverage and action status — 2026-12-16 UTC

**Needs Report Update / Coverage Incomplete — target action drafts are inactive.** The original source findings and stable IDs are preserved below; this is a qualification of the earlier full-coverage claim, not a withdrawal of the retained source assessment.

Saved original-role reports and manifests exist, but their collection receipts identify an internal transcript-store source rather than retained supported sanitized history. Live supported session-history and trajectory-export probes cannot resolve the cleaned original role sessions. The claimed retained complete sanitized trajectories are not available in the packet (the trajectory directory is empty or absent). Those saved collection assertions alone cannot establish complete original finals, ordered source-read results or independent full-scope qualification. Recover and qualify only same-original evidence; do not rerun completed roles or substitute a new panel.

The original SME receipt additionally records failed completion and explicitly reports incomplete staged surrounding and submodule sources. Its available findings are retained as bounded static evidence, not a completed full-scope SME or FIPS compliance sign-off. The missing original evidence and source-scope qualification remain open.

The named page now shows this coverage status without editable target feedback. Earlier findings, drafts, discussion and publication claims remain as clearly qualified history. No target feedback, approval, merge, CI retry, build or native test was performed by this reconciliation.

## Inactive historical drafts — do not submit

<details><summary>Historical text</summary>

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-fips/pull/106
Reviewed HEAD: `b18e0e1f51b46daa05b485a61c1d4d328b27466a`
Report: https://github.com/yxieca/sonic-review-reports/pull/156
Updated: 2026-12-16

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `b18e0e1f51b46daa05b485a61c1d4d328b27466a` (static source review of the superproject commit; submodule trees not populated locally; no builds or tests executed; current CI checks green at head).

Three blocking items to address before merge:

1. **Restore removed Bazel cryptographic validation gates (`.github/workflows/bazel.yml:96-100`).** This PR deletes `.github/workflows/bazel-symcrypt.yml` (which ran SymCrypt upstream unit tests, provider/engine digest checks, sealed-module byte equality, and tamper-rejection checks) and `.github/workflows/bazel-openssl-symcrypt.yml` (which ran the OpenSSL/SymCrypt vendor suite). The replacement `.github/workflows/bazel.yml` builds `tools/bazel/presubmit_targets.txt` (runtime/metadata/debug targets only) and executes only `//krb5:support_test_base64` and `//openssh:unit_sshkey_test`. Please wire `//symcrypt:sealed_core_test`, `//symcrypt:upstream_tests`, and an installed-artifact OpenSSL/SymCrypt provider/engine + tamper-rejection check into `.github/workflows/bazel.yml` for both AMD64 and ARM64.

2. **Inverted capture-group precedence in `renovate.json` (`renovate.json:56`).** The `src/openssl` regex uses `-(?<build>\d+)[_+]deb13u(?<revision>\d+)$`. In Renovate's `regex` versioning, `revision` outranks `build` (`major > minor > patch > revision > prerelease > build`), so `debian/openssl-3.5.9-1_deb13u2` will sort higher than `debian/openssl-3.5.9-2_deb13u1`. Please swap them to `-(?<revision>\d+)[_+]deb13u(?<build>\d+)$`.

3. **Confirm FIPS validation status for SymCrypt `103.13.0` / SymCrypt-OpenSSL `1.11.3` (`.gitmodules:7, 11`, `src/SymCrypt`, `src/SymCrypt-OpenSSL`).** Because `#96` rolled SymCrypt back from `103.13.0` to `103.8.0` as not yet validated for release, please obtain explicit maintainer sign-off confirming `103.13.0` / `1.11.3` is approved for FIPS release (or keep `103.8.0` / `1.8.0` in this PR and split the upgrade out).

Non-blocking nits:
- `renovate.json:46` still references deleted `openssl/sources.bzl` (now `tools/bazel/submodule.bzl`).
- `tools/bazel/submodule.bzl:91-92` checks `.gitmodules` tags for `debian/*` submodules but not `src/SymCrypt` / `src/SymCrypt-OpenSSL` (Make checks `SymCrypt-OpenSSL` against `CMakeLists.txt`).
- `symcrypt/BUILD.bazel:25-43` omits the license files under `usr/share/doc/symcrypt-openssl/` that the replaced Bazel target included — worth confirming this matches downstream license expectations.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/156
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `b18e0e1f51b46daa05b485a61c1d4d328b27466a` (static source review of the superproject commit; no builds or tests executed).

Three questions before merge:

1. `.github/workflows/bazel.yml:96-100` replaces `bazel-symcrypt.yml` and `bazel-openssl-symcrypt.yml` but only runs `//krb5:support_test_base64` and `//openssh:unit_sshkey_test`. Was dropping `//symcrypt:sealed_core_test`, `//symcrypt:upstream_tests`, and the OpenSSL/SymCrypt integration test from presubmit intentional, or should those be wired back into `bazel.yml` for both AMD64 and ARM64?
2. In `renovate.json:56`, `src/openssl` uses `-(?<build>\d+)[_+]deb13u(?<revision>\d+)$`. Since Renovate's `regex` versioning ranks `revision` above `build`, should those two capture groups be swapped so `-2_deb13u1` sorts newer than `-1_deb13u2`?
3. Has a maintainer confirmed whether the `#96` rollback from SymCrypt `103.13.0` to `103.8.0` still applies, or should the SymCrypt `103.13.0` / `1.11.3` bump be split out until confirmed?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/156
```

</details>
