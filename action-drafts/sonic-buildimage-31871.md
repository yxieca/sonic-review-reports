# Inactive reader drafts — sonic-buildimage31871

Target: https://github.com/sonic-net/sonic-buildimage/pull/31871 · Report: https://github.com/yxieca/sonic-review-reports/pull/223 · Reviewed HEAD `fe7402dafc7f1ea5226ec50f7823882e5f2ac420`.

Waiting Author Response: the version-bound parsing concern is already in https://github.com/sonic-net/sonic-buildimage/pull/31871#pullrequestreview-6438129986. Do not duplicate existing feedback. Original drafts are retained below as historical text, not current submission authorization.

<details><summary>Historical drafts — inactive</summary>

# Action Draft — `sonic-net/sonic-buildimage#31871`

Target: https://github.com/sonic-net/sonic-buildimage/pull/31871 · Reviewed HEAD: `fe7402dafc7f1ea5226ec50f7823882e5f2ac420` · Report: https://github.com/yxieca/sonic-review-reports/pull/223

Static-only review. If the target PR has changed since `fe7402dafc7f1ea5226ec50f7823882e5f2ac420`, re-check before using.

## Option A — Request changes with comments

```
Reviewed at `fe7402dafc7f1ea5226ec50f7823882e5f2ac420`. This is a well-scoped addition (`tools/bazel/ci/refresh_vs_host_pypi_lock.py`) that automatically refreshes the configured VS host's PyPI lock when host-image Python pins change. The two prior Copilot findings on earlier commits (test coupled to the real checked-in `bitarray` pin; unfiltered `Requires-Python` wheel selection; wrong build-tag tie-break) are confirmed fixed at this head. One new item, independently reproduced against the staged source, remains before merge:

**Blocking:**
1. **`_release()` silently truncates non-numeric version-specifier suffixes (R1)** — `tools/bazel/ci/refresh_vs_host_pypi_lock.py:54-58`: `_release()` parses only the leading `\d+(?:\.\d+)*` numeric run and discards any suffix (e.g. `.post1`, `.dev1`, `rc1`). Independently reproduced: `_release("3.13.5.post1") == (3, 13, 5)`, so `python_supported(">=3.13.5.post1")` on the configured host (`PYTHON_VERSION = (3, 13, 5)`) incorrectly evaluates `True`. A wheel whose `Requires-Python` lower bound is a post/dev/rc-suffixed version genuinely newer than the host's exact release could be silently accepted into `select_archive()`'s ranking ahead of a compatible sdist, written into `vs_host_pypi.lock`, and pass the lock's own post-write validation (which checks pin/digest/URL shape, not interpreter compatibility) — so the script exits 0 and the pipeline's `git checkout --` fail-safe never triggers. Please either switch to a vetted PEP 440 specifier evaluator, or make `_release()` fail loudly on an unhandled suffix form rather than silently truncating, and add a regression test for a `post`/`dev`/`rc`-suffixed Requires-Python bound.

**Non-blocking nits / questions:**
- The "Send Pull Request" step's PR-creation gate checks only `files/build/versions-public` for changes; if the lock is ever refreshed without `versions-public` also changing, the refreshed lock would be left uncommitted with no PR opened. Worth including the lock path in that status check.
- `refresh()`'s `requirement, _, _ = line.split()` raises an unfriendly bare `ValueError` on a malformed lock line; a clearer error message would help CI-log diagnosis.
- Consider a short inline comment documenting the refresh-time trust model (PyPI JSON response trusted at refresh time, re-verified only against itself at install time) for future maintainers.

Static-only review.
Full report: https://github.com/yxieca/sonic-review-reports/pull/223
```

## Option B — Comment as questions (no verdict)

```
Reviewed at `fe7402dafc7f1ea5226ec50f7823882e5f2ac420`. The new `refresh_vs_host_pypi_lock.py` script and its pipeline wiring look well-scoped, and the two prior Copilot findings on earlier commits appear fixed. A couple of questions before approval (comment only, no formal verdict):

1. **`_release()` (`tools/bazel/ci/refresh_vs_host_pypi_lock.py:54-58`) parses only the leading numeric run of a version string and drops any suffix** — e.g. `_release("3.13.5.post1")` returns `(3, 13, 5)`, so a `Requires-Python` lower bound like `>=3.13.5.post1` would be incorrectly treated as satisfied by the host's exact `3.13.5` interpreter. Is this an intentional simplification (e.g. because no currently-pinned package uses such a specifier), or should the evaluator be hardened/replaced with a vetted PEP 440 implementation?
2. Could the "Send Pull Request" step's change-detection also watch `tools/bazel/ci/vs_host_pypi.lock`, in case a future refresh touches the lock without `versions-public` also changing?

Static-only review.
Full report: https://github.com/yxieca/sonic-review-reports/pull/223
```

</details>
