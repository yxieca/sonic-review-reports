## Draft: Approve with comment

Reviewed at `5c2db2317fb4a3ee5874ff965b1b7a57f9d47405`. The two-phase registry publication workflow (`unit` -> read-only `plan` -> credentialed `publish` without executing registry code) is cleanly engineered with SHA-pinned actions, `persist-credentials: false`, independent source-CI and bundle tree/parent/diff checks, and real git-repo unit tests. `registry-modules.json` (`amd64`, `native` mode, `0001-module-version.patch`, `legacy_repository: securely1g/sonic-gnmi`) matches the live `sonic-bazel-registry` baseline for `sonic-gnmi`. All 54 unit tests pass locally and all PR CI checks are green.

Optional non-blocking nits:
- `.github/registry-publishing.md:3`: refers to upstream `Bazel` push CI; the actual workflow name in `.github/workflows/bazel.yml:1` and `bazel-registry.yml:9` is `Bazel gNMI`.
- `.github/scripts/registry_test.py:61-75`: `RegistryFixture` overrides `CONFIG["architectures"]` to `["amd64", "arm64"]`; adding a small test that loads the checked-in `registry-modules.json` directly would guard the production config.

Static source review + local unit test run (`python3 -B -m unittest`, 54/54 OK; no live registry dry-run executed). Full report: https://github.com/yxieca/sonic-review-reports/pull/215

Reviewed target: https://github.com/sonic-net/sonic-gnmi/pull/964 at `5c2db2317fb4a3ee5874ff965b1b7a57f9d47405`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/215
Original coordinator test results are reused; no live registry dry-run or new test execution is claimed by this follow-up.

## Draft: Comment (no approval)

Reviewed at `5c2db2317fb4a3ee5874ff965b1b7a57f9d47405`. No blocking code defects found — the split read-only `plan` / credentialed `publish` workflow, provenance and bundle verification, and `registry-modules.json` alignment with live `sonic-bazel-registry` are solid, and all 54 unit tests pass locally and in CI.

Minor non-blocking suggestions:
- Update `.github/registry-publishing.md:3` to name the actual trigger workflow `Bazel gNMI`.
- Consider adding a unit test that validates the checked-in `.github/scripts/registry-modules.json` without patching `CONFIG`.

Static source review + local unit test run (54/54 OK). Full report: https://github.com/yxieca/sonic-review-reports/pull/215

Reviewed target: https://github.com/sonic-net/sonic-gnmi/pull/964 at `5c2db2317fb4a3ee5874ff965b1b7a57f9d47405`.
Review report: https://github.com/yxieca/sonic-review-reports/pull/215
Original coordinator test results are reused; no live registry dry-run or new test execution is claimed by this follow-up.
