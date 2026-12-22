# Historical drafts — inactive to prevent duplicate feedback

## Current discussion gate — 2026-12-22 UTC

<!-- report222-existing-discussion-dedup-20261221-1630 -->
**Waiting Author Response.** The completed source assessment and its original R1–R3 reasoning are retained below. All three concerns are already raised in existing target discussions; no distinct blocking feedback remains to submit. Do not duplicate those comments or require another reviewer decision merely to repost them. The next substantive action is an author explanation or fix, with merge conflicts a separate readiness gate. No target feedback or formal review was submitted by this workflow.

| Stable ID | Existing discussion | Immutable source anchor | Current action |
|---|---|---|---|
| R1 | [Root lock-policy reconstruction](https://github.com/sonic-net/sonic-build-infra/pull/46#discussion_r4996762290) | [workspace_lock.py:112–126](https://github.com/sonic-net/sonic-build-infra/blob/79c9fbe749aed99ed81bee98b9132af463be1e0f/python/workspace_lock.py#L112-L126) | Await author response/fix; do not repost |
| R2 | [Relative project-root resolution](https://github.com/sonic-net/sonic-build-infra/pull/46#discussion_r4996762297) | [workspace_lock.py:49–64](https://github.com/sonic-net/sonic-build-infra/blob/79c9fbe749aed99ed81bee98b9132af463be1e0f/python/workspace_lock.py#L49-L64) | Await author response/fix; do not repost |
| R3 | [Sibling staging-directory contract](https://github.com/sonic-net/sonic-build-infra/pull/46#discussion_r4996762301) | [workspace_lock.py:129–142](https://github.com/sonic-net/sonic-build-infra/blob/79c9fbe749aed99ed81bee98b9132af463be1e0f/python/workspace_lock.py#L129-L142) | Await explanation/documented contract or correction; original reasoning retained |

N1–N4 remain nonblocking follow-ups, not additional approval conditions or a request to duplicate existing discussion. The named page is a discussion-status page; the earlier submission drafts remain in file history but are inactive to prevent duplicate feedback. Restricted-panel coverage is retained; this workflow correction is not a new source panel or a withdrawal/acceptance of the retained concerns.

# Action drafts — sonic-build-infra#46

Target: https://github.com/sonic-net/sonic-build-infra/pull/46 · Reviewed HEAD: `79c9fbe749aed99ed81bee98b9132af463be1e0f` (BASE `master` `ada427e6a6ed`) · Report: https://github.com/yxieca/sonic-review-reports/pull/222

Recheck target freshness, CI status, and mergeable state before submitting — this head is currently `CONFLICTING` and will need a rebase regardless of these findings.

## Option A — Request changes

```
Reviewed at `79c9fbe749aed99ed81bee98b9132af463be1e0f` (base `master` `ada427e6a6ed`).

Static source review surfaced 3 blocking issues, all confirming the existing inline review comments on this exact commit:

1. `python/workspace_lock.py:112-126` (`_workspace_manifest`): for a manifestless integration root, the reconstructed `pyproject.toml` only carries `[tool.uv.workspace] members`. Root-level `[tool.uv] environments`/constraint settings from the original lock are not reconstructed, so `lock_update --upgrade` can silently move a dependency past a previously-enforced bound, and `lock_check` can spuriously fail right after the documented bootstrap flow.
2. `python/workspace_lock.py:49,61-64`: a relative `--project-root` is never anchored against `BUILD_WORKING_DIRECTORY`, so under `bazel run` (the documented bootstrap invocation in `workspace_lock.md`) it resolves inside the runfiles/execroot tree instead of the caller's actual working directory.
3. `python/workspace_lock.py:129-137` (`_run_staged`): in the common case (root has its own `pyproject.toml`), the `.sonic-uv-*` staging directory is created in the checkout's *parent* directory rather than inside it or in a system temp dir, and relies solely on `TemporaryDirectory.__exit__` for cleanup — a killed run leaves stale symlinked artifacts outside the checkout.

Also: this head's mergeable state is `CONFLICTING`, independent of the above — a rebase will be needed regardless.

Minor non-blocking items (fine as follow-ups once the above are fixed): the `except PermissionError` fallback in `_run_staged` doesn't cover all read-only-filesystem failure modes; staging symlinks also expose dotfiles like `.git`; `workspace_lock.md` could more fully document `lock_check`/`lock_export` semantics and give a working bootstrap example once the `--project-root` fix lands; and a `bazel run`-launcher-level smoke test (not just direct function calls) would catch regressions at the public-target boundary.

Static source review only — full 3-role panel (2 general + separate SME lens), unanimous `REQUEST_CHANGES`, all 3 findings independently grounded against this exact head; no local Bazel/`uv` execution was performed.
Full report: https://github.com/yxieca/sonic-review-reports/pull/222
```

## Option B — Comment only (no formal verdict)

```
Reviewed at `79c9fbe749aed99ed81bee98b9132af463be1e0f` (base `master` `ada427e6a6ed`).

Static source review confirms the 3 issues already raised in the open inline comments on this commit:

- The manifestless integration-root path (`_workspace_manifest`, `python/workspace_lock.py:112-126`) drops root-level `[tool.uv] environments`/constraint settings when reconstructing `pyproject.toml`, risking silent constraint loss on `--upgrade`.
- `--project-root` (`python/workspace_lock.py:49,61-64`) isn't anchored against `BUILD_WORKING_DIRECTORY`, so a relative value resolves against the `bazel run` execroot rather than the caller's working directory — exactly the invocation pattern the docs use.
- The staging directory in `_run_staged` (`python/workspace_lock.py:129-137`) is created beside (not inside) the checkout for the common manifest-backed case, with cleanup relying only on the context manager — a killed run can leave stale artifacts outside the checkout.

This head is also currently `CONFLICTING` and will need a rebase separately from these findings.

Static source review only — full 3-role panel (2 general + separate SME lens), unanimous `REQUEST_CHANGES`; no local Bazel/`uv` execution was performed.
Full report: https://github.com/yxieca/sonic-review-reports/pull/222
```
