# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `ac03685f76ce2728631d94c2fc1ce8425e8a4161` to `17384a3d6872c1e3caf499782209898419f46b9b`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

## Draft: Request changes with comment

**P2 — migrate the native Bazel VS Python runtime with the shared uploader.** At `ac03685f76ce2728631d94c2fc1ce8425e8a4161` (rebased onto `master` `13bee6a032f1`), `files/image_config/corefile_uploader/core_uploader.py:10-12` unconditionally imports `azure.core.credentials`, `azure.core.exceptions`, and `azure.storage.fileshare`. The native image still installs that script through `tools/bazel/image/vs/host/BUILD.bazel:241-243`, combined with the separate Python runtime in `tools/bazel/image/vs/python/BUILD.bazel:114`. However, `tools/bazel/image/vs/python/BUILD.bazel:114` and its generated requirements/lock/runtime inputs still pin legacy `azure-storage==0.36.0` without `azure-storage-file-share`/`azure-core` (and the pinned native APT package set supplies no alternate Azure SDK). The modern wheels in `tools/bazel/ci/vs_host_pypi.lock` serve the separate configured-host path, not this native runtime.

The native image's uploader therefore lacks providers for its unconditional imports and will fail before upload/retry logic when invoked. Please update the native runtime roots and regenerate the runtime requirements/lock/input metadata with the shared-script migration, or retain an explicitly compatible uploader payload for that image path, and include a focused import/payload regression check. No boot, import, or Azure upload test was run here.

Optional grounded nit (nonblocking): `core_uploader.py:223-240` constructs `ShareClient` inside the retry loop without a context manager or explicit `close()`; consider managing its lifetime explicitly. The existing target thread on `files/build/versions-public` placement is separate and is not duplicated here.

Original independent source coverage is reused after bounded rebase and native-runtime/pinned-APT source cross-checks; exact evidence limits in https://github.com/yxieca/sonic-review-reports/pull/181


## Draft: Comment as questions (no approval)

**Could the native Bazel VS runtime be updated with the shared uploader?** At `ac03685f76ce2728631d94c2fc1ce8425e8a4161` (rebased onto `master` `13bee6a032f1`), `files/image_config/corefile_uploader/core_uploader.py:10-12` unconditionally imports `azure.core.credentials`, `azure.core.exceptions`, and `azure.storage.fileshare`. The native image still installs that script through `tools/bazel/image/vs/host/BUILD.bazel:241-243`, combined with the separate Python runtime in `tools/bazel/image/vs/python/BUILD.bazel:114`, which still pins legacy `azure-storage==0.36.0` without `azure-storage-file-share`/`azure-core` (and the pinned native APT set supplies no alternate Azure SDK). The modern wheels in `tools/bazel/ci/vs_host_pypi.lock` serve the configured-host path, not this native runtime.

Could you update the native runtime roots and regenerate the runtime requirements/lock/input metadata with the shared-script migration, or retain an explicitly compatible uploader payload for that image path, along with a focused import/payload regression check? No boot, import, or Azure upload test was run here.

Optional grounded nit (nonblocking): `core_uploader.py:223-240` constructs `ShareClient` inside the retry loop without a context manager or explicit `close()`. The existing target thread on `files/build/versions-public` placement is separate and is not duplicated here.

Original independent source coverage is reused after bounded rebase and native-runtime/pinned-APT source cross-checks; exact evidence limits in https://github.com/yxieca/sonic-review-reports/pull/181


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-20 UTC

<!-- project61-stale-rebase-20261220-1130-r181 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31602 · Report: https://github.com/yxieca/sonic-review-reports/pull/181

**Needs Report Update. Target action drafts are inactive.** The target changed from previously reviewed HEAD `d2955675a4da00b144783c4a362be90bed3a9da6` (BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`) to HEAD `ac03685f76ce2728631d94c2fc1ce8425e8a4161` / BASE `13bee6a032f1be1d688a920a2ef101776255bed7`. Earlier findings, conclusions, and drafts below apply only to their recorded revisions, not automatically to this new head. Original coverage, independent review evidence, and discussion history are preserved while changed-scope reconciliation completes. No target feedback, approval, merge, or CI retry has been performed.

<details><summary>Historical inactive drafts — do not submit</summary>

## Draft: Request changes with comment

**P2 — migrate the native Bazel VS Python runtime with the shared uploader.** At `d2955675a4da00b144783c4a362be90bed3a9da6`, `files/image_config/corefile_uploader/core_uploader.py:10–12` imports `azure.core.credentials`, `azure.core.exceptions` and `azure.storage.fileshare`. The native image still installs that script through `tools/bazel/image/vs/host/BUILD.bazel:241–243`; `defs.bzl:35–37` combines the static payload with the separate Python runtime selected by `sources.bzl:99`. However, `tools/bazel/image/vs/python/BUILD.bazel:114`, its generated requirements/lock and runtime input metadata still select legacy `azure-storage==0.36.0`, without the modern file-share SDK/azure-core. The exact infrastructure-pinned native APT package set supplies no alternate Azure SDK. The modern wheels in `tools/bazel/ci/vs_host_pypi.lock` serve the separate configured-host path, not this native runtime.

The native image's uploader therefore lacks providers for its new unconditional imports and cannot reach its upload/retry logic. Please update the native runtime roots and regenerate the runtime requirements/lock/input metadata with the shared-script migration, or retain an explicitly compatible uploader payload for that image path. Include a focused import/payload regression check. This is newly discovered in the original migration contribution, not a defect introduced by the rebase. No boot, import or Azure upload test was run here.

Optional grounded nit: `core_uploader.py:223–240` constructs `ShareClient` repeatedly without deterministic close/context-manager cleanup; consider managing its lifetime explicitly. This nit is not an approval condition. The existing target thread about `files/build/versions-public` placement is separate and is not duplicated as a required fix.

Original independent source coverage is reused after bounded rebase and native-runtime/pinned-APT source cross-checks, with exact evidence limits in https://github.com/yxieca/sonic-review-reports/pull/181


## Draft: Comment (no approval)

**Could the native Bazel VS runtime be updated with the shared uploader?** At `d2955675a4da00b144783c4a362be90bed3a9da6`, `files/image_config/corefile_uploader/core_uploader.py:10–12` imports `azure.core.credentials`, `azure.core.exceptions` and `azure.storage.fileshare`. The native image still installs that script through `tools/bazel/image/vs/host/BUILD.bazel:241–243`; `defs.bzl:35–37` combines the static payload with the separate Python runtime selected by `sources.bzl:99`. However, `tools/bazel/image/vs/python/BUILD.bazel:114`, its generated requirements/lock and runtime input metadata still select legacy `azure-storage==0.36.0`, without the modern file-share SDK/azure-core. The exact infrastructure-pinned native APT package set supplies no alternate Azure SDK. The modern wheels in `tools/bazel/ci/vs_host_pypi.lock` serve the separate configured-host path, not this native runtime.

The native image's uploader therefore lacks providers for its new unconditional imports and cannot reach its upload/retry logic. Could you update the native runtime roots and regenerate the runtime requirements/lock/input metadata with the shared-script migration, or retain an explicitly compatible uploader payload for that image path, and include a focused import/payload regression check? This is newly discovered in the original migration contribution, not a defect introduced by the rebase. No boot, import or Azure upload test was run here.

Optional grounded nit: `core_uploader.py:223–240` constructs `ShareClient` repeatedly without deterministic close/context-manager cleanup; consider managing its lifetime explicitly. This nit is not an approval condition. The existing target thread about `files/build/versions-public` placement is separate and is not duplicated as a required fix.

Original independent source coverage is reused after bounded rebase and native-runtime/pinned-APT source cross-checks, with exact evidence limits in https://github.com/yxieca/sonic-review-reports/pull/181


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-18 UTC

<!-- monitor181-stale-rebase-20261218-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31602 · Report: https://github.com/yxieca/sonic-review-reports/pull/181

**Needs Report Update / Coverage Incomplete. Target action drafts are inactive.** The target changed from previously observed HEAD `b29dc56fc783be035577431975d3dc9c3b34c120` to HEAD `d2955675a4da00b144783c4a362be90bed3a9da6` / BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`. Earlier findings, conclusions and validation below apply only to their recorded revisions, not automatically to this new head. This freshness warning is not a new source assessment or an assertion that historical findings remain unfixed. Original coverage, independent review evidence, decisions and discussion history are preserved. No target feedback or CI retry has been performed by this monitor.

<details><summary>Historical inactive drafts — do not submit</summary>

# Action Drafts: sonic-net/sonic-buildimage#31602

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31602
- **Reviewed HEAD:** `b29dc56fc783be035577431975d3dc9c3b34c120`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/181

## Approve with comment (`#approve`)

```markdown
Reviewed at `b29dc56fc783be035577431975d3dc9c3b34c120`. Looks good to merge once stacked prerequisite #31600 lands and the 3 remaining KVM tests finish green.

The unique #31602 commit (`b29dc56fc783`) cleanly migrates `files/image_config/corefile_uploader/core_uploader.py` from end-of-life `azure-storage==0.36.0` (`FileService`) to `azure-storage-file-share==12.27.1` (`ShareClient` + `AzureNamedKeyCredential` + `ResourceExistsError`), swaps `pip3 install azure-storage` to `pip3 install azure-storage-file-share` in `files/build_templates/sonic_debian_extension.j2`, and updates `files/host-python/requirements.in`, `files/host-python/requirements_lock.txt`, and `tools/bazel/ci/vs_host_pypi.lock` with verbatim wheel SHA-256 parity. All multi-arch platform builds, `Python locks match their sources`, and 10 Elastictest KVM suites passed on this head.

Minor non-blocking notes (not blocking merge):
1. `files/host-python/requirements.in:5-6` keeps `python-dateutil`, which `requirements_lock.txt` applies as a pip constraint (`-c`) rather than an install list. Please confirm the Nexthop platform wheel declares `python-dateutil` in its `Requires-Dist` (or installs `python3-dateutil` via apt); if so, placing it under the `# Host wheels' Requires-Dist that requires.in lacks:` section keeps `requirements.in` consistent with its header.
2. Wrapping `ShareClient(...)` in a `with ShareClient(...) as share:` context manager in `files/image_config/corefile_uploader/core_uploader.py:225-240` would ensure deterministic session cleanup on success/retry.
3. Land stacked prerequisite #31600 first (regenerating the lock if #31601 lands earlier) and wait for the 3 in-progress KVM Elastictest jobs (`kvmtest-t2`, `kvmtest-t0-sonic`, `kvmtest-multi-asic-t1`) to pass.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/181
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `b29dc56fc783be035577431975d3dc9c3b34c120`. No blocking defects found in the #31602 `azure-storage-file-share` migration.

The 5-file stacked commit preserves Azure Files account-key configuration (`/etc/sonic/core_analyzer.rc.json`), directory creation with `ResourceExistsError` handling, streamed binary upload, and exact SHA-256 lock parity across `files/host-python/requirements_lock.txt` and `tools/bazel/ci/vs_host_pypi.lock`.

Three non-blocking notes:
1. Confirm `python-dateutil` installation provenance for the Nexthop platform API (`files/host-python/requirements.in:5-6`), since the host lock is used as a pip constraints file (`-c`) rather than an install list.
2. Consider wrapping `ShareClient(...)` in a `with` context manager in `files/image_config/corefile_uploader/core_uploader.py:225-240` for deterministic cleanup.
3. Land stacked prerequisite #31600 first (regenerating the lock if #31601 lands earlier) and wait for the 3 in-progress KVM Elastictest jobs to finish green.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/181
```

</details>

</details>

</details>

</details>
