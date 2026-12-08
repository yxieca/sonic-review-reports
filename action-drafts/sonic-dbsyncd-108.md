# Feedback drafts — sonic-dbsyncd #108

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dbsyncd-108-20261208
Reviewed HEAD: `19d177218d4e4d5ce46dbe51cc1d88f15a5a54a0`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

The existing shared-SHA concerns remain applicable to the reviewed source; please continue the existing discussions rather than reposting this draft.

1. Shared-head discovery: in .github/scripts/merge_readiness.py:event_pulls (lines173–216), a named PR/manual event sets found and skips associated-PR expansion; reconcile (lines501–535) groups only those discovered numbers. When a sibling master PR shares the head but has failing/pending test-merge checks, a passing named PR can publish success for both. Could you expand every resolved head to all applicable open PRs before evaluation, or explain the invariant excluding this? Existing discussion: https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816767301 .

2. Policy collision: reconcile (lines464–516) checks queue-event pull references only; its PR-path queue_targets guard cannot fire because nonempty queue processing returns first. If a PR head equals a queue SHA omitted from event references, either policy can overwrite the other. Could you independently check PR/queue membership and reject collisions in both paths? Existing discussions: https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816851691 and https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816940205 . These are conditional source-path concerns, not a reproduced live bypass.

The documented separately trusted reporter and administrator-activation holds remain in force. No new feedback is needed while those existing threads await the author.

Reviewed HEAD: `19d177218d4e4d5ce46dbe51cc1d88f15a5a54a0`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dbsyncd-108-20261208

## Request changes with comments

The existing shared-SHA concerns remain applicable to the reviewed source; please continue the existing discussions rather than reposting this draft.

1. Shared-head discovery: in .github/scripts/merge_readiness.py:event_pulls (lines173–216), a named PR/manual event sets found and skips associated-PR expansion; reconcile (lines501–535) groups only those discovered numbers. When a sibling master PR shares the head but has failing/pending test-merge checks, a passing named PR can publish success for both. Could you expand every resolved head to all applicable open PRs before evaluation, or explain the invariant excluding this? Existing discussion: https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816767301 .

2. Policy collision: reconcile (lines464–516) checks queue-event pull references only; its PR-path queue_targets guard cannot fire because nonempty queue processing returns first. If a PR head equals a queue SHA omitted from event references, either policy can overwrite the other. Could you independently check PR/queue membership and reject collisions in both paths? Existing discussions: https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816851691 and https://github.com/sonic-net/sonic-dbsyncd/pull/108#discussion_r4816940205 . These are conditional source-path concerns, not a reproduced live bypass.

The documented separately trusted reporter and administrator-activation holds remain in force. No new feedback is needed while those existing threads await the author.

Reviewed HEAD: `19d177218d4e4d5ce46dbe51cc1d88f15a5a54a0`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-dbsyncd-108-20261208

Changes are requested for the unresolved policy conditions described above; repository settings and merge authority remain separate.
