# Super-Pico-vsion
The Super Pico Vision is a Pico-based flash cartridge designed for the Yeno / Epoch Super Cassette Vision (SCV). Based on an RP2040 microcontroller with 16 MB of Flash memory, it replaces the original masked ROM chips with direct emulation on the cartridge bus. It also features a game selection menu, including options for controller testing 
# RP2040 Multi-Game Flash Cartridge for the Super Cassette Vision

The **Super Pico Vision** is a custom multi-game flash cartridge designed for the Yeno / Epoch Super Cassette Vision (SCV), the Japanese 8-bit console released in 1984. Based on an RP2040 microcontroller equipped with 16 MB of Flash memory, it replaces the original masked ROM chips with direct emulation on the cartridge bus. It also features a fully native selection menu that can be displayed directly on a CRT television.

On the Super Cassette Vision, the main processor (**NEC uPD7801G**) and video processor (**EPOCH TV-1**) are built into the console itself. The cartridge only contains the game's ROM memory (and sometimes additional banking logic or RAM). The Super Pico Vision takes advantage of the RP2040's speed to emulate this memory in real time, directly on the hardware bus.

The **Super Pico Vision** fits inside the original cartridge shell, with a cutout required for the USB-C port. On my first prototype, the Pico was mounted vertically, but it protruded about half a millimeter beyond the cartridge shell, so I changed its orientation. Depending on the Pico version used, the USB-C opening will therefore be located on either the right or left side.

*(Note: The shell used for this project comes from an original cartridge with a faulty ROM chip.)*

A 3D model of the original cartridge shell is available here, already featuring the USB-C cutout and the logo. It can be printed in two colors if your 3D printer supports multicolor printing.

## Two Hardware Versions

The **Super Pico Vision** is available in two versions: one for the **Purple RP2040** and another for the **YD-RP2040**. Each version has a different pinout, but this makes no difference to the cartridge's operation, which remains exactly the same on both models.

**Getting started:** Once the Pico has been soldered onto the PCB, simply copy the `.uf2` firmware file to the board, then copy your ROM files onto it to start playing on your console.

## Supported Cartridge Formats

The Super Cassette Vision used several cartridge formats depending on the game. The Super Pico Vision supports all of them:

| Cartridge type | Program memory (ROM) | Additional RAM | Examples |
|---|---:|---:|---|
| Standard cartridge | 8 to 128 KB | None | Most SCV games |
| RAM cartridge | 32 KB | 8 KB | BASIC Nyuumon, Dragon Slayer, Pop & Chips, Shogi |
| Large RAM cartridge | 128 KB | 4 KB | Pole Position II |

## Firmware Overview

The cartridge has its own firmware, allowing games to be loaded via USB-C.

Simply connect the Pico to a computer using a USB cable. It will appear as a removable drive named **"SUPERPICO"**. You can then copy your ROM files (`.bin`, `.scv` or `.rom`) directly onto it, just as you would with a regular USB flash drive.

For games that use battery-backed RAM (*BASIC Nyuumon*, *Dragon Slayer*, *Pop & Chips*, *Shogi* and *Pole Position II*), you must add **"[RAM]"** to the end of the filename so that the cartridge allocates the necessary RAM and save memory.

One of the cartridge's special features is the ability to create and manage save files for `[RAM]` games *(this feature is still in BETA)*.

When saving your progress in a `[RAM]` game, the cartridge creates a save file that can then be shared with other users. This is particularly useful for *BASIC Nyuumon*, as it allows users to share their programs with one another.

Importing a save file for a `[RAM]` game will automatically load the game with that save data.

### Additional Features

- **Return to menu:** While playing a game, simply hold down the console's **PAUSE** button for a few seconds.
- **Button 2:** Opens the controller test, allowing you to check the joystick and every button.
- **Button 3:** Launches a complete hardware diagnostic test of the console (chips, RAM and ROM) to check that everything is working correctly.

The project is available on **GitHub** and **PCBWay** (*Shared Projects*).

## Available for Purchase

- **€40** without the 3D-printed shell (shipping included).
- **€50** with the 3D-printed shell (shipping included).

Shipping available to most countries. *(Customs duties may apply depending on the destination country.)*
