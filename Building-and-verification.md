# Building and verification

Install Python 3 and sjasmplus, with `sjasmplus` on PATH. From the source
repository root:

```sh
./basiclevel3/build.sh
./discbasic/build_complete.sh
```

Original ROM/disk images are not needed. Each build writes into its own
ignored `build/` directory. Level IIIB also supplies `build.bat` for Windows.

| Stock image | Size | SHA-256 |
|---|---:|---|
| Level IIIB PAL v1.0 | 32768 | `5e6eed91bf0006fea60c0993d8270150196cd26aa0e5e73eb5a0455560eeb2c4` |
| Disk BASIC 1.0p | 38912 | `01141dfafb7b6f22ea305f8786f498f58bbe253134305a11ddefd7088a13343f` |

## Configured builds

```sh
./basiclevel3/build_custom.sh profiles/printer_disabled.ini
./basiclevel3/build_custom.sh profiles/cassette_disabled.ini
./discbasic/build_complete.sh --rom-base 0x1000 --ram-base 0xB800
```

Level IIIB configuration is in `basiclevel3/profiles/`. Disc uses command-line
base/size options; see [Memory and relocation](https://github.com/siriokds/SC3000-BASIC/wiki/Memory-and-relocation).

Disc outputs include the image, symbols, assembly listing, layout JSON,
boot-loader fragment and low-vector fragment. They are not a complete bootable
disk. Disk construction and an IPL installation are separate requirements.

## Automated checks

```sh
python3 -m unittest discover -s discbasic/tools -p 'test_*.py'
```

Eight tests cover stock byte identity, service redirection, storage lifecycle
substitution and relocation. The relocation model checks instruction operands
and typed data words across six layouts, plus loader and invalid-layout cases.

These tests require sjasmplus; ensure they run rather than being skipped.
They do not emulate peripherals. Stock byte identity, assembly relocation
checks, and emulator execution are separate kinds of evidence.

The $1000/$B800 Disc layout has passed emulator checks for boot, arithmetic,
arrays, strings and program SAVE/LOAD. Other layouts are covered by assembly
checks, not a claim of comprehensive execution or real-hardware validation.
