# Following SAVE and LOAD

This walkthrough describes Disk BASIC 1.0p program files. In the cartridge
interpreter LOAD/SAVE use cassette; Disk BASIC uses CLOAD/CSAVE for cassette.

## SAVE

1. [disk_program_save.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_program_save.asm) parses and normalizes the filename, checks that a program exists,
   and initializes storage.
2. [directory_entries.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/directory_entries.asm) searches or creates the directory entry. The save path checks
   protection when replacing an existing entry.
3. [fat_lookup.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/fat_lookup.asm) and [fat_sector_io.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/fat_sector_io.asm) support cluster allocation and FAT access.
4. The tokenized program bytes are written through the sector service bound
   by [services.inc](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/platform/services.inc), with the stock implementation in [fdc_sector_io.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/backends/sf7000/fdc_sector_io.asm).
5. The save path persists the required directory/FAT metadata and releases
   the drive when appropriate.

A BASIC program uses directory type zero. The `.BAS` suffix is a naming
convention, not a suffix enforced by the SAVE handler. SAVEM is a separate
path with a four-byte start/end address header; see [disk_machine_save.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_machine_save.asm).

## LOAD

[disk_program_load.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_program_load.asm) parses the filename, finds the directory entry, checks the BASIC file
type, follows the FAT chain, and resets program-storage boundaries. Its
memory limit follows the configured BASIC RAM allocation. `RUN filename`
shares the filename-loading body before starting execution.

LOADM is a separate machine-code/data loading path in [disk_machine_load.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_machine_load.asm).

## Reproducing the basic round trip

On a writable scratch disk, enter and run:

```basic
10 DIM A(3)
20 FOR I=0 TO 3:A(I)=I*I:NEXT I
30 PRINT A(3)
40 A$="RELOC":PRINT A$
RUN
SAVE "RLOC20.BAS"
```

Wait for disk activity to finish before entering each subsequent command:

```basic
NEW
LIST
LOAD "RLOC20.BAS"
LIST
RUN
```

After NEW the listing should be empty. After LOAD all four lines should
return, and RUN should print `9` and `RELOC`. This round trip has been checked
in an SF-7000 emulator with ROMBASE=$1000 and RAMBASE=$B800. It does not cover
all file types, error paths or peripherals, nor by itself verify persistence
of the emulator's disk changes to the host file.
