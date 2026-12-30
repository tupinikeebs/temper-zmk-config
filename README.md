# Temper ZMK Config

This is my personal ZMK config for the [temper](https://github.com/raeedcho/temper).

Some notes about this config:
- Four main layers (default, numbers/symbols, navigation, and function)
- Default layer is Colemak DHm, and there's also a gaming layer that can be toggled on
- Navigation layer has vim-like arrow keys

![Temper Keymap](keymap_img/temper.svg)

## ZMK Studio

1. Flash `temper_left.uf2` to the left half and `temper_right.uf2` to the right half.
2. Connect the **left** half by USB and open [zmk.studio](https://zmk.studio) in Chrome or Edge, or use the desktop app.
3. To unlock, hold both middle thumb keys (Num + Nav) and press the top key of the right half's inner column (J).

Changes saved in Studio stay on the keyboard, so later edits to `temper.keymap` only show up after **Restore Stock Settings** in Studio.

Flash `settings_reset.uf2` to both halves only if they stop pairing with each other, then flash the normal files again.
