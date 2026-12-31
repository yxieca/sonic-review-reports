# Reader drafts — sonic-buildimage31613

Reviewed HEAD `31cd3cb24e06443deeb0cd030a4aae6f3ea0b626` · https://github.com/yxieca/sonic-review-reports/pull/183

## request-changes

```text
Please filter wheel compatibility before selecting the configured-host wheelhouse archive. `tools/bazel/ci/vs_host_pypi.py:34–46` ranks every manylinux x86_64 `abi3` wheel without checking the minimum CPython version or glibc baseline; `locked_archive()` at lines49–68 then selects only one archive for the offline `--no-index` wheelhouse (lines121–125). An incompatible but hash-allowlisted wheel, such as cp314-abi3 on CPython3.13, can therefore outrank a usable sdist and leave no installable artifact. Please compare wheel tags with the target CPython3.13/Linux compatibility set before ranking, including ABI-minimum and manylinux-baseline regression cases. This is a conditional static counterexample, not an observed failure of the current pycairo pins; the removed resolver test is a nonblocking coverage follow-up, not a second defect. No native build/install was run.

Reviewed HEAD `31cd3cb24e06443deeb0cd030a4aae6f3ea0b626`, base `700fabe5d6736978e7db18ae84b0d2b6ca1642e7`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/183
```

## questions

```text
Could `tools/bazel/ci/vs_host_pypi.py:34–46,49–68` filter the target’s wheel compatibility before ranking? It currently accepts any manylinux x86_64 abi3 wheel, so a hash-allowlisted cp314-abi3 wheel can beat an sdist even for CPython3.13; the offline wheelhouse then retains only the selected artifact. What prevents a Python-minimum or glibc-baseline mismatch, and could incompatible-tag regression cases document that contract? This is comment-only questioning of a conditional selector case, not a claim that the current pycairo1.29.2 pin fails. No native build/install was executed.

Reviewed HEAD `31cd3cb24e06443deeb0cd030a4aae6f3ea0b626`, base `700fabe5d6736978e7db18ae84b0d2b6ca1642e7`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/183
```

