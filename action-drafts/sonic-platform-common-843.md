# Feedback drafts — sonic-platform-common #843

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-common-843-20261208
Reviewed HEAD: `c624fcb92f6368156d421dec540fd36ae4862bba`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed HEAD `c624fcb92f6368156d421dec540fd36ae4862bba`, could `event_pulls()` / `reconcile()` in `.github/scripts/merge_readiness.py` expand every eligible open master PR sharing the locked destination head before publishing commit-wide Merge readiness? Event references currently cause an early return, so a manual/PR event selecting only a passing PR can omit another same-head PR with a failing test-merge result; per-SHA serialization alone does not combine omitted evaluations. The existing discussion https://github.com/sonic-net/sonic-platform-common/pull/843#discussion_r4816937790 already covers this concern, so this draft must not be posted as duplicate feedback without a distinct author response or changed scope. Aggregate activation remains blocked pending separately trusted reporter provenance and live deployment qualification.

Reviewed HEAD: `c624fcb92f6368156d421dec540fd36ae4862bba`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-common-843-20261208

## Request changes with comments

At reviewed HEAD `c624fcb92f6368156d421dec540fd36ae4862bba`, could `event_pulls()` / `reconcile()` in `.github/scripts/merge_readiness.py` expand every eligible open master PR sharing the locked destination head before publishing commit-wide Merge readiness? Event references currently cause an early return, so a manual/PR event selecting only a passing PR can omit another same-head PR with a failing test-merge result; per-SHA serialization alone does not combine omitted evaluations. The existing discussion https://github.com/sonic-net/sonic-platform-common/pull/843#discussion_r4816937790 already covers this concern, so this draft must not be posted as duplicate feedback without a distinct author response or changed scope. Aggregate activation remains blocked pending separately trusted reporter provenance and live deployment qualification.

Reviewed HEAD: `c624fcb92f6368156d421dec540fd36ae4862bba`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-common-843-20261208

Changes are requested for the concrete unresolved conditions described above; repository settings and merge authority remain separate.
