# Feedback drafts — sonic-py-swsssdk #180

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-py-swsssdk-180-20261208
Reviewed HEAD: `f1eea76fee060408004ee233fb858d6425bbdba9`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed HEAD `f1eea76fee060408004ee233fb858d6425bbdba9`, event_pulls() in .github/scripts/merge_readiness.py returns when it finds event PR metadata (lines171–212), and reconcile() combines only those discovered numbers (lines501–535). With multiple open master PRs sharing a head but different test-merge results, a passing selected PR can overwrite the shared status without evaluating the failing sibling. Could every eligible PR associated with the locked destination head be discovered before combining/publishing, or can the condition be ruled out? Existing discussion https://github.com/sonic-net/sonic-py-swsssdk/pull/180#discussion_r4816942408 already raises this; do not duplicate it without distinct changed scope. Aggregate activation remains prohibited pending separately trusted reporter provenance and qualified rerun invalidation; current source review does not release that deployment hold.

Reviewed HEAD: `f1eea76fee060408004ee233fb858d6425bbdba9`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-py-swsssdk-180-20261208

## Request changes with comments

At reviewed HEAD `f1eea76fee060408004ee233fb858d6425bbdba9`, event_pulls() in .github/scripts/merge_readiness.py returns when it finds event PR metadata (lines171–212), and reconcile() combines only those discovered numbers (lines501–535). With multiple open master PRs sharing a head but different test-merge results, a passing selected PR can overwrite the shared status without evaluating the failing sibling. Could every eligible PR associated with the locked destination head be discovered before combining/publishing, or can the condition be ruled out? Existing discussion https://github.com/sonic-net/sonic-py-swsssdk/pull/180#discussion_r4816942408 already raises this; do not duplicate it without distinct changed scope. Aggregate activation remains prohibited pending separately trusted reporter provenance and qualified rerun invalidation; current source review does not release that deployment hold.

Reviewed HEAD: `f1eea76fee060408004ee233fb858d6425bbdba9`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-py-swsssdk-180-20261208

Changes are requested for the concrete unresolved conditions described above; repository settings and merge authority remain separate.
