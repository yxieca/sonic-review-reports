# Action Draft — `sonic-net/sonic-dhcpmon#136`

Target: https://github.com/sonic-net/sonic-dhcpmon/pull/136 · Reviewed HEAD: `03f2c0b0d3a6b28b2a5a35326a3a0765d4b7fa12` · Report: https://github.com/yxieca/sonic-review-reports/pull/TBD

Static source review only; no tests, builds, or live publication were run. This draft reflects coverage up to the reviewed HEAD above; if the PR has since changed, re-check before using it.

## Option A — Request changes with comments

```
Reviewed at `03f2c0b0d3a6b28b2a5a35326a3a0765d4b7fa12`. This is a well-structured two-phase Bazel registry publication workflow (unprivileged `plan` job with read-only `github.token`, privileged `publish` job consuming a pre-validated bundle/plan without executing registry code), SHA-pinned Actions, bounded HTTPS-only archive downloads, and a thorough unit test suite. Two blocking items remain before merge:

**Blocking:**
- **Shallow clone breaks publishing push to the bot fork (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240,273-275`: the publishing phase clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1` and pushes the candidate commit to `mssonicbld/sonic-bazel-registry`. When the fork lags the shallow boundary commit (the normal case, since the fork's `main` is never synced), Git rejects even a brand-new branch creation with `shallow update not allowed` (reproduced locally). Please clone without `--depth=1` in the `--publish-plan` path (or `git fetch --unshallow` before pushing), and add a regression test exercising a shallow clone pushing to a lagging fork.
- **Unchecked `presubmit["architectures"]` access in `validate_candidate()` (R2)** — `.github/scripts/publish_registry.py:198-200`: unlike `registry_adapter.py` (which validates `isinstance(presubmit.get("architectures"), list)`), `validate_candidate()` accesses `presubmit["architectures"]` directly, raising an unhandled `KeyError`/`TypeError` on malformed `presubmit.json` instead of a clean `ValueError`. Please add the same type/key validation here.

**Optional non-blocking nits:**
- `.github/scripts/registry_common.py:93-123`, `.github/scripts/publish_registry.py:134,290-291`: consider checking `Content-Length` (when present) and catching `EOFError`/`zlib.error` for unhashed new-commit archive downloads.
- `.github/scripts/registry_test.py:85-92,266-278`: consider using a representative `BUILD.bazel` target (`dhcpmon`, `runtime`, `monitor_metadata`, `util_behavior_test`) in the fixture presubmit instead of the generic `@sonic-dhcpmon//:common`.
- `.github/scripts/registry-modules.json:1-18`: consider documenting which fields are inherited from the reviewed registry release vs explicitly configured here.

Full report: https://github.com/yxieca/sonic-review-reports/pull/TBD
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `03f2c0b0d3a6b28b2a5a35326a3a0765d4b7fa12`. The plan/publish privilege split and provenance checks look solid. Two questions before approval:

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240,273-275`):** The publishing clone uses `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If that fork lags the shallow boundary commit, could this fail with `shallow update not allowed`? Could the publishing clone avoid `--depth=1` or unshallow before pushing?
2. **`presubmit["architectures"]` validation (`.github/scripts/publish_registry.py:198-200`):** Could this mirror `registry_adapter.py`'s `isinstance(presubmit.get("architectures"), list)` check to avoid an unhandled `KeyError`/`TypeError` on malformed `presubmit.json`?

Static source review only; no tests, builds, or live publication were run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/TBD
```
