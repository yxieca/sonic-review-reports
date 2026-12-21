# Action drafts — sonic-build-infra#38

Target: https://github.com/sonic-net/sonic-build-infra/pull/38 · Reviewed HEAD: `d58d5d5c03dd774c9367eb0de15c811e7ef0b233` (BASE `fb1a3bbe27ac`) · Report: https://github.com/yxieca/sonic-review-reports/pull/160

Recheck target freshness and CI status before submitting.

## Option A — Approve with comment

```
Reviewed at `d58d5d5c03dd774c9367eb0de15c811e7ef0b233` (base `master` `fb1a3bbe27ac`).

Commit `d58d5d5c` cleanly addresses the external review feedback: failing early when a lock's markers test `python_full_version` and `python_version` omits a patch release (while honoring `marker_environment["python_full_version"]`), giving targeted errors when a source distribution is also installed from a third-party wheel, renaming `verify_installation`'s `external` flag to `external_lock`, clarifying standalone `check --external-lock` vs `--verify-installation` and exact-match installation in `wheel_layer.md`, and updating the `locked_packages` / `checked_python_runtime` docstrings. Static review found no blocking defects.

Minor non-blocking nits (fine as follow-ups):
- `python/wheel_layer.md:95-98`: Notes that `uv_version` is unused in external mode, but `python_runtime_plan` still marks `uv_version` as `mandatory = True` and rejects an empty value (`python/runtime_lock.bzl:77`, `python/runtime_lock.py:140-141`); worth noting that callers must still supply a non-empty value.
- `python/runtime_lock.py:220-226`: The `python_full_version` check currently does substring matching on `line.partition(";")[2]` (and also runs for owned locks); sharing parsed marker inspection would be slightly cleaner.
- `python/runtime_lock.py:331-338`: A name present only in `source_distributions` (not `expected_sources`) currently hits the "does not select" wording rather than distinguishing inherited/missing-producer cases.

Static source review only (original full 3-role panel at `42a4f09cd88f` preserved + bounded independent SME reconciliation at `d58d5d5c03dd`; no local Bazel or `uv` test execution; CI checks on `d58d5d5c03dd` remain a separate merge gate).
Full report: https://github.com/yxieca/sonic-review-reports/pull/160
```

## Option B — Comment without approval

```
Reviewed at `d58d5d5c03dd774c9367eb0de15c811e7ef0b233` (base `master` `fb1a3bbe27ac`).

Commit `d58d5d5c` addresses all of the review follow-ups cleanly (unpatched `python_version` guard for `python_full_version`-split locks, targeted source-vs-third-party installation errors, `external_lock` rename, exact-match/CLI help documentation, and docstrings) with no blocking defects found in static review.

Minor non-blocking notes:
- `python/wheel_layer.md:95-98`: Worth clarifying that `uv_version` must still be set to a non-empty value on `python_runtime_plan` even though external-lock mode does not use it.
- `python/runtime_lock.py:220-226`: Using parsed marker inspection instead of substring matching on `line.partition(";")[2]` would avoid edge cases; similarly, `python/runtime_lock.py:331-338` could distinguish inherited `source_distributions` from unselected `sources` in the diagnostic message.

Static source review only (original 3-role panel at `42a4f09cd88f` preserved + bounded independent SME reconciliation at `d58d5d5c03dd`).
Full report: https://github.com/yxieca/sonic-review-reports/pull/160
```
