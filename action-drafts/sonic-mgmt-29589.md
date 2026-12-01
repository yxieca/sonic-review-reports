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
