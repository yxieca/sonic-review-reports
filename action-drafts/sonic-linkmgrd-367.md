# Feedback drafts — sonic-linkmgrd #367

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-linkmgrd-367-20261208
Reviewed HEAD: `723cdb259b764ded68968032dc8cdacc5621ae3a`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed head `723cdb259b764ded68968032dc8cdacc5621ae3a`, the remaining concern is already raised in https://github.com/sonic-net/sonic-linkmgrd/pull/367#discussion_r4816877952. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on shared H. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The per-producer precedence and destination-SHA serialization corrections are credited. The documented separate-reporter activation hold remains; no protection change or activation is requested.

Reviewed HEAD: `723cdb259b764ded68968032dc8cdacc5621ae3a`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-linkmgrd-367-20261208

## Request changes with comments

At reviewed head `723cdb259b764ded68968032dc8cdacc5621ae3a`, the remaining concern is already raised in https://github.com/sonic-net/sonic-linkmgrd/pull/367#discussion_r4816877952. In `.github/scripts/merge_readiness.py`, `event_pulls()` returns after matching a payload PR, so `reconcile()` need not include every open master PR sharing its head SHA. If two such PRs have different mandatory test-merge results, a manual/payload event for only the passing PR can publish success on shared H. Could discovery union all associated current-head PRs under the destination-SHA lock and conservatively combine their results, failing closed on incomplete discovery? This is one existing issue, not a request for duplicate feedback. The per-producer precedence and destination-SHA serialization corrections are credited. The documented separate-reporter activation hold remains; no protection change or activation is requested.

Reviewed HEAD: `723cdb259b764ded68968032dc8cdacc5621ae3a`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-linkmgrd-367-20261208

Changes are requested for the unresolved policy conditions described above; repository settings and merge authority remain separate.
