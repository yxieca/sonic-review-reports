# Current redfish50 correction drafts

## Comment
Verified corrections: R2 read-suppression accounting is merged after recordCompleted builds route detail, so it is no longer overwritten. R3 early HTTP/1 unauthenticated body-length401 calls the method/status/address audit hook before direct response write/return. The named HTTP/2 ordinary DEBUG callback now logs header names without values. These are source fixes, not executed test/transport proof; original R1 source-integrity allegation remains withdrawn.

Nonblocking N1 — rmc-events/src/leak_detector_monitor.cpp::sendDetectorStatusChanged sends ResourceStatusChangedWarning/OK/Critical through EventService without recordEvent. Fault/recovery notifications therefore lack structured audit records; Environmental events later audited have different MessageIds. This parallel BASE event behavior is retained, not a new notification/mitigation failure. Add an audit call before status dispatch or document the exclusion, and cover fault/recovery audit plus a verified zero-subscriber fixture (>=0 is not zero). No actual HTTP/device/audit traffic was executed here. Broader DEBUG/privacy and generated/runtime qualifications remain explicit.

HEAD571496d20d6de6aef24884ae69cb54003c3b7998 BASE00f7ce49b825ecea4fa7a86a9fd1bfa1513e98b8 OLD8e26302ff30e0ee986add3bb2dae0a0ce28d394b. Material changed-scope three-independent-general plus separate-SME review and grounding, only missing/contaminated roles repaired; unchanged original scope retained. Tests source-inspected, no native C++/HTTP/credentials/Redis/DBus/device/service/build/install operation. Existing Changes Requested6063995981 remains untouched; source fixes do not authorize dismissal/approval replay. Report:https://github.com/yxieca/sonic-review-reports/pull/31. Reconcile current review gate/source/CI before manual feedback.

## Source approval after gate reconciliation
Source-favorable correction after separate gate reconciliation, with nonblocking follow-up.

Verified corrections: R2 read-suppression accounting is merged after recordCompleted builds route detail, so it is no longer overwritten. R3 early HTTP/1 unauthenticated body-length401 calls the method/status/address audit hook before direct response write/return. The named HTTP/2 ordinary DEBUG callback now logs header names without values. These are source fixes, not executed test/transport proof; original R1 source-integrity allegation remains withdrawn.

Nonblocking N1 — rmc-events/src/leak_detector_monitor.cpp::sendDetectorStatusChanged sends ResourceStatusChangedWarning/OK/Critical through EventService without recordEvent. Fault/recovery notifications therefore lack structured audit records; Environmental events later audited have different MessageIds. This parallel BASE event behavior is retained, not a new notification/mitigation failure. Add an audit call before status dispatch or document the exclusion, and cover fault/recovery audit plus a verified zero-subscriber fixture (>=0 is not zero). No actual HTTP/device/audit traffic was executed here. Broader DEBUG/privacy and generated/runtime qualifications remain explicit.

HEAD571496d20d6de6aef24884ae69cb54003c3b7998 BASE00f7ce49b825ecea4fa7a86a9fd1bfa1513e98b8 OLD8e26302ff30e0ee986add3bb2dae0a0ce28d394b. Material changed-scope three-independent-general plus separate-SME review and grounding, only missing/contaminated roles repaired; unchanged original scope retained. Tests source-inspected, no native C++/HTTP/credentials/Redis/DBus/device/service/build/install operation. Existing Changes Requested6063995981 remains untouched; source fixes do not authorize dismissal/approval replay. Report:https://github.com/yxieca/sonic-review-reports/pull/31. Reconcile current review gate/source/CI before manual feedback.
<!-- monitor31-backport-evidence-20261217-0830 -->

## Requested-branch evidence update — 2026-12-17 UTC

The [target backport bot](https://github.com/sonic-net/sonic-redfish/pull/50#issuecomment-7812449454) removed `Request for msft-202608 Branch` because the matching tested-branch label/evidence is missing. The requested 202608 applicability is therefore **not qualified**: the target description needs an explicit branch entry, a tested checkbox and branch-specific test evidence before that request can be recognized. This is a branch-validation/documentation gate, not a new source regression, proof of failed testing, or permission to run tests or CI.

The target HEAD remains `571496d20d6de6aef24884ae69cb54003c3b7998`; the current source-favorable disposition, corrected R2/R3, optional N1, prior validation limitations and existing formal-review acceptance gate are unchanged. Master source assessment is not backport qualification. No duplicate target feedback or target action was submitted.
