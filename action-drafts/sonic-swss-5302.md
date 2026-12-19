# Action Draft — `sonic-net/sonic-swss#5302`

Target: https://github.com/sonic-net/sonic-swss/pull/5302 · Reviewed HEAD: `7518523d50a6ccd02978065cff27391527b49eb0` · Report: https://github.com/yxieca/sonic-review-reports/pull/TBD

Static source review only; no tests, builds, or live publication were run. This draft reflects coverage up to the reviewed HEAD above; if the PR has since changed, re-check before using it.

## Option A — Request changes with comments

```
Reviewed at `7518523d50a6ccd02978065cff27391527b49eb0`. This is a well-structured two-phase Bazel registry publication workflow (unprivileged `plan` job with read-only `github.token`, privileged `publish` job consuming a pre-validated bundle/plan without executing registry code), SHA-pinned Actions, bounded HTTPS-only archive downloads, and a 39-test unit suite. Two blocking items remain before merge:

**Blocking:**
- **Shallow clone breaks publishing push to the bot fork (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240,273-275`: the publishing phase clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1` and pushes the candidate commit to `mssonicbld/sonic-bazel-registry`. When the fork lags the shallow boundary commit (the normal case, since the fork's `main` is never synced), Git rejects even a brand-new branch creation with `shallow update not allowed` (reproduced locally). Please clone without `--depth=1` in the `--publish-plan` path (or `git fetch --unshallow` before pushing), and add a regression test exercising a shallow clone pushing to a lagging fork.
- **Unchecked `presubmit["architectures"]` access in `validate_candidate()` (R2)** — `.github/scripts/publish_registry.py:198-200`: unlike `registry_adapter.py` (which validates `isinstance(presubmit.get("architectures"), list)`), `validate_candidate()` accesses `presubmit["architectures"]` directly, raising an unhandled `KeyError`/`TypeError` on malformed `presubmit.json` instead of a clean `ValueError`. Please add the same type/key validation here.

**Optional non-blocking nits:**
- `.github/scripts/registry_common.py:94-123`, `.github/scripts/publish_registry.py:290-292`: consider also retrying/catching mid-stream `IncompleteRead`/`ConnectionResetError` for unhashed new-commit archive downloads.
- `.github/workflows/bazel-registry.yml:76-82`: consider skipping the `plan` job's artifact upload on `workflow_dispatch` dry runs.
- `.github/scripts/registry_test.py:85-92,266-279`: consider using a representative `BUILD.bazel` target (`swss_pkg`, `swss_pkg.debug_symbols`) in the fixture presubmit instead of the generic `@sonic-swss//:common`.
- `.github/registry-publishing.md:3`: consider clarifying that 6-hour reconciliation retries only the latest successful upstream push, not a queue of every deferred commit.

Full report: https://github.com/yxieca/sonic-review-reports/pull/TBD
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `7518523d50a6ccd02978065cff27391527b49eb0`. The plan/publish privilege split and provenance checks look solid. Two questions before approval:

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240,273-275`):** The publishing clone uses `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If that fork lags the shallow boundary commit, could this fail with `shallow update not allowed`? Could the publishing clone avoid `--depth=1` or unshallow before pushing?
2. **`presubmit["architectures"]` validation (`.github/scripts/publish_registry.py:198-200`):** Could this mirror `registry_adapter.py`'s `isinstance(presubmit.get("architectures"), list)` check to avoid an unhandled `KeyError`/`TypeError` on malformed `presubmit.json`?

Static source review only; no tests, builds, or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/TBD
```
