# Archived source review — target MERGED

<!-- terminal-archive-report84-20261207 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/29421 · Report: https://github.com/yxieca/sonic-review-reports/pull/84

The target merged at `2026-12-08T07:31:38Z` with merge commit `185a4433c1d65bfeec6a589ded866f7ac97cd1e8` and terminal target HEAD `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`. An assistant-submitted [source approval](https://github.com/sonic-net/sonic-mgmt/pull/29421#pullrequestreview-6235043473) at the covered terminal head is verified before target merge. This is the preserved prior approval, not new feedback or evidence that all optional notes were fixed.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Fixed in source at the reviewed terminal head: unavailable PID and unspecified namespace fail closed. Preserved original blocker and credited correction; target merge is not the basis for declaring this fix. |
| N1 | Repeated scoped IPv6 flushing remains an optional simplification, not a blocking defect; no correction inferred from merge. |
| Coverage | Original full independent source panel plus completed independent bounded correction roles and coordinator grounding preserved. No new native test or hardware qualification during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

<!-- decision7506785608-receipt -->

## Current target submission status — 2026-12-08

The prepared source approval was submitted once at `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`: [verified target approval](https://github.com/sonic-net/sonic-mgmt/pull/29421#pullrequestreview-6235043473). **Ready to Merge.** Required checks and observed checks are green, current approval is verified and GitHub reports APPROVED / CLEAN; no unresolved review thread or source blocker was found. This is report metadata only, not merge authority. Optional source notes remain nonblocking. Earlier source/publication gate statements below are historical snapshots, not instructions to repeat feedback. No target merge was performed.


**Historical prepared draft — approval already submitted; do not repeat it.**

# Current human-operated target drafts

Target: https://github.com/sonic-net/sonic-mgmt/pull/29421
Reviewed HEAD: `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`
Report: https://github.com/yxieca/sonic-review-reports/pull/84

R1 fixed in source; previous questions already submitted. Current drafts acknowledge the correction, not a duplicate request. Recheck freshness before use.

## Comment without approval

Thank you for correcting the missing-PID path. At `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`, `VMTopology.__init__` initializes `pid` to `None`, `add_mgmt_port_to_docker()` rejects an unavailable PID before interface checks, and `flush_intf_addrs()` requires an explicit PID or named namespace instead of emitting host-level flush commands. This addresses the previously raised host-address deletion concern.

The new unit tests assert missing PTF/Keysight PIDs fail before subprocess execution and an unspecified flush target emits no command. They were reviewed as source, not run. No blocking source concern remains from this review.

Nonblocking N1: `add_ip_to_docker_if()` and `add_ip_to_netns_if()` still flush global/site IPv6 twice when dual-stack is configured (first full scoped call, then `ipv6_only=True`). Removing the redundant second flush is optional and should preserve address/routing order.

Source: https://github.com/sonic-net/sonic-mgmt/blob/84bcab7f8284c59f140c5cfbb4f958a99b2c6d38/ansible/roles/vm_set/library/vm_topology.py#L596-L612 and https://github.com/sonic-net/sonic-mgmt/blob/84bcab7f8284c59f140c5cfbb4f958a99b2c6d38/ansible/roles/vm_set/library/vm_topology.py#L1868-L1895.

Static source review only. No native imports, unit/namespace/kernel tests, DUT/hardware operations, builds, or CI retries were performed by this review. The added regression tests were inspected, not executed; author-reported namespace results are not independent runtime qualification.

Reviewed HEAD: `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`. Report: https://github.com/yxieca/sonic-review-reports/pull/84

## Approve with comment

Thank you for correcting the missing-PID path. At `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`, `VMTopology.__init__` initializes `pid` to `None`, `add_mgmt_port_to_docker()` rejects an unavailable PID before interface checks, and `flush_intf_addrs()` requires an explicit PID or named namespace instead of emitting host-level flush commands. This addresses the previously raised host-address deletion concern.

The new unit tests assert missing PTF/Keysight PIDs fail before subprocess execution and an unspecified flush target emits no command. They were reviewed as source, not run. No blocking source concern remains from this review; the source change is acceptable. Integration and qualified-review gates remain separate.

Nonblocking N1: `add_ip_to_docker_if()` and `add_ip_to_netns_if()` still flush global/site IPv6 twice when dual-stack is configured (first full scoped call, then `ipv6_only=True`). Removing the redundant second flush is optional and should preserve address/routing order.

Source: https://github.com/sonic-net/sonic-mgmt/blob/84bcab7f8284c59f140c5cfbb4f958a99b2c6d38/ansible/roles/vm_set/library/vm_topology.py#L596-L612 and https://github.com/sonic-net/sonic-mgmt/blob/84bcab7f8284c59f140c5cfbb4f958a99b2c6d38/ansible/roles/vm_set/library/vm_topology.py#L1868-L1895.

Static source review only. No native imports, unit/namespace/kernel tests, DUT/hardware operations, builds, or CI retries were performed by this review. The added regression tests were inspected, not executed; author-reported namespace results are not independent runtime qualification.

Reviewed HEAD: `84bcab7f8284c59f140c5cfbb4f958a99b2c6d38`. Report: https://github.com/yxieca/sonic-review-reports/pull/84
