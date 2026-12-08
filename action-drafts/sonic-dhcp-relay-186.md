# Feedback drafts — sonic-dhcp-relay #186

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dhcp-relay-186-20261208
Reviewed HEAD: `1340e7284869ba6d33c911125782c7ea67723176`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

A distinct conditional queue/PR collision remains in .github/scripts/merge_readiness.py:reconcile, lines464–516. The queue branch checks only workflow_run.pull_requests and returns before ordinary PR discovery; the PR-branch queue_targets guard cannot fire with a nonempty queue set. If an open master PR uses a queue commit as its head but is omitted from event references, queue-only success can be written to its PR status destination without its PR checks; a later PR event can overwrite queue failure with PR-policy success. Could you independently resolve PR-head and queue membership for each destination and reject collisions in both paths, or establish the invariant making this impossible? No live bypass or merge-group execution was reproduced.

The separate shared-head discovery issue is already raised at https://github.com/sonic-net/sonic-dhcp-relay/pull/186#discussion_r4816771986 and https://github.com/sonic-net/sonic-dhcp-relay/pull/186#discussion_r4816872789 ; continue those threads instead of duplicating them. Per-SHA serialization and the metadata-only resolver correction are credited, but do not expand the evaluated PR set. The separately trusted reporter and administrator-activation holds remain in force.

Reviewed HEAD: `1340e7284869ba6d33c911125782c7ea67723176`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dhcp-relay-186-20261208

## Request changes with comments

A distinct conditional queue/PR collision remains in .github/scripts/merge_readiness.py:reconcile, lines464–516. The queue branch checks only workflow_run.pull_requests and returns before ordinary PR discovery; the PR-branch queue_targets guard cannot fire with a nonempty queue set. If an open master PR uses a queue commit as its head but is omitted from event references, queue-only success can be written to its PR status destination without its PR checks; a later PR event can overwrite queue failure with PR-policy success. Could you independently resolve PR-head and queue membership for each destination and reject collisions in both paths, or establish the invariant making this impossible? No live bypass or merge-group execution was reproduced.

The separate shared-head discovery issue is already raised at https://github.com/sonic-net/sonic-dhcp-relay/pull/186#discussion_r4816771986 and https://github.com/sonic-net/sonic-dhcp-relay/pull/186#discussion_r4816872789 ; continue those threads instead of duplicating them. Per-SHA serialization and the metadata-only resolver correction are credited, but do not expand the evaluated PR set. The separately trusted reporter and administrator-activation holds remain in force.

Reviewed HEAD: `1340e7284869ba6d33c911125782c7ea67723176`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dhcp-relay-186-20261208

Changes are requested for the unresolved policy conditions described above; repository settings and merge authority remain separate.
