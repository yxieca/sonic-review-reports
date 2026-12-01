# Archived source review — target MERGED

<!-- terminal-archive-report86-20261130 -->
Target: https://github.com/sonic-net/sonic-utilities/pull/4716 · Report: https://github.com/yxieca/sonic-review-reports/pull/86

The target merged at `2026-12-01T00:49:44Z` with merge commit `437cad8b10cc9202913b2f257e90195a74f531df`. Reviewed terminal HEAD: `de384f063f71aac047bd353c3f4b17e9ffa658ea`. No verified assistant-submitted source approval preceded the target merge. Existing external approvals are preserved; this does not imply the report was unused or ignored.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| R1 | Source-confirmed MST edge/link configuration-preservation concern remains recorded at the merged head; merge is not evidence that it was fixed or accepted by this review. No target feedback was submitted. |
| N1 | Optional configuration-state test assertions remain recorded; not proven implemented. |
| N2 | Optional inherited initialization cleanup remains recorded; not proven implemented. |
| Q1 | Conditional selected-daemon link-type compatibility question remains unqualified; no runtime qualification inferred. |

Temporary actions are retired. Earlier readiness states and reader drafts below are historical, not current submission instructions. Original full independent coverage and subsequent changed-scope checks, dissent, source history and validation limits are preserved. Installed-image qualification is not inferred from merge or external CI. No target merge, feedback, native test, build or CI retry was performed during archival.

## Historical drafts — not actionable

# Human-operated feedback drafts — sonic-utilities#4716

Report: https://github.com/yxieca/sonic-review-reports/pull/86

## Request changes with comments

Please preserve unrelated MST port configuration when changing priority. In `config/stp.py::stp_interface_priority` (lines1574–1578), the newly matching `mst` branch adds `edge_port=false` and `link_type=auto` to the `mod_entry` update. On an enabled valid L2 interface already configured with `edge_port=true` or `link_type=shared`, running `config spanning-tree interface priority Ethernet4 128` therefore replaces those explicit settings even though only priority was requested. At the true base, the `mstp` condition did not match actual `mst`, so priority updated only priority. `mod_entry` overwrites supplied fields; these are not missing defaults.

Please update only the requested fields for existing rows, initialize missing defaults separately if required, and add a real CLI/state test that configures nondefault edge/link values then changes priority and verifies they survive. The newly activated BPDU/root-guard branches have the same reset dictionary; please audit independent link/edge preservation there, retaining only an explicitly justified compatibility restriction. Current MST priority/guard unit expectations encode the reset rather than preservation.

Optional: the new broad coverage tests check exit status only. Focused state/output assertions for PVST/MST interface enable and disabled-global cleanup with existing/missing STP_PORT rows would better protect these changes; this is a nonblocking test follow-up, not a second runtime defect.

Static source review only; no reviewer tests, native imports, installed-image, hardware or CI retries. Reviewed HEAD: `de384f063f71aac047bd353c3f4b17e9ffa658ea`. Report: https://github.com/yxieca/sonic-review-reports/pull/86

## Comment as questions

Could the MST priority update preserve existing `edge_port` and `link_type` settings? `config/stp.py::stp_interface_priority` lines1574–1578 now matches actual `mst` and writes `edge_port=false, link_type=auto` along with priority. An already configured edge/shared interface therefore loses those settings on a priority-only command, unlike the true base where the `mstp` condition did not match. Would updating only priority for existing rows, with defaults applied only when absent, avoid that new side effect? Please also check the similarly activated BPDU/root-guard branches for independent-property preservation.

Could a stateful CLI regression preconfigure nondefault edge/link values and assert they survive a priority change? Optional coverage for disabled-global interface cleanup with an existing and missing row would also help; the added broad tests currently assert only exit status.

Static source review only; no reviewer tests, native imports, installed-image, hardware or CI retries. Reviewed HEAD: `de384f063f71aac047bd353c3f4b17e9ffa658ea`. Report: https://github.com/yxieca/sonic-review-reports/pull/86
