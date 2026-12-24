<!-- report115-external-review-6281252469 -->
## Current external review and author gate — 2026-12-10 UTC

**Waiting Author Response.** Target HEAD remains `16d2ece2898b2a38616ecbe7902110f55e5d6057`. A current-head [external Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/29607#pullrequestreview-6281252469) is effective. This is another reviewer’s verdict, not an assistant-submitted target action. No report decision or second target feedback is requested for concerns already in that discussion.

The external review requests companion PMON feature integration and a real-platform run, and raises the prerequisite skip-order concern already documented as L2. The prior source assessment explicitly did not establish a supported-image capability marker or qualify deployed companion product/hardware. L2 remains an explicit limit, not a newly confirmed source blocker. Companion merge and hardware claims have not been reproduced by this monitor; the author should address the existing external review before implementation readiness is claimed.

Earlier source findings, stable IDs, full-review coverage and discussion/submission history remain preserved. No source recommendation is changed merely from an external verdict. Historical target drafts are inactive while this external gate is unresolved; source acceptance, CI and product/hardware qualification remain separate. No target feedback, merge, native test, build or CI retry was performed.

## Historical drafts — inactive while external author gate remains

# Feedback drafts — sonic-mgmt #29607

Report: https://github.com/yxieca/sonic-review-reports/pull/115
Reviewed HEAD: `16d2ece2898b2a38616ecbe7902110f55e5d6057`

Freshness warning: recheck target revision/discussion and submission gates. Preparing a draft submits nothing.

## Comment without approval

Source review of the new PMON_DAEMON CLI/GCU test at `16d2ece2898b2a38616ecbe7902110f55e5d6057` found no confirmed blocking source defect. The fixture checks prerequisites before mutation, retains/restores the full configuration table through setup and test failures, and normalizes to a no-override baseline. The current GCU call uses host-specific multi-ASIC formatting. Reset/default checks compare full baseline rows and unchanged peers, while process identification waits beyond a supervisor wrapper rather than reading that wrapper PID. The earlier normalization, host-scope, delayed-wrapper and reset concerns were reconciled rather than reposted.

**Optional snapshot-fidelity hardening (N1):** `write_rows` joins saved field/value tokens directly into its shell command (https://github.com/sonic-net/sonic-mgmt/blob/16d2ece2898b2a38616ecbe7902110f55e5d6057/tests/platform_tests/daemon/test_pmon_daemon_implementation.py#L49-L55). Normal schema enums are simple tokens, but a pre-existing malformed row or shell-sensitive value can be read into the saved snapshot without being independently validated here. Consider quoting each saved key/field/value token so restoration faithfully preserves arbitrary snapshots. This is a bounded robustness suggestion, not a demonstrated failure on valid schema data, a reproduced shell exploit, or an approval condition.

Evidence limits: static source review only; no native tests/imports/builds, regex evaluator, DUT/container/service/hardware actions or CI retries were performed. Author KVM/mutation results are attributed, not independently reproduced. Cleanup restores configuration and restarts PMON, which applies any previously pending choice; it does not recreate an unapplied runtime/config split. Empty reporting can still take the legacy/unsupported skip path; no supported-platform failure is asserted. Companion image integration and actual process/physical qualification remain separate.

Reviewed HEAD: `16d2ece2898b2a38616ecbe7902110f55e5d6057`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/115

## Approve with comment

Source review of the new PMON_DAEMON CLI/GCU test at `16d2ece2898b2a38616ecbe7902110f55e5d6057` found no confirmed blocking source defect. The fixture checks prerequisites before mutation, retains/restores the full configuration table through setup and test failures, and normalizes to a no-override baseline. The current GCU call uses host-specific multi-ASIC formatting. Reset/default checks compare full baseline rows and unchanged peers, while process identification waits beyond a supervisor wrapper rather than reading that wrapper PID. The earlier normalization, host-scope, delayed-wrapper and reset concerns were reconciled rather than reposted.

**Optional snapshot-fidelity hardening (N1):** `write_rows` joins saved field/value tokens directly into its shell command (https://github.com/sonic-net/sonic-mgmt/blob/16d2ece2898b2a38616ecbe7902110f55e5d6057/tests/platform_tests/daemon/test_pmon_daemon_implementation.py#L49-L55). Normal schema enums are simple tokens, but a pre-existing malformed row or shell-sensitive value can be read into the saved snapshot without being independently validated here. Consider quoting each saved key/field/value token so restoration faithfully preserves arbitrary snapshots. This is a bounded robustness suggestion, not a demonstrated failure on valid schema data, a reproduced shell exploit, or an approval condition.

Evidence limits: static source review only; no native tests/imports/builds, regex evaluator, DUT/container/service/hardware actions or CI retries were performed. Author KVM/mutation results are attributed, not independently reproduced. Cleanup restores configuration and restarts PMON, which applies any previously pending choice; it does not recreate an unapplied runtime/config split. Empty reporting can still take the legacy/unsupported skip path; no supported-platform failure is asserted. Companion image integration and actual process/physical qualification remain separate.

Reviewed HEAD: `16d2ece2898b2a38616ecbe7902110f55e5d6057`. Detailed report: https://github.com/yxieca/sonic-review-reports/pull/115

Approved from the inspected test-source perspective, with the validation and integration limits above.
