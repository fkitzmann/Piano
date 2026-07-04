# PCA9635 Note Address Mapping

## Overview
This project uses PCA9635 I2C LED driver / expander chips to control note outputs.
Each board handles 16 note channels, and the board is selected by its I2C address.

## I2C Board Addresses
Each board is created in code with the following I2C addresses:

- Board 1: `0x40`
- Board 2: `0x41`
- Board 3: `0x42`
- Board 4: `0x43`
- Board 5: `0x44`
- Board 6: `0x45`

> The schematic pins labeled `A0` through `A6` are I2C address selection pins for the PCA9635 chips.
> They choose which board responds on the I2C bus, not which note channel is active.

## MIDI Note Ranges per Board
The note ranges used in code are defined in `include/Settings.h`.

- Board 1: MIDI `21` to `36`
- Board 2: MIDI `37` to `52`
- Board 3: MIDI `53` to `68`
- Board 4: MIDI `69` to `84`
- Board 5: MIDI `85` to `100`
- Board 6: MIDI `101` to `108`

## Channel Mapping
The code writes PWM to each board using an inverted index:

`channel = BOARD_X_MAX_ID - midiId`

That means the highest MIDI note on the board maps to channel `0`, and the lowest MIDI note maps to channel `15` (or `7` on board 6).

### Board 1 (I2C `0x40`, MIDI 21-36)
- MIDI 21 → Channel 15
- MIDI 22 → Channel 14
- MIDI 23 → Channel 13
- MIDI 24 → Channel 12
- MIDI 25 → Channel 11
- MIDI 26 → Channel 10
- MIDI 27 → Channel 9
- MIDI 28 → Channel 8
- MIDI 29 → Channel 7
- MIDI 30 → Channel 6
- MIDI 31 → Channel 5
- MIDI 32 → Channel 4
- MIDI 33 → Channel 3
- MIDI 34 → Channel 2
- MIDI 35 → Channel 1
- MIDI 36 → Channel 0

### Board 2 (I2C `0x41`, MIDI 37-52)
- MIDI 37 → Channel 15
- MIDI 38 → Channel 14
- MIDI 39 → Channel 13
- MIDI 40 → Channel 12
- MIDI 41 → Channel 11
- MIDI 42 → Channel 10
- MIDI 43 → Channel 9
- MIDI 44 → Channel 8
- MIDI 45 → Channel 7
- MIDI 46 → Channel 6
- MIDI 47 → Channel 5
- MIDI 48 → Channel 4
- MIDI 49 → Channel 3
- MIDI 50 → Channel 2
- MIDI 51 → Channel 1
- MIDI 52 → Channel 0

### Board 3 (I2C `0x42`, MIDI 53-68)
- MIDI 53 → Channel 15
- MIDI 54 → Channel 14
- MIDI 55 → Channel 13
- MIDI 56 → Channel 12
- MIDI 57 → Channel 11
- MIDI 58 → Channel 10
- MIDI 59 → Channel 9
- MIDI 60 → Channel 8
- MIDI 61 → Channel 7
- MIDI 62 → Channel 6
- MIDI 63 → Channel 5
- MIDI 64 → Channel 4
- MIDI 65 → Channel 3
- MIDI 66 → Channel 2
- MIDI 67 → Channel 1
- MIDI 68 → Channel 0

### Board 4 (I2C `0x43`, MIDI 69-84)
- MIDI 69 → Channel 15
- MIDI 70 → Channel 14
- MIDI 71 → Channel 13
- MIDI 72 → Channel 12
- MIDI 73 → Channel 11
- MIDI 74 → Channel 10
- MIDI 75 → Channel 9
- MIDI 76 → Channel 8
- MIDI 77 → Channel 7
- MIDI 78 → Channel 6
- MIDI 79 → Channel 5
- MIDI 80 → Channel 4
- MIDI 81 → Channel 3
- MIDI 82 → Channel 2
- MIDI 83 → Channel 1
- MIDI 84 → Channel 0

### Board 5 (I2C `0x44`, MIDI 85-100)
- MIDI 85 → Channel 15
- MIDI 86 → Channel 14
- MIDI 87 → Channel 13
- MIDI 88 → Channel 12
- MIDI 89 → Channel 11
- MIDI 90 → Channel 10
- MIDI 91 → Channel 9
- MIDI 92 → Channel 8
- MIDI 93 → Channel 7
- MIDI 94 → Channel 6
- MIDI 95 → Channel 5
- MIDI 96 → Channel 4
- MIDI 97 → Channel 3
- MIDI 98 → Channel 2
- MIDI 99 → Channel 1
- MIDI 100 → Channel 0

### Board 6 (I2C `0x45`, MIDI 101-108)
- MIDI 101 → Channel 7
- MIDI 102 → Channel 6
- MIDI 103 → Channel 5
- MIDI 104 → Channel 4
- MIDI 105 → Channel 3
- MIDI 106 → Channel 2
- MIDI 107 → Channel 1
- MIDI 108 → Channel 0

## Notes
- The `PCA9635` writes use `write1(channel, pwm)` in `src/main.cpp`.
- `A0`-`A6` are I2C address pins on the expander; they select the board address.
- The note mapping is entirely separate from the I2C address select pins.
