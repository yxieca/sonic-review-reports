# Archived source review — target MERGED

<!-- terminal-archive-report14-20261209 -->
Target: https://github.com/sonic-net/sonic-mgmt/pull/28599 · Report: https://github.com/yxieca/sonic-review-reports/pull/14

The target merged at `2026-12-10T03:22:19Z` with merge commit `5710e85b67904ceec22f76b70f09502cdd71154a` and terminal target HEAD `85661d61bfde1285ce38e062317cc65606fb8cca`. An existing [current-head approval](https://github.com/sonic-net/sonic-mgmt/pull/28599#pullrequestreview-6265281892) was reconciled without duplicate submission. Its assistant-submission provenance is not established, so no assistant-submitted approval before merge is claimed. This does not imply the report was unused or ignored.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| Q1 | Nonblocking small-prefix support question and explicit support acceptance preserved; earlier claimed skip implementation remains unverified, not silently marked fixed. |
| Coverage | Completed original independent source review, changed-scope evidence where applicable, dissent and coordinator grounding preserved below. No new source review or native execution during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

> **Existing target approval — do not repeat feedback.** The current-head review and accepted support explanation are linked in the report. Earlier drafts below are historical, not a new submission request. No new assistant target action was submitted.

# Current revision-pinned feedback

## Approve
Source review acceptable at HEAD `85661d61bfde1285ce38e062317cc65606fb8cca` within the declared IPv4 VLAN support boundary (/29 or larger address space). The reviewed BGP test bytes are unchanged from the completed original panel; independent current-claim/caller checks and grounding remain applicable.

The existing small-prefix support discussion remains nonblocking and is not repeated here. The support explanation is not evidence that an unsupported-prefix skip was implemented.

Validation is limited to source inspection and retained arithmetic controls. No native test, BGP runtime, DUT/PTF or CI retry was executed. Source acceptance does not certify runtime or CI readiness.

Supporting report: https://github.com/yxieca/sonic-review-reports/pull/14. AI-assisted source review, reviewed with a human reviewer.

## Preserved earlier draft history — not current approval text
# Current report14 support-claim drafts

## Comment
Q1 small-prefix support is partly explained, not code-fixed: the author declares IPv4 VLAN address space /29 or larger (prefix length <=29), which permits two /30 children with usable addresses. Current tests/bgp/test_bgp_dual_asn.py::BgpDualAsn.__gen_vlan_subnets/dual_asn_setup is byte-identical to the old reviewed file and has no prefix/capacity skip before subdivision and endpoint-excluding randint. A parent/30 produces empty child/31 ranges, /31 produces empty child/32 ranges, and /32 lacks two children. get_vlan_interface_info selects the first nonsecondary interface but does not guard this boundary. Please add the claimed clear unsupported-prefix guard before selection, or correct the implementation-status statement. This remains nonblocking within the declared larger-prefix contract; no standard-topology failure or universal/31 support is demanded. The original question is already posted—avoid duplicate feedback.

HEAD85661d61bfde1285ce38e062317cc65606fb8cca BASE6332386e2e0c8b5c688d2b1184c502f11a192e63 priorfull9a4ae5ec6499fd408bcb26de50a1f63e283122ea. Original full panel carried for identical test bytes; new independent general/SME current-claim/caller source checks complete. stdlibipaddress arithmetic controls only, no pytest/native imports/Ansible/DUT/PTF/network/test/build/install. Source approval is scoped, not claimed skip execution or BGP runtime validation. Report:https://github.com/yxieca/sonic-review-reports/pull/14. Check current source/replies/support contract before manual submission.

## Source approval
Source acceptable within the declared support boundary, with the nonblocking implementation-status question retained.

Q1 small-prefix support is partly explained, not code-fixed: the author declares IPv4 VLAN address space /29 or larger (prefix length <=29), which permits two /30 children with usable addresses. Current tests/bgp/test_bgp_dual_asn.py::BgpDualAsn.__gen_vlan_subnets/dual_asn_setup is byte-identical to the old reviewed file and has no prefix/capacity skip before subdivision and endpoint-excluding randint. A parent/30 produces empty child/31 ranges, /31 produces empty child/32 ranges, and /32 lacks two children. get_vlan_interface_info selects the first nonsecondary interface but does not guard this boundary. Please add the claimed clear unsupported-prefix guard before selection, or correct the implementation-status statement. This remains nonblocking within the declared larger-prefix contract; no standard-topology failure or universal/31 support is demanded. The original question is already posted—avoid duplicate feedback.

HEAD85661d61bfde1285ce38e062317cc65606fb8cca BASE6332386e2e0c8b5c688d2b1184c502f11a192e63 priorfull9a4ae5ec6499fd408bcb26de50a1f63e283122ea. Original full panel carried for identical test bytes; new independent general/SME current-claim/caller source checks complete. stdlibipaddress arithmetic controls only, no pytest/native imports/Ansible/DUT/PTF/network/test/build/install. Source approval is scoped, not claimed skip execution or BGP runtime validation. Report:https://github.com/yxieca/sonic-review-reports/pull/14. Check current source/replies/support contract before manual submission.