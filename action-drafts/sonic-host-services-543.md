# Feedback drafts — sonic-host-services #543

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-543-20261208
Reviewed HEAD: `04d2cd99b355e8852292a0f7b0f46477572be767`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed head `04d2cd99b355e8852292a0f7b0f46477572be767`, the remaining concern is already raised in https://github.com/sonic-net/sonic-host-services/pull/543#discussion_r4816771673. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on shared H. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The documented separate-reporter activation hold remains; no protection change or activation is requested. The databaseId removal allegation was not adopted: current schema marks that field nondeprecated and exposes no fullDatabaseId alternative.

Reviewed HEAD: `04d2cd99b355e8852292a0f7b0f46477572be767`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-543-20261208

## Request changes with comments

At reviewed head `04d2cd99b355e8852292a0f7b0f46477572be767`, the remaining concern is already raised in https://github.com/sonic-net/sonic-host-services/pull/543#discussion_r4816771673. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on shared H. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The documented separate-reporter activation hold remains; no protection change or activation is requested. The databaseId removal allegation was not adopted: current schema marks that field nondeprecated and exposes no fullDatabaseId alternative.

Reviewed HEAD: `04d2cd99b355e8852292a0f7b0f46477572be767`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-543-20261208

Changes are requested for the unresolved policy conditions described above; repository settings and merge authority remain separate.
