# Archived source review — target MERGED

<!-- terminal-archive-report141-20261208 -->
Target: https://github.com/sonic-net/sonic-host-services/pull/517 · Report: https://github.com/yxieca/sonic-review-reports/pull/141

The target merged at `2026-12-09T06:56:21Z` with merge commit `982d4af9d6f185e69c809acee77b377a12602afc` and terminal target HEAD `0a72577916357af4252d03d311d451cf622d81df`. An assistant-submitted [source approval](https://github.com/sonic-net/sonic-host-services/pull/517#pullrequestreview-6255399247) at the covered terminal head is verified before target merge; no new target feedback is submitted.

## Terminal finding outcomes

| ID | Outcome |
|---|---|
| N1 | Nonblocking generic subprocess failure-contract follow-up retained; target merge does not establish a correction or runtime qualification. |
| Coverage | Completed original two-general plus separate SME static source review, risk cross-checks and coordinator grounding preserved. No new source review or native execution during archival. |

The completed original independent review and its dissent, existing feedback receipts, static-source limits and historical conclusions are preserved below. Any newer target corrections and author claims not covered by the retained reviewed revision remain unverified. Target merge retires actionable follow-up without claiming source reconciliation was performed or that open findings were fixed. Temporary actions are retired; earlier readiness states and drafts below are historical, not submission instructions. No new tests, hardware qualification, target feedback, target merge or CI retry occurred during archival.

## Historical drafts — not actionable

# Feedback drafts — sonic-host-services #517

Report: https://github.com/yxieca/sonic-review-reports/pull/141
Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Nonblocking follow-up: in scripts/hostcfgd run_cmd_output(), subprocess.run(..., check=raise_exception) now defaults to check=False. A nonzero command therefore bypasses the existing log_err=True error logging and returns stdout, whereas check_output previously logged the failure and returned empty output. This also affects FipsCfg.restart(), which passes nonempty output directly to json.loads. Could the generic helper preserve its existing failure contract while checksum-specific code explicitly receives returncode/partial stdout, with regression cases for nonzero completion and empty/nonempty output? Preserve the useful partial-checksum correction; this can be a separate focused follow-up. Existing VRF/startup and test-assertion discussions are not repeated here; no live failure or runtime qualification is claimed.

Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/141

## Approve with comment

Nonblocking follow-up: in scripts/hostcfgd run_cmd_output(), subprocess.run(..., check=raise_exception) now defaults to check=False. A nonzero command therefore bypasses the existing log_err=True error logging and returns stdout, whereas check_output previously logged the failure and returned empty output. This also affects FipsCfg.restart(), which passes nonempty output directly to json.loads. Could the generic helper preserve its existing failure contract while checksum-specific code explicitly receives returncode/partial stdout, with regression cases for nonzero completion and empty/nonempty output? Preserve the useful partial-checksum correction; this can be a separate focused follow-up. Existing VRF/startup and test-assertion discussions are not repeated here; no live failure or runtime qualification is claimed.

Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/pull/141

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
