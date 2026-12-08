# ErgoDox EZ void-rift Keymap

## Build

From the repository root:

```sh
env PATH="/opt/homebrew/opt/avr-gcc@8/bin:/opt/homebrew/opt/avr-binutils/bin:$PATH" qmk compile -kb ergodox_ez/base -km void-rift
```

The firmware is written to:

```text
.build/ergodox_ez_base_void-rift.hex
```

## Flash

```sh
/opt/homebrew/bin/teensy_loader_cli -mmcu=atmega32u4 -w -v .build/ergodox_ez_base_void-rift.hex
```

When `Waiting for Teensy device...` appears, enter bootloader mode by pressing `MO(_SYM_NUM)` + top-inner left key (`QK_BOOT`), or press the physical ErgoDox EZ reset button.

## One-Time Setup

If AVR/Teensy tools are missing:

```sh
brew tap qmk/qmk
brew tap osx-cross/arm
brew tap osx-cross/avr
brew install qmk/qmk/qmk teensy_loader_cli
```
