# JiggleSoft welcomes you to the Atari 2600 Budget Cartridge and Programmer Wiki

# Introduction
_Note that this project is still work in progress!_

This site contains a design, schematic, PCB, firmware, and software for an extremely low cost Atari 2600 cartridge PCB and associated programmer for home-brew development of 2K/4K ROM software.

Also planned is a large 512KB ROM and 128KB RAM Bank Switching / Multi-Cart cartridge that can also be programmed by the same budget programmer above.

It is expected that the Budget Programmer will also allow downloading of existing cartridge content from Atari 2600 and if possible Atari 7800 cartridges.

***
# Requirements
## Atari 2600 Budget ROM Cartridge
 * Extremely low cost. Target is < $3 cost each (PCB and components, excluding shell).
 * Support 2K or 4K ROM images.
 * Using modern components.
 * Supports use without a shell.
 * Fits into standard cartridge shells or simple enclosure.
 * Open Source design.
 * Optionally support multiple 4K ROM banks by manual selection from 128KB, 256KB, or 512KB (depending on chip installed).
## Atari 2600 Budget Programmer
 * Extremely low cost. Aim is < $15 per programmer hardware.
 * Support 2K or 4K ROM images.
 * Modern components.
 * Allows programming of the 2K/4K cartridge above.
 * Allows programming all banks for whole chip 128KB, 256KB, or 512KB.
 * Open Source hardware design.
 * Closed source firmware, driver, and software tooling. This is to be reviewed. I will probably just ask that for any cartridges sold comercially that I be sent a copy and open source the whole thing.
 * Target of < $15.00 cost each (PCB and components).
 * USB CDC Serial Port connection to PC.
 * Budget Cartridges (both of those above) can be plugged in directly for programming Atari 2600 ROM images.
 * If possible will be able to allow dumping other Atari 2600 cartridge ROMs.
_Note: The PLD will likely require a separate programmer to flash it._
## Atari 2600 Budget ROM/RAM/Bank Switching Cartridge
 * Target of < $6.00 cost each (PCB and components, excluding shell).
 * ROM of 128KB, 256KB, or 512KB (depending on chip installed).
 * RAM of 128KB (optional installation).
 * PLD providing various Bank Switching methods e.g. 8K, 16K, 32K, up to 512KB ROM + RAM options.
 * DPC functionality if resources allow.
 * Multi-cart boot menu (optional and depends on images installed).
