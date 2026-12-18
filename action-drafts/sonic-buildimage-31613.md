## Revision freshness warning — 2026-12-18 UTC

<!-- monitor183-stale-rebase-20261218-0930 -->
Target: https://github.com/sonic-net/sonic-buildimage/pull/31613 · Report: https://github.com/yxieca/sonic-review-reports/pull/183

**Needs Report Update / Coverage Incomplete. Target action drafts are inactive.** The target changed from previously observed HEAD `a7c5dae9b639dbab083900ed806b600f3999a09d` to HEAD `752fae6b856faba07a7a5b14491be6d39355a109` / BASE `ece472e4d25947c7c0e084f7909d65ec0a6e60a7`. Earlier findings, conclusions and validation below apply only to their recorded revisions, not automatically to this new head. This freshness warning is not a new source assessment or an assertion that historical findings remain unfixed. Original coverage, independent review evidence, decisions and discussion history are preserved. No target feedback or CI retry has been performed by this monitor.

<details><summary>Historical inactive drafts — do not submit</summary>

# Action Drafts: sonic-net/sonic-buildimage#31613

- **Target PR:** https://github.com/sonic-net/sonic-buildimage/pull/31613
- **Reviewed HEAD:** `a7c5dae9b639dbab083900ed806b600f3999a09d`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/183
- **Action page:** https://yxieca.github.io/sonic-review-reports/sonic-buildimage-31613.html

## Request changes (`#request_changes`)

```markdown
Reviewed at `a7c5dae9b639dbab083900ed806b600f3999a09d` (commit 6 stacked on #31600). The direction of sourcing configured-VS-host Python archives from `files/host-python/requirements_lock.txt` is clean, and `vs_configured_host.py` already fingerprints `files/host-python` and `vs_host_pypi.py` in its cache key. Requesting changes for two blocking issues:

1. **`tools/bazel/ci/vs_host_pypi.py:34-46, 63-68` — `rank()` does not bound Python version for `abi3` wheels or glibc floor for `manylinux` wheels:** `if abi == "abi3" and linux: return 1` accepts any `cp3X-abi3` wheel (including `cp314-abi3` from the `--universal --python-version=3.13` lock), and `re.search(r"manylinux.*x86_64", platform)` accepts any `manylinux_X_Y` glibc floor above Trixie's glibc 2.41. Because ties are broken lexicographically (`"cp314" < "cp36"`) and only the single highest-ranked file is staged into the offline `--no-index` wheelhouse, an incompatible hash-authorized wheel can displace a compatible wheel/sdist and break `pip install` or runtime import. Please bound `abi3` tags to `cp3(\\d+)` with minor `<= 13` and bound `manylinux` tags per dot-separated platform token to glibc `<= 2.41`.
2. **`tools/bazel/tests/vs_configured_host_cache_test.py:16, 74-83` — unit test coverage removed without replacement:** Deleting `test_offline_wheelhouse_includes_pyangbind_transient_dependency` leaves `rank()`, `locked_archive()`, and `archives()` completely untested offline. Please add mocked-`open_https` unit tests covering wheel/sdist ranking (`cp313` vs `cp313t`, `cp36-abi3` vs `cp314-abi3`, `manylinux` glibc bounds, `musllinux` rejection, sdist fallback), hash allowlisting, missing-entry errors, and `enum34` inclusion.

Non-blocking notes:
- Querying PyPI JSON live at cache-miss time introduces a new build-time metadata dependency outside the configured-host cache key; consider whether a lock-derived manifest is preferable.
- Fail fast if `hashes` is empty in `locked_archive()` before calling PyPI.
- Use `key=lambda item: (rank(item["filename"]), item["filename"])` in `sorted()` and match `manylinux` per dot-separated platform tag.
- Land stacked prerequisite #31600 first and wait for `kvmtest-t2` to finish green.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/183
```

## Comment without verdict (`#comment`)

```markdown
Reviewed at `a7c5dae9b639dbab083900ed806b600f3999a09d` (commit 6 stacked on #31600). Two issues to address before merge:

1. In `tools/bazel/ci/vs_host_pypi.py:34-46`, `rank()` should bound `abi3` wheels to `cp3X` (`X <= 13`) and `manylinux_X_Y` tags to Trixie's glibc (`<= 2.41`) per dot-separated platform token so incompatible `--universal` lock wheels cannot win over compatible wheels/sdists.
2. In `tools/bazel/tests/vs_configured_host_cache_test.py`, removing the only `vs_host_pypi` test leaves the new `rank()`/`locked_archive()`/`archives()` logic untested offline; please add mocked-`open_https` unit tests.

Static source review only (no local build executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/183
```

</details>
