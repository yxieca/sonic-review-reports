# Action Draft — `sonic-net/sonic-linkmgrd#371`

Target: https://github.com/sonic-net/sonic-linkmgrd/pull/371 · Reviewed HEAD: `1e1698dcc9708ad61ce12d0b17d36102962046d8` · Report: https://github.com/yxieca/sonic-review-reports/pull/216

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1/R2; no live registry publication was run. If the target PR has changed since `1e1698dcc9708ad61ce12d0b17d36102962046d8`, re-check before using.

## Option A — Request changes with comments

```
Reviewed at `1e1698dcc9708ad61ce12d0b17d36102962046d8`. The two-phase plan/publish privilege separation, SHA-pinned Actions, upstream push-CI provenance checks, and bounded HTTPS-only archive downloads are well-engineered. Two blocking items remain before merge:

**Blocking:**
- **Shallow (`--depth=1`) clone breaks cross-fork push in `--publish-plan` (R1)** — `.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`: `clone()` always clones `sonic-net/sonic-bazel-registry` `main` with `--depth=1`, and `--publish-plan` pushes the candidate branch to `mssonicbld/sonic-bazel-registry`. When the bot fork lags upstream `main`'s shallow boundary commit (expected because the workflow never syncs the fork's `main`), Git rejects even a brand-new branch push with `shallow update not allowed` (reproduced locally). Please use a full-history clone or unshallow in `--publish-plan` before pushing, and add a regression test covering a push to a lagging fork.
- **`version_patch()` produces corrupt diffs when `MODULE.bazel` lacks a trailing newline (R2)** — `.github/scripts/registry_adapter.py:139-143`: `difflib.unified_diff()` yields unterminated lines without `\ No newline at end of file` markers, so `"".join(...)` concatenates `-` and `+` lines into an invalid patch (`git apply` exits 128: `error: corrupt patch at line 4`, reproduced locally). Because `recipe()` checks patch integrity rather than applicability, a corrupt patch can be committed. Please emit valid no-newline markers (or generate via `git diff`), verify patch applicability, and add a unit test for a `MODULE.bazel` without a trailing newline.

**Optional non-blocking nits:**
- `.github/registry-publishing.md:21` (and line 3): update `amd64, arm64 validation` to `amd64 validation` to match `.github/scripts/registry-modules.json` (`["amd64"]`), and update `Bazel` to `Bazel Linkmgrd`.
- `.github/scripts/publish_registry.py:63-65, 134, 205-207`: align `validate_candidate()`'s `presubmit["architectures"]` check with `recipe()`'s safe `.get()` + type check, guard `previous_filename` against explicit `null`, and avoid embedding the ephemeral temp path in `planner_command` inside the PR body.
- `.github/scripts/registry_test.py:58-91`: consider adding a test validating the checked-in `registry-modules.json` directly.

Static source review plus local unit-test execution (54/54 passing) and local reproduction of R1/R2; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/216
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `1e1698dcc9708ad61ce12d0b17d36102962046d8`. The plan/publish privilege separation and provenance checks look solid. Two questions before approval (comment only, no formal verdict):

1. **Shallow-clone push to the bot fork (`.github/scripts/registry_common.py:82-84`, `.github/scripts/publish_registry.py:223-240, 273-275`):** `--publish-plan` clones `sonic-net/sonic-bazel-registry` with `--depth=1` and pushes to `mssonicbld/sonic-bazel-registry`. If the fork lacks the shallow boundary commit, Git rejects the push with `shallow update not allowed`. Could `--publish-plan` use a full clone or unshallow before pushing, with a regression test?
2. **`version_patch()` on a no-trailing-newline `MODULE.bazel` (`.github/scripts/registry_adapter.py:139-143`):** Joining `difflib.unified_diff()` output directly concatenates unterminated `-`/`+` lines without `\ No newline at end of file`, causing `git apply` to fail with `corrupt patch`. Could `version_patch()` emit valid no-newline markers and verify applicability, with a unit test?

Also minor doc nit: `.github/registry-publishing.md:21` mentions `amd64, arm64 validation`, while `registry-modules.json` configures `["amd64"]`.

Static source review plus local unit-test execution (54/54 passing) and local reproduction; no live registry publication was run.
Full report: https://github.com/yxieca/sonic-review-reports/pull/216
```
