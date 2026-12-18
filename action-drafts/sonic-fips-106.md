# Reader drafts — sonic-fips106

Reviewed HEAD `b18e0e1f51b46daa05b485a61c1d4d328b27466a` · Report https://github.com/yxieca/sonic-review-reports/pull/156

No automatic submission. Revalidate source revision, existing discussion and release gates.

## Request changes

Static source review of https://github.com/sonic-net/sonic-fips/pull/106 at `b18e0e1f51b46daa05b485a61c1d4d328b27466a`.

R1 — Preserve Bazel cryptographic validation coverage. `.github/workflows/bazel.yml:96-100` builds the runtime/metadata/debug target list then tests only `//krb5:support_test_base64` and `//openssh:unit_sshkey_test`. The removed `.github/workflows/bazel-symcrypt.yml` and `.github/workflows/bazel-openssl-symcrypt.yml` invoked dedicated SymCrypt and OpenSSL/SymCrypt validation paths. The current `symcrypt/BUILD.bazel:56-71` still defines `upstream_tests` and `sealed_core_test`, but this presubmit does not invoke them. During this crypto build rewrite/version upgrade, please restore equivalent Bazel-artifact unit/integrity/provider-engine validation for both architectures (or identify an existing required job covering the same artifacts). This does not claim that all Make/native validation is absent.

R3 — Please resolve the existing maintainer/FIPS release confirmation question for `.gitmodules` selecting SymCrypt103.13.0 / SymCrypt-OpenSSL1.11.3 after the earlier rollback. This is a separate release decision, not a reproduced certification failure.

Nonblocking R2 question: `renovate.json:56` assigns `build` and `revision` to the two Debian tag suffix components. Could the actual Renovate comparison be checked for `debian/openssl-3.5.9-1_deb13u2` versus `debian/openssl-3.5.9-2_deb13u1`? No evaluator was run for this review, so neither the earlier sorting-defect claim nor a required group swap is asserted.

Optional notes: update the deleted `openssl/sources.bzl` reference (`renovate.json:46`); consider explicit Make/Bazel tag/version parity for SymCrypt; confirm the runtime package intentionally omits the previously shipped notice files in `symcrypt/BUILD.bazel:25-43`, accounting for downstream packaging. These are not additional independently proven blocking defects or a legal conclusion.

Report and evidence: https://github.com/yxieca/sonic-review-reports/pull/156 . Static superproject source assessment only; submodule implementations and complete downstream packaging were not reproduced; no tests/builds/evaluators/CI retries were run.

Request changes for R1; R3 remains a separate maintainer/release gate. R2/N1/N2/N3 are not additional established blocking code defects.

## Questions

Static source review of https://github.com/sonic-net/sonic-fips/pull/106 at `b18e0e1f51b46daa05b485a61c1d4d328b27466a`.

R1 — Can the replacement required Bazel validation path be identified or restored? `.github/workflows/bazel.yml:96-100` builds the runtime/metadata/debug target list then tests only `//krb5:support_test_base64` and `//openssh:unit_sshkey_test`. The removed `.github/workflows/bazel-symcrypt.yml` and `.github/workflows/bazel-openssl-symcrypt.yml` invoked dedicated SymCrypt and OpenSSL/SymCrypt validation paths. The current `symcrypt/BUILD.bazel:56-71` still defines `upstream_tests` and `sealed_core_test`, but this presubmit does not invoke them. During this crypto build rewrite/version upgrade, could you restore equivalent Bazel-artifact unit/integrity/provider-engine validation for both architectures (or identify an existing required job covering the same artifacts). This does not claim that all Make/native validation is absent.

R3 — Please resolve the existing maintainer/FIPS release confirmation question for `.gitmodules` selecting SymCrypt103.13.0 / SymCrypt-OpenSSL1.11.3 after the earlier rollback. This is a separate release decision, not a reproduced certification failure.

Nonblocking R2 question: `renovate.json:56` assigns `build` and `revision` to the two Debian tag suffix components. Could the actual Renovate comparison be checked for `debian/openssl-3.5.9-1_deb13u2` versus `debian/openssl-3.5.9-2_deb13u1`? No evaluator was run for this review, so neither the earlier sorting-defect claim nor a required group swap is asserted.

Optional notes: update the deleted `openssl/sources.bzl` reference (`renovate.json:46`); consider explicit Make/Bazel tag/version parity for SymCrypt; confirm the runtime package intentionally omits the previously shipped notice files in `symcrypt/BUILD.bazel:25-43`, accounting for downstream packaging. These are not additional independently proven blocking defects or a legal conclusion.

Report and evidence: https://github.com/yxieca/sonic-review-reports/pull/156 . Static superproject source assessment only; submodule implementations and complete downstream packaging were not reproduced; no tests/builds/evaluators/CI retries were run.

Questions only, no formal verdict.
