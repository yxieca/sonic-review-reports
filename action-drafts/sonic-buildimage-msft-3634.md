# Archived source review — target MERGED

<!-- terminal-archive-report143-20261209 -->
Target: https://github.com/Azure/sonic-buildimage-msft/pull/3634 · Report: https://github.com/yxieca/sonic-review-reports/pull/143

The target merged at `2026-12-09T16:52:23Z` with merge commit `bf6cdb0ed9c8b54c835c0a26eba5a6996530004b` and terminal target HEAD `67459aea288e0dc3c6f4ee22baeff0efeca747a3`. An assistant-submitted [source approval](https://github.com/Azure/sonic-buildimage-msft/pull/3634#pullrequestreview-6255399503) at the covered terminal head is verified before target merge; no new target feedback is submitted.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Nonblocking management-interface scope clarification retained; target merge does not establish runtime regex qualification, image/default/opt-in behavior or upgrade validation. |
| Coverage | Completed original two-general plus separate SME static source review, risk cross-checks and coordinator grounding preserved. No new source review or native execution during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

<!-- prior-decision-sync-7542878566 -->
## Current target review receipt — 2026-12-09

Source **APPROVED** at `67459aea288e0dc3c6f4ee22baeff0efeca747a3`: [verified review](https://github.com/Azure/sonic-buildimage-msft/pull/3634#pullrequestreview-6255399503). Workflow: **Waiting CI**; the published CLA check is still queued/pending and prior image/default/opt-in/upgrade qualifications remain separate. N1 remains a nonblocking management-interface scope clarification, not an asserted runtime regex result or an approval condition. No second target submission was made. Earlier unsubmitted-feedback statements below are historical.

## Historical submitted drafts — do not repeat

# Feedback drafts — sonic-buildimage-msft #3634

Report: https://github.com/yxieca/sonic-review-reports/pull/143
Reviewed HEAD: `67459aea288e0dc3c6f4ee22baeff0efeca747a3`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Source review of the BMC ZTP backport at `67459aea288e0dc3c6f4ee22baeff0efeca747a3` found no confirmed blocking source defect within the stated scope. Build/default propagation, persistent-state seeding and the exact sonic-ztp consumer were inspected statically; no image build, boot, firmware, evaluator or ZTP execution was performed.

Nonblocking clarification: `files/build_templates/sonic_debian_extension.j2:307-322` says eth0-only provisioning, while the sonic-ztp engine pinned at `036c8eaad345102e92d085bf36f30e4585934135` retains the literal `eth.*` interface selector in its non-inband branch (`src/usr/lib/ztp/ztp-engine.py:140-175`). Can the image documentation confirm whether all eligible management-style interfaces are intended, or clarify the wording as OOB/no-front-panel discovery? If strict eth0-only operation is required, please point to the enforcing image policy. This is a follow-up clarification, not an asserted runtime regex result, demonstrated unintended interface path or approval condition. Native default/opt-in/upgrade qualification remains separate.

Reviewed HEAD: `67459aea288e0dc3c6f4ee22baeff0efeca747a3`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/143

## Approve with comment

Source review of the BMC ZTP backport at `67459aea288e0dc3c6f4ee22baeff0efeca747a3` found no confirmed blocking source defect within the stated scope. Build/default propagation, persistent-state seeding and the exact sonic-ztp consumer were inspected statically; no image build, boot, firmware, evaluator or ZTP execution was performed.

Nonblocking clarification: `files/build_templates/sonic_debian_extension.j2:307-322` says eth0-only provisioning, while the sonic-ztp engine pinned at `036c8eaad345102e92d085bf36f30e4585934135` retains the literal `eth.*` interface selector in its non-inband branch (`src/usr/lib/ztp/ztp-engine.py:140-175`). Can the image documentation confirm whether all eligible management-style interfaces are intended, or clarify the wording as OOB/no-front-panel discovery? If strict eth0-only operation is required, please point to the enforcing image policy. This is a follow-up clarification, not an asserted runtime regex result, demonstrated unintended interface path or approval condition. Native default/opt-in/upgrade qualification remains separate.

Reviewed HEAD: `67459aea288e0dc3c6f4ee22baeff0efeca747a3`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/143

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
