> Current author/CI evidence (2026-12-23 19:34 UTC): The author reports that attempt7 cleared all earlier failures, including the previously discussed missing-tool cases. The only remaining reported modules are arm64 p4lang-pi and sonic-swss-common, both cancelled at the three-hour job limit on the same runner. The author compares these with seven- and twenty-minute runs on2026-12-17, suspects a stuck runner and says failed jobs were rerun. These are attributed author observations and a runner diagnosis, not independently reproduced results or an established source defect. Live module-check snapshot: 2 in progress, 122 success. Plan module validation, both architecture runner tests, ARM cross-compiler/runtime fixture, DCO and EasyCLA pass. This does not establish full module/aggregate CI clearance. Earlier disk, gdb/readelf and pkg-config symptoms remain historical rather than current confirmed failures. The source-favorable recommendation, nonblocking N1/N2, original full independent panel, changed-scope evidence and dissent remain unchanged. A source decision is still pending; CI readiness is a separate gate. No source review, native test/build, CI retry, runner intervention or target feedback was executed for this update. [Discussion](https://github.com/sonic-net/sonic-bazel-registry/pull/73#issuecomment-8004452069).

# Reader drafts — sonic-bazel-registry73

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d` · https://github.com/yxieca/sonic-review-reports/pull/213

## approve

```text
Source review is favorable at the recorded revision. The registry version/archive switch to upstream f30ce44b adds external-runtime-lock validation; owned-input versus external modes, target markers, source/third-party ownership and mandatory installation validation are consistent under the reviewed source contracts. Original full coverage and independent changed-scope coverage are combined. Nonblocking follow-ups: clarify PATCHES.md wording about unchanged changed-lines for the version-stamping patch, and consider adding the new runtime_lock/inherited_runtime regression targets to the unchanged presubmit.json list. These are not new approval conditions. Current plan, architecture-runner and cross-compiler/fixture checks pass, but the author reports attempt7 cleared prior failures; arm64 p4lang-pi and sonic-swss-common timed out on one runner and author retries are reported; full module/aggregate CI clearance remains unestablished; this source approval does not certify CI, native/architecture behavior or authorize a merge. Static review and artifact-integrity verification only; no tests/builds executed.

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d`, base `cd43608b3a8ddd2953fea39746299077aed66f1d`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/213
```

## comment

```text
Comment only, without an approval verdict: the registry switch to upstream f30ce44b and its external-runtime-lock implementation are source-favorable under the retained full review plus independently reviewed changed scope. Owned/external input modes, target markers and source/third-party ownership checks are consistent. Nonblocking notes remain in PATCHES.md version-patch wording and the unchanged presubmit.json coverage list for new runtime_lock/inherited_runtime behavior. The author reports attempt7 cleared prior failures; arm64 p4lang-pi and sonic-swss-common timed out on one runner and author retries are reported; full module/aggregate CI clearance remains unestablished, despite passing plan, architecture-runner and cross-compiler/fixture checks; source consistency and correct archive/patch/overlay integrity do not establish native or architecture runtime success. No tests/builds or CI retries were performed.

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d`, base `cd43608b3a8ddd2953fea39746299077aed66f1d`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/213
```

