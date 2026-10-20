# Memory and relocation

## Disk BASIC layout

| Region | Stock | Example relocated build |
|---|---|---|
| Interpreter image | $0000–$97FF | $1000–$A7FF |
| BASIC RAM allocation | $9800–$FFFF | $B800–$FFFF |
| RESET / IRQ / NMI entry addresses | $0000 / $0038 / $0066 | unchanged |

`ROMBASE` names the code base; on SF-7000 the interpreter resides in RAM and
requires writable code. `RAMBASE` names the interpreter workspace base.
`RAMSIZE` bounds its RAM allocation, including program and variable storage.

```sh
./discbasic/build_complete.sh --rom-base 0x1000 --ram-base 0xB800
```

The default RAMSIZE is `$10000 - RAMBASE`. The builder rejects overlapping
allocations, addresses outside the Z80 address space, insufficient workspace,
and code that extends into the boot sector at $FF00.

## Selected workspace locations

These are stock Disk BASIC 1.0p addresses, with names used in the sources.

| Purpose / source symbol | Stock address | Relocated expression |
|---|---|---|
| NumericAccumulator / QRAC | $9800 | RAMBASE+$0000 |
| ProgramTextStart | $9954 | RAMBASE+$0154 |
| ArrayStorageStart | $9956 | RAMBASE+$0156 |
| ScalarStorageStart | $9958 | RAMBASE+$0158 |
| FreeStorageStart | $995A | RAMBASE+$015A |
| OutputVector | $9A8B | RAMBASE+$028B |
| InputVector | $9A8D | RAMBASE+$028D |
| VDP_TEXT_PATTERN_SHADOW | $A316 | RAMBASE+$0B16 |
| FileRecordCount | $B02A | RAMBASE+$182A |
| DirectoryBuffer | $B02B | RAMBASE+$182B |
| DirectorySector | $B12B | RAMBASE+$192B |
| FatBuffer | $B12C | RAMBASE+$192C |

## Boot and fixed addresses

The IPL loads the boot sector at $FF00 and enters its loader at $FF20.
The supplied loader fragment loads the BASIC image at ROMBASE. For relocated
code it unmaps IPL, installs the image's first $69 bytes at the fixed low
addresses, and jumps to the new code base. The boot printer table at $FF70
is separate and must be preserved when composing a disk.

Ports, VRAM addresses, IPL interfaces and high-memory handoff trampolines do
not move with ROMBASE or RAMBASE. BOOT and UTILITY return to the installed
firmware/disk environment; they do not inherently retain a custom layout.

Machine-code applications and BASIC programs using absolute CALL/PEEK/POKE
addresses need separate review. Relocating the interpreter does not rewrite
the addresses embedded in user programs.

Level IIIB uses its own `ROM_BASE`, RAMBASE and RAMSIZE configuration. Its
startup and low-vector requirements must be considered separately; do not
assume the Disk BASIC loader applies to a cartridge build.

Source: [config.inc](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/config.inc); [boot_loader.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/boot_loader.asm).
