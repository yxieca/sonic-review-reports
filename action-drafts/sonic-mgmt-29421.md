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
