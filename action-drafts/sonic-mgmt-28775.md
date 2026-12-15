## Current source correction and remaining gates — 2026-12-15 UTC

<!-- monitor38-source-correction-a2b0caed-20261214-2230 -->
**Needs Report Update / Coverage Incomplete.** Target remains OPEN at HEAD `a2b0caed6978f8706aae0bfc361a43dd2961a17b` against observed `master` BASE `c6ae91c3f535820406e4ee619a8754c348b8db9c`. The earlier completed full review and current-base assessment at `90541245` are retained as historical evidence, not silently relabeled as fresh coverage of this new head/base.

### Correction credit and current issue index

The new [commit](https://github.com/sonic-net/sonic-mgmt/commit/a2b0caed6978f8706aae0bfc361a43dd2961a17b) addresses three items from the [existing external review](https://github.com/sonic-net/sonic-mgmt/pull/28775#pullrequestreview-6281542671):

| Existing review item | Current disposition |
|---|---|
| Image-feature explanation (#2) | Corrected in [traffic_generation.py:821–823](https://github.com/sonic-net/sonic-mgmt/blob/a2b0caed6978f8706aae0bfc361a43dd2961a17b/tests/common/snappi_tests/traffic_generation.py#L821-L823): CLI availability is tied to the MACsec image build, not whether MACsec is configured. The commit supplies a specific platform/image example; that runtime claim has not been independently reproduced. |
| Commit formatting (#3) | Corrected: a short subject and blank line now precede the explanatory body; DCO trailer retained. |
| Existing setup-block placement (#5, optional) | Corrected: counter clear now ends the existing `if ptype:` block, outside the egress-tracking loop. |
| Non-MACsec Snappi run / MACsec run where available (#1) | Still not evidenced by current discussion. Ordinary repository CI is not a substitute for this requested runtime path. |
| PR-body test-result placeholder (#4) | Still present. Awaiting author test evidence and description update. |
| Grounded introduced source findings | None identified in the narrow old-head → new-head correction; no synthetic finding ID assigned. |

### Source reasoning and actual coverage

Direct full-file comparison of the previously reviewed head `2fc07add58fc6ef901c97a351d926432ab0a35f7` with this head isolates the correction to the same guard/comment block. `ptype` is still computed from `--snappi_macsec`; counter clear executes once after MACsec setup and before protocol START, and is skipped for non-MACsec traffic. This consolidates a second existing guard without changing its predicate. No new blocking source finding is established.

A separate independent **SME lens** completed a bounded static delta check and reached the same narrow source conclusion; coordinator inspected the enclosing traffic path and discussion. This is not a new full panel. The visible final is retained, but the supported evidence export masks **24 of 30 tool-response contents**. Calls were restricted to read/list within the source packet, with no prohibited calls or tool errors. Those masked responses prevent complete independent source-result qualification; current Coverage Incomplete remains explicit. The broader current-base integration has not been fully requalified by this bounded correction. Unrelated upstream-versus-branch differences are not attributed to this commit.

The external Changes Requested review remains recorded against the previous head; it has not been dismissed or treated as an assistant-submitted review. Its runtime/author-response gate remains open. Required CI is observed separately and no green-CI or readiness claim is made here. No duplicate target feedback or new reader decision is needed for already-raised requests.

Historical source acceptance, external review, CI and runtime qualification remain distinct. Historical drafts are inactive until current evidence and freshness gates are resolved. No target feedback, native/DUT test, build, CI retry or merge was performed.

## Inactive historical drafts

Do not submit these historical drafts.

<details><summary>Prior draft text retained for history only</summary>

<!-- report38-external-review-6281542671 -->
## Current external review and author gate — 2026-12-10 UTC

**Waiting Author Response.** Target HEAD remains `2fc07add58fc6ef901c97a351d926432ab0a35f7`. A current-head [external Changes Requested review](https://github.com/sonic-net/sonic-mgmt/pull/28775#pullrequestreview-6281542671) is effective. This is another reviewer’s verdict, not an assistant-submitted target action. No report decision or second target feedback is requested for concerns already in that discussion.

The external review requests a current-head non-MACsec Snappi run, a MACsec run where available, and corrections to the image-feature explanation and test-result/commit metadata. These are existing runtime qualification and author-response gates, not independently verified new source defects. The prior completed source assessment remains retained; no synthetic blocker or new full-panel review is asserted.

Earlier source findings, stable IDs, full-review coverage and discussion/submission history remain preserved. No source recommendation is changed merely from an external verdict. Historical target drafts are inactive while this external gate is unresolved; source acceptance, CI and product/hardware qualification remain separate. No target feedback, merge, native test, build or CI retry was performed.

## Historical drafts — inactive while external author gate remains

<!-- required-ci-green-20261202-0130-report38-2fc07add58fc6ef901c97a351d926432ab0a35f7 -->

**Current remaining gate — Awaiting Reviewer.** Required Azure.sonic-mgmt, Semgrep and EasyCLA checks are now green at the covered head. The retained source assessment remains favorable with no blockers or grounded nits. No qualifying target approval is recorded, so reviewer action remains pending; this is not Ready to Merge and does not authorize any target feedback or merge.

# Human-operated target feedback drafts

## Comment without approval

Source review observations (`2fc07add58fc6ef901c97a351d926432ab0a35f7`): Gating `clear_macsec_counters(duthost)` behind `if ptype:` in `tests/common/snappi_tests/traffic_generation.py` (`run_traffic`) correctly avoids invoking `sonic-clear macsec` during ordinary Snappi runs while preserving MACsec counter clearing order and failure propagation when `--snappi_macsec` is set. No blocking defect or grounded code nit was retained.

Reconciled against current `master` (`9054124524da6d383a6f729ba43a5acee8bb3b70`): the `2fc07add` update adds the DCO `Signed-off-by` trailer with an identical Git tree to `10253dda`, and the guard remains semantically compatible and cleanly mergeable with recent upstream Snappi/MACsec changes (PR #28329, PR #28985). DCO is now green; Azure impacted-area CI (build `1294236`) is currently in progress and remains a separate readiness gate.

Reviewed HEAD: `2fc07add58fc6ef901c97a351d926432ab0a35f7`
Compared current BASE: `9054124524da6d383a6f729ba43a5acee8bb3b70`
Report: https://github.com/yxieca/sonic-review-reports/pull/38
Evidence limits: static-only current-base reconciliation plus preserved inert differential controls from the identical tree; no live Snappi/DUT/hardware execution. Check current target head, CI, and replies before submitting. Nothing is submitted automatically.

## Approve with comment

Source approval draft, subject to independent reader review and current CI gates (`2fc07add58fc6ef901c97a351d926432ab0a35f7`): Gating `clear_macsec_counters(duthost)` behind `if ptype:` in `tests/common/snappi_tests/traffic_generation.py` (`run_traffic`) correctly avoids invoking `sonic-clear macsec` during ordinary Snappi runs while preserving MACsec counter clearing order and failure propagation when `--snappi_macsec` is set. No blocking defect or grounded code nit was retained.

Reconciled against current `master` (`9054124524da6d383a6f729ba43a5acee8bb3b70`): `2fc07add` adds the DCO `Signed-off-by` trailer with an identical Git tree to `10253dda`, and the guard remains compatible and cleanly mergeable with recent upstream Snappi/MACsec changes (PR #28329, PR #28985). DCO is green; Azure impacted-area CI (build `1294236`) is currently in progress and remains a separate readiness gate.

Reviewed HEAD: `2fc07add58fc6ef901c97a351d926432ab0a35f7`
Compared current BASE: `9054124524da6d383a6f729ba43a5acee8bb3b70`
Report: https://github.com/yxieca/sonic-review-reports/pull/38
Evidence limits: static-only current-base reconciliation plus preserved inert differential controls from the identical tree; no live Snappi/DUT/hardware execution. Check current target head, CI, and replies before submitting. Nothing is submitted automatically.

</details>
