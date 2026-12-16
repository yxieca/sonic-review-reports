# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-bazel-registry/pull/35
Reviewed HEAD: `e98ab1c5ed942a4aca137066f19ff458a1967418`
Report: https://github.com/yxieca/sonic-review-reports/pull/157
Updated: 2026-12-16

## Request changes with comments (`#request-changes`)

```markdown
Reviewed at `e98ab1c5ed942a4aca137066f19ff458a1967418` (static source review only; no local test execution or fault-injection run; all 122 CI module validation jobs and runner unit tests are green at head).

The large-runner routing, backward-compatibility matrix validation shim, QEMU moderate-test timeout updates, and narrow credential-timeout retry gating look clean and well-tested. One P2 blocking interaction to fix before merge:

1. **Cache-timeout retry overwrites `execution.json`, risking false-failure of `build_cache_audit` (`ci/registry_ci.py:1277-1302`, `1892-1917`, `2120-2124`).** `build_cache_audit()` yields a single temporary execution-log path (`--execution_log_json_file=.../execution.json`), and `run()` passes those `*audit_flags` unchanged into `run_bazel_phase("build", ...)`. If a module using `cache_audit_targets` completes an audited action on attempt 1 before another action hits an exit-36 `/opt/sonic-runner/cache_credentials.py` timeout, attempt 2 overwrites `execution.json`; the already-built audited action can be satisfied from Bazel's local action cache without emitting a new spawn record, causing `require(observed == set(targets), ...)` at `ci/registry_ci.py:1914-1916` to fail an otherwise-recovered build.
   - **Suggested fix:** Use per-attempt temporary execution-log files (still outside `artifacts` so raw execution logs are never uploaded) and reconcile selected successful spawn records across attempts in `build_cache_audit()`, plus a unit test covering an audited action completed in attempt 1 and reused locally in attempt 2.

Non-blocking nits:
- `ci/registry_ci.py:1291-1293` hard-codes `/opt/sonic-runner/cache_credentials\.py`; a brief constant/comment linking it to the runner image path will help prevent silent regressions if relocated.
- `ci/README.md:850-856` groups pre-existing unconditional `otelcol-contrib` alongside the new architecture-keyed `LARGE_RUNNER_TARGETS` entries; noting that distinction improves doc clarity.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/157
```

## Comment as questions, no verdict (`#questions`)

```markdown
Reviewed at `e98ab1c5ed942a4aca137066f19ff458a1967418` (static source review only; all CI checks green at head).

One question on the `run_bazel_phase` retry interaction with `build_cache_audit` (`ci/registry_ci.py:1297-1302`, `1898-1916`, `2120-2124`):

When a `build` attempt exits `36` mid-build due to a `/opt/sonic-runner/cache_credentials.py` timeout, the retry reuses the same `--execution_log_json_file=<tmp>/execution.json` path from `build_cache_audit()`. If a module configures `cache_audit_targets` and an audited action already completed on attempt 1 before the timeout, won't attempt 2 overwrite `execution.json` and potentially satisfy that action from Bazel's local cache without logging a spawn — causing `require(observed == set(targets), ...)` to fail even though the retry succeeded? Should `build_cache_audit` preserve per-attempt execution logs and merge selected spawn records across attempts?

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/157
```
