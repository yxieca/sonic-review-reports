# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-gnmi/pull/962
Reviewed HEAD: `abd09078af909af968e147d71089c550962de994`
Report: https://github.com/yxieca/sonic-review-reports/pull/152
Updated: 2026-12-16

## Approve (`#approve`)

```markdown
Reviewed at `abd09078` (static source review; 18/18 CI checks green).

LGTM — clean, minimal fix that handles both legacy `pyang-*.data/scripts/pyang` wheels and newer `pyang.scripts.pyang_tool:run` entry points without changing dependency pins or public targets, and adds an isolated Bazel regression test (`pyang_cli_test`).

Two minor non-blocking nits (no change required to merge):
- `tools/bazel/BUILD.bazel:20`: `grep` is invoked via `PATH` unlike the toolchained `$(BSDTAR_BIN)`; fine on current builders, optional follow-up to match the tar listing with a POSIX shell builtin for stricter hermeticity on minimal remote executors.
- `tools/bazel/check_pyang_cli.py:30,33-34`: `test_rejects_invalid_type` asserts exact pyang stderr wording (`'type "missing" not found'`) and `__main__` pops `sys.argv[1]` before `unittest.main()`; works cleanly for the current Bazel `py_test` invocation.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/152
```

## Comment as questions without a verdict (`#questions`)

```markdown
Reviewed at `abd09078` (static source review; 18/18 CI checks green). No blocking issues found — one minor question:

1. `tools/bazel/BUILD.bazel:20`: Is `grep` guaranteed on all Bazel executors here, or is it worth matching `$(BSDTAR_BIN) -tf` output with a POSIX shell builtin to keep the genrule strictly hermetic?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/152
```
