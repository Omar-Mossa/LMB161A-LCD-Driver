# ATmega32 character LCD driver

A configurable Embedded C driver for an HD44780-compatible character LCD,
written as part of early microcontroller coursework. It supports four-bit and
eight-bit data modes through an ATmega32 digital-I/O abstraction.

## Capabilities

- Initialize the display in four-bit or eight-bit mode.
- Send commands, characters, strings, and unsigned integer values.
- Position the cursor by row and column.
- Clear or home the display and shift the cursor or display.
- Define and display up to eight custom CGRAM characters.
- Configure the data and control pins in `LCD_config.h`.

## Public API

`LCD_interface.h` exposes initialization, command/data transfer, cursor
positioning, text/number output, display shifts, and custom-character helpers.
Begin by calling `LCD_voidInit()`, then use the higher-level output functions.

## Dependencies

- AVR C toolchain and `<util/delay.h>`
- `STD_TYPES.h` and `BIT_MATH.h`
- The companion ATmega32 DIO interface and implementation
- A correctly wired HD44780-compatible LCD

The dependency headers are intentionally not duplicated in this repository;
provide them from the surrounding firmware project and select the wiring in
`LCD_config.h`.

## Validation status

This repository preserves a 2020 coursework driver. It has no standalone build,
simulator test, or current hardware regression suite, so wiring, timing, and
integration must be validated on the intended target before reuse.
