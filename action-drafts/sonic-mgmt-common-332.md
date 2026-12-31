# Action drafts — sonic-mgmt-common#332

Target: https://github.com/sonic-net/sonic-mgmt-common/pull/332

Reviewed HEAD: `5a60c8aa08080aff40a7632085c90900f390940c`. Report: https://github.com/yxieca/sonic-review-reports/pull/217. Recheck freshness before use.

## Option A — Request changes with comments

```
Reviewed at `5a60c8aa08080aff40a7632085c90900f390940c`. The two-phase plan/publish privilege separation, SHA-pinned Actions, upstream push-CI provenance checks, bounded HTTPS-only archive downloads, and alignment with `MODULE.bazel` / `sonic-bazel-registry` (`amd64`, `arm64`) are well-engineered. One distinct blocking item is proposed below; the other current blocker is already in target discussion:

**Blocking:**
- **Shallow (`--depth=1`) clone breaks cross-fork push in `--publish-plan` (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`: `clone()` always clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1`, and `--publish-plan` pushes the candidate branch to `mssonicbld/sonic-bazel-registry`. When the bot fork lags upstream `main`'s shallow boundary commit (expected because the workflow never syncs the fork's `main`), Git rejects even a brand-new branch push with `shallow update not allowed` (reproduced locally). Please use a full-history clone or unshallow in `--publish-plan` before pushing, and add a regression test covering a push to a lagging fork.

**Optional non-blocking nits:**
- `.github/scripts/publish_registry.py:63-65, 134`: guard `previous_filename` against explicit `null`, and avoid embedding an ephemeral temporary path in the public `planner_command`.
- `.github/scripts/registry_adapter.py:162-173, 258-261`: consider verifying no extra files are created in `validate_version_patch()` and normalizing single- vs double-quoted `version` literals in `prepare_release()`.
- `.github/scripts/registry_test.py:58-91`: consider adding a test validating the checked-in `registry-modules.json` directly.

Static source review; earlier coordinator unit tests (54/54 passing) and local reproductions are reused evidence, not newly executed here. No live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/217

R2 remains tracked in the existing discussion (https://github.com/sonic-net/sonic-mgmt-common/pull/332#discussion_r4940687397) and is intentionally not repeated here; this is not acceptance of that unresolved concern.
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `5a60c8aa08080aff40a7632085c90900f390940c`. The plan/publish privilege separation and provenance checks look solid. One distinct question (comment only, no formal verdict):

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`):** `--publish-plan` clones `sonic-net/sonic-bazel-registry` with `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If the fork lacks the shallow boundary commit, Git rejects the push with `shallow update not allowed`. Could `--publish-plan` use a full clone or unshallow before pushing, with a regression test?

Static source review; earlier coordinator unit tests (54/54 passing) and local reproductions are reused evidence, not newly executed here. No live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/217

R2 remains tracked in the existing discussion (https://github.com/sonic-net/sonic-mgmt-common/pull/332#discussion_r4940687397) and is intentionally not repeated here; this is not acceptance of that unresolved concern.
```

