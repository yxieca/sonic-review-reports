<!-- monitor52-discussion-20261230-0630 -->
## Current external-review reconciliation — 2026-12-30 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28836 · Report: https://github.com/yxieca/sonic-review-reports/pull/52  
Reviewed HEAD `bf03c7306bf774dfa747182a9788e64512207dbd` · BASE `89beb8ae0fefd60f734e1d4b939be7b25a0e9f71` (unchanged).

**Waiting Author Response — G1 remains the source/integration blocker.** The new [external review](https://github.com/sonic-net/sonic-mgmt/pull/28836#pullrequestreview-6561575247) repeats G1/G2 and adds conditional transport-option and documentation observations. All retained concerns are already in target discussion; no duplicate feedback or new target verdict is requested.

### Current issue index

| ID | Disposition and evidence |
|---|---|
| G1 | **P2 / blocking, unchanged.** [The shared-client import](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/common/pygnmi_client.py#L27) still uses the root-level `tests.pygnmi_subscription`. Retained dependency-checker source and prior CI evidence establish the existing placement gate; this cadence did not rerun the checker. Preserve lightweight spawn isolation when correcting placement, rather than blindly importing the parent-heavy `tests.common` package in the worker. |
| G2 | **Nonblocking for the supplied tests; reusable API defect retained.** [The initial-POLL accumulator](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/pygnmi_subscription.py#L68-L85) is local to each call. A pre-sync timeout consumes entries that a retry cannot recover. The [fixture](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/gnmi/test_gnmi_revocation.py#L79-L83) does not retry, so no silent pass of the five cases is alleged. Preserve partial data or narrow the recoverability promise. Earlier higher-severity API assessments remain in history. |
| G3 | **Low / conditional integration note, not a current regression.** [`_connection_options()`](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/common/pygnmi_client.py#L242-L274) supplies no `grpc_options` at this head; the isolated subscriber therefore discards none today. If a later shared-builder change supplies options, preserve/extend them rather than overwrite them. [#29579](https://github.com/sonic-net/sonic-mgmt/pull/29579) remains open; its proposed receive-limit integration is not assumed merged. |
| G4 | **Low / existing CRL tracking correction, now indexed.** [The module docstring](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/gnmi/test_gnmi_revocation.py#L1-L9) describes [#27429](https://github.com/sonic-net/sonic-mgmt/pull/27429) as maintained CRL coverage, but that PR is closed unmerged. Reword or link a verified tracker. These five role/CN authorization cases are not CRL tests; expanding their scope is not required by this note. |
| G5 | **Low / explanatory cleanup note, already raised by CodeQL.** [The pipe-error catch](https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/common/pygnmi_client.py#L289-L307) ignores only sending the close command, then still joins, terminates/kills if needed, and rejects forced/nonzero exit. Explain that a closed pipe must not prevent cleanup; this is not blanket suppression of worker failure. No claim that an explanatory comment has cleared the alert. |

### Coverage, discussion and readiness

Original full-review coverage, findings, dissent, historical validation and disclosed process deviations remain preserved. One independent general source check and a separate SME source check, each platform-restricted to read/list and source-only packet paths, plus coordinator grounding covered this new discussion. Their complete finals and paired tool receipts were retained. This is a bounded supplement, not a replacement panel or new test pass.

The general check's claim that no prior full-panel acceptance existed is not adopted: retained original coverage remains applicable to unchanged source. Its fresh CI-failure/no-job assertions exceeded the packet evidence; the current import and earlier verified gate are retained without claiming a newly executed checker. Both checks distinguish future option coupling from present behavior. The historical POLL severity disagreement remains explicit.

Companion #789/#807 merge metadata is verified, but a merge does not prove a deployed image or current test execution. Author-reported runtime evidence and earlier dependency-check results remain attributed historical evidence. No native test, package import, CI retry, target comment/review/approval or merge was performed.

[Named status page — duplicate target actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28836.html). Author correction of the existing discussion remains the next step.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

# Inactive reader drafts — sonic-mgmt28836

Target: https://github.com/sonic-net/sonic-mgmt/pull/28836 · Report: https://github.com/yxieca/sonic-review-reports/pull/52 · Reviewed HEAD `bf03c7306bf774dfa747182a9788e64512207dbd`.

Waiting Author Response: no duplicate feedback or current source acceptance is requested from these historical drafts. The controlling recommendation is in the report.

<details><summary>Historical drafts — inactive</summary>

# Historical drafts — inactive pending reconciliation

> **Current coverage hold — 2026-12-22 UTC:** New external review at unchanged target `bf03c7306bf774dfa747182a9788e64512207dbd` identifies a dependency-check placement concern and an initial-POLL timeout documentation concern. Those claims require source-grounded reconciliation; they are not adopted here as confirmed new findings. Prior completed independent review coverage, findings and dissent remain historical evidence. Prior action drafts are inactive until revision and discussion reconciliation is complete. This is not a new verdict or acceptance of any fix.

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/52

Reviewed target head: `bf03c7306bf774dfa747182a9788e64512207dbd`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**G1 — shared-client worker import is rejected by the dependency checker (P2).** `tests/common/pygnmi_client.py:27` imports `tests.pygnmi_subscription`. The actual repository policy permits common/common2/same-feature imports and named root exceptions, but not this feature-root module from the shared client. The retained exact-head CI and policy inspection reject this import, preventing dependency-check admission. Preserve the lightweight fresh-spawn entry by choosing an approved shared location or a narrowly justified policy accommodation. Do not blindly move it under `tests.common`: its initializer eagerly imports reboot/config_reload/port_toggle and Ansible dependencies, defeating the lightweight entry. Check both dependency-policy admission and fresh-spawn behavior after correction. The already-raised partial initial-POLL snapshot issue is nonblocking for the current no-retry caller; do not duplicate it.

Source: https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/common/pygnmi_client.py#L27

Reviewed target head: `bf03c7306bf774dfa747182a9788e64512207dbd`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/52.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**G1 — shared-client worker import is rejected by the dependency checker (P2).** `tests/common/pygnmi_client.py:27` imports `tests.pygnmi_subscription`. The actual repository policy permits common/common2/same-feature imports and named root exceptions, but not this feature-root module from the shared client. The retained exact-head CI and policy inspection reject this import, preventing dependency-check admission. Preserve the lightweight fresh-spawn entry by choosing an approved shared location or a narrowly justified policy accommodation. Do not blindly move it under `tests.common`: its initializer eagerly imports reboot/config_reload/port_toggle and Ansible dependencies, defeating the lightweight entry. Check both dependency-policy admission and fresh-spawn behavior after correction. The already-raised partial initial-POLL snapshot issue is nonblocking for the current no-retry caller; do not duplicate it.

Source: https://github.com/sonic-net/sonic-mgmt/blob/bf03c7306bf774dfa747182a9788e64512207dbd/tests/common/pygnmi_client.py#L27

Reviewed target head: `bf03c7306bf774dfa747182a9788e64512207dbd`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/52.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.

</details>

</details>
