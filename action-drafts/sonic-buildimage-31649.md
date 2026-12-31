## Draft: Comment (no approval)

Source review of sonic-net/sonic-buildimage#31649 at `92b73710af9df6d1541cae1dd78e00467a9ebee4`: the correction in `tools/bazel/tests/runtime.bzl:21` sets `legacy_create_init = False` on the outer `common_runtime_test` Python rule, addressing the previously reported synthetic-`__init__.py` runfiles regression. `tools/bazel/tests/swss_owner_workflow_test.py:138–158` captures the real macro's rule arguments and now asserts this value is exactly `False`. The wheel payload equality check is unchanged. No remaining blocking source finding was identified in the two-line correction; unchanged original scope retains its prior independent review coverage.

Static review only: the macro argument test and DHCP wheel probe were inspected, not run; prior passing reproduction runs are external reviewer evidence, not fresh current-head validation. Required CI completion and maintainer review remain separate readiness gates. This comment does not request another copy of the already-raised R1 feedback.

Reviewed target: https://github.com/sonic-net/sonic-buildimage/pull/31649
Review report and retained finding history: https://github.com/yxieca/sonic-review-reports/pull/201


## Draft: Approve with comment

Source review of sonic-net/sonic-buildimage#31649 at `92b73710af9df6d1541cae1dd78e00467a9ebee4`: the correction in `tools/bazel/tests/runtime.bzl:21` sets `legacy_create_init = False` on the outer `common_runtime_test` Python rule, addressing the previously reported synthetic-`__init__.py` runfiles regression. `tools/bazel/tests/swss_owner_workflow_test.py:138–158` captures the real macro's rule arguments and now asserts this value is exactly `False`. The wheel payload equality check is unchanged. No remaining blocking source finding was identified in the two-line correction; unchanged original scope retains its prior independent review coverage.

Static review only: the macro argument test and DHCP wheel probe were inspected, not run; prior passing reproduction runs are external reviewer evidence, not fresh current-head validation. Required CI completion and maintainer review remain separate readiness gates. This comment does not request another copy of the already-raised R1 feedback.

Reviewed target: https://github.com/sonic-net/sonic-buildimage/pull/31649
Review report and retained finding history: https://github.com/yxieca/sonic-review-reports/pull/201


<details><summary>Historical inactive drafts — do not submit</summary>

# Historical drafts — inactive while existing target discussion awaits author response

**Workflow: Waiting Author Response.** R1 is already raised in [the existing target discussion](https://github.com/sonic-net/sonic-buildimage/pull/31649#discussion_r4971162003); an author response or correction is the next useful action. No duplicate target feedback or additional reviewer decision is needed for that concern. Optional N1–N2 remain nonblocking. Source recommendation and original split conclusions are unchanged. Earlier request-changes/question drafts below are historical and inactive while they duplicate that discussion.

## Draft: Request changes with comments

Reviewed at `9c36644f8199c58eb94b8d01a78cd56b782a44c0`. The root `MODULE.bazel` `gawk_toolchain` registration, `tools/bazel/dpkg/BUILD.bazel` `dpkg_patterns` update, and `src/systemd-sonic-generator/BUILD.bazel` `ssg_test` update all cleanly match `@sonic_build_infra//tools/build_tools` targets. However, one blocking regression remains in `tools/bazel/tests/runtime.bzl`:

**Must-fix (R1): Missing `legacy_create_init = False` in `common_runtime_test` (`tools/bazel/tests/runtime.bzl:16-30`)**
- Converting `common_runtime_test` from `sh_test` to `py_test` without `legacy_create_init = False` causes `rules_python` to synthesize empty `__init__.py` files in the test's runfiles tree (unlike other wheel-contract `py_test` targets in `tools/bazel/tests/BUILD.bazel`).
- As reproduced in discussion `r4971162003`, this injects `dhcprelayd/__init__.py` and `dhcpservd/__init__.py` into runfiles and breaks `//src/sonic-dhcp-utilities:installed_wheel_test` (`wheel_contract.py` expects every `.py` file in runfiles to exist in the wheel), which is not exercised by PR CI.
- **Fix:** Add `legacy_create_init = False,` to the `py_test(...)` call in `tools/bazel/tests/runtime.bzl` (next to `python_version = "3.13"`) and assert `self.assertIs(test["legacy_create_init"], False)` in `tools/bazel/tests/swss_owner_workflow_test.py`.

Optional non-blocking nits:
- `tools/bazel/tests/swss_owner_workflow_test.py:156-157`: confirm whether asserting the root `patchelf` `bazel_dep` version still belongs in `test_runtime_adapter_matches_common_interface` now that `runtime.bzl` consumes `@sonic_build_infra//tools/build_tools:patchelf`.
- `tools/bazel/tests/runtime.bzl:3`: load `py_test` from `@rules_python//python:defs.bzl` for consistency with `tools/bazel/tests/BUILD.bazel`.

Note on CI: `sonic_python_wheels_test` (`Requires-Dist` mismatch for `sonic-py-common` and `sonic-config-engine`) and `sonic_py_common_full_test` failures appear unrelated to this PR.
Static source review only.
Full report: https://github.com/yxieca/sonic-review-reports/pull/201

## Draft: Comment as questions (no verdict)

Reviewed at `9c36644f8199c58eb94b8d01a78cd56b782a44c0`. The `gawk_toolchain`, `dpkg_patterns`, and `ssg_test` changes look clean, but one question on `tools/bazel/tests/runtime.bzl:16-30`:

- Switching `common_runtime_test` from `sh_test` to `py_test` without `legacy_create_init = False` injects empty `__init__.py` files into runfiles and breaks `//src/sonic-dhcp-utilities:installed_wheel_test` (as reproduced in `r4971162003`, outside PR CI). Could we add `legacy_create_init = False,` to `py_test(...)` in `runtime.bzl` and cover it in `tools/bazel/tests/swss_owner_workflow_test.py`?

Static source review only.
Full report: https://github.com/yxieca/sonic-review-reports/pull/201

</details>
