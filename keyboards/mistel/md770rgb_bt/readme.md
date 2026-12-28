# Mistel MD770 RGB BT

![Mistel Barocco MD770 RGB BT](https://api.mistelkeyboard.com/upload/keyboard/cover_1591780850.png)

[Right PCB](https://raw.githubusercontent.com/markwellis/mistel-md770-qmk/main/docs/mistel-md770-photos/right-pcb.jpg)

A split 85-key keyboard with a built-in Bluetooth module and a USB updater.

* Keyboard Maintainer: [Mark Ellis](https://github.com/markwellis)
* Hardware Supported: MD770BT-M, US 85-key layout, HT32F52352
* Hardware Availability: [Mistel Barocco MD770 RGB BT](https://www.mistelkeyboard.com/products/94f05206cb24bbeeb103e664e89d7b98)

## Build

After [setting up the build environment](https://docs.qmk.fm/getting_started_build_tools),
build each half from the QMK root:

    make mistel/md770rgb_bt/right:default
    make mistel/md770rgb_bt/left:default

The [default keymap](keymaps/default/readme.md) provides QWERTY, Fn shortcuts,
lighting and connection controls. For DIP switches, programmable profiles and
macros, use [default_mistel](keymaps/default_mistel/readme.md) instead of
`default` in the build and flash commands. Clear QMK settings when switching
between these keymaps.

## Flash

**Back up any stock settings and macros before installing QMK.** The right
half uses the first 64 KiB of external SPI flash for EEPROM. Resetting settings
or consolidating the wear-levelling journal erases that entire block.
Standalone left-half settings are transient.

Install [pok3rtool](https://github.com/pok3r-custom/pok3rtool) with MD770 RGB BT
support. Until that support is merged, use the
[MD770 device-ID branch](https://github.com/markwellis/pok3rtool/tree/mistel-md770).
The tool's existing CYKB protocol handles both the initial stock-to-QMK
installation and subsequent updates through the retained Mistel bootloader.
On Linux, the user running `pok3rtool` needs USB device access to the
connected half and its updater.

Flash each half separately, using its normal host USB port with the
inter-half cable disconnected:

    make mistel/md770rgb_bt/right:default:flash
    make mistel/md770rgb_bt/left:default:flash

Equivalent QMK CLI commands are `qmk flash -kb mistel/md770rgb_bt/right -km default`
and `qmk flash -kb mistel/md770rgb_bt/left -km default`. The tool requests updater
entry automatically from stock firmware. From QMK, use one of the bootloader
shortcuts below before flashing. Connect only the half being flashed and
check that the image belongs to that half.

The flash target invokes the external tool as follows:

    pok3rtool flash QMK mistel_md770rgb_bt_right_default.bin --no-boot

Use the left binary for the left half. The tool verifies application checksums
and writes its version metadata. It leaves the half in the updater after a
successful update: disconnect host USB at the keyboard for ten seconds, then
reconnect without holding keys to start QMK. Keep the inter-half cable
disconnected during this power cycle. Automatic return checking expects
Mistel's vendor interface, which QMK does not expose.
Normal flashing preserves the factory bootloader and protection settings
and needs no PCB bridge. Images must be word-aligned and no larger than
115 KiB (`0x1cc00`); the port's normal builds satisfy these requirements.

## Hardware

The right half is the USB master. The left half also works independently over
USB. The two halves exchange key and lighting data over UART. Do not mix QMK
and stock halves; that combination has not been tested.

LED2 blue follows the stock charging input: steady when high, or three short
flashes followed by a three-second gap when low and charging indication is
eligible. Low battery uses the same burst on red and disables RGB. Caps Lock is
steady red over USB and briefly flashes over Bluetooth; blue charging and red
Caps indications can coexist.

On battery power, the right half idles after ten minutes and wakes from a
local key. The left half can idle after 300 ms without activity. USB and
power-bank Bluetooth typing, reconnection, RGB and USB suspend/wake have
been tested. Battery sleep/wake, runtime, charge current and termination
have not been verified on hardware.

## Bootloader

* Hold Delete on the right half, or Escape on the left half, while connecting USB to clear QMK settings and enter the stock updater.
* On the right half, press Pn+Insert to enter the updater without clearing settings. Both status indicators flash three times.

These methods need functioning firmware. ROM recovery requires opening the
case: SEL2 on the right and SEL4 on the left select ROM recovery at power-on.
Do not bridge pads during normal flashing. Board photos and verified stock
recovery procedures are available in the optional
[hardware and recovery reference](https://github.com/markwellis/mistel-md770-qmk).
