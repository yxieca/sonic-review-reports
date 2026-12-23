# Reader drafts — sonic-bazel-registry73

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d` · https://github.com/yxieca/sonic-review-reports/pull/213

## approve

```text
Source review is favorable at the recorded revision. The registry version/archive switch to upstream f30ce44b adds external-runtime-lock validation; owned-input versus external modes, target markers, source/third-party ownership and mandatory installation validation are consistent under the reviewed source contracts. Original full coverage and independent changed-scope coverage are combined. Nonblocking follow-ups: clarify PATCHES.md wording about unchanged changed-lines for the version-stamping patch, and consider adding the new runtime_lock/inherited_runtime regression targets to the unchanged presubmit.json list. These are not new approval conditions. Current plan, architecture-runner and cross-compiler/fixture checks pass, but module validation remains non-green with author-reported missing arm64 runner tools after earlier disk errors cleared; this source approval does not certify CI, native/architecture behavior or authorize a merge. Static review and artifact-integrity verification only; no tests/builds executed.

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d`, base `cd43608b3a8ddd2953fea39746299077aed66f1d`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/213
```

## comment

```text
Comment only, without an approval verdict: the registry switch to upstream f30ce44b and its external-runtime-lock implementation are source-favorable under the retained full review plus independently reviewed changed scope. Owned/external input modes, target markers and source/third-party ownership checks are consistent. Nonblocking notes remain in PATCHES.md version-patch wording and the unchanged presubmit.json coverage list for new runtime_lock/inherited_runtime behavior. Current module CI remains non-green with author-reported missing arm64 runner tools after earlier disk errors cleared, despite passing plan, architecture-runner and cross-compiler/fixture checks; source consistency and correct archive/patch/overlay integrity do not establish native or architecture runtime success. No tests/builds or CI retries were performed.

Reviewed HEAD `cf1c8d877c5901c193a8d94362bf06a6d66bb57d`, base `cd43608b3a8ddd2953fea39746299077aed66f1d`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/213
```

