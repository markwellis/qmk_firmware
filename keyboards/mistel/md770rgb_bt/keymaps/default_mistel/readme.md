# Factory-style MD770 RGB BT keymap

Build both halves from the QMK root:

    make mistel/md770rgb_bt/right:default_mistel
    make mistel/md770rgb_bt/left:default_mistel

See the [keyboard instructions](../../readme.md) for flashing and recovery.

## Connections

Pn+1 selects Bluetooth output; Pn+2 selects USB. Startup restores the last
selected output and Bluetooth slot. Tap Pn+F1/F2/F3 to select slot 1/2/3. On
USB, the selection takes effect when you switch to Bluetooth with Pn+1 and
release all keys. Hold Pn+F1/F2/F3 for three seconds to pair. USB uses QMK
rollover settings; Bluetooth uses six-key reports.

## Layouts and profiles

Pn+Quote cycles QWERTY, Colemak and Dvorak. Pn+Left GUI toggles GUI lock. Pn+M
selects the default profile; Pn+comma, Pn+dot and Pn+slash select three
programmable QMK profile layers. The selected base layout and profile persist
independently. The layer indicator is off, red, green or blue respectively. Fn+R
held for one second resets the selected profile's assignments after all keys are
released when dynamic keymaps are enabled. Hold both physical Alt keys for one
second to reset all QMK settings and reboot.

The right-half DIP switches retain their factory functions:

| Switch | On |
| --- | --- |
| 1 | Mac function keys and Alt/GUI ordering |
| 2 | Swap Caps Lock and left Ctrl |
| 3 | Swap left Alt and GUI outside Mac mode |
| 4 | Swap Caps Lock and Fn, unless switch 2 is on |

## Assignments and macros

The right `default_mistel` build enables QMK dynamic keymaps without requiring
host software. In any profile, press Fn+Right Ctrl, tap a destination, type its
replacement key or macro, then press Pn to save. Hold Fn or Pn while choosing a
destination to edit its function bank. Release all keys to apply the assignment.
Press Fn+Right Ctrl again to exit. White indicates the editor; blinking white
indicates recording; solid red after saving indicates a capacity error.
Single-key assignments retain normal held-key behaviour. Recorded macro
sequences persist across normal reboots.

Recording reads original layout assignments and uses a 40 ms interval rather
than measuring typing speed. Fn+T/G/B during recording add 15/100/500 ms per
complete tap before the next recorded event. The first explicit interval starts
from zero; subsequent explicit intervals start from 40 ms. Half-millisecond
intervals round up to a millisecond. Recorded delays keep keyboard tasks
running; playback stops when another key is pressed. Imported native tap
commands retain QMK tap timing. Held ordinary keys prevent playback from
starting; held modifiers are allowed.

Hold Fn+Left Shift or Pn+Left Shift for three seconds, release them, then tap a
new position to relocate that control within the selected profile. Both Shift
keys and Right Ctrl are excluded. Fn/Pn assignments remain reserved even when
DIP4 temporarily changes their roles. The original Fn and Pn positions restore
Right GUI and Application respectively. Explicit Caps assignments or Fn
relocation take precedence over DIP4's Fn swap.

Profile reset and full reset flash the profile indicator white five times. The
recorder defaults to 20 shared macro slots and 200 events in 800 bytes of RAM.
`DYNAMIC_KEYMAP_MACRO_COUNT` and `MD770_MACRO_RECORD_EVENTS` change these
limits; recordings share the remaining logical EEPROM space after 19 keymap
layers and other settings. Each profile, including the default, has independent
ordinary, Fn and Pn assignments. Profile reset restores all three banks; later
recordings reclaim macro slots without remaining assignments.
`DYNAMIC_KEYMAP_ENABLE=no` removes the editor from a custom build. An
interrupted macro-store update disables playback until a full settings reset.

## Lighting

The `default_mistel` keymap keeps the factory Fn media/navigation shortcuts and
Pn lighting controls. Pn+Escape selects a colour, Pn+F5 advances the effect,
Pn+0 turns lighting off, Pn+Up/Down changes brightness and Pn+Left/Right changes
speed. Pn+F6/F7/F8 adjusts red/green/blue. Lighting defaults off; effects use
QMK RGB Matrix.

Pn+F9 enters per-key colour editing and lights the layer indicator white. Select
a colour with Pn+Escape or Pn+F6/F7/F8, then tap ordinary keys to paint them;
tapping with the same colour again clears a key. Ordinary typing is suppressed
while editing; Fn and Pn remain controls. Pn+F9 saves and exits; Pn+F10 shows
the saved colours. Pn+F5 also selects native QMK effects, including a
WASD/arrow-key effect. Lighting sleeps with the USB host. The Caps Lock
indicator follows the host independently of RGB Matrix.

## Userspace

It can be built with external QMK userspace using `USER_NAME=<name>`.
The optional `housekeeping_task_keymap()` callback lets that userspace add
housekeeping without replacing the factory task. Other standard QMK user
hooks are available where the factory keymap does not already implement them.
