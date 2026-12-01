# Archived source review — target MERGED

<!-- terminal-archive-report89-20261201 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29589 · Report: https://github.com/yxieca/sonic-review-reports/pull/89

The target merged at `2026-12-01T09:50:56Z` with merge commit `558c48fec7b7b89b46d00631d18f313b2617c2cb` and reviewed HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`. Source approval was submitted before the target merged: [verified approval](https://github.com/sonic-net/sonic-mgmt/pull/29589#pullrequestreview-6126273745). No new target action was performed during archival.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Nonblocking async-launch versus observed changed-boot qualification remains unverified; merge does not demonstrate physical fallback completion. |
| N2 | Optional unexpected-exception restoration hardening remains recorded, not demonstrated fixed by merge. |
| Q1 | PDU factory availability contract clarification preserved, including unsuccessful manager construction. |

The completed original independent review and its dissent, approval receipt, static-source limits and historical conclusions are preserved below. The later external merge-risk assessment and CI/physical qualification claims were queued but not independently reconciled before target merge; they remain attributed and unresolved in the archive, not completed coverage or newly confirmed defects. Target merge retires that actionable follow-up without claiming it was performed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

<!-- report-monitor-evidence-20261201-89-618c4f7ec437a8de70a134cdf55f5e776a48a23a -->

**Historical drafts — inactive pending source/evidence reconciliation.**

**Needs Report Update — current scope/evidence reconciliation incomplete.** Observed target HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`; retained reviewed HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`. A new external merge-risk assessment requests validation before merge and adds a comparable shutdown/changed-boot implementation reference and detailed CI coverage claims. Its asynchronous launch/completion and physical qualification concerns overlap the retained nonblocking review qualifications; its additional evidence has not yet been independently reconciled. This does not establish a new blocking source defect, revoke the existing approval or authorize any test or merge.

<!-- decision-receipt-7302093537 -->

# Current reader status — approval already submitted

Source approval was submitted and verified at the unchanged reviewed HEAD. Required Azure.sonic-mgmt, Semgrep and EasyCLA checks are green; the one-approval branch requirement is satisfied, the existing source discussion is resolved/outdated, and the target reports APPROVED / MERGEABLE / CLEAN. No current source blocker or explicit dependency hold is retained. The linked target is Ready to Merge, but no merge was performed or authorized by this report state. Static-source limits, mixed severity assessments and nonblocking N1/N2/Q1 qualifications remain unchanged; physical fallback qualification was not performed.

Reviewed HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`. [Verified approval](https://github.com/sonic-net/sonic-mgmt/pull/29589#pullrequestreview-6126273745). Report: https://github.com/yxieca/sonic-review-reports/pull/89. No duplicate approval/comment is prepared.

<details><summary>Prior authorized drafts — historical, already acted on</summary>

# Human-operated target feedback drafts

No target feedback has been submitted. Recheck target revision, discussion and review permissions before manual use.

## comment

Source review found no verified merge-blocking defect in the SSH pre-upgrade reboot fallback at HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`. The existing sudo-in-command concern is addressed by Ansible become=True; target selection and immediate failure/unreachable handling match the real dispatcher. The mixed-host expected-failure path powers PDU-backed hosts back on before always-mode aborts.

Optional follow-ups (not approval conditions):
- In `.azure-pipelines/upgrade_image.py:163-178,219-278`, async poll=0 confirms launch, while the final ICMP/SSH gate does not establish a changed boot. A post-launch failed reboot can leave an unchanged reachable host. Consider recording boot identity and boundedly checking a changed boot plus readiness after the single dispatch, or keep the best-effort contract explicit. Never resend an uncertain reboot. Existing mocked controls do not establish this transition.
- The outer power-off/power-on loop at219-239 lacks finally protection for unrelated unexpected exceptions. Expected SSH/Ansible errors are handled correctly; no concrete new normal exception was demonstrated. Restoring already-disabled outlets while re-raising the original error is optional hardening, not a confirmed new stranding bug.
- `common.py:19-40` uses the existing PDU factory whose None includes absent and unsuccessfully built wiring. Distinct diagnostics could help; this does not establish a double-reboot path.

The asynchronous completion concern drew mixed independent severity assessments; grounded final severity is nonblocking, not unanimous approval. This was static source inspection only: no reviewer tests, imports, SSH/PDU/Ansible actions or physical/VS qualification. Green aggregate CI and the supplied upgrade-completion excerpt do not prove fallback execution. Report: https://github.com/yxieca/sonic-review-reports/pull/89

## approve

No merge-blocking source issue identified in this reviewed scope. The following improvements are optional and can follow separately.

Source review found no verified merge-blocking defect in the SSH pre-upgrade reboot fallback at HEAD `618c4f7ec437a8de70a134cdf55f5e776a48a23a`. The existing sudo-in-command concern is addressed by Ansible become=True; target selection and immediate failure/unreachable handling match the real dispatcher. The mixed-host expected-failure path powers PDU-backed hosts back on before always-mode aborts.

Optional follow-ups (not approval conditions):
- In `.azure-pipelines/upgrade_image.py:163-178,219-278`, async poll=0 confirms launch, while the final ICMP/SSH gate does not establish a changed boot. A post-launch failed reboot can leave an unchanged reachable host. Consider recording boot identity and boundedly checking a changed boot plus readiness after the single dispatch, or keep the best-effort contract explicit. Never resend an uncertain reboot. Existing mocked controls do not establish this transition.
- The outer power-off/power-on loop at219-239 lacks finally protection for unrelated unexpected exceptions. Expected SSH/Ansible errors are handled correctly; no concrete new normal exception was demonstrated. Restoring already-disabled outlets while re-raising the original error is optional hardening, not a confirmed new stranding bug.
- `common.py:19-40` uses the existing PDU factory whose None includes absent and unsuccessfully built wiring. Distinct diagnostics could help; this does not establish a double-reboot path.

The asynchronous completion concern drew mixed independent severity assessments; grounded final severity is nonblocking, not unanimous approval. This was static source inspection only: no reviewer tests, imports, SSH/PDU/Ansible actions or physical/VS qualification. Green aggregate CI and the supplied upgrade-completion excerpt do not prove fallback execution. Report: https://github.com/yxieca/sonic-review-reports/pull/89

</details>
