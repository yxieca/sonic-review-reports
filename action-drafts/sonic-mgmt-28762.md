<!-- readiness-39-20261230 -->
## Current readiness — 2026-12-30 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28762 · Report: https://github.com/yxieca/sonic-review-reports/pull/39

Covered HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6`.

**Ready to Merge.** Formal required Azure.sonic-mgmt, Semgrep and EasyCLA checks now pass. All other observed checks are successful/skipped; the earlier failed-Azure snapshots below are superseded. The target remains OPEN, non-draft and mergeable. [Existing current-head source approval](https://github.com/sonic-net/sonic-mgmt/pull/28762#pullrequestreview-6382935134) is still active; do not submit duplicate feedback.

The current-head approval is from an account verified as a repository administrator. Under the repository bot's [published coverage rule](https://github.com/sonic-net/sonic-mgmt/pull/28762#issuecomment-7397472311), an active current-head administrator approval qualifies all changed paths. The bot's older 0-of-1 snapshot applies to the prior head and is not a current coverage count. No effective Changes Requested review, unresolved technical thread, source blocker, dependency hold or conflict was found. **Ready to Merge is report status only, not merge authorization.**

G1 remains corrected in inherited current source; original full review and bounded current-scope evidence are reused, not rerun. Attributed NH-4010 no-regression evidence does not establish NH-42 hardware qualification.

No new source panel, target comment/review, approval, merge, CI retry, build or native test was performed. Historical drafts below are audit material, not instructions to resubmit. Report archival waits for a terminal target.

<details><summary>Historical draft — prior CI statements superseded; no duplicate feedback</summary>

<!-- report-decision-sync-7790131861 -->
## Current target feedback — 2026-12-17 UTC

**Source approval submitted and verified at HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d`.** [Approval receipt](https://github.com/sonic-net/sonic-mgmt/pull/28762#pullrequestreview-6382935134). The exact published approval draft and its evidence limits were used; this does not assert new tests, source coverage or hardware qualification. The original source findings, correction credit and dated history remain preserved below. Feedback has already been submitted; do not duplicate it.

**Remaining gate: Waiting CI.** Required `Azure.sonic-mgmt` is failed; Semgrep and EasyCLA pass. The failure was not diagnosed or retried. Prior author-reported NH-4010 no-regression evidence remains distinct from NH-42 hardware qualification. No target or report merge, CI retry, build or native test was performed.

Target: https://github.com/sonic-net/sonic-mgmt/pull/28762 · Report: https://github.com/yxieca/sonic-review-reports/pull/39

Covered HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6`.

---

<!-- monitor39-author-evidence-7764950051 -->
### Author discussion reconciliation — 2026-12-16 UTC

The [author follow-up](https://github.com/sonic-net/sonic-mgmt/pull/28762#issuecomment-7764950051) confirms the already-reviewed `729885ab1` prefix change and upstream rebase; target HEAD and BASE are unchanged. G1 stays corrected in inherited source, not attributed to the prefix-only patch. The request for renewed external approvals is not itself an approval; the prior-head approval and dismissed review remain distinct from current-head clearance.

The current PR description supplies **author-reported** 202611 evidence: two all-port storm cases passed in 190 seconds on `lt2-min`, plus five passing/one skipped pre/post checks. It explicitly limits that run to no-regression coverage: the fanout is NH-4010, so it does not exercise the edited NH-42 fallback. Listed NH-42 lookup outputs are author-reported off-hardware checks, not measured NH-42 hardware storm qualification. The listed DUT image is `202605.Nexthop.396196-2f8e1f14ad8`; the stated test branch must not be conflated with independently verified release-image qualification. No tests or CI retries were performed by this monitor, and no new source review is claimed for a discussion-only corroboration at unchanged source revisions.

Source recommendation, corrected G1 disposition and completed original/bounded source coverage are unchanged. The historical release-applicability question is now answered to this limited author-reported no-regression extent; no backport PR or broader release qualification is inferred. Formal required Azure CI remains queued; Semgrep and EasyCLA pass. The report remains Awaiting Reviewer, with no target feedback submitted.

---

<!-- monitor39-changed-729885ab-20261215-2130 -->
## Current source reconciliation — 2026-12-16 UTC

Target: https://github.com/sonic-net/sonic-mgmt/pull/28762 · Report: https://github.com/yxieca/sonic-review-reports/pull/39  
Inspected HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d` · BASE `ebbd23da7a9733c856c2cbb57c41e71d4e7db5b6` · prior reviewed HEAD `d5bc80720c7438cc48033976442cabb576ac5ac8`.

**Source-favorable; Awaiting Reviewer.** G1 is corrected, no new blocking source finding was established, and the original full review plus bounded current-scope reconciliation is retained. Target feedback remains unsubmitted; CI and external approval readiness are separate.

### Current issue index

| ID | Current disposition | Evidence |
|---|---|---|
| G1 | Corrected in the inherited current source; no longer an open exact-T2 blocker | `PFCStorm.start_storm`/`stop_storm` ensure deployment before template selection; the exact-T2 CPU branches now require an absent chip name, and a selected XGS generator uses the matching ASIC start/stop templates. |

### Correction credit and scope separation

The earlier conditional G1 was valid at the old reviewed revision. It is not being withdrawn as a false positive: the current inherited helper has changed. At [the current helper](https://github.com/sonic-net/sonic-mgmt/blob/729885ab1d4ff481f4e32ab0c3be56ac90bd276d/tests/common/helpers/pfc_storm.py#L243-L286), deployment resolves and stores the chip and executable together, resets the requested executable for a non-XGS fanout, and records the deployed peer. Both start and stop call `_ensure_pfc_gen_deployed` before selecting their template (`429–444`). The [exact-T2 branches](https://github.com/sonic-net/sonic-mgmt/blob/729885ab1d4ff481f4e32ab0c3be56ac90bd276d/tests/common/helpers/pfc_storm.py#L355-L399) choose CPU templates only without a chip name; recognized Broadcom XGS fanouts instead use `pfc_storm_arista_sonic.j2` and its matching stop template. Their `-c/-o` arguments match the XGS parser rather than the old incompatible `-t/-s/-n` combination.

This correction is already present in the captured current base; it is not falsely credited to this PR's prefix-only patch. The current merge-base PR diff changes only the fallback mapping from `NH-4210-F-O256` to `NH-42` with an explanatory comment (`47–49`). The whole helper at captured base reconstructs HEAD exactly with that replacement/comment. The 780-file old-to-new history largely reflects upstream evolution and is not represented as a new 780-file source review. No new defect is established merely from a hypothetical unsupported SKU sharing the prefix; physical family coverage and actual storm generation remain unmeasured.

### Discussion, CI and evidence limits

The new target comments are an external CI-run command and its bot acknowledgment, not a technical rebuttal or proof of a fix. The historical release-applicability question remains visible; no backport or release qualification is inferred. The previously current approval is now dismissed, while another approval refers to the old head. Neither is represented as a new current-head approval. Formal required checks show Azure queued and Semgrep/EasyCLA successful at this observation; this does not establish completed CI or qualified external review.

The completed original three-general-plus-separate-SME review and all earlier reasoning remain preserved below. This update reuses that original coverage and adds a bounded independent SME source cross-check plus coordinator grounding for the one-file patch and reached inherited correction, not a fresh full panel. No tests, parser/render evaluators, builds, hardware/DUT operations, CI retries, target feedback, approval or merge were performed. Historical synthetic validation belongs only to its original revision and is not claimed rerun here.

The bounded SME completed with a fully visible retained final and full changed-helper read coverage; all 43 observed calls were read/list within the pinned packet. Thirty-five source-result projections were masked, which is recorded separately from call-range evidence and the complete final. The CPU generator was inspected through its option definitions, not claimed read in full. Coordinator source inspection independently confirmed the exact-base reconstruction, deployment/template order and nonblocking limits. No omitted changed helper range remains.

### Human-operated target actions

[Comment without approval](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28762.html#comment) · [Approve with comment](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28762.html#approve). These editable drafts do not submit anything; recheck current revision and discussion before use. The old Questions/Request-changes drafts are historical and inactive.

## Current editable target drafts

### Comment without approval

Source assessment only; no formal verdict.

Source review of HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d`: no remaining blocking source finding was established in the inspected patch. The earlier G1 exact-T2 executable/template mismatch is corrected in the inherited current helper: start/stop ensure deployment before template selection, CPU exact-T2 templates require an absent chip name, and XGS deployment selects the matching ASIC templates. The current patch broadens the fallback hardware-SKU prefix to NH-42; the inherited fix is not attributed to that one-line change.

Evidence: https://github.com/sonic-net/sonic-mgmt/blob/729885ab1d4ff481f4e32ab0c3be56ac90bd276d/tests/common/helpers/pfc_storm.py#L243-L286 and #L355-L444. Original completed source review reused with a bounded independent SME correction cross-check and coordinator grounding; no new tests, template/parser execution, builds or hardware qualification. CI and qualified external review remain separate gates.

Supporting report: https://github.com/yxieca/sonic-review-reports/pull/39. Recheck the target revision and discussion before submission; do not duplicate prior feedback.

### Approve with comment

Source review of HEAD `729885ab1d4ff481f4e32ab0c3be56ac90bd276d`: no remaining blocking source finding was established in the inspected patch. The earlier G1 exact-T2 executable/template mismatch is corrected in the inherited current helper: start/stop ensure deployment before template selection, CPU exact-T2 templates require an absent chip name, and XGS deployment selects the matching ASIC templates. The current patch broadens the fallback hardware-SKU prefix to NH-42; the inherited fix is not attributed to that one-line change.

Evidence: https://github.com/sonic-net/sonic-mgmt/blob/729885ab1d4ff481f4e32ab0c3be56ac90bd276d/tests/common/helpers/pfc_storm.py#L243-L286 and #L355-L444. Original completed source review reused with a bounded independent SME correction cross-check and coordinator grounding; no new tests, template/parser execution, builds or hardware qualification. CI and qualified external review remain separate gates.

Supporting report: https://github.com/yxieca/sonic-review-reports/pull/39. Recheck the target revision and discussion before submission; do not duplicate prior feedback.


<details><summary>Inactive prior draft history — do not submit</summary>

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/39

Reviewed target head: `d5bc80720c7438cc48033976442cabb576ac5ac8`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**P2 — exact-T2 generator/template mismatch for newly recognized NH-4210 variants.** `tests/common/helpers/pfc_storm.py:39,190–195,278–314,439–454` deploys the XGS executable for newly recognized NH-4210 SKUs on exact `t2`, but still selects the CPU start/stop templates `pfc_storm_sonic_t2.j2` and its stop counterpart. Their -t/-s/-n options are rejected by the XGS parser before storm generation; the all-port caller then waits for a storm never started. Pair executable with compatible start/stop templates, preserve the T2 CPU executable if intentional, or explicitly exclude unsupported topology. This newly affects variants such as P128-C1; the O256 mismatch is inherited. LT2 controls are compatible and are not claimed broken. Source/retained renderer evidence is not a lab-incidence or hardware measurement.

Source: https://github.com/sonic-net/sonic-mgmt/blob/d5bc80720c7438cc48033976442cabb576ac5ac8/tests/common/helpers/pfc_storm.py#L278-L314

Reviewed target head: `d5bc80720c7438cc48033976442cabb576ac5ac8`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/39.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**P2 — exact-T2 generator/template mismatch for newly recognized NH-4210 variants.** `tests/common/helpers/pfc_storm.py:39,190–195,278–314,439–454` deploys the XGS executable for newly recognized NH-4210 SKUs on exact `t2`, but still selects the CPU start/stop templates `pfc_storm_sonic_t2.j2` and its stop counterpart. Their -t/-s/-n options are rejected by the XGS parser before storm generation; the all-port caller then waits for a storm never started. Pair executable with compatible start/stop templates, preserve the T2 CPU executable if intentional, or explicitly exclude unsupported topology. This newly affects variants such as P128-C1; the O256 mismatch is inherited. LT2 controls are compatible and are not claimed broken. Source/retained renderer evidence is not a lab-incidence or hardware measurement.

Source: https://github.com/sonic-net/sonic-mgmt/blob/d5bc80720c7438cc48033976442cabb576ac5ac8/tests/common/helpers/pfc_storm.py#L278-L314

Reviewed target head: `d5bc80720c7438cc48033976442cabb576ac5ac8`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/39.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.

</details>

</details>
