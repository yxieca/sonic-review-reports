<!-- monitor92-discussion-20261230-0930 -->
## Current CodeQL annotation and CI reconciliation — 2026-12-30 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `fb8a4ec1975b8058c96fc859aec71c4d5547dcc8` · BASE `7acc5c2f186345e3a0dea847c9e68776ed724212` (unchanged).

**Needs Report Update / Coverage Incomplete — original whole-review qualifications remain unresolved; target actions remain inactive.** The new CodeQL annotation does not establish a current-source defect: its reported line contains a lambda predicate, not a return from the enclosing cleanup block. CodeQL and Semgrep have now completed successfully at this head, superseding the earlier `action_required` observation. Neither fact completes source coverage or clears the integration and runtime-evidence gates.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited enabled-only console disable/save and saved-file restoration retained; no full running-CONFIG_DB rollback guarantee. |
| R2 | Previously credited asynchronous restart and early UART observation corrections retained. |
| R3 | Previously credited shared platform-API cleanup retained; existing rationale is preserved. |
| N1 / N3 | Previously credited recovery-finally and expected SSH-disconnect handling retained. |
| N2 | Initially powered-on, SSH-reachable SWITCH-HOST remains the explicit module-entry prerequisite. |
| N4 | Nonblocking refusal-diagnostic limitation retained: polling catches/retries `pytest.fail`, delaying the explicit failure. Warm/fast unsupported-platform `pytest.skip` escapes that catch. |
| Q1 / Q2 | Existing conditional DUT-selector alignment and immediate-UART-failure limitations retained. |
| D1 | Current-master integration gate retained: the inspected CLI requires `shutdown_allowed=true`; [sonic-platform-daemons#1045](https://github.com/sonic-net/sonic-platform-daemons/pull/1045), which adds the publisher, remains OPEN. Verify the prerequisite on the intended image; source merge alone will not prove image readiness. |
| N5 | Nonblocking shutdown-acknowledgment diagnostic correction retained; verify actual off-state even after accepting the acknowledgment. |
| A1 | **New analyzer annotation, not a confirmed defect:** the claimed return-in-finally suppression is not present in the pinned fixture. The target annotation remains unresolved; no target thread or alert was changed. |
| Coverage | Original independent general-final/source and risk-lens qualifications remain unresolved. This bounded annotation check does not replace them. |

### A1 — annotation does not match the enclosing fixture

The new [CodeQL comment](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r5100614027) reports that a `return` in a `finally` block swallows exceptions. At the pinned revision, [`console_switch_disabled`](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/bmc/conftest.py#L86-L104) has **no `return` or `break` statement in its `finally` block**. Line 103 calls `wait_until` with `lambda: _console_proxy_state(duthost) == 'active'`. That lambda returns a Boolean to its caller; it does not exit the enclosing fixture or discard a pending exception.

Successful restoration permits a pending setup exception to propagate. Restoration shell failures or the explicit `pytest.fail` at line104 can instead raise a cleanup error; that is distinct from silently suppressing an exception through a return. During normal pytest yield-fixture finalization, a cleanup error does not erase the recorded test-body failure. [`wait_until`](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/utilities.py#L130-L174) catches errors from its own predicate calls, not an earlier setup failure waiting outside that function. This does not withdraw the separate N4 callback/refusal limitation.

The [dependent host/mux fixture](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/bmc/test_serial_console_auto_switch.py#L85-L102) and [saved-file backup/restore fixture](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/fixtures/duthost_utils.py#L32-L64) retain their earlier scope and limitations. No runtime execution or analyzer query-internals investigation was performed, so the precise reason CodeQL emitted the annotation is not established. Do not prescribe a source change solely from this warning.

### CI and remaining gates

Current-head [CodeQL run52426352014](https://github.com/sonic-net/sonic-mgmt/actions/runs/52426352014) and [Semgrep run52426350694](https://github.com/sonic-net/sonic-mgmt/actions/runs/52426350694) are now **completed / success**, replacing the earlier maintainer-workflow-approval wait. The observed status rollup is successful, and the formal required-check query exposes successful EasyCLA. Workflow success does not resolve or validate the inline annotation, establish hardware behavior, or constitute qualified approval; the target still reports `REVIEW_REQUIRED`.

The D1 image dependency, external request for final-code/master-image runtime evidence, and original independent coverage gaps remain separate. Earlier reported hardware results predate the final refusal-verdict adjustment and remain supporting history, not fresh exact-head validation. No target review, comment, thread resolution, alert dismissal, workflow approval/retry, or merge was performed.

### Coverage and retained history

One independent, platform-restricted read/list-only SME check and coordinator immutable-source grounding cover the new annotation and reached fixture/polling contracts only. The complete final and paired packet-only source-call evidence were retained through supported collection interfaces. This is not a new full panel, a replacement for missing original roles, or a passing test result. Earlier findings, dissent, dependency reasoning, process qualifications and review history remain preserved below.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html).

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-discussion-20261230-0630 -->
## Current dependency and refusal-diagnostic reconciliation — 2026-12-30 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `fb8a4ec1975b8058c96fc859aec71c4d5547dcc8` · BASE `7acc5c2f186345e3a0dea847c9e68776ed724212` (unchanged).

**Needs Report Update / Coverage Incomplete — original whole-review qualifications remain unresolved; target actions remain inactive.** The [round-3 external review](https://github.com/sonic-net/sonic-mgmt/pull/28936#pullrequestreview-6561620072) identifies a concrete current-master integration prerequisite and refines earlier refusal-diagnostic concerns. These bounded claims were checked against pinned source; they do not complete the original review or qualify a deployed BMC image.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited enabled-only console disable/save and saved-file restoration retained; no full running-CONFIG_DB rollback guarantee. |
| R2 | Previously credited asynchronous restart and early UART observation corrections retained. |
| R3 | Previously credited shared platform-API cleanup retained. Current comments retain the reasons for removing firewall rules first and removing residual files even without a running server. No restoration of older prose is required. |
| N1 / N3 | Previously credited recovery-finally and expected SSH-disconnect handling retained. |
| N2 | Initially powered-on, SSH-reachable SWITCH-HOST remains the explicit module-entry prerequisite; no automatic initially-offline recovery promise is inferred. |
| N4 | **Nonblocking diagnostic limitation, refined:** the refusal callback's `pytest.fail` is logged/retried inside `wait_until`, delaying the explicit failure and producing a generic final timeout. The warm/fast rc 2/101 **skip escapes** that catch; unsupported-platform skipping is not generally broken. |
| Q1 / Q2 | Existing conditional DUT-selector alignment and immediate-UART-failure limitations retained; no fresh whole-scope disposition. |
| D1 | **Current-master integration gate, now explicit:** the observed CLI requires `shutdown_allowed=true`; the observed daemon master does not publish that field. Open [sonic-platform-daemons#1045](https://github.com/sonic-net/sonic-platform-daemons/pull/1045) adds the publisher. Name the dependency and verify it on the intended image; source merge alone will not prove image readiness. |
| N5 | **Nonblocking diagnostic correction:** the new power-off helper ignores CLI acknowledgment. A refusal with rc 0 reaches the off-state timeout instead of reporting the immediate reason. Check the shutdown acknowledgment while retaining actual off-state verification. |
| Coverage | Original independent general-final/source and risk-lens qualifications remain unresolved. The bounded checks below do not replace those obligations or clear Coverage Incomplete. |

### D1 — source-proven prerequisite, image-specific applicability

At observed utilities master `7be4dfaa46022065bf4d807489cf361dab2cd43a`, [the lookup](https://github.com/sonic-net/sonic-utilities/blob/7be4dfaa46022065bf4d807489cf361dab2cd43a/config/chassis_modules.py#L105-L116) reads STATE_DB `CHASSIS_MODULE_TABLE|SWITCH-HOST.shutdown_allowed`. [Shutdown](https://github.com/sonic-net/sonic-utilities/blob/7be4dfaa46022065bf4d807489cf361dab2cd43a/config/chassis_modules.py#L223-L253) and [startup](https://github.com/sonic-net/sonic-utilities/blob/7be4dfaa46022065bf4d807489cf361dab2cd43a/config/chassis_modules.py#L286-L293) return without the operation unless the value lowercases to `true`.

At observed daemon master `e4203386b8fe5a9306bf5afb319e3ef8e0a91ba2`, [startup initialization](https://github.com/sonic-net/sonic-platform-daemons/blob/e4203386b8fe5a9306bf5afb319e3ef8e0a91ba2/sonic-bmcctld/scripts/bmcctld#L955-L998) publishes identity/status but not that field. [#1045's proposed initialization](https://github.com/sonic-net/sonic-platform-daemons/blob/aafab853963909cb5f2f7982e6bd78737eb9576f/sonic-bmcctld/scripts/bmcctld#L956-L1000) adds `True`; the PR is still OPEN, not merged.

The target's [readiness check and power-off helper](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/platform/bmc_utils.py#L510-L534) establish only daemon-running/module-row presence, not shutdown permission. With the inspected CLI and an absent/non-true field, an initially powered-on host stays on and the three [power-off scenarios](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/bmc/test_serial_console_auto_switch.py#L320-L333) cannot complete that step. This is a qualified integration dependency, not proof that every downstream image fails or that this PR introduced the upstream daemon omission. The other callers are at lines418–434 and458–476 of that test file.

### N4/N5 — preserve useful failures without confusing acknowledgment with completion

[`bmc_power_off_host`](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/platform/bmc_utils.py#L526-L559) is new relative to the PR base. It discards shutdown output, while recovery already checks a startup acknowledgment. A normal-return CLI refusal therefore becomes “SWITCH-HOST did not power off” after the configured wait. Check for the appropriate acceptance message and expose refusal output, but still verify actual off-state; an acknowledgment is not completed power-off. Handle an already-down state explicitly rather than assuming every missing acknowledgment is the same failure.

The PR also introduces the [refusal callback](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/platform/bmc_utils.py#L494-L507) inside an inherited [`wait_until`](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/utilities.py#L128-L174) that catches `Exception` and `pytest.fail.Exception`. Failure verdicts are logged and retried; they are not silently converted to a passing test by this observation. [Warm/fast unsupported return codes](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/bmc/test_serial_console_auto_switch.py#L158-L201) produce `pytest.skip`, which is not that caught failure type. Direct refusal checks outside polling remain able to surface failure. Preserve the verdict outside the retry boundary or otherwise distinguish terminal command refusal from transient polling exceptions; no global wait-helper rewrite is required by this note.

### CI and discussion

The new [rebase request](https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-8223916828) was [explicitly corrected by its author](https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-8224099166): the issue is maintainer-side approval of fork workflows, not an author rebase. Live current-head [CodeQL](https://github.com/sonic-net/sonic-mgmt/actions/runs/52426352014) and [Semgrep](https://github.com/sonic-net/sonic-mgmt/actions/runs/52426350694) runs both report `action_required`. The required-check listing exposes only successful EasyCLA and must not be used to call these missing workflow results green. No approval/retry of CI was attempted.

The external request for final-code/master-image runtime evidence remains outstanding. Earlier author-reported hardware results predate the final refusal-verdict adjustment; they are supporting history, not fresh exact-head validation. Plan/commit wording and overlapping helper/API proposals remain discussion observations, not additional confirmed blockers in this bounded check. All concerns already have a target discussion; no duplicate target feedback was posted.

### Coverage and retained qualifications

One attempted general source check was excluded for using discovery-wrapper calls outside its read/list contract; its output and violation remain retained, not counted as qualifying evidence. A subsequent general attempt was rejected by the provider before source review. Only the missing bounded general check was recovered with a separately isolated, read/list-restricted pass; the completed independent SME was not rerun. The accepted supplemental general and SME use the same model family in separate source-only sessions: execution is independent, but this supplement does not add model diversity. The accepted general/SME finals, paired packet-only calls and direct coordinator source grounding cover these specific discussion claims. The general check rates the callback issue P2; the SME classifies the diagnostics as nonblocking. That difference is retained: the coordinator keeps D1 as the conditional integration gate and N4/N5 as diagnostic corrections, because these source paths demonstrate refusal/failure delay rather than a false pass. Original whole-review gaps, findings, dissent, earlier source corrections and process limitations remain unchanged. No native/DUT/hardware test, build, package import, target review/comment/dismissal, CI retry or merge was performed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). This update records a bounded reconciliation, not full source acceptance or readiness to merge.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-fb8a4ec1-20261228-1830 -->
## Current rebase and teardown-comment reconciliation — 2026-12-29 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `fb8a4ec1975b8058c96fc859aec71c4d5547dcc8` · BASE `7acc5c2f186345e3a0dea847c9e68776ed724212` · previous inspected HEAD `91a54feba6e8088dc5a1bc5709c4522c02310021`.

**Needs Report Update / Coverage Incomplete — target action drafts remain inactive.** The target rebased onto a newer upstream revision. The serial-console tests, BMC fixtures, UART helper, SSH-console implementation, unit-test file and test plan are byte-identical to the previous inspected head. The platform-API cleanup loop has comment/whitespace changes only; the current base also changes shared Redis commands and timeout diagnostic text. No new blocker was established in the bounded changed-scope check. This is not a replacement full review or hardware qualification.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited enabled-only console disable/save and saved-file restoration retained; no full running-CONFIG_DB rollback guarantee. |
| R2 | Previously credited asynchronous restart and early UART observation corrections retained. |
| R3 | Previously credited shared platform-API cleanup and resolved cleanup discussion retained; this rebase does not change the cleanup loop's executable behavior. |
| N1 / N3 | Previously credited recovery-finally and expected SSH-disconnect handling retained. |
| N2 | Initially powered-on and SSH-reachable SWITCH-HOST remains the documented module-entry prerequisite, not a newly introduced blocker or automatic offline-recovery promise. |
| N4 / Q1 / Q2 | Existing nonblocking or conditional diagnostic-delay, DUT-selector alignment and immediate-UART-failure limitations retained; no new disposition inferred from the rebase. |
| Coverage | Earlier independent general-role final/source and risk-lens qualifications remain unresolved; no fresh full-panel acceptance. |

### Exact changed scope

The [platform API rule cleanup](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/platform/device_utils.py#L1326-L1375) still attempts bounded IPv4/IPv6 rule deletion with `module_ignore_errors=True`, stopping when `result.get('rc', 1)` is nonzero, before server cleanup. Revised prose explains that absent rules after reboot are expected. This is not a new runtime fix and does not prove every transport exception is suppressed or that physical teardown succeeded.

The current base supplies shared Redis-command changes, including [`SonicHost.is_console_switch`](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/devices/sonic.py#L316-L336) using `sonic-db-cli -s`, and a [`wait_until` timeout log](https://github.com/sonic-net/sonic-mgmt/blob/fb8a4ec1975b8058c96fc859aec71c4d5547dcc8/tests/common/utilities.py#L129-L176) that reports elapsed rather than configured time. These must not be attributed as new PR-authored corrections. Retained source paths and changed enclosing contracts were inspected; unrelated upstream changes and physical Redis/console behavior were not exhaustively revalidated. The unchanged console fixture still issues a direct query without `-s`; its compatibility with a socket-only image was not established by this source check and is not being asserted as a newly demonstrated blocker.

### Discussion and remaining gates

The previous external approval [review](https://github.com/sonic-net/sonic-mgmt/pull/28936#pullrequestreview-6401590699) is now DISMISSED. This observation is not a new negative source finding or permission to resubmit feedback. The external round-2 source-fix credit and request for final-code runtime evidence remain in the history. Existing inline-comment bodies are unchanged; rebase-associated position/commit metadata moved. No new technical author response or new decision signal was found this cadence.

Earlier author-reported hardware results remain supporting evidence that predates the final refusal-verdict adjustment, not exact-head validation. Original findings, dissent and coverage gaps are preserved. A bounded independent read/list-only SME source check and coordinator immutable-source grounding cover this delta only; no native/DUT/hardware test, linter, CI retry, target comment/review/approval or merge was performed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). All earlier reasoning and stable IDs are preserved below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

> Discussion update; historical target drafts remain inactive. The [external round-2 review](https://github.com/sonic-net/sonic-mgmt/pull/28936#pullrequestreview-6447326130) credits the prior proxy teardown, guarded config restore, UART/PDU cleanup, async-result guard and boot-ID fixes. The old formal Changes Requested review is now DISMISSED; its replacement is COMMENTED, not a formal approval. It still requests final-code runtime evidence with the skipped case identified, and describes swallowed refusal diagnostics and shared-helper documentation as nonblocking follow-ups. These are attributed external dispositions, not a new independent full review or a claim that runtime evidence has been produced. Retained coverage qualifications and inactive drafts remain.

<!-- monitor92-changed-91a54feb-20261216-2330 -->
## Current author-response reconciliation — 2026-12-17 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `91a54feba6e8088dc5a1bc5709c4522c02310021` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · source unchanged since the preceding documentation review.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The [author response](https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7797888317) consolidates previously inspected corrections and reports supporting hardware results. It does not change source or satisfy the outstanding original independent general/risk coverage qualifications. No new blocking source defect or fresh full-panel acceptance is claimed.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited enabled-only console disable/save and saved-file restoration retained; no complete running-CONFIG_DB rollback guarantee. |
| R2 | Previously credited asynchronous restart / early UART observation correction retained. |
| R3 | Previously credited shared platform-API cleanup and resolved cleanup discussion retained. |
| N1 / N3 | Previously credited recovery-finally and expected SSH-disconnect handling retained. |
| N2 | Inherited nonblocking setup limitation: initially powered-on and SSH-reachable SWITCH-HOST is now an explicit documented module-entry prerequisite. Acceptable as the stated scope of this test, not a new unconditional source blocker or automatic recovery guarantee. Initially-offline recovery remains an optional shared-fixture follow-up, not a prerequisite to this patch. |
| N4 / Q1 / Q2 | Prior diagnostic-delay, conditional DUT-selector alignment and immediate-UART-failure limitations retain their existing nonblocking/conditional dispositions; the response alone does not clear them. |
| Coverage | Earlier required independent general-role final/source and risk-lens qualifications remain outstanding; actions stay inactive. |

### Response and correction credit

The response explicitly acknowledges proxy-state restoration, disable/save guarding and saved configuration, early UART capture, PDU-finally recovery, SSH-loss/refusal handling and shared API cleanup. These corrections were already credited in the retained revision-pinned history; the new summary is not evidence that they were previously ignored. Boot-ID checks, zero power-off delays, scenario documentation and line-ending corrections retain their inspected dispositions. No duplicate target feedback was posted.

The initial-power question is answered at the source-scope level above: [`switch_host`](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/tests/bmc/conftest.py#L43-L46) constructs the paired host before the per-case power guard. Requiring a reachable host at module entry avoids promising unsupported startup recovery, and matches the [documented prerequisite](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/docs/testplan/bmc/sonic-bmc/BMC-serial-console-auto-switch-test-plan.md#L94-L146). The inherited limitation is not promoted to a blocking finding. AlwaysOn routing remains a separate nonblocking behavior clarification; the stated current scope uses the platform default AlwaysOff.

### Hardware evidence and remaining gates

Credit the author-reported **202608: 12 passed, 1 skipped, 0 failed** (warm-reboot skipped by the existing Redmine condition) and **202611: pass**. The target PR description explicitly says the run **predates the final refusal-verdict adjustment** and is **supporting evidence, not exact-head validation** of the current community PR. Preserve that qualification: these counts are not independently reproduced or proof of a current-head passing run, and do not by themselves resolve an external request for current-head hardware logs. No new log attachment was fetched or executed.

A bounded independent platform-restricted read/list-only SME response/evidence cross-check plus coordinator unchanged-revision grounding covers this conversation update only. Original independent general/risk qualifications, CI and external-review gates remain separate. No native/DUT/hardware tests, test/linter execution, CI retry, target comment/review/approval/merge or replacement panel was run.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). Stable IDs and all earlier issue reasoning are preserved below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-91a54feb-20261216-2230 -->
## Current documentation clarification — 2026-12-17 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `91a54feba6e8088dc5a1bc5709c4522c02310021` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · previous inspected HEAD `5889afa95ae7589cdcf2ac733e80a5d985df04dc`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** This revision adds nine documentation lines describing an existing setup prerequisite and console-fixture lifecycle; executable source is unchanged. No new blocking source defect was established in this bounded delta. Earlier independent general-role final/source and risk-lens qualifications remain unresolved; this update does not replace the original full review or clear hardware/external-review gates.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited console-disable/save and saved-file restoration corrections retained; current documentation now describes them. Saved-file restoration is not a complete running-CONFIG_DB rollback guarantee. |
| R2 | Previously credited asynchronous-restart/UART sequencing correction retained. |
| R3 | Previously credited standalone BMC API cleanup correction and resolved cleanup discussion retained. |
| N1 / N3 | Previously credited recovery-finally and asynchronous connection-error handling retained. |
| N2 / N4 / Q1 / Q2 | Prior availability, diagnostic-delay, conditional DUT-selector alignment and immediate-UART-failure limitations retain their existing nonblocking/conditional dispositions. The initial powered-on/reachable requirement is now explicit, not newly implemented recovery. |
| Coverage | Earlier required general-role final/source and risk-lens qualifications remain outstanding; no fresh full-panel acceptance. |

### Exact changed scope and correction credit

Only [`BMC-serial-console-auto-switch-test-plan.md`](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/docs/testplan/bmc/sonic-bmc/BMC-serial-console-auto-switch-test-plan.md#L94-L146) changed: two lines add the powered-on/SSH-reachable prerequisite before module setup, and seven lines describe the existing module-scoped console fixture. All executable files and the target base remain unchanged from the previous inspected revision.

The prerequisite accurately separates setup from per-case recovery: [`switch_host`](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/tests/bmc/conftest.py#L43-L46) constructs the paired host before the per-case `ensure_host_on` fixture can execute. The constructor gathers remote facts on uncached initialization; a cached fact result can avoid that particular read, but does not establish a general initially-offline recovery path. This does not claim support for initially powered-off hosts or a newly passing physical test.

The lifecycle description matches [`console_switch_disabled`](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/tests/bmc/conftest.py#L69-L104): disable/save/wait only when originally enabled, restore enabled state during teardown, and require proxy recovery only if initially active. Its dependency on the [`saved-config backup/restore fixture`](https://github.com/sonic-net/sonic-mgmt/blob/91a54feba6e8088dc5a1bc5709c4522c02310021/tests/common/fixtures/duthost_utils.py#L32-L64) restores the original saved file after dependent fixture teardown on the normal finalization path. This preserves the saved-file contents; it does not promise rollback of every running database mutation or success after an underlying restore-command failure.

### Discussion, CI and evidence limits

The only two new target conversation comments are another participant's pipeline command and its bot acknowledgment, not a new technical reply or passing result. Inline comment text is unchanged; commit associations advanced with the target SHA. No duplicate target feedback was posted. All stable IDs and original issue history are retained below.

One bounded independent restricted read/list-only SME cross-check plus coordinator revision-pinned source grounding cover this documentation-only delta and reached fixture/setup contracts. Original missing-role qualifications remain separate. No runtime/native/hardware tests, test or linter execution, CI retry, target comment/review/approval/merge or fresh full-panel verdict is claimed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html).

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-5889afa9-20261216-1830 -->
## Current line-ending correction — 2026-12-17 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `5889afa95ae7589cdcf2ac733e80a5d985df04dc` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · previous inspected HEAD `2db857d2deac0b51c9067ad24adec9687e382714`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The current change normalizes line endings in one existing unit-test file; no Python statement or assertion changes. No new blocking source defect was established in this bounded delta. Earlier independent general-role final/source qualifications remain unresolved; this update does not replace the original full review or clear hardware/external-review gates.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Previously credited console-disable/save and saved-file restoration corrections retained; no complete running-CONFIG_DB rollback guarantee claimed. |
| R2 | Previously credited asynchronous-restart/UART sequencing correction retained. |
| R3 | Previously credited standalone BMC API cleanup correction and resolved cleanup discussion retained. |
| N1 / N3 | Previously credited recovery-finally and asynchronous connection-error handling retained. |
| N2 / N4 / Q1 / Q2 | Prior availability, diagnostic-delay, conditional DUT-selector alignment and immediate-UART-failure limitations retain their existing nonblocking/conditional dispositions. |
| Coverage | Earlier required general-role final/source qualifications remain outstanding; no fresh full-panel acceptance. |

### Exact changed scope

The only changed path is [`tests/common/unit_tests/connections/unit_test_ssh_console_conn.py`](https://github.com/sonic-net/sonic-mgmt/blob/5889afa95ae7589cdcf2ac733e80a5d985df04dc/tests/common/unit_tests/connections/unit_test_ssh_console_conn.py#L159-L186). Direct revision-pinned byte comparison shows all 858 logical lines unchanged after CRLF-to-LF normalization: the previous file had 831 CRLF and 27 bare LF endings; the current file has 858 CRLF and no bare LF endings. The apparent 27 additions/deletions are solely this normalization, not new tests or runtime behavior.

The existing console-only preparation test still asserts no UART read/write/buffer clearing; the cleanup test still asserts a single transport close without prompt probing or UART I/O. The reached [`session_preparation`](https://github.com/sonic-net/sonic-mgmt/blob/5889afa95ae7589cdcf2ac733e80a5d985df04dc/tests/common/connections/ssh_console_conn.py#L194-L197) and [`cleanup`](https://github.com/sonic-net/sonic-mgmt/blob/5889afa95ae7589cdcf2ac733e80a5d985df04dc/tests/common/connections/ssh_console_conn.py#L665-L673) guards are unchanged. This credits a formatting correction, not newly executed regression coverage.

### Discussion, CI and evidence limits

The two new target comments are another participant's pipeline command and its bot acknowledgment; they do not establish a new technical response or passing result. Existing inline-comment text and review-thread dispositions are unchanged; several API commit associations advanced with the target SHA. No duplicate target feedback was posted. Earlier lint corrections and all finding history remain preserved below.

One bounded independent restricted read/list-only SME cross-check and coordinator byte/source grounding cover this newline-only change and the reached console-only guards. Complete role/final/call-range receipts are retained privately; sanitized tool-result masking is distinguished from final-text visibility. No original missing-role qualification, broader integration, hardware/runtime testing, local test/linter execution, CI retry, target comment/review/approval/merge or new source blocker is claimed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). Stable IDs and prior reasoning remain accessible below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-2db857d2-20261215-2330 -->
## Current lint-correction reconciliation — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `2db857d2deac0b51c9067ad24adec9687e382714` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · prior inspected HEAD `2693d6aa14f85f7a1dda97965806986824447af6`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The eight-line deletion across five files addresses the unused fixture import and extra final blank lines. No new blocking source defect was established in this bounded correction. Earlier independent general-role final/source qualifications remain unresolved; this follow-up does not replace the original full review or clear hardware/external-review gates.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Prior conditional console-disable/save and saved-file restoration corrections retained. Removing the redundant direct fixture import does not remove fixture registration. No complete running-CONFIG_DB rollback guarantee is claimed. |
| R2 | Prior asynchronous-restart/UART sequencing correction retained; test/helper runtime statements unchanged by this update. |
| R3 | Prior standalone BMC API cleanup correction retained; startup still depends on module cleanup. The existing target cleanup thread is now resolved, consistent with the previously inspected source fix, not independent proof of runtime testing. |
| N1 / N3 | Previously credited recovery-finally and asynchronous connection-error handling remain. |
| N2 / N4 / Q1 / Q2 | Prior host-availability, refusal diagnostic delay, conditional DUT-selector alignment and immediate-UART-failure recovery limitations retained at their existing nonblocking/conditional dispositions. |
| Coverage | Earlier required general-role final/source qualifications remain outstanding; no fresh full-panel acceptance. |

### Exact correction and evidence

The only non-whitespace deletion removes the unused `backup_and_restore_config_db_on_duts` import from BMC conftest. The fixture remains requested by [`console_switch_disabled`](https://github.com/sonic-net/sonic-mgmt/blob/2db857d2deac0b51c9067ad24adec9687e382714/tests/bmc/conftest.py#L69-L104), remains defined with module scope in [`duthost_utils.py`](https://github.com/sonic-net/sonic-mgmt/blob/2db857d2deac0b51c9067ad24adec9687e382714/tests/common/fixtures/duthost_utils.py#L58-L64), and remains exposed through the root [`pytest_plugins` registration](https://github.com/sonic-net/sonic-mgmt/blob/2db857d2deac0b51c9067ad24adec9687e382714/tests/conftest.py#L145-L168). Under the normal repository pytest entry point, this does not introduce a fixture-not-found regression. Registration is source-verified; test collection was not executed.

The remaining deletions remove final blank lines from the BMC test, UART helper, API conftest and test plan, plus BMC conftest itself. All five inspected files now end in exactly one newline, verified from revision-pinned bytes. Runtime statements, cleanup ordering and assertions otherwise remain unchanged. No unrelated upstream re-review is claimed.

### CI, discussion and evidence limits

The [latest retained pre-commit bot result](https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7762664010) reports F401 passing but EOF failures at its observation. The inspected later file bytes address those EOF symptoms; that is not a claim that the latest pipeline is green. Subsequent pipeline commands were posted by other participants, not this reviewer. Existing external Changes Requested/hardware-evidence gates remain separate. The [API-cleanup discussion](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137) is now resolved with unchanged text; no duplicate target feedback was posted.

One bounded independent restricted read/list-only SME cross-check and coordinator source grounding cover this lint-only delta and reached fixture-registration contract. Exact role/call-range/final receipts are retained privately; source-result masking is distinguished from final-text visibility. No original missing-role qualification, broader integration, hardware/runtime testing, local linter execution, CI retry, target comment/review/approval/merge or new source blocker is claimed.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). Prior reasoning and all stable IDs remain preserved below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-2693d6aa-20261215-2230 -->
## Current rebase and reached-source reconciliation — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `2693d6aa14f85f7a1dda97965806986824447af6` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · prior inspected HEAD `3c4c187e32f0f78ae0a22389c8535f352bdf4228`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The current rebase preserves the previously credited R1/R2/R3 fixes; no new PR-introduced blocking runtime defect was established in the bounded reached-source inspection. Earlier current-panel final/source qualifications remain unresolved, independently of this successful bounded follow-up. CI and external hardware-review gates also remain separate.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Prior conditional-disable/save and saved-file restoration fixes retained. `tests/bmc/conftest.py` is byte-identical to the prior inspected head. Complete running-CONFIG_DB rollback across reboot is not claimed. |
| R2 | Prior asynchronous-restart/UART sequencing fix retained. `tests/bmc/test_serial_console_auto_switch.py` and `tests/common/helpers/bmc_serial_console.py` are byte-identical to the prior inspected head. |
| R3 | Prior standalone BMC API cleanup fix retained. BMC startup still depends on its module cleanup fixture; the shared stop helper still removes server files and matching IPv4/IPv6 rules. It does not snapshot ownership of pre-existing resources. |
| N1 / N3 | Previously credited recovery-finally and asynchronous connection-error handling remain. |
| N2 / N4 / Q1 / Q2 | Prior inherited host-availability, refusal diagnostic delay, conditional DUT-selector alignment and immediate-UART-failure recovery limitations retained at their prior nonblocking/conditional dispositions. No new unconditional blocker inferred. |
| Coverage | Earlier required general-role final/source qualifications remain outstanding; this bounded SME follow-up is not a replacement full panel. |

### Reached inherited changes and grounding

The 557-file old-to-new history largely reflects upstream evolution and is not represented as a new 557-file review. The unchanged three-file BMC suite was checked with the changed reached console and cleanup contracts. The new [`LineWatch`](https://github.com/sonic-net/sonic-mgmt/blob/2693d6aa14f85f7a1dda97965806986824447af6/tests/common/connections/line_watch.py#L11-L44) detects busy-line notices while connecting; the [base console](https://github.com/sonic-net/sonic-mgmt/blob/2693d6aa14f85f7a1dda97965806986824447af6/tests/common/connections/base_console_conn.py#L47-L69) also retains authentication-disconnect reasons for Cisco busy-line classification. This is inherited global Paramiko behavior, not a new patch-local defect or runtime qualification.

`SSHConsoleConn` no longer exports the old busy-line exception, but the complete current source importer index has no remaining old-path import. `dut_utils.py` and the test importers use `line_watch`; an actual ImportError is therefore not established. Console creation forwards cancellation only to SSH, and reboot signals cancellation before dispatch; this prevents subsequent writes, not termination/join of every worker. The narrower inherited catch preserves the cancellation/busy-line exceptions rather than swallowing them as a generic probe failure.

The [shared cleanup rename and extracted fixture](https://github.com/sonic-net/sonic-mgmt/blob/2693d6aa14f85f7a1dda97965806986824447af6/tests/common/platform/device_utils.py#L1325-L1380) are consistent: `stop_platform_api_server` invokes the renamed rule-removal helper, API conftest explicitly imports the autouse fixture, and BMC retains its own startup/cleanup dependency. Importing other helpers does not silently activate that unrelated fixture. Prior N4 remains a diagnostic issue: `wait_until` catches the refusal's failure exception and eventually produces a generic reboot failure; it is not false acceptance of a refused reboot.

### CI, discussion and limits

The latest [pre-commit bot observation](https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7761299209) reports end-of-file formatting failures and an F401 fixture-import warning. Place the fixture-import suppression on the import statement and correct file endings as appropriate; no local linter, test or CI retry was run by this reviewer. Existing target questions, the API-cleanup thread and external Changes Requested/hardware-evidence gate remain the right discussion locations; no duplicate target feedback was posted.

One independent restricted read/list-only SME and a same-original missing-caller continuation were used with coordinator grounding. Complete visible finals and exact call/range audits are retained; masked source-result projections are recorded separately rather than treated as missing final text. Reached BMC fixture/test/UART code and console classes were inspected; unrelated upstream files, complete SSH unit-test source, hardware execution, integration/runtime compatibility and the missing original general-role evidence were not qualified. The source importer index, not execution of those unit tests, establishes import-path consistency.

[Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28936.html). No target comment/review/approval/merge, test/evaluator/native/DUT operation, build or CI retry was performed. Prior reasoning and all stable IDs remain preserved below.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- monitor92-changed-3c4c187e-20261215-2030 -->
## Current source correction review — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · Report: https://github.com/yxieca/sonic-review-reports/pull/92  
Inspected HEAD `3c4c187e32f0f78ae0a22389c8535f352bdf4228` · BASE `9530030a9d1998e59902f14c62842cc12063feca` · prior reviewed HEAD `1f23c3c8906dbe109074ba7e104e19e6c57d5287`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The original R1/R2/R3 source corrections below are credited, not a complete current-head panel acceptance. No confirmed current-scope blocking defect remains after grounding; external review/hardware gates remain separate.

### Current issue index and correction credit

| ID | Current disposition | Source evidence |
|---|---|---|
| R1 | Original unconditional-save and saved-file-loss defects corrected in source | `tests/bmc/conftest.py:72–108` now guards disable/save on `was_enabled`; its backup-fixture dependency restores the saved file after running-console restoration. The dependency's complete generator is in `tests/common/fixtures/duthost_utils.py:31–63`. This does not claim complete running-CONFIG_DB rollback across BMC reboot. |
| R2 | Original UART-after-boot-ID sequencing corrected in source | `_trigger_self_rebooting` yields a refusal callback without waiting for reboot; `_restart(..., reboot_timeout=0)` allows UART readers to start while the command worker remains alive (`test_serial_console_auto_switch.py:180–255,301–316,408–416`). |
| R3 | Missing standalone BMC API teardown corrected in source; resource-ownership limitations must remain explicit | BMC startup now depends on module cleanup in `tests/bmc/conftest.py:22–32`; `stop_platform_api_server` removes matching firewall rules and server files, including partial startup (`device_utils.py:1257–1289`). This cleanup is not an ownership snapshot or restoration of a pre-existing server/rule. |
| N1 | Corrected | Both PDU-cycle phases now run `_wait_bmc_up` in `finally` (`test_serial_console_auto_switch.py:381–396`). |
| N2 | Retained inherited, nonblocking initial-host-availability limitation | `switch_host` still constructs the paired host before the later power-on guard. No new regression is inferred from this unchanged pattern. |
| N3 | Corrected | `_read_restart_refusal` explicitly handles both expected Ansible connection-failure classes (`test_serial_console_auto_switch.py:158–177`). |

Additional source credit: proxy reactivation is required only when it was active before setup; power-off calls avoid the default delay; same-side console setting checks both boot IDs, and the test plan/PR body clarify scenario selection and PDU behavior. An immediate boot-ID comparison after a two-second observation is not a universal proof against delayed reboot.

### Qualification and discussion

The existing target questions at https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345 and the API-cleanup thread https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137 remain the discussion history; no duplicate target feedback was posted. The earlier external Changes Requested review remains a separate human gate. Its current-head hardware-log/skip-accounting and platform power-policy questions are not satisfied by this static source correction or by the historical PR-body pass counts. No hardware evidence is newly claimed.

No target comment/review/approval/merge, test execution, evaluator, native/DUT operation, build or CI retry was performed. Earlier reasoning and submitted-feedback receipts remain preserved below, but old open-finding wording and old action drafts are historical rather than current submission instructions.

### Bounded follow-up concerns — nonblocking

- **N4 — Refusal diagnostics/latency:** `bmc_utils.py:409–423` invokes the refusal callback inside `wait_until`; `utilities.py:152–163` catches its failure exception, so a refused restart can consume the timeout and end with a generic assertion. This still fails rather than silently accepting a refused reboot; the proposed high/P2 severity was downgraded. Record a settled refusal in the predicate and invoke its verdict outside polling. Two BMC-default-console call sites also discard the callback. These are diagnostic/recovery refinements, not a new approval condition.
- **Q1 — Conditional multi-DUT selector alignment:** BMC startup/cleanup use session `duthost`, while `platform_api_conn` selects the hardware-SKU enumerator (`device_utils.py:1293–1297`). If an admitted testbed can choose a different DUT, align these selectors; otherwise document/enforce the single-DUT precondition. No actual admitted multi-BMC failure was established, so this is not an unconditional blocker.
- **Q2 — Per-case recovery after immediate UART failure:** the host path at `test_serial_console_auto_switch.py:301–316` can exit before its recovery wait if UART EOF occurs just after asynchronous launch. Function setup and module teardown do provide recovery, so “no recovery” is incorrect; an added per-case `finally` would contain the newly opened delayed-restart window. Current evidence supports nonblocking hardening, not a demonstrated new testbed failure.

### Actual review coverage and retained limitation

Original full-review history remains preserved at the prior head. This changed-scope run used two general roles, a separate SME role and an additional shared-cleanup risk lens with read/list-only tool enforcement. The first general final is capped/masked in supported projections; the second general omitted parts of the changed source and read guidance reserved for the SME role. The risk job executed on the same model family as the second general (not the requested distinct risk model), omitted source ranges, and its complete final is unavailable. Those slots are not counted as complete current coverage. There were no non-read/list tools or out-of-packet accesses; the guidance-access deviation remains recorded rather than concealed by a replacement.

The original separate SME read all seven changed HEAD files. Its first pass failed a mistakenly staged 41,944-line direct-base comparison obligation; the same original restricted job then reconciled the correct 1,725-line merge-base PR diff and retained its complete final. Its proportional severity corrections above were independently grounded. This correction did not rerun or replace either general role. Source-result masking is distinguished from missing final text and missing reads.

The full current-head review remains held for complete original general-final retention, remaining second-general source coverage/instruction-boundary reconciliation and the risk-lens evidence gap. No unrestricted replacement panel was launched. Unrelated queues remain independent of these scoped holds.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

<!-- report92-external-review-6281793386 -->
## Current external review and author gate — 2026-12-10 UTC

**Waiting Author Response.** Target HEAD remains `1f23c3c8906dbe109074ba7e104e19e6c57d5287`. A current-head [external Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/28936#pullrequestreview-6281793386) is effective. This is another reviewer’s verdict, not an assistant-submitted target action. No report decision or second target feedback is requested for concerns already in that discussion.

The external review repeats the already-grounded persistent-save concern R1, UART timing R2 and platform-API cleanup R3, alongside existing nits and hardware qualification. It also asserts proxy-startup teardown and other platform/precondition concerns which are recorded as external claims, not new independently confirmed findings. Current R1/R2/R3 and prior submitted questions remain unchanged; the author can answer in the existing target discussions without duplicate feedback.

Earlier source findings, stable IDs, full-review coverage and discussion/submission history remain preserved. No source recommendation is changed merely from an external verdict. Historical target drafts are inactive while this external gate is unresolved; source acceptance, CI and product/hardware qualification remain separate. No target feedback, merge, native test, build or CI retry was performed.

## Historical drafts — inactive while external author gate remains

<!-- report92-r3-fixture-ownership-20261208 -->

# Current issue update — 2026-12-08

Target: https://github.com/sonic-net/sonic-mgmt/pull/28936 · reviewed HEAD unchanged: `1f23c3c8906dbe109074ba7e104e19e6c57d5287`. **Waiting Author Response.** Current source concerns R1/R2 remain; R3 below is a newly grounded concern already raised by another reviewer. Existing assistant questions remain at https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345. No duplicate target feedback or new formal verdict is needed or submitted.

## Current issue index

| ID | Priority / disposition | Next action |
|---|---|---|
| R1 | P2, open: unconditional persistent console-disable/save | Author response/fix to existing questions |
| R2 | P2, open: UART observation starts after reboot-ID wait | Author response/fix to existing questions |
| R3 | P2, open: standalone BMC test startup lacks matching platform-API server/firewall cleanup | Author response/fix in [existing external thread](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137); do not duplicate |
| N1–N3 | Prior grounded nonblocking notes retained | Optional; not additional approval conditions |

## R3 — Scope platform-API server and firewall cleanup to the new BMC consumers

**Introduced, P2; already externally raised.** The new [BMC conftest imports startup/client fixtures](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/bmc/conftest.py#L7-L10), and the new [power/reset tests request `platform_api_conn`](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/bmc/test_serial_console_auto_switch.py#L472-L502). When port8000 is initially unavailable, [the complete startup helper](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/common/platform/device_utils.py#L1193-L1250) copies an autostart/autorestart server and supervisor configuration into pmon, inserts an IPv4 or IPv6 INPUT ACCEPT rule, then reloads Supervisor. [The client finalizer](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/common/platform/device_utils.py#L1253-L1264) only closes HTTPConnection.

For a standalone run of the new BMC module, the entire84-line BMC conftest registers no corresponding cleanup. The available [module-scoped server/firewall cleanup](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/platform_tests/api/conftest.py#L19-L81) is in a sibling conftest, not automatically imported by BMC tests. Countercheck: [root plugin registration](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/conftest.py#L138-L160) loads the `tests.platform_tests.api` package; [that package](https://github.com/sonic-net/sonic-mgmt/blob/1f23c3c8906dbe109074ba7e104e19e6c57d5287/tests/platform_tests/api/__init__.py) only registers an option and does not export the sibling cleanup fixture. Thus a standalone BMC run that starts the server can leave its autostarting process/configuration and port8000 rule for later tests. This is not a claim that every combined test selection necessarily leaks; an independently collected API module can have its own cleanup.

Provide matching scoped cleanup/finalization for the resources this test run creates, including setup-failure paths, while preserving any pre-existing server/rules. Reuse an appropriately scoped existing cleanup helper or factor common ownership-aware cleanup rather than relying on a sibling module being selected. Continue the [existing reviewer thread](https://github.com/sonic-net/sonic-mgmt/pull/28936#discussion_r4834970137); no second identical question is requested.

## Evidence and retained coverage

This bounded same-head discussion reconciliation read the complete BMC conftest, complete startup/client fixture symbols, their actual test consumers, the sibling cleanup and package plugin, and the relevant root plugin-registration list. Both BMC files are newly added by the PR, confirmed via its live file inventory. Original full-panel current-head coverage and R1/R2 reasoning are carried forward; this is not a new whole-head panel. The separate CodeQL annotations were not adopted as findings. No pytest, imports, service/DUT operations, native tests, build or CI retry was run. No target write was performed.

## Historical inactive drafts — do not repeat already-posted feedback

# Editable target feedback drafts: sonic-net/sonic-mgmt #28936

> 2026-12-06: Questions were posted as a plain target comment (no formal verdict): https://github.com/sonic-net/sonic-mgmt/pull/28936#issuecomment-7467112345. Waiting Author Response; R1–R2 remain unresolved. Do not repost the same feedback. Drafts below are retained for history/reference, not a pending decision.

- **Target PR:** https://github.com/sonic-net/sonic-mgmt/pull/28936
- **Reviewed HEAD:** `1f23c3c8906dbe109074ba7e104e19e6c57d5287`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/92
- **Evidence limits:** Static-only source review (3 independent general lenses + 1 separate SME lens + coordinator grounding; no pytest, BMC, or hardware execution). Verify current target head and recent replies before posting. Nothing is submitted automatically.

---

## Draft 1: Request changes with comments (`#request-changes`)

Thanks for addressing the earlier review feedback — the `SSHConsoleConn(console_only=True)` integration, AuthType credential handling, narrow restart-refusal skip logic, mux teardown restore, and post-PDU `ensure_host_on` all look solid.

Two blocking issues remain before approval:

### Must fix

1. **`console_switch_disabled` unconditionally runs `config console disable` and `config save -y` without preserving saved config (`tests/bmc/conftest.py:55-84`)** [R1]
   - **Condition:** `console_switch_disabled` (pulled in by the module `autouse=True` fixture `restore_switch_host`) checks only whether running `CONFIG_DB` has `CONSOLE_SWITCH|console_mgmt enabled == yes` (`was_enabled`), then unconditionally runs `sudo config console disable` and `sudo config save -y` even when `was_enabled` is `False`, and in teardown runs `sudo config console enable` + `sudo config save -y`.
   - **Consequence:**
     1. On BMC images that do not ship `config console disable`, module setup fails with `RunAnsibleModuleFail` before any test runs.
     2. Even when the CLI exists and the feature is already disabled, `sudo config save -y` still executes with no teardown restore.
     3. Running an unrestricted `sudo config save -y` persists the *entire* running `CONFIG_DB` into `/etc/sonic/config_db.json`, overwriting any intentional difference between running and saved BMC configuration (and leaking across the BMC reboots in this module into later test suites).
   - **Suggested fix:** Guard disabling/saving on `was_enabled` (or active proxy state), back up `/etc/sonic/config_db.json` before `sudo config save -y`, and restore the original saved `config_db.json` in `finally` alongside restoring the running state.

2. **UART boot/panic observation starts only after `_trigger_self_rebooting()` waits for a new boot ID (`tests/bmc/test_serial_console_auto_switch.py:185-265`, `:300-316`, `:406-425`)** [R2]
   - **Condition:** `_assert_host_restart_leaves_console` (for `reboot` and `panic`) and `test_bmc_reboot_uart_shows_bmc_boot` call `_restart(..., wait=False)` and then `uart.expect_host_boot_log()` / `uart.expect_panic()` / `uart.expect_bmc_boot_log()`. However, `wait=False` only skips the trailing `wait_host_rebooted()` call; `_trigger_self_rebooting()` still blocks in `wait_until(reboot_timeout, 1, 0, _settled)` until `_boot_id_changed()` succeeds (i.e., until the host/BMC has already finished rebooting and SSH is back up).
   - **Consequence:** Nothing reads from the `SharedUart` SSH channel during the entire reboot window. Early bootloader/panic fingerprints (`GNU GRUB`/AMI, `Kernel panic`/`SysRq`, `U-Boot`) are emitted minutes before `_restart()` returns, so capture depends on unread console-server/SSH buffers surviving the full reboot without stalling or dropping — defeating the intent of `wait=False` and `pool.terminate()`.
   - **Suggested fix:** When UART observation is requested, start reading the UART immediately after dispatching the async restart (instead of blocking on `_boot_id_changed()` first), checking for restart refusal and waiting for the new boot ID alongside or after the UART expect while still cleaning up the pool in `finally`.

### Non-blocking follow-ups (optional)

- **PDU power-cycle `try/finally` (`tests/bmc/test_serial_console_auto_switch.py:381-403`)** [N1]: Unlike `test_bmc_reboot_uart_shows_bmc_boot`, `test_bmc_power_cycle_routes_console_to_bmc` does not wrap `uart.expect_bmc_boot_log()` in `try ... finally: _wait_bmc_up(duthost, boot_id_before, console_mux)`. If the UART check fails while the BMC is still booting, teardown fixtures will hit an unreachable BMC.
- **Explicit disconnect handling in `_read_restart_refusal()` (`tests/bmc/test_serial_console_auto_switch.py:166-205`)** [N3]: Catching `(AnsibleConnectionFailure, PytestAnsibleConnectionFailure)` around `async_res.get()` avoids relying on `wait_until()` swallowing the exception when SSH drops mid-reboot.
- **Pre-powered-off `SWITCH-HOST` (`tests/bmc/conftest.py:29-32`)** [N2]: `switch_host` calls `duthost.get_bmc_host()` (which gathers running `config_facts` over SSH) before `_ensure_switch_host_on` can run. Inherited from existing BMC tests, so fine to handle separately if needed.

Reviewed HEAD: `1f23c3c8906dbe109074ba7e104e19e6c57d5287` (static source review only; no live BMC/hardware execution).  
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/92

---

## Draft 2: Comment as questions without a verdict (`#questions`)

Thanks for the updates on this PR — the `SSHConsoleConn(console_only=True)` integration, AuthType credential handling, narrow restart-refusal skip logic, mux restore, and post-PDU recovery look clean. A few questions before finalizing review:

1. **`console_switch_disabled` persistent config save and `was_enabled` guard (`tests/bmc/conftest.py:55-84`)** [R1]:
   - Currently `console_switch_disabled` (used by autouse `restore_switch_host`) runs `sudo config console disable` and `sudo config save -y` unconditionally, even when `was_enabled` is `False`, and `config save -y` persists the full running `CONFIG_DB` into `/etc/sonic/config_db.json`.
   - Could we guard disabling/saving on `was_enabled` (so images without `config console disable` or with it already disabled don't fail or write `config_db.json`) and back up/restore `/etc/sonic/config_db.json` in `finally` so unrelated running-vs-saved BMC config differences are preserved across BMC reboots?

2. **UART observation timing vs `_trigger_self_rebooting()` boot-ID wait (`tests/bmc/test_serial_console_auto_switch.py:185-265`, `:300-316`, `:406-425`)** [R2]:
   - Even when callers pass `wait=False` to `_restart(...)`, `_trigger_self_rebooting()` still polls until `_boot_id_changed()` succeeds before returning, so `uart.expect_host_boot_log()`, `uart.expect_panic()`, and `uart.expect_bmc_boot_log()` only begin reading the UART after SSH is back up.
   - Should UART capture start immediately after launching the async restart (similar to the PDU case) rather than relying on unread console-server/SSH buffers retaining early GRUB/SysRq/U-Boot output across the full reboot?

3. **PDU power-cycle teardown safety (`tests/bmc/test_serial_console_auto_switch.py:381-403`)** [N1]:
   - Should both `uart.expect_bmc_boot_log()` calls in `test_bmc_power_cycle_routes_console_to_bmc` be wrapped in `try ... finally: _wait_bmc_up(duthost, boot_id_before, console_mux)` (matching `test_bmc_reboot_uart_shows_bmc_boot`) so a UART failure during boot doesn't leave the BMC unreachable for module teardown?

4. **Minor (`tests/bmc/test_serial_console_auto_switch.py:166-205` and `tests/bmc/conftest.py:29-32`)** [N3, N2]:
   - Would it be cleaner to catch `(AnsibleConnectionFailure, PytestAnsibleConnectionFailure)` explicitly around `async_res.get()` in `_read_restart_refusal()` instead of relying on `wait_until()` swallowing it?
   - Is starting with `SWITCH-HOST` powered off out of scope for `switch_host` (`duthost.get_bmc_host()` gathers `config_facts` over SSH before `_ensure_switch_host_on` runs)?

Reviewed HEAD: `1f23c3c8906dbe109074ba7e104e19e6c57d5287` (static source review only; no live BMC/hardware execution).  
Detailed report: https://github.com/yxieca/sonic-review-reports/pull/92

</details>

</details>

</details>

</details>

</details>

</details>

</details>

</details>

</details>
