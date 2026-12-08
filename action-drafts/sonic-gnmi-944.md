# Feedback drafts — sonic-gnmi #944

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-gnmi-944-20261208
Reviewed HEAD: `3e5bc9ed7a148eaeffab81b2a24d9bfa42bca4b6`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed head `3e5bc9ed7a148eaeffab81b2a24d9bfa42bca4b6`, the remaining concern is already raised in https://github.com/sonic-net/sonic-gnmi/pull/944#discussion_r4816792177 and https://github.com/sonic-net/sonic-gnmi/pull/944#discussion_r4816854518. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on the shared SHA. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The synchronous authz Send-failure regression test appears consistent with real rollback and locking. The documented separate-reporter activation hold remains; no protection change or activation is requested.

Reviewed HEAD: `3e5bc9ed7a148eaeffab81b2a24d9bfa42bca4b6`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-gnmi-944-20261208

## Request changes with comments

At reviewed head `3e5bc9ed7a148eaeffab81b2a24d9bfa42bca4b6`, the remaining concern is already raised in https://github.com/sonic-net/sonic-gnmi/pull/944#discussion_r4816792177 and https://github.com/sonic-net/sonic-gnmi/pull/944#discussion_r4816854518. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on the shared SHA. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The synchronous authz Send-failure regression test appears consistent with real rollback and locking. The documented separate-reporter activation hold remains; no protection change or activation is requested.

Reviewed HEAD: `3e5bc9ed7a148eaeffab81b2a24d9bfa42bca4b6`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-gnmi-944-20261208

Changes are requested for the unresolved policy conditions described above; repository settings and merge authority remain separate.
