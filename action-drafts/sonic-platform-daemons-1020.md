# Action Drafts: sonic-net/sonic-platform-daemons#1020

- **Target PR:** https://github.com/sonic-net/sonic-platform-daemons/pull/1020
- **Reviewed HEAD:** `9bfec9bbd2d683790020aea61baa5755d0f95530`
- **Status:** Active (HELD — human-operated target actions only)

## Request changes (`#request-changes`)

The core CMIS 5.x default-datapath validation (`ConfigUndefined`, full staged/active `DPConfigLane` bytes, `DPInitPending`, and first-cold-discovery RX/TX output checks) looks solid, and the prior removal and unsupported-frequency fixes are clean.

### Blocking
1. **First physical insertion into an initially empty port is ignored (`sonic-xcvrd/xcvrd/cmis/cmis_manager_task.py:113-136, 1063-1064, 1203-1207, 1530-1542`):**
   - When a port is physically empty at `xcvrd` startup, `process_single_lport()` sees `not present` and sets `port_dict[lport]['discovery_config'] = None` (`:1532`), but does not record `self._hotplug_presence[pport] = False`.
   - When a transceiver is later inserted into that empty cage, `SfpStateUpdateTask` enqueues `(pport, SFP_STATUS_INSERTED)` with no prior `SFP_STATUS_REMOVED`. `_handle_physical_presence_events()` gates `SFP_STATUS_INSERTED` on `self._hotplug_presence.get(pport) is False` (`:127`), so this first insertion is ignored:
     - `replacement_pport` is never set and the stale `discovery_config = None` remains, rejecting a valid CMIS 5.x default datapath with `"not initial discovery of the same datapath"` (`:1204-1205`) and forcing `DP_DEINIT`.
     - `pport` is never added to `_hotplug_presence`, so `_is_reboot_restore()` (`:113-115`) and `is_fast_reboot` (`:1063-1064`) stay `True` during warm/fast-reboot windows, allowing a newly inserted module to bypass cold-discovery optics SI/precoding and RX/TX output checks (or fast-reboot deinit).
   - Please record verified initial absence (e.g., `self._hotplug_presence[pport] = False` when `not present` is observed in `process_single_lport()`, or seed initial physical presence at startup) while still ignoring duplicate `INSERTED` events for an already-present module, and add regression coverage for initially-empty → first insertion under cold, warm, and fast boot (without a preceding `REMOVED` event).

### Nonblocking
1. **TX power mutation ordering (`cmis_manager_task.py:1186-1193` vs `:628-629`):** `configure_tx_output_power()` mutates hardware TX power before `_default_datapath_rejection()` checks `port['tx_power'] != api.get_tx_config_power()`. Please clarify whether live TX-power configuration before adoption is intended or evaluate `_default_datapath_rejection()` first.
2. **Strict bool check (`cmis_manager_task.py:1539`):** After `if not present ...: return`, `if present is True:` will fall into `else` for non-`bool` truthy driver return values (e.g., `1`); `bool(present)` is safer.

## Comment without formal state (`#comment`)

Reviewed at `9bfec9bbd2d6` — the CMIS 5.x default-datapath validation and the prior removal/frequency fixes look clean, with one lifecycle issue to address before merge:

1. **First insertion into an initially empty port (`cmis_manager_task.py:113-136, 1063-1064, 1530-1542`):** Because `process_single_lport()` sets `discovery_config = None` on `not present` without setting `_hotplug_presence[pport] = False`, a first `SFP_STATUS_INSERTED` on an initially empty port (no prior `REMOVED`) is ignored by `_handle_physical_presence_events()`. That leaves stale `discovery_config = None` (forcing `DP_DEINIT` on cold boot) and keeps `_is_reboot_restore()` / `is_fast_reboot` `True` during warm/fast-reboot windows. Recording verified initial absence and adding an initially-empty → `INSERTED` regression test (cold/warm/fast) would close this gap.
2. **Nonblocking:** `configure_tx_output_power()` (`:1186-1193`) writes TX power before `_default_datapath_rejection()` (`:628-629`) checks it, and `:1539` uses strict `present is True` instead of `bool(present)`.
