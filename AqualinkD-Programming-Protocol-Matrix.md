# AqualinkD programming protocol matrix

AqualinkD can emulate several interfaces at the same time. Enabling an
interface does not make every request use it: selection is made per action,
and some protocol-specific functions exist without being selected by the
generic dispatcher.

This page records the behavior in
[`aq_programmer.c`](https://github.com/aqualinkd/AqualinkD/blob/00edab95a6e911f6a5893c24cfdfea11b64266c3/source/aq_programmer.c),
[`aq_panel.c`](https://github.com/aqualinkd/AqualinkD/blob/00edab95a6e911f6a5893c24cfdfea11b64266c3/source/aq_panel.c), and
[`aq_programmer.h`](https://github.com/aqualinkd/AqualinkD/blob/00edab95a6e911f6a5893c24cfdfea11b64266c3/source/aq_programmer.h)
at AqualinkD revision `00edab9`. Recheck the source when dispatch logic changes.

## Interfaces and configuration

<!-- markdownlint-disable MD013 -->

| Interface | Typical configuration | Role |
| --- | --- | --- |
| AllButton | `device_id=0x08` through `0x0b` or another free AllButton ID | Required baseline interface for an RS panel; default for generic programming |
| RS Serial Adapter (RSSA) | `rssa_device_id=0x48` | Concurrent fast path for heater setpoints and some equipment/light operations |
| OneTouch | `extended_device_id=0x40` through `0x43` plus `extended_device_id_programming=yes` | Optional extended programmer, especially for VSP RPM |
| iAquaTouch | `extended_device_id=0x30` through `0x33` plus `extended_device_id_programming=yes` | Optional extended programmer for time, VSP, SWG, heaters, and newer features |
| Native iAquaLink | Activated with the iAquaTouch/iAquaLink interface | Direct commands used for selected heater and Jandy Infinite light operations |
| PDA/AquaPalm | PDA panel mode and a PDA ID | Separate programmer used by PDA-only panels |

<!-- markdownlint-enable MD013 -->

`enable_iaqualink=yes` and `extended_device_id_programming=yes` are not
synonyms. The former enables iAquaLink behavior on a Touch interface. The
latter allows generic programmer requests to be redirected to the configured
OneTouch or iAquaTouch interface.

## RS-panel action selection

Legend:

- **Selected**: the generic request or normal startup path can select it.
- **Available**: an implementation exists, but normal generic dispatch does
  not currently select it for this action.
- **Direct**: selected outside the threaded generic-programmer override.
- **No**: no applicable implementation is selected.

<!-- markdownlint-disable MD013 -->

| Programming action | AllButton | RSSA | OneTouch | iAquaTouch | Native iAquaLink | Effective preference and conditions |
| --- | --- | --- | --- | --- | --- | --- |
| Read pool/spa heater setpoints | Selected | Selected | Selected | Selected | No | Startup prefers RSSA when enabled. Without RSSA it uses the configured extended programmer; otherwise AllButton. |
| Set pool heater temperature | Selected | Selected | Selected | Selected | Direct | RSSA wins first. Without RSSA, the configured extended programmer wins; active native iAquaLink replaces the iAquaTouch heater command. AllButton is the fallback. |
| Set spa heater temperature | Selected | Selected | Selected | Selected | Direct | Same order as pool heater temperature. |
| Increment pool/spa heater temperature | No | Direct | No | No | No | RSSA is required; there is no generic fallback. |
| Read freeze-protect setpoint | Selected | No | Available | Available | No | Normal RS startup deliberately uses AllButton; the extended implementations are not selected. |
| Set freeze-protect temperature | Selected | No | Available | No | No | Generic RS dispatch remains AllButton. The OneTouch implementation exists but is not selected. |
| Set date and time | Selected | No | Available | Selected | No | iAquaTouch wins only when Touch extended programming is active; otherwise AllButton. The OneTouch override is intentionally disabled. RSSA does not affect selection. |
| Set SWG percentage | Selected | No | Selected | Selected | No | The configured extended programmer wins; otherwise AllButton. |
| Set SWG boost | Selected | No | Selected | Selected | No | The configured extended programmer wins; otherwise AllButton. |
| Set pump RPM | No | No | Selected | Selected | No | OneTouch is used when configured; otherwise iAquaTouch. An extended interface is required. |
| Set VSP program | No | No | No | Selected | No | iAquaTouch is required. |
| Set chiller temperature | No | No | No | Selected | Available | Generic dispatch selects iAquaTouch. A native iAquaLink implementation exists but is not currently selected. |
| Read diagnostics/model | Selected | No | No | No | No | AllButton only. |
| Read panel programs | Selected | No | No | No | No | AllButton only. |
| Read auxiliary labels | Selected | No | No | Available | No | Normal RS dispatch uses AllButton; the iAquaTouch implementation is not selected by the generic request. |
| Set programmable-light mode | Selected | No | No | No | No | `LC_PROGRAMABLE` is forced through AllButton. |
| Set other light mode or dimmer | Selected | Direct | No | Selected | Direct | Selection depends on light type and `light_programming_interface`: explicit AllButton; native iAquaLink for Jandy Infinite; explicit/virtual-button iAquaTouch; then RSSA; finally AllButton fallback. |
| Operate a virtual button | No | No | No | Selected | No | Virtual buttons require iAquaTouch. They are not physical AllButton circuits. |
| Run a OneTouch macro | No | No | Selected | No | No | Explicit OneTouch-only action rather than a generic fallback. |

<!-- markdownlint-enable MD013 -->

OneTouch and iAquaTouch are alternative extended interfaces in the normal RS
configuration. The table does not imply that both will be active and competing
for the same request.

## PDA-panel action selection

PDA panels use their own menu programmer for initialization, wake-up, device
status and on/off control, heater setpoints, freeze protection, SWG percentage
and boost, time, and light modes. A generic request is translated to its PDA
equivalent before execution. PDA auxiliary-label programming remains guarded
by the beta compile-time path.

Do not infer PDA support from an RS implementation with a similar name. The
normal startup path rejects a configured extended ID for a PDA panel, and
iAquaTouch-on-PDA behavior should be treated as separate experimental coverage.

## Time-validation coverage

<!-- markdownlint-disable MD013 -->

| Validator suite | Panel mode | Expected programmer | Purpose |
| --- | --- | --- | --- |
| `rs-time` | RS with AllButton isolated; RSSA and iAquaTouch extended programming currently disabled by the target | `Set time` | Exercise and measure the AllButton path changed by AqualinkD PR #559 |
| Planned representative AllButton + RSSA run | RS with RSSA enabled and iAquaTouch extended programming disabled | `Set time` | Prove that the recommended concurrent RSSA interface does not alter or interfere with AllButton time programming |
| `pda-live-time` | PDA | `Set PDA time` | Exercise and measure the PDA-specific implementation |
| Planned `rs-time-iaqtouch` | RS with iAquaTouch extended programming | `Set AqualinkTouch Set Time` | Measure the unchanged alternate path and prove that generic time requests bypass the AllButton implementation |

<!-- markdownlint-enable MD013 -->

RSSA should remain enabled in representative AllButton time tests because it
does not implement or override time programming. The current `rs-time`
AllButton-only target is useful as an isolation baseline, but it should not
remain the only RS configuration tested.

## Maintaining this table

When AqualinkD changes programmer routing, review all of the following:

1. Generic overrides and their order in `_aq_programmer_()`.
2. Startup reads in `queueGetProgramData()`.
3. Direct equipment and light selection in `aq_panel.c`.
4. Protocol-specific functions present in `_prog_functions` but not reachable
   through a generic action.
5. PDA translations and compile-time feature guards.

Add or update validator targets only after identifying the programmer name and
active/completed log markers for the selected path. An HTTP acceptance response
does not prove which protocol performed the panel operation.
