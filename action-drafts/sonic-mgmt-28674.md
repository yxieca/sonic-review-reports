# Current target drafts inactive — evidence qualification pending

Report: https://github.com/yxieca/sonic-review-reports/pull/42
Target: https://github.com/sonic-net/sonic-mgmt/pull/28674
HEAD `884d83d5b2004efe94a408189147690880ffc6b3` · BASE `9925ff2fdca2d133ecb053513ca6ba6360693b03`

Substantial TC7 corrections credited: staggered multi-QP cases and explicit True/False setter, required pair capacity, Q6 ACK/NAK, a hard staggered-spread floor, positive-transmit count and noncongested ordering checks. Retained R3/P1 local caller/helper API and QP-support blocker remains; helper restoration still fixes historical R2. Current evidence qualification is incomplete, so no target action is offered.

Two independent general correction-source jobs and a separate SME actually ran with the read/ls-only allowlist, followed by coordinator grounding; previous qualified coverage is reused only over verified unchanged helper/plan bytes. All visible role finals and dissent are retained. The second general role initially skipped the required helper and full author diff, then omitted one claimed diff range: two same-original missing-only continuations supplied the helper and missing diff ranges and explicitly corrected the earlier low-risk/full-read overclaims; no replacement panel was run. Its initial favorable correction assessment is not adopted as whole-test acceptance. Supported history marks the first general assistant final as display-capped and source-response history is elided/capped; current canonical final/source-response qualification is therefore incomplete. Needs Report Update / Coverage Incomplete remains, with target drafts inactive. The original completed review is preserved, not reclassified as never performed; no fresh full-transitive or runtime review is claimed.

No current request-changes/comment/approval draft is offered; do not repost existing external concerns.

## Preserved historical drafts — superseded and inactive

# Current reader drafts — R3 only; Awaiting Reviewer

R1/Q2 are already raised externally and must not be duplicated. R3 is a distinct, newly identified caller-contract blocker that has not been submitted to the target; human review of this new feedback remains pending. Therefore the controlling report state is Awaiting Reviewer, not Waiting Author Response. No target feedback is submitted by this correction.

## Request changes

R3 — New TC7 caller requires APIs missing from the restored baseline helper. At reviewed HEAD `6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9`, `tests/snappi_tests/rocev2/test_rocev2_hashing_lb.py:123` calls `build_fabric_map`, which is not defined/exported by the restored `tests/snappi_tests/rocev2/files/helper.py`. The added test also passes `pre_traffic_hook` at line193 and `wait_convergence` at line251, absent from the corresponding baseline helper signatures (`collect_flow_queue_stats` at helper1001 and `start_stop` at helper308). A configured run reaching these calls cannot use the required interface. Please provide the complete TC7-support implementation/exports and compatible hook/cleanup signatures, or adapt the new test to the supported helper while preserving existing callers. The eight-QP cases also reach a seven-entry baseline default indexing limit, so include compatible QP handling. This is static source evidence, not an executed NameError/TypeError or device-test result. Credit: restoring the helper fixes the intermediate R2 deletion/collection regression; R2 is not a current blocker.

Source: https://github.com/sonic-net/sonic-mgmt/blob/6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9/tests/snappi_tests/rocev2/test_rocev2_hashing_lb.py#L119-L130

Existing plan-acceptance and stagger questions are already raised at https://github.com/sonic-net/sonic-mgmt/pull/28674#issuecomment-7293346832 and are intentionally not repeated here.

Reviewed HEAD: 6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9
Report: https://github.com/yxieca/sonic-review-reports/pull/42
Static review only; no tests, imports or hardware operations were executed. Recheck the current target revision and replies before using this draft. Nothing is submitted automatically.

## Questions without verdict

Could you clarify or correct the new TC7 helper contract described below? This comment asks a question without a formal review verdict.

R3 — New TC7 caller requires APIs missing from the restored baseline helper. At reviewed HEAD `6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9`, `tests/snappi_tests/rocev2/test_rocev2_hashing_lb.py:123` calls `build_fabric_map`, which is not defined/exported by the restored `tests/snappi_tests/rocev2/files/helper.py`. The added test also passes `pre_traffic_hook` at line193 and `wait_convergence` at line251, absent from the corresponding baseline helper signatures (`collect_flow_queue_stats` at helper1001 and `start_stop` at helper308). A configured run reaching these calls cannot use the required interface. Please provide the complete TC7-support implementation/exports and compatible hook/cleanup signatures, or adapt the new test to the supported helper while preserving existing callers. The eight-QP cases also reach a seven-entry baseline default indexing limit, so include compatible QP handling. This is static source evidence, not an executed NameError/TypeError or device-test result. Credit: restoring the helper fixes the intermediate R2 deletion/collection regression; R2 is not a current blocker.

Source: https://github.com/sonic-net/sonic-mgmt/blob/6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9/tests/snappi_tests/rocev2/test_rocev2_hashing_lb.py#L119-L130

Existing plan-acceptance and stagger questions are already raised at https://github.com/sonic-net/sonic-mgmt/pull/28674#issuecomment-7293346832 and are intentionally not repeated here.

Reviewed HEAD: 6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9
Report: https://github.com/yxieca/sonic-review-reports/pull/42
Static review only; no tests, imports or hardware operations were executed. Recheck the current target revision and replies before using this draft. Nothing is submitted automatically.

---

## Historical drafts and prior gate — superseded

# Completed reconciliation — existing external feedback; no active submission draft

Target HEAD `6bb9a8e788c4b0585fa7b81a77e8bbc88b9c43f9` · BASE `c7401d77a0d164a5ee2763b9f5522a4b847a0c00`  
Report: https://github.com/yxieca/sonic-review-reports/pull/42

Changes requested: R2 deletion is fixed, but new R3/P1 restored baseline helper lacks the TC7 APIs/signatures required by the added test. Changes also needed before claiming TC7 plan compliance. R1/P2 acceptance criteria and promoted Q2/P2 staggered multi-QP coverage also remain open and already raised externally. Q1 remains an unexecuted measurement-validity question; Q3 pair coverage, Q4 newer ACK/NAKQ6 and Q5 newer internal-T2 scope remain explicit qualifications. No target feedback submitted.

The original three-general-plus-separate-SME review carries forward only over verified unchanged source/dependencies; the augmented helper is historical; the latest implementation is the original baseline. Two independent general follow-up passes and a separate SME follow-up, with narrowly bounded own-role missing-source/provenance corrections and coordinator grounding, complete the external-evidence scope. Independent intermediate deletion checks and latest restoration-contract checks verify only these newly changed scopes; no full source panel was restarted. All 143 required per-role source/proof packet response receipts are reconciled against pinned bytes through supported sanitized history or complete retained export text; complete visible role final texts are retained (literal sanitizer masking is preserved and disclosed, not guessed away). The initial Sonnet pass read17of37packets; only its20missing packets were repaired across two bounded own-role corrections. The helper deletion/restore sequence is recorded with R2 fixed and R3 current. Earlier plan-version misidentification was corrected, not silently carried into conclusions. No original full panel or source pass was replayed merely to retrieve records.

No duplicate target-facing draft is prepared. Existing external concern: https://github.com/sonic-net/sonic-mgmt/pull/28674#issuecomment-7293346832. All old drafts below are historical/non-actionable, including the superseded comment-only recommendation. No test/evaluator/device/CI operation in this update.

---

## Historical drafts — superseded and inactive

<!-- discussion-reconciliation-7293346832 -->

**Retained drafts — inactive pending additional-evidence reconciliation.**

**Needs Report Update — additional test-plan review evidence requires reconciliation.** A new external review at the unchanged covered HEAD `babffe9faadeb0aefe7cad1129a5659e2ef9886f` disputes test-plan compliance: TC7 load balancing: uplink/congestion acceptance criteria, multi-QP stagger requirements, pair-count coverage, per-QP traffic/ordering/loss validation, ACK/NAK priority, and internal-fabric/T2 plan coverage. Discussion: https://github.com/sonic-net/sonic-mgmt/pull/28674#issuecomment-7293346832 These are attributed review claims, not newly verified findings. Some overlap with retained questions; others require comparison with the current and originally linked plan and the actual source/evaluator. Original completed panel coverage, findings, reasoning and validation limits remain preserved; no fresh panel or runtime validation has completed for this additional evidence. Historical drafts are inactive and must not be reposted. Existing submitted feedback remains recorded without duplication.

# Human-operated target feedback drafts

## Comment without approval

Source review observations: Could the new X-QP cases reconcile expected active sender/QP names against valid returned metrics and set stagger flags explicitly for both cases? Current drop/aggregate activity acceptance is narrower than statistical hashing or message-completion qualification. Exact pandas false-pass behavior was not executed, so these remain measured-contract questions rather than proved blockers.

Completed three-general plus separate SME source review and coordinator grounding are reused at the same head. No new source panel/test or DUT/HW operation is performed by this publication.
Reviewed HEAD: babffe9faadeb0aefe7cad1129a5659e2ef9886f
Report: https://github.com/yxieca/sonic-review-reports/pull/42
Check the current target head/replies before using this edited draft. Nothing is submitted automatically.

## Questions without verdict

Could you review the following grounded questions? Could the new X-QP cases reconcile expected active sender/QP names against valid returned metrics and set stagger flags explicitly for both cases? Current drop/aggregate activity acceptance is narrower than statistical hashing or message-completion qualification. Exact pandas false-pass behavior was not executed, so these remain measured-contract questions rather than proved blockers.

Completed three-general plus separate SME source review and coordinator grounding are reused at the same head. No new source panel/test or DUT/HW operation is performed by this publication.
Reviewed HEAD: babffe9faadeb0aefe7cad1129a5659e2ef9886f
Report: https://github.com/yxieca/sonic-review-reports/pull/42
Check the current target head/replies before using this edited draft. Nothing is submitted automatically.

