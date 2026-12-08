# Feedback drafts — sonic-platform-daemons #1007

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-daemons-1007-20261208
Reviewed HEAD: `bf598313ede793c1ef35cc315a05054b0ae7f2c0`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed HEAD `bf598313ede793c1ef35cc315a05054b0ae7f2c0`, could `event_pulls()` / `reconcile()` in `.github/scripts/merge_readiness.py` expand every eligible open master PR sharing the locked destination head before publishing commit-wide Merge readiness? Event references currently cause an early return, so a manual/PR event selecting only a passing PR can omit another same-head PR with a failing test-merge result; per-SHA serialization alone does not combine omitted evaluations. The existing discussion https://github.com/sonic-net/sonic-platform-daemons/pull/1007#discussion_r4816850299 already covers this concern, so this draft must not be posted as duplicate feedback without a distinct author response or changed scope. Aggregate activation remains blocked pending separately trusted reporter provenance and live deployment qualification.

Reviewed HEAD: `bf598313ede793c1ef35cc315a05054b0ae7f2c0`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-daemons-1007-20261208

## Request changes with comments

At reviewed HEAD `bf598313ede793c1ef35cc315a05054b0ae7f2c0`, could `event_pulls()` / `reconcile()` in `.github/scripts/merge_readiness.py` expand every eligible open master PR sharing the locked destination head before publishing commit-wide Merge readiness? Event references currently cause an early return, so a manual/PR event selecting only a passing PR can omit another same-head PR with a failing test-merge result; per-SHA serialization alone does not combine omitted evaluations. The existing discussion https://github.com/sonic-net/sonic-platform-daemons/pull/1007#discussion_r4816850299 already covers this concern, so this draft must not be posted as duplicate feedback without a distinct author response or changed scope. Aggregate activation remains blocked pending separately trusted reporter provenance and live deployment qualification.

Reviewed HEAD: `bf598313ede793c1ef35cc315a05054b0ae7f2c0`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-platform-daemons-1007-20261208

Changes are requested for the concrete unresolved conditions described above; repository settings and merge authority remain separate.
