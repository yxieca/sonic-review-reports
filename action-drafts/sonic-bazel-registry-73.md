# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `47c3c5a6d857f4416929c57fa371f1fde1b98343` to `cf1c8d877c5901c193a8d94362bf06a6d66bb57d`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

## Draft: Approve with comment

Reviewed at `47c3c5a6d857f4416929c57fa371f1fde1b98343`. Registering `sonic-build-infra` `0.0.47-84fb39b27be2aeaf9555edaf31360decf599afa9` (adding `site_packages`'s `requires_file` from sonic-build-infra#42, plus Renovate Rust crate / click updates) is cleanly scoped: `MODULE.bazel` differs from `0.0.46` only in the version string, `presubmit.json` and all 4 overlay files are byte-for-byte identical, and all 5 patch/overlay SRI digests in `source.json` verify correctly. `ci/cross_toolchain.py` and its tests correctly extend `VERIFIED_SONIC_CROSS_VERSIONS` and the Bookworm `published_distribution` allowlist for `0.0.47`, and both module-level `Validate module` jobs (amd64/arm64) pass.

The only red check (`rules_distroless 0.9.4.sonic.27 (arm64) / Validate module`) is an unrelated runner HTTP proxy timeout that also fails identically on `main` — not a defect in this PR. Please rebase onto #72 (native ARM64 runners) and get a green aggregate run before merging.

Optional non-blocking nits:
- `modules/sonic-build-infra/0.0.47-.../PATCHES.md:3`: "Their changed lines are unchanged" is slightly imprecise since patch 0001 updates the version string (0002-0005 are unchanged).
- `modules/sonic-build-infra/0.0.47-.../presubmit.json:115-116`: if sonic-build-infra#42 added a dedicated `requires_file` test target, consider listing it explicitly.

Static source review only (no local Bazel build/test executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/213

Reviewed target: https://github.com/sonic-net/sonic-bazel-registry/pull/73 at `47c3c5a6d857f4416929c57fa371f1fde1b98343`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/213


## Draft: Comment (no approval)

Reviewed at `47c3c5a6d857f4416929c57fa371f1fde1b98343`. No blocking defects found — the `0.0.47` registration is a clean, verified drift-free bump from `0.0.46` (MODULE.bazel version-only diff, identical presubmit/overlay, verified patch/overlay SRI digests), and the `ci/cross_toolchain.py` + test wiring for the new version looks correct on both Trixie and Bookworm paths.

Minor non-blocking suggestions:
- Tighten the `PATCHES.md` wording about "unchanged" lines (patch 0001 does change the version string).
- Consider whether `presubmit.json` should list a dedicated test target for the new `site_packages` `requires_file` attribute.

Note the aggregate CI failure (`rules_distroless` ARM64) is a pre-existing runner proxy issue unrelated to this diff, also failing on `main`; a green rerun after #72 lands would be good before merge.

Static source review only. Full report: https://github.com/yxieca/sonic-review-reports/pull/213

Reviewed target: https://github.com/sonic-net/sonic-bazel-registry/pull/73 at `47c3c5a6d857f4416929c57fa371f1fde1b98343`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/213

