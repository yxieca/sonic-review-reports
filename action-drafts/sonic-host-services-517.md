# Feedback drafts — sonic-host-services #517

Report: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-517
Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`

Freshness warning: verify current target revision and discussion before any submission.

## Comment without approval

Nonblocking follow-up: in scripts/hostcfgd run_cmd_output(), subprocess.run(..., check=raise_exception) now defaults to check=False. A nonzero command therefore bypasses the existing log_err=True error logging and returns stdout, whereas check_output previously logged the failure and returned empty output. This also affects FipsCfg.restart(), which passes nonempty output directly to json.loads. Could the generic helper preserve its existing failure contract while checksum-specific code explicitly receives returncode/partial stdout, with regression cases for nonzero completion and empty/nonempty output? Preserve the useful partial-checksum correction; this can be a separate focused follow-up. Existing VRF/startup and test-assertion discussions are not repeated here; no live failure or runtime qualification is claimed.

Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-517

## Approve with comment

Nonblocking follow-up: in scripts/hostcfgd run_cmd_output(), subprocess.run(..., check=raise_exception) now defaults to check=False. A nonzero command therefore bypasses the existing log_err=True error logging and returns stdout, whereas check_output previously logged the failure and returned empty output. This also affects FipsCfg.restart(), which passes nonempty output directly to json.loads. Could the generic helper preserve its existing failure contract while checksum-specific code explicitly receives returncode/partial stdout, with regression cases for nonzero completion and empty/nonempty output? Preserve the useful partial-checksum correction; this can be a separate focused follow-up. Existing VRF/startup and test-assertion discussions are not repeated here; no live failure or runtime qualification is claimed.

Reviewed HEAD: `0a72577916357af4252d03d311d451cf622d81df`. Static source assessment only: no reviewer-executed tests, native imports, builds, services, hardware actions or CI retries. Hosted CI and author validation are attributed evidence, not reviewer reproduction. Detailed review: https://github.com/yxieca/sonic-review-reports/tree/review/sonic-host-services-517

Source changes are acceptable within the stated scope; deployment qualification and repository merge authority remain separate.
