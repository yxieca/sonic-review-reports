<!-- report-decision-sync-7831850691 -->
## Current target feedback — 2026-12-18 UTC

**Source approval submitted and verified at HEAD `ec93950fe5ad27452401d018532502c584305c79`.** [Approval receipt](https://github.com/sonic-net/sonic-buildimage/pull/30221#pullrequestreview-6405811676). The exact published approval draft and its evidence limits were used; this does not assert new tests, source coverage or hardware qualification. The original source findings, correction credit and dated history remain preserved below. Feedback has already been submitted; do not duplicate it.

**Remaining gate: Waiting CI.** Required `Azure.sonic-buildimage` is failed; Semgrep and EasyCLA pass. The failure was not diagnosed or retried. The optional N1 missing-prerequisite fixture suggestion remains nonblocking; N2 and the bgpcfgd scope question remain mapped to their existing discussions. This approval does not certify bgpcfgd parity, a deployed image, runtime behavior or release qualification. No target or report merge, CI retry, build or native test was performed.

Target: https://github.com/sonic-net/sonic-buildimage/pull/30221 · Report: https://github.com/yxieca/sonic-review-reports/pull/175

Covered HEAD `ec93950fe5ad27452401d018532502c584305c79` · BASE `c5b893abddd6abebb23d021958905bc5d7ddf4f2`.

---

# Reader drafts — sonic-buildimage30221

Reviewed HEAD `ec93950fe5ad27452401d018532502c584305c79` · Report https://github.com/yxieca/sonic-review-reports/pull/175

Revalidate revision and review/CI gates before use. No automatic target submission.

## Comment

Static source review of https://github.com/sonic-net/sonic-buildimage/pull/30221 at `ec93950fe5ad27452401d018532502c584305c79` found no introduced blocking correctness defect in the disclosed scope. The grouped live handler, optional-field deletion path and startup template were inspected; no tests, evaluators, builds or hardware validation were run. The FRR prerequisite #30220 is already merged and its landed commit is contained in this reviewed source; a deployed image is not certified.

Optional test precision: `src/sonic-yang-models/tests/yang_model_tests/tests_config/bgp.json:232-253` names a case NO_ADVERTISE_ALL_VNI but explicitly supplies `advertise-all-vni: "false"`. Retain that explicit-false case and add an EVPN case omitting the prerequisite while enabling `advertise-all-vni-l3vni-neigh`, asserting the intended validation error. This improves missing-field regression coverage; it is not evidence that the present YANG constraint is wrong and is not a merge-blocking request. The dependency placeholder correction already exists in prior discussion and need not be reposted.

Scope note: a separate existing discussion asks about bgpcfgd support and rollout; this assessment covers frrcfgd and the startup template, not bgpcfgd feature parity. Follow https://github.com/sonic-net/sonic-buildimage/pull/30221#issuecomment-7825100960 rather than duplicating that question.

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/175

AI-assisted source assessment; the submitting reviewer has reviewed this text. Source acceptance is separate from pending CI, current qualified approval, release qualification and merge permission.

## Approve

Static source review of https://github.com/sonic-net/sonic-buildimage/pull/30221 at `ec93950fe5ad27452401d018532502c584305c79` found no introduced blocking correctness defect in the disclosed scope. The grouped live handler, optional-field deletion path and startup template were inspected; no tests, evaluators, builds or hardware validation were run. The FRR prerequisite #30220 is already merged and its landed commit is contained in this reviewed source; a deployed image is not certified.

Optional test precision: `src/sonic-yang-models/tests/yang_model_tests/tests_config/bgp.json:232-253` names a case NO_ADVERTISE_ALL_VNI but explicitly supplies `advertise-all-vni: "false"`. Retain that explicit-false case and add an EVPN case omitting the prerequisite while enabling `advertise-all-vni-l3vni-neigh`, asserting the intended validation error. This improves missing-field regression coverage; it is not evidence that the present YANG constraint is wrong and is not a merge-blocking request. The dependency placeholder correction already exists in prior discussion and need not be reposted.

Scope note: a separate existing discussion asks about bgpcfgd support and rollout; this assessment covers frrcfgd and the startup template, not bgpcfgd feature parity. Follow https://github.com/sonic-net/sonic-buildimage/pull/30221#issuecomment-7825100960 rather than duplicating that question.

Reviewed source report: https://github.com/yxieca/sonic-review-reports/pull/175

AI-assisted source assessment; the submitting reviewer has reviewed this text. Source acceptance is separate from pending CI, current qualified approval, release qualification and merge permission.

Source approval with the optional test follow-up above; no runtime/image certification.

