> Discussion update; historical target drafts remain inactive. The [external round-4 review](https://github.com/sonic-net/sonic-mgmt/pull/28405#pullrequestreview-6446764566) independently raises the already-retained R5 single-queue empty-frame failure, R4 sample completeness and R3 helper prerequisite. Those concerns are already in target discussion: do not duplicate them. The prior formal Changes Requested reviews now read DISMISSED; the new review is COMMENTED, not a formal approval. Its pre-merge concerns and the report's missing original review qualifications remain distinct. No new source commit, full-panel completion or target submission is implied.

## Current weighted-share correction and author evidence — 2026-12-16 UTC

<!-- monitor35-weightshare-20261216-1330 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28405 · Report: https://github.com/yxieca/sonic-review-reports/pull/35

Observed HEAD `f30cfbef5d90c4252df1051c80b508424c935acb` · BASE `1c5ef53f5841909c9a41201fb8b01e74d3b949cb` · previous HEAD `7b615aaf8dfd170a263ff163635ebdb5d2fd3b17`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.**

### Current issue index — controlling dispositions

| ID | Current disposition |
|---|---|
| R1 | Historical flat-rate correction remains credited. |
| R2 | Direct weight-proportional comparison replaces the measured-Tx-capped expected-rate assertion. The original vacuous-oracle defect is corrected for admitted positive multi-queue rows. Sample completeness remains R4; backlog/load qualification is not established by positive Rx alone. |
| R3 | Declared helper integration prerequisite remains OPEN; no claim that the author ignored it. |
| R5 / P1 | New deterministic single-queue regression: no cross-queue rows are constructed for either single_q3 case, yet Check10 unconditionally queries the columnless frame. |
| R4 / P2 | Positive/finite sampled-rate validation remains unresolved in reduced-rank dual cases. The new filter changes the failure mode; do not repeat the old NaN-error comparison description as the current implementation. |
| N1 | Historical Tx/Rx correction retained. |
| N2 | Scenario tiering remains credited; larger-box preference is optional coverage. |
| N3 | Existing five-port diagnostic-count nit remains: ranks are2/1, not universally1/1. |
| Q1–Q5 | Earlier correction credits and source/platform qualifications retained. |
| Q6 | Two new dual-queue hardware passes credited as author-reported dependency-composed evidence. Workload-size/T2-placement confirmation remains external discussion, not a new reviewer demand. |

### Source correction, remaining limits and existing discussion

The author explicitly acknowledges and corrects the circular expected-rate calculation in the [round-3 response](https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7786393677). For each admitted egress group, the new code derives expected rates as total measured Rx multiplied by each configured weight divided by the summed weights. The previous `byq_df` water-fill table is diagnostic only; the asserted table is now `ratio_df`. Thus an unfair positive Q3/Q4 split no longer receives zero error merely because congestion-controlled Tx equals Rx. Credit that concrete correction rather than retaining R2's old code description as an unresolved defect.

**R5 — new single-queue regression (P1, introduced in this update); R4 — sampled admission remains a separate gate (P2).** At [test lines238–253](https://github.com/sonic-net/sonic-mgmt/blob/f30cfbef5d90c4252df1051c80b508424c935acb/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L238-L253), the new code discards nonpositive/nonnumeric Rx and nonpositive weights, then emits no rows when fewer than two survive. `ratio_df = pd.DataFrame(ratio_rows)` has no declared columns when empty, yet [Check10 at lines345–351](https://github.com/sonic-net/sonic-mgmt/blob/f30cfbef5d90c4252df1051c80b508424c935acb/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L345-L351) unconditionally queries `pct_err` and selects its diagnostic columns. With the actual published [`assert_queries()` implementation](https://github.com/sonic-net/sonic-mgmt/blob/f30cfbef5d90c4252df1051c80b508424c935acb/tests/snappi_tests/rocev2/files/helper.py#L733-L761) this is an undefined-column/query failure, not a proven false PASS. Even healthy `single_q3` cases have only one queue, so no ratio rows are produced; once the declared helper dependency is composed, the cross-queue check needs scenario-aware omission plus an explicit expected-queue/positive-finite sample guard. Do not mask malformed or missing dual-queue samples as a legitimate single-queue case. Positive infinity is also admitted by `>0` and can yield nonfinite derived errors; require finite inputs and outputs, without claiming the supplied hardware produced such samples. Keep positive/finite per-rank validation independent of whether within-queue spread is meaningful. This is static source reasoning; no pandas, evaluator or DUT execution was performed. The prior unconditional claim that zero samples necessarily slip through the current cross-queue predicate is superseded.

**R3 — explicit sequencing retained.** The author says #29644 must merge first, followed by a rebase and contract recheck. The current published helper remains unchanged and lacks the map/queue selection symbols and cleanup keyword required by this test. Proposed dependency-composed runs do not establish that the exact published branch contains those contracts. No workaround is demanded merely to bypass the declared sequencing.

The PR description now correctly attributes the chassis-wide modular flag to `duthosts[0]`, while the chosen box supplies its DSCP-to-TC map. The author reports `dual_q3q4` with one rank per queue, **2 passed in772.39s**, using #29644's helper plus this fix. Supplied rates159.048/79.640 compare with independent weight-derived expectations159.125/79.563 (about0.05%/0.10% error), rather than the old identically zero offered-aware table. These are useful attributed observations, not reviewer-reproduced results or single-queue validation. Positive Rx alone does not demonstrate persistent backlog in every supported workload; retain that evidence limit without inventing a separate reproduced scheduler defect. The author also acknowledges the requested descriptive squash message; no target merge is authorized here.

### Evidence, scope and reader actions

The current three-dot contribution adds only the373-line TC6 test. Its update is29additions/5deletions; the broad old-to-new history also contains upstream master changes, not all newly contributed test code. Shared RoCE helper, common snappi fixtures/helpers, QoS fixtures and snappi conftest are byte-identical to their prior reviewed versions. This bounded pass does not certify every upstream change.

A separate independent **SME lens** completed the bounded weighted-share and source-contract cross-check under platform-enforced read/list-only tools: 32packet-only source/list calls,0prohibited/outside calls,0missing/error results. Its complete unmasked final was retained through the supported sanitized export; 17tool-result bodies are masked, separately disclosed and directly source-grounded. Latest and anchored history views flag contentTruncated even though the final prose ends normally; no raw transcript store was accessed, and the complete unmasked supported export is the retained final evidence. Actual reads cover the full373-line head test and1087-line helper; prior test90–349/base helper702–1036 and selected fixture/discussion ranges were inspected, not all transitive implementation. The job used some larger-than-requested chunks; no packet/tool boundary violation occurred. No fresh full-panel acceptance is claimed. Original general-final qualifications and prior review/decision history remain preserved; this correction cross-check does not replace missing historical roles.

Existing external discussion already raises the corrected oracle and explicit dependency; no duplicate target feedback was submitted. R5 is newly source-grounded in the fix, while R4 retains its stable ID and corrected current failure mode. [Named report status page — target actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28405.html). No target comment/review/approval/merge/label, native/DUT/hardware test, build/import/evaluator or CI retry was performed. Earlier conclusions are preserved below as history, not current recommendations.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## Current external-review reconciliation — 2026-12-15 UTC

<!-- monitor35-external-round3-20261215-1330 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28405 · Report: https://github.com/yxieca/sonic-review-reports/pull/35  
Observed and inspected HEAD `7b615aaf8dfd170a263ff163635ebdb5d2fd3b17` (unchanged); BASE `512a447709f8004c802c6f22f65764ea08f0e074`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** The new [external round-3 Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/28405#pullrequestreview-6360492663) independently raises the already-retained R2 oracle-independence concern at the exact inspected revision. It explicitly withdraws its earlier suggestion that running one rank per queue alone establishes cross-queue fairness. This corrects the interpretation of external option(c), not the credited implementation or the existence of the author's four-case run. No new source commit or fresh panel is implied.

### Current issue index

| ID | Current disposition |
|---|---|
| R1 | Historical flat-rate comparison correction preserved. |
| R2 | OPEN P2: measured congestion-controlled Tx caps expected cross-queue service; round-3 external review now raises the same concern. No duplicate target feedback required. |
| R3 | OPEN integration prerequisite: #29644 supplies map/queue APIs and cleanup keyword not yet in this published composition. |
| R4 | OPEN P2: reduced-rank branch also skips positive sampled-rate validation; unchanged current-source finding. |
| N1/N2/N3 | Prior Tx/Rx correction, optional chassis-selection coverage and diagnostic rank-count nit preserved. |
| Q1–Q5 | Original sample/denominator/error/ACK corrections and attributed IB-MTU history retained. |
| Q6 | Four-case hardware evidence credited; external reviewer now rejects its earlier cross-queue-only acceptance rationale and asks for an independent demand/weight oracle plus revised dual-case rows. |
| N4 | External nonblocking prose/source nit: modular flag is read from `duthosts[0]` before box selection, not from the subsequently selected box. |

### Discussion and next useful action

The external reviewer explains that using measured Tx as offered demand can give `expected == offered == rx_rate` under no-loss DCQCN regardless of the queue split, and proposes configured demand or an independently justified weight-ratio check. This overlaps retained R2; it is not a new independent defect ID or a runtime reproduction by this report. The author-provided approximately2:1 hardware observation remains credited, but is not proof that the current oracle rejects a different split. The review also repeats the declared #29644 merge/rebase prerequisite already tracked as R3. Existing questions about4GB/rank and T2 placement remain attributed to their original reviewer.

N4 is a documentation accuracy nit, not a blocking code defect: the reviewer accepts the current pre-selection flag read and requests aligning description/commit wording. The external squash-title suggestion is not a source acceptance condition. Existing author responses and correction credits are preserved; the next useful action on already-raised R2/R3/Q6 is an author response/fix, not duplicate target comments. Original current-head R4 and collection qualifications remain independent.

No new source review is required merely to record this unchanged-head external assessment. Existing completed original and changed-scope role evidence, independent dissent, original missing-final qualification and inactive drafts remain unchanged. No target comment/review/approval/merge, test execution, evaluator, build or CI retry was performed. [Named status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28405.html). Earlier current tables below are preserved dated history where superseded.

## Inactive historical drafts — do not submit

<details><summary>Historical draft text</summary>

## Current queue/map and hardware-response reconciliation — 2026-12-15 UTC

<!-- monitor35-source-7b615aa-20261215-1130 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28405 · Report: https://github.com/yxieca/sonic-review-reports/pull/35  
Observed HEAD `7b615aaf8dfd170a263ff163635ebdb5d2fd3b17` · BASE `512a447709f8004c802c6f22f65764ea08f0e074` · previous HEAD `d8b6291adba7d1c3aa0a6c87567783badb01b002`.

**Needs Report Update / Coverage Incomplete — target action drafts inactive.** A second author update followed the master rebase. It changes one test file (59 additions,31 deletions): per-selected-box DSCP lookup, active lossy-queue selection, and explicit cross-queue-only execution when each queue has only one rank. These are substantive changes, not merely a rebase. The author also supplies a fresh four-case hardware summary on the declared helper dependency. Corrections and that evidence are credited below; the exact published branch still does not contain its required helper contracts.

### Current issue index — controlling dispositions

| ID | Current disposition |
|---|---|
| R1 | Historical flat-rate comparison corrected; no replay. |
| R2 | Retained P2 independent-entitlement concern: measured post-DCQCN Tx still caps expected cross-queue service. The intentional conditional rank-coverage change is not itself treated as a new blocker. |
| R4 | New P2 sample-validation regression: reduced-rank cases now disable the sampled-positive-rate guard as well as within-queue spread checks; zero/invalid live samples can escape the remaining NaN-error comparison. |
| R3 | Declared helper integration gate remains OPEN and expands: current branch lacks the two newly called helper symbols and still lacks the cleanup keyword. Foundation #29644 supplies proposed definitions, but has not landed. |
| N1 | Historical Tx/Rx correction preserved. |
| N2 | Prior “dual case skips despite a later six-port box” consequence is superseded: dual now executes cross-queue-only on four ports. First-box selection can still choose reduced within-queue coverage; preferring a larger box is an optional coverage improvement, not a blocking demand. |
| Q1 | Prior aggregate/rank-membership history retained; the newly disabled sampled-positive-rate guard is now tracked separately as R4. Cumulative message-completion checks are not instantaneous sample validation. |
| N3 | New grounded diagnostic nit: “1 rank/queue” is inaccurate for five-port dual_q3q4, whose cycling gives Q3two/Q4one; report actual counts or “a queue has <2 ranks.” |
| Q2/Q3/Q4 | Prior denominator/error/ACK corrections retained. |
| Q5 | IB-MTU behavior remains attributed platform evidence. |
| Q6 | Existing external option(c) implemented: one rank/queue may exercise cross-queue fairness without claiming within-queue fairness. New author four-case evidence and revised run description credited; helper-composed provenance and external reviewer disposition remain separate. |

### Credited changes and source details

- **Chosen-box map and lossy queues:** [lines130–142](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L130-L142) now request the DSCP->TC map from the selected traffic box rather than the independently selected map fixture. Requested lossy DATA queues are Q0/Q1/Q2, filtered by that map; ACK/CNP remain separate. This expresses the intended mixed-SKU correction, conditional on the declared helper implementation being present. It is not proof that the current master-based branch can execute those new calls.
- **Tiered fairness coverage:** [lines145–155](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L145-L155) allow one sender per lossless queue for cross-queue coverage, and [lines332–347](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L332-L347) add the within-queue and live-rate-positive checks only when every queue has at least two senders. This follows option(c) in the existing [round-2 external review](https://github.com/sonic-net/sonic-mgmt/pull/28405#pullrequestreview-6316670069), rather than silently presenting one-rank measurements as within-queue validation. Single_q3 with two ranks retains its within-queue checks. Four-port dual_q3q4 does not establish within-queue fairness. The earlier unconditional six-port run gate and blanket “dual cases still skip” statements are superseded.
- **R2 — oracle independence remains:** [the cross-queue call](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L228-L231) still uses the unchanged [`build_rate_fairness_by_queue()`](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/files/helper.py#L909-L957), whose offered cap comes from measured `data_tx_rate_live`. The author's observed approximately2:1 Q3/Q4 rates are useful attributed evidence of that run's behavior, but `offered == rx_rate == expected_rate` in the supplied rows is not independent proof that the oracle would reject an unfair congestion-controlled split. Existing reasoning/dissent is retained; no pandas, evaluator or device counterexample was executed here.
- **R4 — preserve sampled-positive validation independently of rank spread (P2, introduced in this update):** [lines332–343](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L332-L343) move both the rank-spread check **and** `min_rate <= 0` behind `within_queue_valid`. Four/five-port dual_q3q4 now runs with that flag false, whereas the prior revision skipped these cases. Once the declared helper dependency is integrated, zero or nonnumeric sampled rates can aggregate to zero; [the cross-queue helper](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/files/helper.py#L939-L957) assigns zero expected rates and then NaN percentage errors, while [the only remaining fairness predicate](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L321-L327) rejects only `pct_err > 30`. Such rows are not rejected by that comparison. Cumulative positive completed messages, ACK/CNP presence and zero frame loss can describe earlier traffic and do not establish positive activity during the sampled window. This permits a test result without valid live fairness evidence; it is static conditional reasoning, not an executed DUT/pandas failure or a claim that the supplied hardware run had zero rates. Keep the positive/finite sample check unconditional and gate only multi-rank spread comparisons; reject nonfinite percentage errors/nonpositive expected rates explicitly. Two independent lenses identified this regression. Another general lens endorsed the tiering and said no positive-guard regression remained; coordinator comparison of the actual moved conditional supersedes that narrower claim, without rejecting the intended cross-queue-only option.
- **N3 — diagnostic rank count (nonblocking):** [the new log text](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L346-L347) says one rank per queue whenever any queue lacks two. With five tester ports there are three lossless senders cycling Q3/Q4, so the counts are2/1. Prefer the actual counts or “at least one queue has fewer than two ranks”; this is a message-accuracy nit, not a reason to require within-queue checks on a single rank.
- **R3 — exact published versus proposed dependency:** the test's star import resolves from the current shared helper, where `prio_dscp_map_from_dut` and `select_lossy_queues` are absent from both implementation and exports. The first new [map call at line132](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L130-L142) therefore has no definition in this published composition; it would fail before traffic setup. Separately, [cleanup at line106](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L100-L109) still passes `wait_convergence=False` to the current [`start_stop()` signature](https://github.com/sonic-net/sonic-mgmt/blob/7b615aaf8dfd170a263ff163635ebdb5d2fd3b17/tests/snappi_tests/rocev2/files/helper.py#L308-L331), and catches the resulting argument-binding error before issuing the intended stop. This is a declared integration prerequisite, not evidence that the author ignored the concern or that every normal run necessarily leaks traffic. Foundation [#29644](https://github.com/sonic-net/sonic-mgmt/pull/29644) remains OPEN at `28793be9ab15593e3db77b744317787836a44714`; coordinator separately verified its proposed [queue/map helpers](https://github.com/sonic-net/sonic-mgmt/blob/28793be9ab15593e3db77b744317787836a44714/tests/snappi_tests/rocev2/files/helper.py#L1090-L1123), exports, and [cleanup signature](https://github.com/sonic-net/sonic-mgmt/blob/28793be9ab15593e3db77b744317787836a44714/tests/snappi_tests/rocev2/files/helper.py#L330-L359). Those proposed bytes were not substituted into the actual target branch and are not a completed independent review of the entire foundation. Verify landing and the exact rebased composition before clearing this gate; no unnecessary sequencing workaround is demanded.

### Author evidence and discussion

The new [author response](https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7747506783) explicitly selects external option(c), retains the helper-dependency sequencing, and says the run used #29644's helper (including receive-drain handling). The revised PR body reports **4 passed in1386.26s**, on an Arista-7060X6-64PE-B-O128400G DUT with four tester ports: both single_q3 cases have two ranks and within-queue deviations11.46%/5.77%; both dual cases have one rank per Q3/Q4 and omit within-queue checks. Supplied cross-queue rows show Q3weight20/rate159.053 and Q4weight10/rate79.637, each with offered=received=expected and0% error. This supersedes the stale two-pass/two-skip table; do not keep asking for dual execution as though no evidence was supplied. It remains author-provided, dependency-composed evidence, not a reviewer reproduction or proof that the current published branch includes those helpers. Exact tested composition and external review acceptance are not inferred from a green CI result.

Concerns remain mapped to the existing conversation; no duplicate target feedback or unsolicited review is submitted. Required Azure.sonic-mgmt, Semgrep and EasyCLA checks were observed successful after this push; source/dependency/coverage and external-review gates remain separate.

### Independent evidence, scope and reader actions

Two independent general source roles and a separate SME role ran with platform-enforced read/list-only tools for this expanded revision. All three exact runs succeeded and their call audits show 146 packet-only source/list calls, no outside/prohibited access, and no missing/error results. Complete visible finals retained for 2 of 3 roles; the remaining visible final text is qualified as incomplete, so no complete-current-panel claim is made. Supported export masks 114 tool-result bodies; masking is disclosed separately and does not by itself invalidate complete visible finals. Cited source claims were directly grounded. This changed-scope evidence does not erase the existing original general-final qualifications or certify unreviewed transitive/test-plan/dependency implementation scope. Full current-panel acceptance remains held; historical target drafts remain inactive.

Original stable IDs, correction credits, independent dissent and review/decision history remain preserved below. No target comment/review/approval/merge, native/DUT/hardware test, build/import/evaluator or CI retry was performed. [Named report status page — actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28405.html).

## Inactive historical drafts — do not submit

<details><summary>Prior draft text retained for history only</summary>

## Current rebase reconciliation — 2026-12-15 UTC

<!-- monitor35-rebase-d8b6291-20261215-1130 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28405 · Report: https://github.com/yxieca/sonic-review-reports/pull/35  
Observed HEAD `d8b6291adba7d1c3aa0a6c87567783badb01b002` · BASE `512a447709f8004c802c6f22f65764ea08f0e074` · previous HEAD `6df380429c20f6c9e02326a87fca9181a0d8df72`.

**Needs Report Update / Coverage Incomplete — historical target drafts remain inactive.** The new commit merges current master; the added TC6 test, shared RoCEv2 helper, common snappi fixtures/helpers and snappi conftest are byte-identical to their previous versions. The current three-dot contribution adds only `tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py`. The 138-file old-head-to-new-head difference is upstream history, not 138 files introduced by this test. No rebase-introduced source defect was established in this bounded assessment, and the rebase does not resolve existing concerns.

### Current issue index and detailed dispositions

| ID | Current disposition / consequence |
|---|---|
| R1 | Historical flat-rate comparison corrected; no replay. |
| R2 | Retained P2 source concern: cross-queue expected entitlement remains capped by measured post-DCQCN Tx rather than independently established offered demand/backlog. The earlier rank-count correction remains credited. |
| R3 | Declared integration dependency remains unresolved: #29644 is OPEN, and the exact current helper still lacks the finalizer's `wait_convergence` argument. A master merge alone does not supply that contract. |
| N1 | Historical Tx/Rx selection correction retained. |
| N2 | Grounded nonblocking avoidable-skip nit unchanged: first qualifying four-port box can hide a later six-port box for `dual_q3q4`. |
| Q1 | Aggregate positive-rate/membership qualifications and credited rank guards retained; no new executed dataframe or false-PASS claim. |
| Q2/Q3/Q4 | Prior denominator/error/ACK corrections retained; no new regression established. |
| Q5 | IB-MTU behavior remains attributed platform evidence, not independently reproduced. |
| Q6 | Single-box Topology-1 scope and prior documentation corrections credited; remaining workload/coverage qualifications and external reviewer disposition remain separate. |

- **R2 — independent entitlement, unchanged:** the [cross-queue caller](https://github.com/sonic-net/sonic-mgmt/blob/d8b6291adba7d1c3aa0a6c87567783badb01b002/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L203-L215) still calls [`build_rate_fairness_by_queue()`](https://github.com/sonic-net/sonic-mgmt/blob/d8b6291adba7d1c3aa0a6c87567783badb01b002/tests/snappi_tests/rocev2/files/helper.py#L909-L957) with its default measured `data_tx_rate_live` offered cap. A congestion-controlled sender rate is not independent proof of configured demand/backlog; preserve the existing concern and independent dissent rather than treating an upstream merge or a single-queue pass as its resolution. No runtime counterexample was executed here.
- **R3 — dependency contract, unchanged:** [cleanup](https://github.com/sonic-net/sonic-mgmt/blob/d8b6291adba7d1c3aa0a6c87567783badb01b002/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L100-L107) passes `wait_convergence=False`, but [`start_stop()` at this head/base](https://github.com/sonic-net/sonic-mgmt/blob/d8b6291adba7d1c3aa0a6c87567783badb01b002/tests/snappi_tests/rocev2/files/helper.py#L308-L331) still has only `api, operation, op_type, waittime`. Python argument binding therefore fails before either intended stop call reaches the helper body, and the finalizer catches/logs the exception. This does not prove a universal traffic leak after every normal run: the separate collector can already have stopped traffic; the important remaining risk is best-effort cleanup after an earlier failure. The [declared foundation #29644](https://github.com/sonic-net/sonic-mgmt/pull/29644) remains OPEN at `28793be9ab15593e3db77b744317787836a44714`. Verify its landing and actual integration before crediting R3 as fixed; do not demand an unnecessary sequencing workaround or imply the author's explanation was ignored.
- **N2 — scenario-aware selection, unchanged/nonblocking:** [selection and the later guard](https://github.com/sonic-net/sonic-mgmt/blob/d8b6291adba7d1c3aa0a6c87567783badb01b002/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L109-L137) still choose the first >=4-port box before requiring six ports for dual-queue coverage. Select using the scenario minimum or largest group to avoid a needless safe skip. This is not a new blocker or an incorrect DUT PASS.

### Discussion, bounded evidence and readiness

The existing [round-2 external review](https://github.com/sonic-net/sonic-mgmt/pull/28405#pullrequestreview-6316670069) credits rank/doc/lab corrections and retains the helper-dependency/hardware gate. The [author explanation](https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7636218931) already declares helper sequencing. Existing concerns remain mapped to that conversation; no duplicate target feedback or new reader decision is requested. The PR body's physical evidence still identifies `0e2724c` and two passed/two skipped cases; this rebase is not new physical dual-queue validation.

Coordinator verified exact source hashes and current-base helper identity. A separate independent **SME lens** completed the bounded rebase cross-check with a successful platform-enforced read/list-only run and retained final/call audit. This supplements unchanged-scope history; it does not replace missing original general-role evidence or qualify all upstream code. Supported export masks 31 of 45 tool-result bodies; masking is disclosed separately from final-text visibility, and cited source claims were directly grounded. The independent lens read the full 321-line test and 1087-line helper; common fixtures were read at L1–999,1100–1849,1900–2299, common snappi helpers at L1–350, snappi conftest at L1–219, and root conftest at L650–829,4350–4549. Other transitive/base ranges and runtime behavior remain outside this bounded pass. Full current-panel acceptance remains held by the previously recorded original general-final/coverage qualifications, not merely by sanitized tool-result masking.

Required checks observed after the push: Azure.sonic-mgmt QUEUED; Semgrep and EasyCLA successful. Those are observations, not reviewer-triggered CI runs, and not proof source/dependency/external gates cleared. No native/DUT/hardware test, import/evaluator, build, target comment/review/approval, CI retry or target merge was performed.

### Reader actions

[Named report status page — target actions inactive](https://yxieca.github.io/sonic-review-reports/sonic-mgmt-28405.html). Prior findings, dissent, author replies, decisions and complete earlier review history are preserved below; superseded current tables are historical.

## Inactive historical drafts — do not submit

<details><summary>Prior draft text retained for history only</summary>

# Inactive historical drafts — sonic-mgmt28405

Report: https://github.com/yxieca/sonic-review-reports/pull/35
HEAD `6df380429c20f6c9e02326a87fca9181a0d8df72` · BASE `97ee45ef0bd0c9c41be2a7d315a2ad51dda8e9bf`

Rank-count safeguards, documentation and single-box placement credited. R2 measured-Tx entitlement limitation retained; R3 reclassified as declared helper dependency #29644, still unlanded at the current SHA. Required CI green; original evidence qualifications and external review remain. Target actions inactive.

Two independent general and one separate SME changed-scope jobs completed with platform-enforced read/list-only tools, followed by coordinator grounding. One general initially omitted required helper ranges; its same-original missing-only continuation read the omitted source and corrected its universal traffic-leak overstatement (the normal collector already stops traffic). Its dissent that offered-aware expectation is a design limitation rather than a defect is preserved; SME retained the independent-entitlement concern. The new selector note is nonblocking after grounding, not the SME-proposed P2. Original canonical/source-response qualifications remain unresolved. The current general1 final is display-capped in supported history and redacted in sanitized export; the initial general2 terminal final was retained from visible history, while its initial export preceded completion. No canonical-byte/full-panel completeness is claimed. Needs Report Update / Coverage Incomplete remains; this bounded update does not replace or clear parked original coverage. No peer-report reads or unrestricted replacement panels were used.

## Preserved historical drafts — do not repost

<!-- report35-external-review-6299501938 -->
## Current external review and author gate — 2026-12-11 UTC

**Needs Report Update / Coverage Incomplete; external author response pending.** Target HEAD remains `0e2724cb2c02c88325591bfc1690c58cef3dce9b`. A current-head [external Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/28405#pullrequestreview-6299501938) is effective. This is another reviewer’s verdict, not an assistant-submitted target action. No report decision or second target feedback is requested for concerns already in that discussion.

The current-head external review independently raises the unsupported cleanup keyword already retained as R3 and the one-rank-per-queue blind spot already described under R2. It also asks for current-head hardware summaries and documentation corrections, and repeats outstanding scenario-placement questions. These are mapped to existing R2/R3 and Q6; no new independently confirmed source defect or false-negative claim is inferred from this review. Earlier text saying R2/R3 were not present in the inspected target conversation describes the prior inspection; that discussion snapshot is now superseded by this linked external review. The next target-side action is an author explanation or correction, not duplicate feedback. Original canonical/source-response coverage qualification remains incomplete, under its existing owner, so Needs Report Update / Coverage Incomplete remains the controlling report state.

Earlier source findings, stable IDs, recorded coverage and its explicit qualifications and discussion/submission history remain preserved. No source recommendation is changed merely from an external verdict. Historical target drafts are inactive while this external gate is unresolved; source acceptance, CI and product/hardware qualification remain separate. No target feedback, merge, native test, build or CI retry was performed.

## Historical drafts — inactive while external author gate remains

# Inactive target drafts — sonic-mgmt28405

Report: https://github.com/yxieca/sonic-review-reports/pull/35
HEAD `0e2724cb2c02c88325591bfc1690c58cef3dce9b` · BASE `9925ff2fdca2d133ecb053513ca6ba6360693b03`

Needs Report Update / Coverage Incomplete. Prior flat-rate correction credited; R2 circular entitlement and R3 cleanup mismatch remain current source concerns. No submit-ready draft or approval is offered.

Two independent general and one separate SME changed-source assessments ran with read/ls-only tools, followed by coordinator grounding. Their complete visible final text and original dissent are retained, but supported history marks the general final messages as display-capped and source-response exports contain sanitization elisions. Canonical original-final/source-response qualification is not claimed complete. A same-original general follow-up read the two previously omitted empty review/thread files and corrected the earlier no-gaps overclaim; it is not a replacement panel. Needs Report Update / Coverage Incomplete remains until the retained-evidence qualification is resolved. No submit-ready target draft is offered.

## Preserved historical drafts — do not repost

# Completed review — 2026-12-01; existing questions await author response

Target HEAD `90125a5622a28de95d79c22d240fa1b887d33a8d` · BASE `e79fc2631600dac338ea9bb4ecd88096eb5d476a`  
Report: https://github.com/yxieca/sonic-review-reports/pull/35

Bounded additional-evidence review and required record collection are complete at the unchanged target revision. R1 remains open and already raised. N1 and Q1/Q2 retain their nonblocking qualifications; Q3–Q6 corroborate source-to-plan differences requiring scope clarification, not newly demonstrated P1 runtime defects. No approval or new target feedback is implied.

Two independently executed general follow-up passes, a separately executed SME follow-up and coordinator grounding complete the additional-evidence scope. Each source worker successfully read all34 bounded packets. All102 per-role packet responses are now reconciled against pinned packet/source bytes using supported sanitized history or retained export evidence; complete original final text for each role is retained. The final-text audit distinguishes a complete visible final text block from an enclosing history response that flags truncation of other content. Export elisions were collection issues, not proof of unread source. No source worker or original panel was rerun to collect the records. Earlier full-panel coverage carries forward only over verified unchanged bytes and dependencies.

R1 is already submitted; no duplicate feedback draft. N1 is nonblocking; Q1/Q2 remain unexecuted validation questions, Q3–Q6 source/plan scope clarification. No new target-facing draft is prepared. Historical drafts below must not be copied/reposted. Existing feedback: https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7177731221. The source-record qualification hold is cleared; author/source gate remains. No tests or target action in this update.

---

## Historical drafts and intermediate collection hold — superseded/non-actionable

# Current state — 2026-12-01: no actionable target draft

Report: https://github.com/yxieca/sonic-review-reports/pull/35  
HEAD `90125a5622a28de95d79c22d240fa1b887d33a8d` · BASE `e79fc2631600dac338ea9bb4ecd88096eb5d476a`

R1 remains open and already raised. Additional source-to-plan differences are now independently corroborated, but the external false-PASS assertions and P1 severities are not adopted without the actual evaluator. Complete evidence-record qualification remains pending; drafts stay inactive.

R1 remains open/already raised; N1 metric wording and Q1/Q2 evaluator questions remain nonblocking. Q3 error policy, Q4 ACK/NAKQ6, Q5 IBMTU and Q6 mixed/scenario/counter/volume/T2 coverage are source-to-plan questions, not newly proven runtime failures. Do not copy the historical R1 request again. No additional target-facing draft is prepared while complete evidence qualification remains pending.

Two independent general follow-up passes, a separate SME follow-up and coordinator grounding inspected the bounded additional-evidence scope. All three workers successfully read all34 small source packets; this is not an unread-source claim. Complete conclusions for two roles are retained, and the other conclusion is visible through exact sanitized history. Some exported public-source response text is elided, and complete canonical per-role response/final retention has not yet been established. Exact small-response history retrieval can recover content; that remaining collection task is not claimed impossible. No new full-coverage clearance or full-panel approval is asserted. The original completed source review and model/run evidence are preserved, not replayed.

Existing target receipt: https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7177731221. No target action was submitted by this update. All copy/submission controls remain inactive.

---

## Historical draft source — non-actionable, do not repost

<!-- discussion-reconciliation-7293244864 -->

**Retained drafts — inactive pending additional-evidence reconciliation.**

**Needs Report Update — additional test-plan review evidence requires reconciliation.** A new external review at the unchanged covered HEAD `90125a5622a28de95d79c22d240fa1b887d33a8d` disputes test-plan compliance: TC6 fairness: loss/protocol-error acceptance, zero or absent live-rate samples and Tx/Rx selection, CNP counter validity, ACK/NAK priority, IB MTU, and mixed-priority/PFC/ECN/volume/T2 plan coverage. Discussion: https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7293244864 These are attributed review claims, not newly verified findings. Some overlap with retained questions; others require comparison with the current and originally linked plan and the actual source/evaluator. Original completed panel coverage, findings, reasoning and validation limits remain preserved; no fresh panel or runtime validation has completed for this additional evidence. Historical drafts are inactive and must not be reposted. Existing submitted feedback remains recorded without duplication.

> **Feedback already submitted:** https://github.com/sonic-net/sonic-mgmt/pull/28405#issuecomment-7177731221. The original revision-bound drafts below are retained as history; do not repost identical feedback.

# Self-contained reader drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/35

Reviewed target head: `90125a5622a28de95d79c22d240fa1b887d33a8d`. Existing issue dispositions, coverage limits and target-feedback receipts remain unchanged. This presentation update submits no target feedback.



## Questions without verdict

Questions for correction or explanation; no formal verdict.

**P2 — establish per-rank entitlement before raw cross-queue fairness.** `tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py:81–107,128–141,195–200` accepts at least four ports, cycles senders over Q3/Q4, and compares raw rates to one 30% spread bound without checking weights/entitlement. With five ports, four senders split 2:2 and weights20:10, correct weighted within-queue sharing gives33.33/16.67/33.33/16.67, a50% raw spread incorrectly rejected. Verify/select equal per-rank entitlement or retain within-queue fairness and normalize cross-queue expectations by weights and sender counts; do not merely increase tolerance. Exact four-port selection alone still needs the2:1 weight premise. This is a prerequisite/oracle mismatch, not an independently observed RoCE hardware failure. Optional live-positive-sample and zero/missing CNP-denominator questions remain unexecuted qualifications, not extra blockers.

Source: https://github.com/sonic-net/sonic-mgmt/blob/90125a5622a28de95d79c22d240fa1b887d33a8d/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L81-L107

Reviewed target head: `90125a5622a28de95d79c22d240fa1b887d33a8d`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/35.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Request changes with comment

Request-changes reader draft for the retained findings below.

**P2 — establish per-rank entitlement before raw cross-queue fairness.** `tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py:81–107,128–141,195–200` accepts at least four ports, cycles senders over Q3/Q4, and compares raw rates to one 30% spread bound without checking weights/entitlement. With five ports, four senders split 2:2 and weights20:10, correct weighted within-queue sharing gives33.33/16.67/33.33/16.67, a50% raw spread incorrectly rejected. Verify/select equal per-rank entitlement or retain within-queue fairness and normalize cross-queue expectations by weights and sender counts; do not merely increase tolerance. Exact four-port selection alone still needs the2:1 weight premise. This is a prerequisite/oracle mismatch, not an independently observed RoCE hardware failure. Optional live-positive-sample and zero/missing CNP-denominator questions remain unexecuted qualifications, not extra blockers.

Source: https://github.com/sonic-net/sonic-mgmt/blob/90125a5622a28de95d79c22d240fa1b887d33a8d/tests/snappi_tests/rocev2/test_rocev2_qp_fairness_dcqcn.py#L81-L107

Reviewed target head: `90125a5622a28de95d79c22d240fa1b887d33a8d`. Retained source evidence and its stated scope/coverage are reused; this audit executed no candidate code, native tests, build, device, service or network payload validation. Supporting report: https://github.com/yxieca/sonic-review-reports/pull/35.

Check current revision and replies, and avoid duplicating existing feedback. This editable draft does not submit anything automatically.



## Prior draft history

The prior wording is preserved in the preceding report commit. This update expands author-facing explanations only; it does not change findings, severity, source coverage, target verdict or submission state.

</details>

</details>

</details>

</details>
