# SC3000-BASIC

A guide to the reconstructed Sega SC-3000 BASIC Level IIIB PAL v1.0 and
SF-7000 Disk BASIC 1.0p sources.

Start with [Building and verification](https://github.com/siriokds/SC3000-BASIC/wiki/Building-and-verification) to assemble
an image, or [Code navigation](https://github.com/siriokds/SC3000-BASIC/wiki/Code-navigation) to explore the interpreter.

| Guide | What it covers |
|---|---|
| [Code navigation](https://github.com/siriokds/SC3000-BASIC/wiki/Code-navigation) | Entry points, modules and shared source |
| [Memory and relocation](https://github.com/siriokds/SC3000-BASIC/wiki/Memory-and-relocation) | Code, workspace and fixed hardware addresses |
| [Hardware services](https://github.com/siriokds/SC3000-BASIC/wiki/Hardware-services) | Providers and replacement boundaries |
| [SAVE and LOAD](https://github.com/siriokds/SC3000-BASIC/wiki/SAVE-and-LOAD) | Following program storage from BASIC to floppy |
| [Building and verification](https://github.com/siriokds/SC3000-BASIC/wiki/Building-and-verification) | Commands, outputs and validation scope |

This wiki documents the reconstruction. It is not an original Sega manual.
Source labels include descriptive names introduced by the reconstruction;
they should not all be interpreted as recovered manufacturer symbols.

The stock builds reproduce the target images byte for byte. Relocation and
hardware-service bindings are extensions provided by this project. Exact
reproduction does not imply that every original behavior or peripheral has
been tested.

[Browse the source repository](https://github.com/siriokds/SC3000-BASIC)
