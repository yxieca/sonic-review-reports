# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `470f54a7d43665a97a699390b66873dc3d93457f` to `d3d899bd3a867058411ca39e636b49415b9da170`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

## Draft: Comment (no approval)

Static source review at `470f54a7d43665a97a699390b66873dc3d93457f` (rebased onto `master` `13bee6a032f1`) remains favorable for the host-lock consumer/retry contribution. Across all 16 PR-touched files, the rebase from `ddab3211cfb4` changes only a 6-line comment in `src/sonic-build-hooks/scripts/buildinfo_base.sh:454-459` (adapting to master's landed `BackendUnavailable` check; zero executable diff). Original independent 3-role static coverage was reused after a bounded independent rebase SME cross-check and coordinator grounding; no new native build, lock regeneration, multi-architecture/FIPS, or runtime validation was run. Version-constraint enforcement is not archive-hash enforcement. Prerequisite #31598 and downstream ownership protections (#31615) remain separate readiness gates; current CI is not certified by historical snapshots.

Optional, nonblocking follow-ups:
- `src/sonic-build-hooks/scripts/buildinfo_base.sh:429-468`: document that retry changes affect the shared hook and that isolated retries need available build backends; do not describe all Docker/slave paths as unchanged.
- Hook `358-382`: document intentional locked constraints with Python version control disabled unless the hook is skipped.
- `scripts/python_lock_pins.py:29-45`: make marker defaults independent of the executing interpreter and document the target micro-version assumption; current inputs are not shown to fail.
- `scripts/prepare_debian_image_buildinfo.sh:28-35` and hook helper paths: consider temp-file-and-move output and quoting to preserve failure diagnostics.
- Stubbed-pip installer tests do not establish resolver, backend, or Debian-owned package compatibility; targeted regression evidence is useful before downstream activation.

Report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/176


## Draft: Approve with comment

Source acceptance for the reviewed preparatory integration/retry scope only; not downstream release qualification.

Static source review at `470f54a7d43665a97a699390b66873dc3d93457f` (rebased onto `master` `13bee6a032f1`) remains favorable for the host-lock consumer/retry contribution. Across all 16 PR-touched files, the rebase from `ddab3211cfb4` changes only a 6-line comment in `src/sonic-build-hooks/scripts/buildinfo_base.sh:454-459` (adapting to master's landed `BackendUnavailable` check; zero executable diff). Original independent 3-role static coverage was reused after a bounded independent rebase SME cross-check and coordinator grounding; no new native build, lock regeneration, multi-architecture/FIPS, or runtime validation was run. Version-constraint enforcement is not archive-hash enforcement. Prerequisite #31598 and downstream ownership protections (#31615) remain separate readiness gates; current CI is not certified by historical snapshots.

Optional, nonblocking follow-ups:
- `src/sonic-build-hooks/scripts/buildinfo_base.sh:429-468`: document that retry changes affect the shared hook and that isolated retries need available build backends; do not describe all Docker/slave paths as unchanged.
- Hook `358-382`: document intentional locked constraints with Python version control disabled unless the hook is skipped.
- `scripts/python_lock_pins.py:29-45`: make marker defaults independent of the executing interpreter and document the target micro-version assumption; current inputs are not shown to fail.
- `scripts/prepare_debian_image_buildinfo.sh:28-35` and hook helper paths: consider temp-file-and-move output and quoting to preserve failure diagnostics.
- Stubbed-pip installer tests do not establish resolver, backend, or Debian-owned package compatibility; targeted regression evidence is useful before downstream activation.

Report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/176


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-20 UTC

<!-- project61-stale-rebase-20261220-1130-r176 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31600 · Report: https://github.com/yxieca/sonic-review-reports/pull/176

**Needs Report Update. Target action drafts are inactive.** The target changed from previously reviewed HEAD `ddab3211cfb4196cc28825539e81f01a29623346` (BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`) to HEAD `470f54a7d43665a97a699390b66873dc3d93457f` / BASE `13bee6a032f1be1d688a920a2ef101776255bed7`. Earlier findings, conclusions, and drafts below apply only to their recorded revisions, not automatically to this new head. Original coverage, independent review evidence, and discussion history are preserved while changed-scope reconciliation completes. No target feedback, approval, merge, or CI retry has been performed.

<details><summary>Historical inactive drafts — do not submit</summary>

## Draft: Comment (no approval)

Static source review at `ddab3211cfb4196cc28825539e81f01a29623346` remains favorable for the host-lock consumer/retry contribution. Original independent source coverage was reused after a bounded rebase SME and direct source/integration comparison; no new native build, lock regeneration, multi-architecture/FIPS or runtime validation was run. Version-constraint enforcement is not archive-hash enforcement. Prerequisite #31598 and downstream ownership protections remain separate readiness gates; current CI is not certified by historical snapshots.

Optional, nonblocking follow-ups:
- `src/sonic-build-hooks/scripts/buildinfo_base.sh:429–468`: document that retry changes affect the shared hook and that isolated retries need available build backends; do not describe all Docker/slave paths as unchanged.
- Hook `358–382`: document intentional locked constraints with Python version control disabled unless the hook is skipped.
- `scripts/python_lock_pins.py:29–45`: make marker defaults independent of the executing interpreter and document the target micro-version assumption; current inputs are not shown to fail.
- `scripts/prepare_debian_image_buildinfo.sh:28–35` and hook helper paths: consider temp-file-and-move output and quoting to preserve failure diagnostics.
- Stubbed-pip installer tests do not establish resolver, backend or Debian-owned package compatibility; targeted regression evidence is useful before downstream activation.

Report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/176


## Draft: Approve with comment

Source acceptance for the reviewed preparatory integration/retry scope only; not downstream release qualification.

Static source review at `ddab3211cfb4196cc28825539e81f01a29623346` remains favorable for the host-lock consumer/retry contribution. Original independent source coverage was reused after a bounded rebase SME and direct source/integration comparison; no new native build, lock regeneration, multi-architecture/FIPS or runtime validation was run. Version-constraint enforcement is not archive-hash enforcement. Prerequisite #31598 and downstream ownership protections remain separate readiness gates; current CI is not certified by historical snapshots.

Optional, nonblocking follow-ups:
- `src/sonic-build-hooks/scripts/buildinfo_base.sh:429–468`: document that retry changes affect the shared hook and that isolated retries need available build backends; do not describe all Docker/slave paths as unchanged.
- Hook `358–382`: document intentional locked constraints with Python version control disabled unless the hook is skipped.
- `scripts/python_lock_pins.py:29–45`: make marker defaults independent of the executing interpreter and document the target micro-version assumption; current inputs are not shown to fail.
- `scripts/prepare_debian_image_buildinfo.sh:28–35` and hook helper paths: consider temp-file-and-move output and quoting to preserve failure diagnostics.
- Stubbed-pip installer tests do not establish resolver, backend or Debian-owned package compatibility; targeted regression evidence is useful before downstream activation.

Report and evidence limits: https://github.com/yxieca/sonic-review-reports/pull/176


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-18 UTC

<!-- monitor176-stale-rebase-20261218-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31600 · Report: https://github.com/yxieca/sonic-review-reports/pull/176

**Needs Report Update / Coverage Incomplete. Target action drafts are inactive.** The target changed from previously observed HEAD `824aaba49ff76c5f97828ddd2be725d605be8c3d` to HEAD `ddab3211cfb4196cc28825539e81f01a29623346` / BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`. Earlier findings, conclusions and validation below apply only to their recorded revisions, not automatically to this new head. This freshness warning is not a new source assessment or an assertion that historical findings remain unfixed. Original coverage, independent review evidence, decisions and discussion history are preserved. No target feedback or CI retry has been performed by this monitor.

<details><summary>Historical inactive drafts — do not submit</summary>

# Action Drafts: sonic-net/sonic-buildimage#31600

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31600
- **Reviewed HEAD:** `824aaba49ff76c5f97828ddd2be725d605be8c3d`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/176

## Approve with comment (`#approve`)

```markdown
Reviewed at `824aaba49ff76c5f97828ddd2be725d605be8c3d`. Looks good to merge once stacked prerequisite #31598 lands and KVM CI finishes.

The stacked #31600 commits cleanly wire `files/host-python/requirements_lock.txt` into the host rootfs build info (`scripts/prepare_debian_image_buildinfo.sh` -> `scripts/python_lock_pins.py`), enforce non-releasable locked pins in `src/sonic-build-hooks/scripts/buildinfo_base.sh`, drop the five now-redundant inline pins in `files/build_templates/sonic_debian_extension.j2`, update Make/Bazel cache keys and `tools/bazel/ci/vs_host_pypi.lock` (`bitarray==2.8.5`), and reorder the non-isolated source-build retry ahead of pin release (`BackendUnavailable|has inconsistent version`).

A few minor non-blocking notes/questions (not blocking merge):
1. `src/sonic-build-hooks/scripts/buildinfo_base.sh:451-468`: While locked pins are host-scoped by the presence of `locked-versions-py3`, the reordered/expanded isolated-build retry is in the shared `run_pip_command` path (affecting Docker/slave builds too). Worth clarifying the PR description ("Docker and slave builds are unchanged") and documenting the validated pip version / offline-build boundary.
2. `src/sonic-build-hooks/scripts/buildinfo_base.sh:358-368`: Applying `-c "$locked_file"` even when `ENABLE_VERSION_CONTROL_PY != "y"` matches the PR intent, though an inline comment noting this intentional change to version-control-off semantics would help future maintainers.
3. `scripts/python_lock_pins.py:29-36`: Adding `"implementation_version": version + ".0"` to `environment` would avoid inheriting the build host's Python `implementation_version` during marker evaluation; adding a small unit test for marker filtering and malformed-line rejection is a nice follow-up.

Static source review only (no local build executed; all 9 Azure platform/arch builds passed on this head). Full report: https://github.com/yxieca/sonic-review-reports/pull/176
```

## Comment without approval (`#comment`)

```markdown
Reviewed at `824aaba49ff76c5f97828ddd2be725d605be8c3d`. No blocking defects found in the stacked #31600 changes.

A few non-blocking questions/nits:
1. `src/sonic-build-hooks/scripts/buildinfo_base.sh:451-468`: Because the reordered isolated-build retry (`BackendUnavailable|has inconsistent version`) is not gated on `locked_file`, it applies to Docker/slave pip installs as well as host builds. Could we clarify that in the PR description and note the offline/no-index boundary for isolated retries?
2. `src/sonic-build-hooks/scripts/buildinfo_base.sh:358-368`: Applying `-c "$locked_file"` when `ENABLE_VERSION_CONTROL_PY != "y"` is intentional per the PR description; a brief inline comment would prevent future refactors from reverting it to pass-through.
3. `scripts/python_lock_pins.py:29-36` & `scripts/prepare_debian_image_buildinfo.sh:31-34`: Adding `"implementation_version": version + ".0"` makes marker evaluation fully host-independent, and writing to a temp file before moving to `locked-versions-py3` avoids leaving a 0-byte file on error.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/176
```

</details>

</details>

</details>

</details>
