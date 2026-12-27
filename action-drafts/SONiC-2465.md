# SONiC #2465 — current feedback drafts

Target: https://github.com/sonic-net/SONiC/pull/2465

Report: https://github.com/yxieca/sonic-review-reports/pull/87

Existing author discussions are the preferred place to continue; do not duplicate them. Verify current head before use. No automatic submission.

## Request changes

Reviewed documentation revision: `2f977c579c929440a789b7e43949139ee0fde794`. Report: https://github.com/yxieca/sonic-review-reports/pull/87.

The Nephos inventory and Bookworm prerequisite/cleanup corrections are appreciated. This is documentation feedback, not implementation or runtime qualification. Please reconcile with existing discussions before submitting duplicate feedback.

**Reconcile the immediate-removal verdicts with known-user responses (R1).** Sections 7.1.7 and 7.1.9 of `doc/eol-planning/202611-eol-and-deprecation.md` still propose immediate removal of Kubernetes master and System Telemetry, whereas `tsc/eol-deprecation/sonic_eol_deprecation_policy.md` defines that verdict as dead/broken/EOL with no real users. The existing Kubernetes response (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4033807435) asks to keep it during migration; the telemetry response (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4040048427) reports ongoing use. Please record the current resolution for each: Keep/defer with a named release and migration prerequisites, or cite a subsequent agreed resolution justifying Remove now. Historical usage is not proof of present-day deployment, but it needs reconciliation in the plan. Later implementation sign-off does not by itself resolve that document inconsistency.

**Nonblocking documentation follow-ups:**
- **Bookworm cleanup consumers (N6, nonblocking):** Section 7.2.1 should also name the generic Makefile recipe's `BLDENV=bookworm ... docker-cleanup` outside the `NOBOOKWORM` guard, `Makefile.work`'s Bookworm slave-reuse branch, and its `debian:bookworm` cleanup helper. Otherwise removing just the enumerated targets/directories leaves these uses. Add their retirement/migration to the checklist; this is not an observed build failure. Exact source: https://github.com/sonic-net/sonic-buildimage/blob/07b0b1a0c25ee58a97959932c46ac11afcce4982/Makefile#L41-L57 and https://github.com/sonic-net/sonic-buildimage/blob/07b0b1a0c25ee58a97959932c46ac11afcce4982/Makefile.work#L228-L231 / #L391-L395.
- **Centec RPC derivatives (N7, nonblocking):** Say “four direct consumers plus their two RPC derivatives” in sections 7.1.10/12/14. Both `platform/centec/docker-syncd-centec-rpc.mk` and `platform/centec-arm64/docker-syncd-centec-rpc.mk` separately register Bullseye RPC images derived from syncd-centec. Include these rules in migration qualification. #29196 includes both rules but remains open; this is an inventory-precision request, not a claim that its implementation omitted them.
- Section 7.1.9's unconditional claim that both telemetry containers use `TELEMETRY|gnmi` with identical RPC behavior should be qualified against the intended release's GNMI/TELEMETRY configuration and effective native-write settings. Credit the existing migrator; specify endpoint, authentication/authorization and denied-write acceptance rather than asserting migration support is absent. See https://github.com/sonic-net/SONiC/blob/2f977c579c929440a789b7e43949139ee0fde794/doc/eol-planning/202611-eol-and-deprecation.md#L279-L291 and the report's immutable evidence.
- The TAM definition/DTEL paragraph should distinguish the merged HFT design #2379 from proposals and shipped replacement functionality, rather than saying none of the cited work merged. The retained finding is a document-status correction, not a prerequisite to removing unsupported DTEL hardware.

Source inspection only; no native, image, migration or hardware tests were executed by this review. No formal target approval is implied.

## Questions without a verdict

Reviewed documentation revision: `2f977c579c929440a789b7e43949139ee0fde794`. Report: https://github.com/yxieca/sonic-review-reports/pull/87.

The Nephos inventory and Bookworm prerequisite/cleanup corrections are appreciated. This is documentation feedback, not implementation or runtime qualification. Please reconcile with existing discussions before submitting duplicate feedback.

**Could the plan record how the known-user responses affect the removal verdicts?** Sections 7.1.7 and 7.1.9 of `doc/eol-planning/202611-eol-and-deprecation.md` still propose immediate removal of Kubernetes master and System Telemetry, whereas `tsc/eol-deprecation/sonic_eol_deprecation_policy.md` defines that verdict as dead/broken/EOL with no real users. The existing Kubernetes response (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4033807435) asks to keep it during migration; the telemetry response (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4040048427) reports ongoing use. Could the plan record the current resolution for each: Keep/defer with a named release and migration prerequisites, or cite a subsequent agreed resolution justifying Remove now. Historical usage is not proof of present-day deployment, but it needs reconciliation in the plan. Later implementation sign-off does not by itself resolve that document inconsistency.

**Nonblocking documentation follow-ups:**
- **Bookworm cleanup consumers (N6, nonblocking):** Section 7.2.1 should also name the generic Makefile recipe's `BLDENV=bookworm ... docker-cleanup` outside the `NOBOOKWORM` guard, `Makefile.work`'s Bookworm slave-reuse branch, and its `debian:bookworm` cleanup helper. Otherwise removing just the enumerated targets/directories leaves these uses. Add their retirement/migration to the checklist; this is not an observed build failure. Exact source: https://github.com/sonic-net/sonic-buildimage/blob/07b0b1a0c25ee58a97959932c46ac11afcce4982/Makefile#L41-L57 and https://github.com/sonic-net/sonic-buildimage/blob/07b0b1a0c25ee58a97959932c46ac11afcce4982/Makefile.work#L228-L231 / #L391-L395.
- **Centec RPC derivatives (N7, nonblocking):** Say “four direct consumers plus their two RPC derivatives” in sections 7.1.10/12/14. Both `platform/centec/docker-syncd-centec-rpc.mk` and `platform/centec-arm64/docker-syncd-centec-rpc.mk` separately register Bullseye RPC images derived from syncd-centec. Include these rules in migration qualification. #29196 includes both rules but remains open; this is an inventory-precision request, not a claim that its implementation omitted them.
- Section 7.1.9's unconditional claim that both telemetry containers use `TELEMETRY|gnmi` with identical RPC behavior should be qualified against the intended release's GNMI/TELEMETRY configuration and effective native-write settings. Credit the existing migrator; specify endpoint, authentication/authorization and denied-write acceptance rather than asserting migration support is absent. See https://github.com/sonic-net/SONiC/blob/2f977c579c929440a789b7e43949139ee0fde794/doc/eol-planning/202611-eol-and-deprecation.md#L279-L291 and the report's immutable evidence.
- The TAM definition/DTEL paragraph should distinguish the merged HFT design #2379 from proposals and shipped replacement functionality, rather than saying none of the cited work merged. The retained finding is a document-status correction, not a prerequisite to removing unsupported DTEL hardware.

Source inspection only; no native, image, migration or hardware tests were executed by this review. No formal target approval is implied.
