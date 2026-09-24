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

The numbered cells show effective preference order. The dispatcher uses the
lowest available number whose conditions apply. Equal numbers identify
mutually exclusive alternatives, such as the configured OneTouch or
iAquaTouch extended interface; they do not compete at runtime.

- **Available**: an implementation exists, but normal generic dispatch does
  not currently select it for this action.
- **No**: no applicable implementation is selected.

<!-- markdownlint-disable MD013 -->

| Programming action | AllButton | RSSA | OneTouch | iAquaTouch | Native iAquaLink | Effective preference and conditions |
| --- | --- | --- | --- | --- | --- | --- |
| Read pool/spa heater setpoints | 3rd | 1st | 2nd | 2nd | No | Startup prefers RSSA when enabled. Without RSSA it uses the configured extended programmer; otherwise AllButton. |
| Set pool heater temperature | 3rd | 1st | 2nd | 2nd | 2nd | RSSA wins first. Without RSSA, the configured extended programmer wins; active native iAquaLink replaces the iAquaTouch heater command. AllButton is the fallback. |
| Set spa heater temperature | 3rd | 1st | 2nd | 2nd | 2nd | Same order as pool heater temperature. |
| Increment pool/spa heater temperature | No | 1st | No | No | No | RSSA is required; there is no generic fallback. |
| Read freeze-protect setpoint | 1st | No | Available | Available | No | Normal RS startup deliberately uses AllButton; the extended implementations are not selected. |
| Set freeze-protect temperature | 1st | No | Available | No | No | Generic RS dispatch remains AllButton. The OneTouch implementation exists but is not selected. |
| Set date and time | 2nd | No | Available | 1st | No | iAquaTouch wins only when Touch extended programming is active; otherwise AllButton. The OneTouch override is intentionally disabled. RSSA does not affect selection. |
| Set SWG percentage | 2nd | No | 1st | 1st | No | The configured extended programmer wins; otherwise AllButton. |
| Set SWG boost | 2nd | No | 1st | 1st | No | The configured extended programmer wins; otherwise AllButton. |
| Set pump RPM | No | No | 1st | 1st | No | The configured OneTouch or iAquaTouch interface is required. |
| Set VSP program | No | No | No | 1st | No | iAquaTouch is required. |
| Set chiller temperature | No | No | No | 1st | Available | Generic dispatch selects iAquaTouch. A native iAquaLink implementation exists but is not currently selected. |
| Read diagnostics/model | 1st | No | No | No | No | AllButton only. |
| Read panel programs | 1st | No | No | No | No | AllButton only. |
| Read auxiliary labels | 1st | No | No | Available | No | Normal RS dispatch uses AllButton; the iAquaTouch implementation is not selected by the generic request. |
| Turn ordinary physical equipment on/off | 1st | No | No | No | No | Physical filter pump, spa, heater-enable, and auxiliary buttons send their AllButton key directly. Enabling RSSA or an extended interface does not override this path. |
| Turn an `LC_PROGRAMABLE` light or dimmer on/off | 1st | No | No | No | No | These physical-light types deliberately use AllButton. A dimmer is turned on through the AllButton dimmer programmer and turned off with its AllButton key. |
| Turn another physical programmable light on/off | 2nd | 1st | No | No | No | RSSA is used when enabled; otherwise the operation falls back to AllButton. This is on/off selection, not color/mode selection. |
| Turn a virtual-button light on/off | No | No | No | 2nd | 1st | The light-mode selector uses native iAquaLink for an eligible Jandy Infinite light; otherwise a virtual-button light requires iAquaTouch. |
| Turn a non-light virtual button on/off | No | No | 1st when OneTouch is configured | 2nd | 1st | With a Touch interface, a directly addressable native iAquaLink command wins, followed by the iAquaTouch menu programmer. A OneTouch configuration uses its macro programmer instead. |
| Set programmable-light mode | 1st | No | No | No | No | `LC_PROGRAMABLE` is forced through AllButton. |
| Set other light mode or dimmer | 1st or fallback | 4th | No | 3rd | 2nd | An explicit AllButton preference wins first; otherwise native iAquaLink handles Jandy Infinite, explicit/virtual-button iAquaTouch follows, then RSSA, with AllButton as the final fallback. |
| Run a OneTouch macro | No | No | 1st | No | No | Explicit OneTouch-only action rather than a generic fallback. |

<!-- markdownlint-enable MD013 -->

OneTouch and iAquaTouch are alternative extended interfaces in the normal RS
configuration. The table does not imply that both will be active and competing
for the same request.

Ordinary AllButton and RSSA on/off operations send commands directly and do
not create an AqualinkD programming thread. Validator cases must confirm the
resulting equipment state rather than wait for programmer active/completed
markers.

## PDA-panel action selection

PDA panels use their own menu programmer for initialization, wake-up, device
status and on/off control, heater setpoints, freeze protection, SWG percentage
and boost, time, and light modes. Ordinary PDA equipment on/off requests use
`AQ_PDA_DEVICE_ON_OFF`; programmable-light on/off requests use the PDA light
mode programmer. A generic request is translated to its PDA equivalent before
execution. PDA auxiliary-label programming remains guarded by the beta
compile-time path.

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

## Equipment on/off validation coverage

<!-- markdownlint-disable MD013 -->

| Validator suite | Covered on/off path |
| --- | --- |
| `rs-fast` | Ordinary physical Filter Pump and Aux 1 through direct AllButton keys |
| `rs-full` | Ordinary physical Filter Pump and every discovered auxiliary through direct AllButton keys |
| PDA live and Power Center equipment suites | PDA menu programmer with original-state restoration |

<!-- markdownlint-enable MD013 -->

Dedicated coverage is still needed for RSSA physical-light on/off, AllButton
dimmer behavior, iAquaTouch virtual-button lights, native iAquaLink virtual
buttons, and OneTouch macros. These are separate paths and should not be
inferred from an ordinary Aux on/off test.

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
