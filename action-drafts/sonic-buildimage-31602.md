# Reader drafts — sonic-buildimage31602

Reviewed HEAD `17384a3d6872c1e3caf499782209898419f46b9b` · https://github.com/yxieca/sonic-review-reports/pull/181

## request-changes

```text
Please migrate the native Bazel VS Python runtime together with the shared core uploader. `files/image_config/corefile_uploader/core_uploader.py:10–12` now imports `azure.core`/`azure.storage.fileshare`, and `tools/bazel/image/vs/host/BUILD.bazel:241–243` installs it into the image; however `tools/bazel/image/vs/python/BUILD.bazel:114` and the generated runtime requirements/lock still select legacy `azure-storage==0.36.0`. The modern configured-host wheelhouse does not populate that separate native runtime. Running the installed uploader therefore has unsatisfied declared imports before its upload/retry logic. Please update the native runtime roots and regenerate its requirements/lock/input metadata (or keep a compatible uploader payload), with a focused payload/import regression check. Static packaging review only; no native boot/import/upload was executed. The unrelated layout discussion is already answered and is not an additional approval condition.

Reviewed HEAD `17384a3d6872c1e3caf499782209898419f46b9b`, base `700fabe5d6736978e7db18ae84b0d2b6ca1642e7`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/181
```

## questions

```text
Could the native Bazel VS runtime be migrated alongside the core uploader? The installed `files/image_config/corefile_uploader/core_uploader.py:10–12` imports the modern `azure.core` and `azure.storage.fileshare`, while `tools/bazel/image/vs/python/BUILD.bazel:114` and generated runtime inputs still root legacy `azure-storage==0.36.0`. The configured-host wheelhouse is separate from this native runtime. Is another declared image layer supplying these imports? Otherwise, could the runtime roots/requirements/lock/input metadata be regenerated with the modern SDK and a focused payload/import check? This is a question without a formal verdict; source packaging evidence only, not a native execution result.

Reviewed HEAD `17384a3d6872c1e3caf499782209898419f46b9b`, base `700fabe5d6736978e7db18ae84b0d2b6ca1642e7`. Full report and retained findings: https://github.com/yxieca/sonic-review-reports/pull/181
```

