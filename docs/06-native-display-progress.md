# Native live-view resources and display completion

Published 2026-11-29, covering experiments through 2026-11-23 on **ILCE-1M2 firmware 4.00**. This continuation concerns reusable frame ownership, native rendering and capture-lifecycle interfaces. There is no integrated four-operation realtime overlay, completed capture pause/resume binding or overlay frame-rate result.

## What completed on the camera

A bounded diagnostic on 2026-11-18 acquired and converted four native YC frames. It received 158 image references, released all 158, disconnected its spare output and closed its private queues. The retained outcome records error 0 and a 640 × 480 converted output. Original photographs were not modified. See E08 in [the observation index](../evidence/observations.json).

The four recorded acquisition/conversion intervals were 0.6532285, 0.6577625, 0.6789725 and 0.6041105 seconds. These are diagnostic intervals, not native display frame times or a measurement of the processor's rendering limit. The test did not display a native overlay and did not exercise capture interruption while rendering. A full reset and normal camera operation were subsequently confirmed; this historical observation does not describe the camera's present state.

The intended implementation keeps the live image in the native rendering path and updates a resident base image when a photograph is accepted. Per-frame CPU readback/composite/re-upload has been excluded from the implementation direction. The native version of that design remains unresolved.

## The inspected Vfxmix call mixes OSD layers

The original command class is `VDF::DevCmdUpdateOsdPin` (CID/MID `0x2001/0x501`). Thirteen named AP setters in `C_DataflowInfra_Entry_OsdImageSize` were executed together with the CP parameter builder in four format/order cases:

| OsdImageSize payload field | Meaning established by the named setter |
| --- | --- |
| `+0x10` | `Image_Common_Address_For_Mix` — output |
| `+0x28` | `Image_Rt_Info_Address` — OSD input |
| `+0x38` | `Image_Be_Info_Address` — OSD input |

The checked call chain is `0x72a332 -> 0x1ff698 -> 0x1ff92c -> 0x72331a`. Its two inputs are OSD Rt/Be fields. This corrects the provisional interpretation that they could be treated as a live YC image and a confirmed photograph. It does not prove that the hardware has no other usable entry. E09 records the scope and retained source digest.

All CP addresses in this note refer to the pinned Thumb firmware image at base `0x108000`. They are not directly callable AArch64 Linux pointers or a ready-to-use extension API. [Firmware identities](../evidence/firmware-identities.json) distinguish the two execution environments.

## Four operation names do not establish four hardware operations

The requested operations are linear Average, linear Additive, per-channel Lighten (`max`) and per-channel Darken (`min`). The examined interfaces do not yet establish those pixel equations:

- **Vfxmix:** 576 original-instruction cases followed the dual-input operation `0x10000` through coefficient register writes in simulated MMIO. Single-input operation 0 preserves that coefficient register on the checked path. The coefficient selectors remain unnamed hardware controls; writing them is not evidence of a particular pixel equation. See E10.
- **GPE BitBlit:** 3,060 original-instruction cases covered both engines, the tested CME/SPC dispatches and opacity values 0/128/255. Under those tested conditions, mode 1 and modes 3–255 emitted identical commands. Mode 2 has a separate work-image path whose pixel equation is unproven. Assigning 0/1/2/3 to the four photo modes would therefore be incorrect. See E11.

These checks execute original CPU instructions with intercepted hardware boundaries. They do not simulate or run the graphics hardware's pixel arithmetic. An OSD transparency setting cannot substitute for all four operations.

## YC submission and OSD submission are separate

The traced YC path is `0x1fbc90 -> 0x1fbd94/0x722964 -> 0x733af4 -> 0xc58176`. It constructs a 0x98-byte parameter block from YC image/state/timing metadata. OSD submission reaches `0xc583c2` with a 0x40-byte parameter block.

| Internal queue | Command | Parameters | Receiver cache within the selected target slot |
| --- | --- | --- | --- |
| `0x906605a9` | `0x22` — YC | 0x98 bytes | Valid byte `+0x38`, parameters `+0x40` |
| `0x906605a9` | `0x20` — OSD | 0x40 bytes | Valid byte `+0x190`, parameters `+0x198` |

Receiver `0x59f958` copies parameters, translates the image address through native memory windows and releases the message packet. Target slots have stride `0x488`. Queue acceptance or packet release does not establish displayed pixels or retirement of the underlying image reference. These are internal factory-owned updates; an extension has not acquired ownership merely by finding the queue.

## Why capture recovery needs more than an update notification

Bottom-level completion dispatchers `0xc71390` (OSD) and `0xc72438` (YC) pass `(status, uint16_identity, display_target)` to a callback. Both successful and unsuccessful callbacks clear their pending flag. A cleared flag alone is not evidence of success.

The upper adapters discard information:

| Adapter | Upper event | Preserved | Lost or otherwise insufficient |
| --- | --- | --- | --- |
| `0x1fc368` — OSD | 8 | Task identity and target | Driver status |
| `0x1fc118` — YC | 7 | Target | Driver status and task identity |
| `0x722900` — YC callback selection | 7 on bypass branches | An immediate update notification | It can clear the hardware callback and send this event before subsequent submission |

E12 covers 12 queue cases, 160 completion cases, 12 adapter status comparisons and 4 bypass cases. Message transport, synthetic address windows, hardware-state predicates and the terminal callback are test substitutes. No pixels, actual IRQ timing, hardware frame retirement or camera performance were tested by this suite.

Consequently, event 7, event 8, completion of still-image processing and restoration of an early capture reference are each insufficient on their own to prove that a fresh live view is displayed. A future overlay binding needs a successful completion associated with the correct generation and displayed image, plus retirement of its own previous resources. The current capture hooks do not yet implement that complete display pause/resume flow.

## Remaining integration work

1. Establish the hardware pixel equations for all four operations, including the required color-space behavior.
2. Obtain a controlled extension entry into the native live-frame owner, with verified formats, resource ownership and completion handling.
3. Bind capture pause, retirement and fresh-view restoration without mistaking upper update events for successful display completion.
4. Only then validate sustained display cadence, latency, capture interruption, repeated operation and normal controls on the physical camera.

Legacy-program porting is paused while the current-firmware native path is investigated. There is no deployable four-mode candidate in this publication. The selected records document progress and rejected assumptions; they are not a self-contained device reproduction kit. The [evidence boundaries](04-evidence.md) continue to apply.
