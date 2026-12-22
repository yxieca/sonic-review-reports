# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** The target advanced from reviewed `2af2e7ba8a4dba0232f50eb51aac27916d07ca2d` to `b2ccc77ba8911a3b2638228b7f6dc41a22a527f4`. Current changed-scope coverage has not been verified. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

## Draft: Approve with comment

Reviewed at `2af2e7ba8a4dba0232f50eb51aac27916d07ca2d` (rebased onto `master` `13bee6a032f1`; H7 in the Python dependency-lock series, stacked on `#31613`). Across all 20 PR-touched files, the rebase from `34f2cc618900` changes only a 6-line comment in `src/sonic-build-hooks/scripts/buildinfo_base.sh:454-459` (zero executable diff). Removing the 6 `python3-*` Debian packages that duplicated pip-owned lock entries (`cffi`, `paramiko`, `scp`, `requests`, `click`, `lxml`) while retaining `python3-cryptography` for system FIPS OpenSSL and armhf-only `lxml`/`cffi`/`nacl` remains clean and well-reasoned. Static review found no blocking defects in H7.

Items worth addressing before or shortly after merge:

1. **Verify `python3-bcrypt` still installs after dropping `python3-paramiko`**: `requirements_lock.txt` shows `bcrypt` as a dependency of `paramiko` (not `cryptography`, as the commit message states). Please confirm in the built host image that another Debian package still pulls it in; if not, `provided.txt`/`renovate.json`'s `ignoreDeps` for `bcrypt` should be dropped since pip would then own it.
2. **`renovate.json`'s new `files/host-python/**` disable rule has a stale description**: this PR's stacked commit makes `vs_host_pypi.py` read the host lock, contradicting the rule's stated reason ("Bazel's VS image does not read the host Python lock yet"). Consider updating the description or narrowing the rule's scope to only the generated artifacts so hand-curated `requirements.in` pins keep getting normal Renovate updates.

Non-blocking: `scripts/host_python_requires.py:45`'s `roots` regex lacks `re.DOTALL` (fragile to reformatting); optionally guard `ignoreDeps` vs `PROVIDED_DEBS` in `host_python_provided_test.py`.

Static source review only (original independent 3-role coverage reused after bounded rebase SME cross-check; no Debian chroot build or image build executed). This PR is stacked on `#31613` (which has an open conditional blocker tracked separately in Report #183) -- merge order and required CI remain separate readiness gates. Full report: https://github.com/yxieca/sonic-review-reports/pull/194


## Draft: Comment (no approval)

Reviewed at `2af2e7ba8a4dba0232f50eb51aac27916d07ca2d` (rebased onto `master` `13bee6a032f1`). Across all 20 PR-touched files, the rebase from `34f2cc618900` changes only a 6-line comment in `src/sonic-build-hooks/scripts/buildinfo_base.sh:454-459`. No blocking defects found in the H7 changes -- Debian/pip package ownership transition, FIPS `cryptography` handling, and cache-key coverage look correct (note stacked prerequisite `#31613` is tracked separately).

Items worth a reply:
1. Please confirm whether `python3-bcrypt` is still installed by Debian after dropping `python3-paramiko` (the lock shows `bcrypt` depending on `paramiko`, not `cryptography`).
2. `renovate.json`'s new `files/host-python/**` disable rule's description is contradicted by the stacked `vs_host_pypi.py` change -- worth clarifying or narrowing its scope.

Static source review only (original 3-role coverage reused after bounded rebase SME cross-check). Full report: https://github.com/yxieca/sonic-review-reports/pull/194


<details><summary>Historical inactive drafts — do not submit</summary>

## Revision freshness warning — 2026-12-20 UTC

<!-- project61-stale-rebase-20261220-1130-r194 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31615 · Report: https://github.com/yxieca/sonic-review-reports/pull/194

**Needs Report Update. Target action drafts are inactive.** The target changed from previously reviewed HEAD `34f2cc6189007ee4d635580968ca9ecc4e6a016a` (BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`) to HEAD `2af2e7ba8a4dba0232f50eb51aac27916d07ca2d` / BASE `13bee6a032f1be1d688a920a2ef101776255bed7`. Earlier findings, conclusions, and drafts below apply only to their recorded revisions, not automatically to this new head. Original coverage, independent review evidence, and discussion history are preserved while changed-scope reconciliation completes. No target feedback, approval, merge, or CI retry has been performed.

<details><summary>Historical inactive drafts — do not submit</summary>

## Draft: Approve with comment

Reviewed at `34f2cc6189007ee4d635580968ca9ecc4e6a016a` (H7 in the Python dependency-lock series, stacked on H8 `#31613`). Removing the 6 `python3-*` Debian packages that duplicated pip-owned lock entries (`cffi`, `paramiko`, `scp`, `requests`, `click`, `lxml`) while correctly retaining `python3-cryptography` for the system FIPS OpenSSL and armhf-only `lxml`/`cffi`/`nacl` is clean and well-reasoned. Static review found no blocking defects.

A few items worth addressing before or shortly after merge:

1. **Verify `python3-bcrypt` still installs after dropping `python3-paramiko`**: `requirements_lock.txt` shows `bcrypt` as a dependency of `paramiko` (not `cryptography`, as the commit message states). Please confirm in the built host image that another Debian package still pulls it in; if not, `provided.txt`/`renovate.json`'s `ignoreDeps` for `bcrypt` should be dropped since pip would then own it.
2. **`renovate.json`'s new `files/host-python/**` disable rule has a stale description**: this PR's own commit `752fae6b` makes `vs_host_pypi.py` read the host lock, contradicting the rule's stated reason ("Bazel's VS image does not read the host Python lock yet"). Consider updating the description or narrowing the rule's scope to only the generated artifacts so hand-curated `requirements.in` pins keep getting normal Renovate updates.

Non-blocking: `scripts/host_python_requires.py:45`'s `roots` regex lacks `re.DOTALL` (fragile to reformatting); an unused `local para` in `buildinfo_base.sh`.

Static source review only (no Debian chroot build or image build executed). This PR is stacked on `#31613` -- merge order matters. Full report: https://github.com/yxieca/sonic-review-reports/pull/194

## Draft: Comment (no approval)

Reviewed at `34f2cc6189007ee4d635580968ca9ecc4e6a016a`. No blocking defects found in the H7 changes or the stacked `#31613` base -- Debian/pip package ownership transition, FIPS `cryptography` handling, and cache-key coverage all look correct.

Items worth a reply:
1. Please confirm whether `python3-bcrypt` is still installed by Debian after dropping `python3-paramiko` (the lock shows `bcrypt` depending on `paramiko`, not `cryptography`).
2. `renovate.json`'s new `files/host-python/**` disable rule's description is already contradicted by this PR's own `vs_host_pypi.py` change -- worth clarifying or narrowing its scope.

Static source review only. Full report: https://github.com/yxieca/sonic-review-reports/pull/194

</details>

</details>
