# Retired target drafts — terminal target

Target https://github.com/sonic-net/sonic-sairedis/pull/2114 merged at 2026-12-23T20:19:11Z. Report: https://github.com/yxieca/sonic-review-reports/pull/144. No active target actions. Bounded R1 source correction is qualified; original independent-general/full-review coverage remains incomplete.

<details><summary>Retired historical drafts — not submission instructions</summary>

# Target merged — actions retired; full-review evidence remains incomplete

<!-- monitor-terminal144-20261223-1230 -->
Target: https://github.com/sonic-net/sonic-sairedis/pull/2114 · Report: https://github.com/yxieca/sonic-review-reports/pull/144

The target merged externally at `2026-12-23T20:19:11Z`, terminal HEAD `5a95f6c1c3607c8077d3adb4003f8867fec68c46`, merge commit `851918f6f256ea56625a909e59faad2e157e1287`. This is the latest coordinator-inspected revision, not a fully qualified independent-panel revision. No verified assistant-submitted approval preceded merge. This does not establish that the report was unused or ignored.

## Terminal finding outcomes and remaining archival gate

| ID | Terminal disposition |
|---|---|
| R1 | Correction credited in coordinator-inspected source: ES same-port learning now requires committed PRIMARY, with AUTO/false suppression assertions before the PRIMARY positive control. The bounded independent final agrees, but its source-result qualification remains held; target merge does not fill that evidence gap. |
| N1 | Retained nonblocking 802.1D SET-versus-packet VLAN-key aging concern; no correction inferred from target merge. |
| N2 | Retained nonblocking dynamic-FDB flush side effect before a bridge-port removal can fail; no correction inferred from target merge. |
| N3 | Retained nonblocking manifest/source-count provenance clarification; historical evidence is not current qualification. |
| Coverage | Original first-general and separate SME evidence, original dissent and dated history remain retained. The original second-general pass is excluded from qualifying coverage because of calls outside the enforced read/list-only assignment. An execution-compliant independent general pass and final coverage reconciliation remain missing. The bounded R1 supplement additionally has12 masked source-result bodies; its complete final and paired packet-only calls do not qualify unreadable source results. |

**Ready to Archive / Coverage Incomplete.** Archival merge is held because this is not a verified completed full review. The original source-review owner retains the missing-evidence obligation; the hourly monitor owns report/page lifecycle completion. The report and branch remain open. The unique temporary page and all target actions are retired; all earlier links and drafts below are historical, not submission instructions. External approval and target merge do not restore missing coverage or establish that a concern was fixed. No target feedback, native tests, CI retry, replacement panel or target merge was performed by this lifecycle update.

## Historical drafts — inactive

# Inactive historical drafts — inspected HEAD 5a95f6c1c3607c8077d3adb4003f8867fec68c46

The R1 correction is present in coordinator-inspected source: ES same-port learning now requires committed PRIMARY, and tests assert suppression after AUTO/false before an explicit PRIMARY positive control. The bounded independent final agrees, but its source-result evidence remains incomplete because supported collection masks source bodies. That new evidence hold and the original independent-general coverage gap remain open; the report stays Needs Report Update / Coverage Incomplete with inactive target drafts.

Report: https://github.com/yxieca/sonic-review-reports/pull/144

R1 is addressed in coordinator-inspected source; the new independent source-result evidence hold remains open. No actionable target-submission draft is provided while the original full-coverage gap remains open. N1/N2/N3 stay nonblocking and retain their historical evidence.

<details><summary>Earlier drafts — do not submit; earlier R1 wording superseded</summary>

# Inactive historical drafts — inspected HEAD 3b6787633400c7648683b501ee5a42b5103ea9a0

The rebase exposes an ES-protection state mismatch: returning the requested mode to AUTO (or clearing the deprecated switchover control) retains the committed PROTECTION path, but the FDB predicate resumes local learning. New Bazel source registrations are consistent. The report remains HELD / Coverage Incomplete because the original independent-general coverage gap is unchanged; target drafts remain inactive.

Report: https://github.com/yxieca/sonic-review-reports/pull/144

No current target-submission draft is authorized by this page. R1 is documented in the report; complete original coverage and reconcile the whole scope before preparing actionable feedback.

<details><summary>Earlier drafts — do not submit</summary>

> **INACTIVE — Coverage Incomplete.** Original final-text recovery is verified: all three full original finals are retained. The restored full-compliance claim is nevertheless superseded: the second general reviewer made 11 tool-search calls outside the exact read/ls-only assignment. That pass is excluded from qualifying coverage. The first general and separate SME evidence, original findings, dissent and prior coordinator reasoning remain retained; there is no fully qualified current panel recommendation. One execution-compliant independent general pass and final coverage/grounding reconciliation remain missing. Current recommendation HELD; target-action drafts inactive. No replacement panel, target feedback, native test or CI retry was started.

The draft text below is retained as historical analysis only, not authorized current feedback.

# Human-operated target drafts

Target: https://github.com/sonic-net/sonic-sairedis/pull/2114
Reviewed HEAD: `f21ed6676be0d052dd2e6f485ea20421c438eef9`
Report: https://github.com/yxieca/sonic-review-reports/pull/144
Updated: 2026-12-09

## Historical approve draft (`#approve`)

```markdown
Reviewed at `f21ed6676be0` (static source review only; all 21 CI checks passing).

Looks good — clean, well-tested fixes across `vslib` FDB learning/aging/MAC move, EVPN ES peer static-entry conversion, bridge-port-list consolidation, VXLAN P2P tunnel oper status, and capability buffer-overflow counts.

Two optional nonblocking follow-ups (fine to address separately):
1. **`vslib/SwitchStateBaseFdb.cpp:292-326` (`updateFdbInfoOnSet`)**: `FdbInfo::operator<` keys `m_fdb_info_set` by `(mac_address, m_vlanId)`, and `updateFdbInfoOnSet()` populates `m_vlanId` only when `bv_id` is `SAI_OBJECT_TYPE_VLAN`. For an 802.1D sub-port bridge (`SAI_OBJECT_TYPE_BRIDGE`), `m_vlanId` stays `0`, while the packet path keys by ingress VLAN tag/PVID, so a SET-to-dynamic 802.1D entry can expire unrefreshed. Resolving `SAI_BRIDGE_PORT_ATTR_VLAN_ID` for sub-ports (or matching by `fdbEntry` on erase) would close that gap.
2. **`vslib/Sai.cpp:382-392` (`Sai::remove`)**: `flushLearnedOnBridgePort()` runs whenever `getObjectReferenceCount(bridgePortId) > 0`, so a failed `remove()` on a bridge port still referenced by a VLAN member or static FDB entry will already have flushed dynamic FDBs as a side effect.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/144
```

## Historical comment draft (`#comment`)

```markdown
Reviewed at `f21ed6676be0` (static source review only; all 21 CI checks passing).

The main 802.1Q FDB learning/aging/MAC-move, EVPN ES peer, bridge-port-list, and VXLAN P2P tunnel oper-status changes look solid. Two nonblocking follow-ups worth checking:
1. **`vslib/SwitchStateBaseFdb.cpp:292-326` (`updateFdbInfoOnSet`)**: `m_fdb_info_set` is keyed by `(mac_address, m_vlanId)`, but `updateFdbInfoOnSet()` only sets `m_vlanId` when `bv_id` is `SAI_OBJECT_TYPE_VLAN`. On an 802.1D sub-port bridge, `m_vlanId` stays `0`, which does not match the ingress VLAN key used by the packet learning path and can prematurely age an active entry after `set(TYPE=DYNAMIC)`.
2. **`vslib/Sai.cpp:382-392` (`Sai::remove`)**: flushing dynamic FDBs whenever `getObjectReferenceCount(bridgePortId) > 0` leaves a side-effect flush if `m_meta->remove()` subsequently fails with `SAI_STATUS_OBJECT_IN_USE` due to a VLAN member or static FDB entry.

Detailed review report: https://github.com/yxieca/sonic-review-reports/pull/144
```

</details>

</details>

</details>
