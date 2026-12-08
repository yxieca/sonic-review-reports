<!-- coverage-gate-report111-20261208 -->

> **Coverage incomplete — actions inactive.** The existing single-model source assessment below is preserved, not a completed independent multi-model review. Report-repository monitoring now owns lifecycle maintenance; the earlier pending-handoff text is historical. Required independent general/SME coverage and coordinator reconciliation remain outstanding. This report is **Needs Report Update**, not awaiting a reader decision. Source drafts are retained for history only; no hosted action page is deployed and no target feedback is authorized by this maintenance update.

# Editable feedback: sonic-mgmt #24959

**Target:** https://github.com/sonic-net/sonic-mgmt/pull/24959  
**Reviewed head:** `534b918ad160049a2309f61d5a49a574f874993b`  
**Reviewed base:** `538018fb8585d9c398e9a4a56f1f4d6cbdaf9575`  
**Report PR:** https://github.com/yxieca/sonic-review-reports/pull/111

Drafts only; nothing has been submitted. Recheck that the target is open at both reviewed revisions and that feedback is not duplicated. Q1 already exists on the target: use its existing thread, not a new repeated question. No approval draft is provided because release-scope clarification and acceptance of the validation reduction remain outstanding. No request-changes draft is warranted by the source findings. HTML is not deployed; browser interaction is unverified.

## Questions

Review note (existing-thread follow-up, no verdict):

- Q1: Following the existing release-need question at https://github.com/sonic-net/sonic-mgmt/pull/24959#issuecomment-4617922431, the old source PR was explicitly superseded by https://github.com/sonic-net/sonic-mgmt/pull/24958, which merged with the same inspected `tests/common/configlet/utils.py` exclusion. Could the backport description point at that replacement and the release-branch need be resolved in this thread? The closed predecessor alone is not evidence that the change was abandoned.
- The edit intentionally removes both values and presence of `idriver`/`ipredriver` from APP_DB snapshots in `get_dump`; it does not establish that the SerDes values converge. No new blocking source defect was established, and no runtime or independent multi-model review was performed.

Reviewed head: `534b918ad160049a2309f61d5a49a574f874993b`. Report: https://github.com/yxieca/sonic-review-reports/pull/111

AI-assisted draft for human editing; not a submitted review.

## Comment

Review note (non-blocking source assessment, not approval):

- At the reviewed head, `tests/common/configlet/utils.py` adds `idriver` and `ipredriver` to the existing APP_DB exclusion set. `get_dump` applies it to both reference and later snapshots; the remaining CONFIG_DB/STATE_DB comparisons and BGP convergence checks are unchanged. No new blocking source defect was established.
- This deliberately stops checking these two fields' values and presence, rather than fixing or proving SerDes reprogramming. The existing release-scope question remains at https://github.com/sonic-net/sonic-mgmt/pull/24959#issuecomment-4617922431; its source-reference context is clarified by merged replacement https://github.com/sonic-net/sonic-mgmt/pull/24958. Please resolve that discussion before a merge decision.
- This was a single-model static assessment, without runtime tests or independent consensus. Successful GitHub checks do not prove the omitted hardware assertions, and this comment is not an approval.

Reviewed head: `534b918ad160049a2309f61d5a49a574f874993b`. Report: https://github.com/yxieca/sonic-review-reports/pull/111

AI-assisted draft for human editing; not a submitted review.
