# Hardware services

Disk BASIC separates several hardware providers from their callers.
[services.inc](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/platform/services.inc) defines 19 overridable service entry addresses. Defaults point
to the original routines and follow ROMBASE.

| Provider | Source directory / module | Role |
|---|---|---|
| SF-7000 floppy | [sf7000](https://github.com/siriokds/SC3000-BASIC/tree/main/discbasic/src/backends/sf7000) | Controller initialization, commands and sector transfers |
| SF-7000 USART | [sf7000](https://github.com/siriokds/SC3000-BASIC/tree/main/discbasic/src/backends/sf7000) | Initialization and byte transfers |
| SF-7000 Centronics | [centronics.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/backends/sf7000/centronics.asm) | Printer byte and command-sequence output |
| SC-3000 SP-400 | [sc3000](https://github.com/siriokds/SC3000-BASIC/tree/main/discbasic/src/backends/sc3000) | Plotter initialization and byte output |
| SC-3000 cassette | [sc3000](https://github.com/siriokds/SC3000-BASIC/tree/main/discbasic/src/backends/sc3000) | Motor control and tape transport |

A composition can predefine a service address before including the bindings.
That changes call targets; it neither implements a replacement driver nor
removes the original provider from the image. Replacement routines must
preserve the calling convention and result flags expected by consumers.

## Storage beyond sector transfers

[storage_lifecycle.inc](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/backends/sf7000/storage_lifecycle.inc) also provides three replaceable macros:

- `PlatformStorageNeedsInitialize`: decides whether initialization is needed.
- `PlatformStorageStopDevice`: performs physical device release.
- `PlatformStorageRefineError`: refines a generic error using device status.

A future storage provider needs these lifecycle/error contracts as well as
read/write operations. Redirecting one floppy CALL is not a complete port.

## Remaining dependencies

VDP, keyboard, interrupts and sound still have platform dependencies.
COMLOAD and COMSET retain 8251-specific behavior. The calibrated cassette
delay is shared by other subsystems and cannot simply be removed with tape I/O.

Level IIIB has configurable printer/cassette feature profiles and audio
backend selection. Disk BASIC does not yet expose equivalent feature-removal
profiles. Keep the distinction between removing a language feature and
replacing its hardware provider.
