# Historical drafts — INACTIVE

CURRENT REVISION NOT YET QUALIFIED: target advanced from ad1cab6671165f0116c25b607cec16517ea752d7 to 84bcab7f8284c59f140c5cfbb4f958a99b2c6d38. The retained report and drafts below describe the previous revision, not a current blocking verdict. R1/N1 history and submitted questions https://github.com/sonic-net/sonic-mgmt/pull/29421#issuecomment-7466994250 are preserved. Do not copy or repost historical feedback. Current source coverage is incomplete.

# Human-operated target drafts

> 2026-12-06: Questions were posted as a plain target comment (no formal verdict): https://github.com/sonic-net/sonic-mgmt/pull/29421#issuecomment-7466994250. Waiting Author Response; R1 (P1) remain unresolved. Do not repost the same feedback. Drafts below are retained for history/reference, not a pending decision.

Target: https://github.com/sonic-net/sonic-mgmt/pull/29421
Reviewed HEAD: `ad1cab6671165f0116c25b607cec16517ea752d7`
Report: https://github.com/yxieca/sonic-review-reports/pull/84

## Request changes with comments

**P1 — Reject unavailable container PIDs before address flushing.** In `ansible/roles/vm_set/library/vm_topology.py`, `get_pid()` (2044–2057) can return `None`, and `init()` (251–258) retains it. On bind/renumber, if the host has an interface named `mgmt`, inherited pid=None checks inspect that host interface and skip creation. With IPv6 configured, the new helper (719–721,1882–1894) emits bare host `ip -4/-6 addr flush` commands. BASE emitted `nsenter -t None`, which failed before deletion. HEAD's next nsenter fails after the host addresses have already been cleared; there is no rollback.

Please fail closed on missing/invalid container PIDs before Docker checks or mutation, or require a valid container namespace for those helper calls. Keep named-netns support and link-local preservation for valid targets. Add a regression asserting unavailable containers cannot issue host flush commands. Orchestration starts the PTF before binding, but does not eliminate later stop/removal before lookup. This requires missing PID plus a host interface-name collision; no live damage or native reproduction is claimed.

**Nonblocking:** the second scoped IPv6 flush at739/765 repeats work already done by the first call; consider removing duplicate subprocesses while preserving ordering.

Source anchors: https://github.com/sonic-net/sonic-mgmt/blob/ad1cab6671165f0116c25b607cec16517ea752d7/ansible/roles/vm_set/library/vm_topology.py#L712-L725 and https://github.com/sonic-net/sonic-mgmt/blob/ad1cab6671165f0116c25b607cec16517ea752d7/ansible/roles/vm_set/library/vm_topology.py#L1882-L1894.

Static source review only; no reviewer namespace/kernel tests, native imports, hardware actions or CI retries. Candidate namespace tests are author-reported; physical results cover an earlier revision. Required checks passed; explicit optional dualtor-vpp failure remains an uninvestigated CI caveat. Reviewed HEAD: `ad1cab6671165f0116c25b607cec16517ea752d7`. Full report: https://github.com/yxieca/sonic-review-reports/pull/84

## Comment as questions

Could the Docker address path reject a missing/stopped PTF PID before interface checks and address mutation? get_pid returns None, and inherited checks then inspect the host. If a host interface is named mgmt, the new helper falls back to bare ip and flushes host IPv4/global/site IPv6 before the following nsenter -t None fails. BASE failed at nsenter before deletion. Is there a caller guarantee that excludes this state at the lookup, or can the path fail closed and gain a no-host-flush regression test?

The valid-target IPv6 link-local fix should remain. Repeated scoped flushes are an optional simplification, not a blocker.

Source anchors: https://github.com/sonic-net/sonic-mgmt/blob/ad1cab6671165f0116c25b607cec16517ea752d7/ansible/roles/vm_set/library/vm_topology.py#L712-L725 and https://github.com/sonic-net/sonic-mgmt/blob/ad1cab6671165f0116c25b607cec16517ea752d7/ansible/roles/vm_set/library/vm_topology.py#L1882-L1894.

Static source review only; no reviewer namespace/kernel tests, native imports, hardware actions or CI retries. Candidate namespace tests are author-reported; physical results cover an earlier revision. Required checks passed; explicit optional dualtor-vpp failure remains an uninvestigated CI caveat. Reviewed HEAD: `ad1cab6671165f0116c25b607cec16517ea752d7`. Full report: https://github.com/yxieca/sonic-review-reports/pull/84
