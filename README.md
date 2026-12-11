ZMK config for my TOTEM split keyboard (two halves + a plain XIAO BLE dongle over USB).

## Keymap

[`config/totem.keymap`](config/totem.keymap) is a **QWERTY Miryoku-style layout** with home-row mods,
based on [Miryoku](https://github.com/manna-harbour/miryoku). The home-row mods use
[urob's "timeless" timing](https://github.com/urob/zmk-config#timeless-homerow-mods).
Every layer is drawn in the comments of the keymap file.

```
╭─────┬─────┬─────┬─────┬─────╮           ╭─────┬─────┬─────┬─────┬─────╮
│  Q  │  W  │  E  │  R  │  T  │           │  Y  │  U  │  I  │  O  │  P  │
│A/GUI│S/ALT│D/CTL│F/SFT│  G  │           │  H  │J/SFT│K/CTL│L/ALT│'/GUI│
┌─────┼─────┼─────┼─────┼─────┼─────┤     ├─────┼─────┼─────┼─────┼─────┼─────┐
│SHIFT│  Z  │  X  │  C  │  V  │  B  │     │  N  │  M  │  ,  │  .  │  /  │SHIFT│
└─────┴─────┴─────┼─────┼─────┼─────┤     ├─────┼─────┼─────┼─────┴─────┴─────┘
                  │ ESC │SPACE│ TAB │     │ENTER│BKSPC│ DEL │
                  │media│ nav │mouse│     │ sym │ num │ fun │
                  ╰─────┴─────┴─────╯     ╰─────┴─────┴─────╯
```

* **Tap** a thumb key for Esc / Space / Tab / Enter / Backspace / Delete.
  **Hold** it for a layer. The layer's keys are on the *other* hand.
  * Space → NAV: arrows, Home/End, PgUp/PgDn, copy/paste/undo, Caps Word
  * Tab → MOUSE: mouse movement, scrolling, clicks
  * Esc → MEDIA: volume, play/pause, Bluetooth, **ZMK Studio unlock** (Y position)
  * Backspace → NUM: numpad on the left hand (`7 8 9` / `4 5 6` / `1 2 3`, `0` on the thumb)
  * Enter → SYM: the NUM layer with Shift held (`!@#$%^&*()` sit on the same keys as `1`–`0`)
  * Delete → FUN: F1–F12 laid out like the numpad
* **Hold** A S D F / J K L ' for GUI, Alt, Ctrl, Shift.
  Use the mod on the *opposite* hand from the key it modifies: for `R`, hold `J` and tap `R`.
  For a same-hand shortcut, hold the mod a bit longer (more than 280 ms).
* Hold Backspace to get the NUM layer. To repeat Backspace, **tap it once, then press and hold**.
* The outer pinky keys are Shift. Tap one to capitalise the next letter, or hold it like a normal Shift.
* To flash a half, enter its bootloader: hold Space, Tab or Esc and **double-tap** Q (left half),
  or hold Enter, Backspace or Delete and **double-tap** P (right half).

Set the computer's keyboard layout to **English (US)**.

> If you saved changes with ZMK Studio, they override the keymap in this file. To use the
> keymap from the firmware again, click "Restore Stock Settings" in ZMK Studio.
