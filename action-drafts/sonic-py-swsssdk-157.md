# Action Drafts: sonic-net/sonic-py-swsssdk#157

- **Target PR:** https://github.com/sonic-net/sonic-py-swsssdk/pull/157
- **Reviewed HEAD:** `8d4e76d39ce16d72e25eade0854eaecd1b99ba86`
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/166

## Request changes with comments (`#request-changes`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `8d4e76d39ce16d72e25eade0854eaecd1b99ba86`.

This is a solid first bzlmod/uv skeleton, but there are 6 blocking defects:

1. **R1 — All 3 `py_test` targets silently execute zero tests** (`BUILD.bazel:55-89`): none of `test/test_moduleLoad.py`, `test/sonic_db_dump_load_test.py`, `test/test_port_util.py` has a `pytest.main()`/`unittest.main()` entrypoint, so `bazel test //...` just imports the files and exits 0 without running any assertion. Needs an explicit pytest runner entrypoint (e.g. `py_pytest_main`) plus `pytest` added as a dep on all three targets.
2. **R2 — `sonic-db-dump`/`sonic-db-load` binaries are no-ops** (`BUILD.bazel:35-52`, `src/swsssdk/sonic_db_dump_load.py`): `sonic_db_dump_load()` is defined but never called, so both binaries exit 0 doing nothing; `sys.argv[0]`-based dump/load dispatch also breaks when `main` is the same file for both. Either remove these targets (matching `setup.py`'s empty `entry_points={}`) or add real wrappers with distinct dispatch.
3. **R3 — test fixture glob on the wrong target** (`BUILD.bazel:55-78`): `test/test_moduleLoad.py` reads `test/config/database_global.json` but has no `data` attribute; the glob is instead on `sonic_db_dump_load_test`, which never touches that path. Move `data = glob(["test/config/*.json"])` to `test_moduleLoad`.
4. **R4 — `:swsssdk` py_library has no `deps`** (`BUILD.bazel:15-32`): Redis/hiredis/redisdl deps are only attached to consumers, not the library itself, so any new downstream target depending on `:swsssdk` alone will `ModuleNotFoundError`. Add `deps = PIP_DEPS` to the library.
5. **R5 — `MODULE.bazel.lock` was generated with Bazel 9's lockfile format** (`lockFileVersion: 24`) while `MODULE.bazel` pins `bazel_compatibility` strictly to `8.5.1` (which uses lockfile versions 16–18). Regenerate the lock with Bazel 8.5.1.
6. **R6 — root `pyproject.toml` changes PEP 621 distribution metadata** (`pyproject.toml:1-13`): adds `requires-python>=3.11` and makes `pytest`/`mock`/`build`/`setuptools` runtime deps and `hiredis` non-optional, diverging from `setup.py`'s existing contract. Isolate the Bazel/uv manifest from root package metadata, or move dev tools into `[dependency-groups]` and keep `hiredis` as the `high_perf` extra.

3 non-blocking nits also noted (see full report): root-only Bzlmod override/registry portability (N1), `redis==7.1.0`'s `hmset` deprecation compatibility (N2), and an existing EasyCLA gap on one commit (N3, independent of source).

Static source review only (no local Bazel builds or pytest execution performed). Full report: https://github.com/yxieca/sonic-review-reports/pull/166
```

## Comment as questions, no verdict (`#questions`)

```markdown
AI-assisted review (3-role restricted read,ls panel: two general passes + a separate SME lens, coordinator-grounded, full uncapped transcripts collected and trajectories exported). Reviewed at `8d4e76d39ce16d72e25eade0854eaecd1b99ba86`.

A few questions on this bzlmod skeleton before it lands:

1. None of the three `py_test` targets (`BUILD.bazel:55-89`) appear to invoke `pytest`/`unittest` explicitly — was `bazel test //...` actually confirmed to execute test assertions (vs. just importing the files and exiting 0)?
2. `sonic-db-dump`/`sonic-db-load` (`BUILD.bazel:35-52`) use `src/swsssdk/sonic_db_dump_load.py` as `main`, but that file only defines `sonic_db_dump_load()` without calling it — are these binaries expected to be runnable, or are they placeholders?
3. `test/test_moduleLoad.py` reads `test/config/database_global.json`, but the `data` glob for that directory is attached to `sonic_db_dump_load_test` instead of `test_moduleLoad` (`BUILD.bazel:55-78`) — intentional, or a copy/paste slip?
4. `:swsssdk`'s `py_library` has no `deps` (`BUILD.bazel:15-32`) even though it imports `redis`/`hiredis`/`redisdl` internally — should downstream consumers expect to redeclare those themselves?
5. `MODULE.bazel.lock` reports `lockFileVersion: 24` while `MODULE.bazel` pins `bazel_compatibility` to exactly `8.5.1` — was this lock regenerated with 8.5.1, or a newer Bazel?
6. The root `pyproject.toml` adds `requires-python>=3.11` and runtime deps on `pytest`/`mock`/`build` — is this meant to replace `setup.py`'s distribution metadata, or just drive the Bazel/uv build?

Static source review only (no local Bazel builds or pytest execution performed). Full report: https://github.com/yxieca/sonic-review-reports/pull/166
```
