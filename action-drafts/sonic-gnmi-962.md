# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-gnmi/pull/962
Reviewed HEAD: `abd09078af909af968e147d71089c550962de994`
Report: https://github.com/yxieca/sonic-review-reports/pull/152
Updated: 2026-12-15

## Approve (`#approve`)

```markdown
Reviewed at `abd09078` (static source review; CI green).

LGTM — clean, minimal fix that handles both legacy `pyang-*.data/scripts/pyang` wheels and newer `pyang.scripts.pyang_tool:run` entry points without altering pins or public targets, and adds a well-isolated Bazel regression test (`pyang_cli_test`).

Two minor non-blocking nits (no change required to merge):
- `tools/bazel/BUILD.bazel:20`: `grep` is invoked via `PATH` unlike the toolchained `$(BSDTAR_BIN)`; fine on current builders, optional follow-up to match the tar listing with a POSIX shell builtin for stricter hermeticity.
- `tools/bazel/check_pyang_cli.py:15-18,31`: `run_pyang` inherits `os.environ` (unlike `generate_yang.py` which strips `RUNFILES_*`/`PYTHONPATH`) and asserts the exact diagnostic string `'type "missing" not found'`.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/152
```

## Comment as questions without a verdict (`#questions`)

```markdown
Reviewed at `abd09078` (static source review; CI green). No blocking issues found — two minor questions:

1. `tools/bazel/BUILD.bazel:20`: Is `grep` guaranteed on all Bazel executors here, or is it worth matching `$(BSDTAR_BIN) -tf` output with a shell builtin to keep the genrule strictly hermetic?
2. `tools/bazel/check_pyang_cli.py:15-18`: Should `run_pyang` strip `RUNFILES_*`/`PYTHONPATH` like `generate_yang.py` so the test mirrors build-action execution?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/152
```
