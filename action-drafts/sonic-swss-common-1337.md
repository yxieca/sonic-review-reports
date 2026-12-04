# Action Drafts — sonic-swss-common #1337

- **Target PR:** https://github.com/sonic-net/sonic-swss-common/pull/1337
- **Report PR:** https://github.com/yxieca/sonic-review-reports/pull/100
- **Reviewed HEAD:** `ef2f6b726f5afa6d59f0ba765ed19cc2db77c7f1`
- **Source Recommendation:** APPROVE (0 blocking findings; 3 minor non-blocking nits/notes `N1`–`N3`)

---

## Approve with comment (`#approve`)

```markdown
Source review of `ef2f6b726f5a` looks good — approving.

- Per-key coalescing cleanly handles `SET`/`DEL`/`HSET` transitions (including `DEL -> HSET` promoting to `SET` and `SET` issuing `del` before `set`, preventing stale Redis hash fields, plus copy-before-merge preserving caller `shared_ptr` immutability).
- `RedisPipeline` batching (`2 * DB_UPDATE_BATCH_SIZE`), the condition-variable mutex fix (`m_dbUpdateDataQueueMutex`), and destructor drain semantics are sound.

Optional non-blocking notes (no action required to merge):
1. `common/asyncdbupdater.h:23-25`: since an updated key stays at its first-arrival position in `m_pendingOps`, clarifying that the in-order equivalence guarantee is per key (rather than across distinct keys) makes the header comment exact.
2. `tests/zmq_state_ut.cpp:1025-1042`: an RAII scope guard for `unpauseWrites(db)` would avoid a 10-second teardown stall if an assertion fails while `CLIENT PAUSE 10000 WRITE` is active.
3. `tests/zmq_state_ut.cpp:1046-1145`: optional extra coverage for unknown-op preservation, `> 1024`-key multi-batch splitting, and caller `shared_ptr` immutability after `HSET` merge.

*(Static source review only; all 32 CI checks green. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/100)*
```

---

## Comment without approval (`#comment`)

```markdown
Completed a static source review of `ef2f6b726f5a` — no blocking issues found. The per-key coalescing (`DEL -> HSET` -> `SET`, copy-before-merge), pipelined batching, and condition-variable mutex fix all look solid. A few minor non-blocking notes:

1. **Header comment precision (`common/asyncdbupdater.h:23-25`):** Coalescing keeps an already-pending key at its first-arrival position in `m_pendingOps` (`A1, B1, A2` writes `A2` before `B1`). Clarifying that the in-order equivalence is per key (not cross-key) would match the implementation precisely.
2. **Test cleanup (`tests/zmq_state_ut.cpp:1025-1042`):** Wrapping `unpauseWrites(db)` in a small RAII guard avoids a 10-second `~AsyncDBUpdater()` join stall if an assertion fails during `CLIENT PAUSE 10000 WRITE`.
3. **Optional edge-case tests (`tests/zmq_state_ut.cpp:1046-1145`):** Unknown-op preservation (`SET` followed by unknown op), multi-batch flushing (`> 1024` distinct keys), and caller `shared_ptr` immutability after `HSET` merge.

*(Static source review only; all 32 CI checks green. Full review notes: https://github.com/yxieca/sonic-review-reports/pull/100)*
```
