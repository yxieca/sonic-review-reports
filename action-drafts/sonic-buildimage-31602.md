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
