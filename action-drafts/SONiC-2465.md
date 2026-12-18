<!-- report87-reconcile-4778718034-20261202 -->

**Status: Waiting Author Response (reconciled at unchanged HEAD `43abdd7b`; no target feedback posted).**

External suggestion [4778718034](https://github.com/sonic-net/SONiC/pull/2465#discussion_r4778718034) (additional 202705 Bookworm removal inventory: `docker-ptf` Bookworm branch/patch, 27 `files/build/versions-public/` freeze files, 4 nested `dockers/docker-sonic-mgmt/files/` `sonic-slave-bookworm` copies) is verified against immutable `sonic-buildimage@c272cdd1` and recorded as additive non-blocking completeness note `N5`. Prior findings `R1`, `N1`–`N4`, and `Q1`–`Q3` remain preserved and unchanged.

---

<!-- report87-hourly1830-20261202 -->

**Historical drafts — inactive pending current evidence reconciliation.**

**Needs Report Update — current evidence reconciliation pending.** At unchanged target 43abdd7bc7c9e5118d69d4d43174b0caf398ca25, an external reviewer identifies additional Bookworm inventory outside the named directories: Makefile.work SLAVE_DIR, docker-ptf Dockerfile/patch, version-freeze files and docker-sonic-mgmt slave copies (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4778718034). The claimed counts, version staleness and proposed correction are attributed external evidence pending bounded independent source reconciliation, not a confirmed new finding. R1, N1–N4 and Q1–Q3 and original completed coverage remain preserved; no existing finding is cleared.

# SONiC #2465 — editable target feedback drafts

Report: https://github.com/yxieca/sonic-review-reports/pull/87

Reviewed HEAD: `43abdd7bc7c9e5118d69d4d43174b0caf398ca25`. Recheck freshness and existing discussion. Nothing here submits target feedback.

## Request changes with comments

Please reconcile the Kubernetes-master and System Telemetry **Remove now** verdicts with the known-user responses before accepting this release plan. In `doc/eol-planning/202611-eol-and-deprecation.md` sections7.1.7 (lines240–257) and7.1.9 (267–279), both remain immediate removals. The policy introduced by this same PR, `tsc/eol-deprecation/sonic_eol_deprecation_policy.md` lines34–44, defines immediate removal around no real users and provides Keep/deferred removal for usage or migration discoveries.

The existing Kubernetes thread reports use for a VS VM and asks to keep it during migration (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4033807435). The author asks for a removal date and an interim security upgrade; the response agrees to upgrade first without naming the removal release (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4067590043). The telemetry thread reports that the container is still used and needed (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4040048427).

Please record the current resolution in each candidate: Keep or a deferred release with migration prerequisites while retention remains necessary, or evidence of the subsequently agreed migration/removal resolution that justifies Remove now. Retain the Kubernetes interim security-update action and adjust the summary counts if needed. This is a plan/policy consistency correction, not an allegation that removal happened without owner sign-off or that historical users are definitely still unmigrated today.

Nonblocking documentation corrections: §7.1.1 should reflect the acknowledged seven ODM-owned Nephos device directories, which merged buildimage#29862 actually removed; §7.1.9 should qualify the same-configuration/identical-Set claim (the current launchers consume GNMI vs TELEMETRY, and telemetry explicitly disables native writes); §§12/14 should retain all five Bookworm consumers listed in§7.2.1; the TAM definition/status should distinguish still-open#2094/#2344 from merged HFT design#2379. These are not additional deployed-source vulnerabilities.

Static documentation/reached-source review only; no reviewer product tests, native imports, builds, hardware actions, installations or CI retries. Reviewed HEAD: `43abdd7bc7c9e5118d69d4d43174b0caf398ca25`. Report: https://github.com/yxieca/sonic-review-reports/pull/87

## Comment as questions

Could the release plan record the current resolution of the known-user responses for Kubernetes master and System Telemetry? Sections7.1.7 (lines240–257) and7.1.9 (267–279) of `doc/eol-planning/202611-eol-and-deprecation.md` still select Remove now, while the new policy lines34–44 defines that verdict around no real users and supplies Keep/deferred removal for migration work.

In the existing Kubernetes thread, the consumer asks to keep its VS-VM master during migration (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4033807435), and the later response agrees to an interim version upgrade without naming a removal release (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4067590043). The telemetry thread explicitly reports current use at the time of that response (https://github.com/sonic-net/SONiC/pull/2465#discussion_r4040048427). Would Keep/deferred removal be appropriate until the migration is resolved, or is there a subsequent agreed resolution to cite? This asks for the plan's documented disposition; it does not assert an unauthorized removal or that those consumers are definitely still unmigrated today.

Could the nonblocking factual corrections also be folded in: the seven ODM-owned Nephos device directories acknowledged in discussion (already included in merged buildimage#29862); the GNMI-vs-TELEMETRY and native-write differences behind§7.1.9's categorical parity claim; five rather than three Bookworm consumers in the summaries; and feature-specific TAM/HFT maturity? No deployed authentication bypass or missing existing migrator is alleged.

Static documentation/reached-source review only; no reviewer product tests, native imports, builds, hardware actions, installations or CI retries. Reviewed HEAD: `43abdd7bc7c9e5118d69d4d43174b0caf398ca25`. Report: https://github.com/yxieca/sonic-review-reports/pull/87
