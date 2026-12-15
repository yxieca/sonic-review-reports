## Current evidence-retention qualification — 2026-12-15 UTC

<!-- monitor152-original-finals-qualification-20261215-1330 -->
Target: https://github.com/sonic-net/sonic-gnmi/pull/962 · Report: https://github.com/yxieca/sonic-review-reports/pull/152  
Inspected HEAD `abd09078af909af968e147d71089c550962de994` · BASE `a1d5b7c355aa1458f04a808c67f2a05f61a45377` (unchanged).

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The originating review's favorable source assessment and nonblocking concerns (N1/N2) remain retained below. This reconciliation introduces no new code defect and does not change those concern severities. Full-panel acceptance is held because the complete original first- and second-general final texts are not currently retained in verifiable supported projections.

### Current issue index and evidence

- **N1/N2:** prior nonblocking dispositions preserved; no new source concern or blocking code finding added by this monitor.
- **General1 / General2 final retention:** both exact restricted runs succeeded, but their final text is masked in the supported sanitized exports. A success receipt, capped run summary, coordinator report or source-tool-call count is not the complete original role report.
- **Separate SME:** complete visible original final retained from supported export, including its scope/omissions. Its successful read/list-only run does not replace either general final.
- **Tool discipline:** all three role manifests enforce read/list-only tools, and supported call audits confirm packet-only access with no prohibited calls. Source-tool-result masking is separate and is not by itself the reason for this hold.

The temporary original jobs were already cleaned by the originating review owner. Preserve those completed runs and recover only already-existing original final evidence through supported history/export or a verifiable retained capture; do not launch replacement passes to conceal missing retention. No full coverage claim or fresh source acceptance is inferred merely from the public report's earlier completion wording. CI status and existing external discussions remain separate from this evidence-retention gate.

The current actionable recommendation is **hold target submission until both original general-final records are reconciled**. Earlier approval/question drafts, links and favorable completion wording below are preserved dated history, not current submission instructions. The existing originating review owner and hourly monitor retain this scoped continuation; unrelated review queues are not blocked.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-gnmi-962.html). No target feedback/approval/merge, test execution, evaluator/build, CI retry, new review role or replacement panel was performed by this reconciliation.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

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

</details>
