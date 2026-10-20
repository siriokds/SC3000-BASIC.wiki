# Code navigation

## Two interpreters, shared modules

`basiclevel3/` contains the cartridge interpreter. `discbasic/` contains the
disk interpreter and includes selected cartridge modules with different
address bindings. Keep both directories together when building.

Cartridge assembly starts at [basic_level3b.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/basic_level3b.asm). Its composition is in [level3b_full_body.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/manifests/level3b_full_body.asm).
Disk assembly order and address boundaries are in [layout.csv](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/layout.csv); [build_complete.py](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/tools/build_complete.py)
generates the assembly manifest from that table.

## Finding a feature

| Area | Cartridge starting point | Disk starting point |
|---|---|---|
| Startup | [system_startup.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/system_startup.asm) | [startup_command_loop.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/startup_command_loop.asm) |
| Keyword tables | [keyword_tables.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/parser/keyword_tables.asm) | [keyword_tables.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/keyword_tables.asm) |
| Statement execution | [command_statement_engine.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/command_statement_engine.asm) | [statement_engine.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/statement_engine.asm) |
| Numeric expression evaluation | [numeric_evaluator.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/runtime/numeric_evaluator.asm) | [numeric_evaluator.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/numeric_evaluator.asm) |
| Program listing | [program_listing.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/commands/program_listing.asm) | [listing_commands.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/listing_commands.asm) |
| Disk program storage | — | [disk_program_save.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_program_save.asm), [disk_program_load.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/disk_program_load.asm) |
| Random files | — | [random_file_get.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/random_file_get.asm), [random_file_put.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/random_file_put.asm) |
| VDP services | [core.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/basiclevel3/src/modules/vdp/core.asm) | [vdp_core.asm](https://github.com/siriokds/SC3000-BASIC/blob/main/discbasic/src/vdp_core.asm) |

Begin with the statement handler, follow its CALL/JP targets, then inspect the
EQU definitions at the top of the module. These distinguish code addresses,
workspace variables, and platform service bindings.

## Reading the assembly

- Comments with hexadecimal addresses generally identify positions in the
  stock image, even when the assembled image is relocated.
- `ORG` and `ASSERT` preserve layout boundaries.
- Some Disc files are wrappers which include a shared module or a hardware
  provider. Follow the INCLUDE to find the actual implementation.
- Labels such as `L_22E4` retain stock addresses; descriptive names make a
  routine's role easier to follow. Neither spelling proves historical origin.
- Generated `.sym` and `.lst` files show addresses for the selected build.

See [SAVE and LOAD](https://github.com/siriokds/SC3000-BASIC/wiki/SAVE-and-LOAD) for a concrete path through the layers.
