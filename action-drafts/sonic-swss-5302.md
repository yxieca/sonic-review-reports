## Draft: Request changes with comment

The publishing phase starts with a depth-one upstream registry clone (`.github/scripts/registry_common.py:82–84`, used from `.github/scripts/publish_registry.py:273–275`) and later pushes a candidate branch to a different bot fork (`publish_registry.py:223–240`). If that fork does not contain the upstream shallow boundary commit, Git can reject even a new branch push with `shallow update not allowed`; repeated scheduled attempts use the same shallow clone. This is a conditional history-availability issue, not a claim that the fork is currently stale. Please use a full-history clone or unshallow the publishing clone before pushing, and add coverage for a fork that lacks the boundary commit.

Reviewed target: https://github.com/sonic-net/sonic-swss/pull/5302 at `7518523d50a6ccd02978065cff27391527b49eb0`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/212
Static source review with retained prior coordinator reproduction; no target tests/builds or CI retries performed by this follow-up. The original malformed-architectures/unhandled-error claim is withdrawn because main catches the failure before publication.

## Draft: Questions (no approval)

The publishing phase starts with a depth-one upstream registry clone (`.github/scripts/registry_common.py:82–84`, used from `.github/scripts/publish_registry.py:273–275`) and later pushes a candidate branch to a different bot fork (`publish_registry.py:223–240`). If that fork does not contain the upstream shallow boundary commit, Git can reject even a new branch push with `shallow update not allowed`; repeated scheduled attempts use the same shallow clone. This is a conditional history-availability issue, not a claim that the fork is currently stale. Could the publishing path use full history or unshallow before pushing, with a regression covering a fork missing that boundary? This is a question comment, without a formal review verdict.

Reviewed target: https://github.com/sonic-net/sonic-swss/pull/5302 at `7518523d50a6ccd02978065cff27391527b49eb0`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/212
Static source review with retained prior coordinator reproduction; no target tests/builds or CI retries performed by this follow-up. The original malformed-architectures/unhandled-error claim is withdrawn because main catches the failure before publication.
