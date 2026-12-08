# Feedback drafts — sonic-snmpagent #410

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-snmpagent-410-20261208
Reviewed HEAD: `1a60ef3977054ba30a6e065fca0860428d9007c7`

Freshness warning: verify current target revision and discussion before any submission.

## Comment as questions

At reviewed HEAD `1a60ef3977054ba30a6e065fca0860428d9007c7`, event_pulls() in .github/scripts/merge_readiness.py returns when event PR metadata is found (lines171–212); reconcile() combines only those discovered PR numbers (lines501–535). With multiple open master PRs sharing a head but different test-merge results, a passing selected PR can overwrite their shared status while omitting a failing sibling. Could every eligible PR associated with the locked destination head be discovered before combining/publishing, or can the condition be ruled out? Existing discussion https://github.com/sonic-net/sonic-snmpagent/pull/410#discussion_r4816854011 already raises it; do not duplicate without distinct changed scope. Aggregate activation remains prohibited pending separately trusted reporter provenance and live collision/event-delivery/enforcement qualification.

Reviewed HEAD: `1a60ef3977054ba30a6e065fca0860428d9007c7`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-snmpagent-410-20261208

## Request changes with comments

At reviewed HEAD `1a60ef3977054ba30a6e065fca0860428d9007c7`, event_pulls() in .github/scripts/merge_readiness.py returns when event PR metadata is found (lines171–212); reconcile() combines only those discovered PR numbers (lines501–535). With multiple open master PRs sharing a head but different test-merge results, a passing selected PR can overwrite their shared status while omitting a failing sibling. Could every eligible PR associated with the locked destination head be discovered before combining/publishing, or can the condition be ruled out? Existing discussion https://github.com/sonic-net/sonic-snmpagent/pull/410#discussion_r4816854011 already raises it; do not duplicate without distinct changed scope. Aggregate activation remains prohibited pending separately trusted reporter provenance and live collision/event-delivery/enforcement qualification.

Reviewed HEAD: `1a60ef3977054ba30a6e065fca0860428d9007c7`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-snmpagent-410-20261208

Changes are requested for the concrete unresolved conditions described above; repository settings and merge authority remain separate.
