# Orca Echo layout, draft v1 (ported from the Kyria)

Keymap: [config/orca_echo.keymap](../config/orca_echo.keymap). Made 2026-12-13 from `kyria_rev3.keymap` (commit 64d2395). The Kyria's Gallium layer and its toggle are left out at Daniel's request, as are the Bluetooth and bootloader combos. Trackball clicks come only from the Mouse layer, which turns on when the ball moves.

Legend: `Nav` / `Num` = hold for that layer. `x/y` = tap x, hold y. `▽` = transparent.

## Layer 0: QWERTY

```
Esc   Q    W    E     R    T                              Y    U     I     O    P    Bksp
Tab   A    S    D     F    G                              H    J     K     L    ;    '
Del*  Z    X    C     V    B   Nav                  Nav   N    M     ,     .   /\   Enter
Num  PrtSc* Win Alt  Ctrl Spc/Shift        (ball)  Spc/Ctrl Alt  Win BT→/Caps Num
                  ^ thumb wheel: volume
```

Same as the Kyria in the 3x6 blocks. What moved:

| Kyria key | Orca home | Why |
|---|---|---|
| Space/Shift (L thumb) | Left Space thumb | 1:1 |
| Num (L thumb, next to Space) | Both bottom corner keys | Daniel's choice |
| Del* (L inner) | Left pinky, row 3 (where Shift is on the stock board) | Daniel's choice |
| Enter (L inner) | Removed; that bottom-row key is empty | Enter stays on the right pinky |
| LCtrl, LAlt (L thumb) | Bottom row, Ctrl / Opt keys | Stock Orca spots |
| RWin (R thumb) | Right bottom row, next to right Ctrl | Daniel's choice |
| PrtSc (L thumb) | Left bottom row, between Alt and Ctrl | Daniel's choice |
| Space/Num (R thumb) | Right thumb (stock Backspace), now tap Space / hold Ctrl | Daniel's choice |
| Nav (R thumb) | Right inner key | Right-hand Nav kept |
| RCtrl (R thumb) | Hold the right Space | Daniel's choice |
| Play/Lock (R thumb) | Removed; lock is now on the Num layer (right Ctrl key) | Your call |
| Gallium toggle (R inner) | Removed, with the Gallium layer | Your call |
| Caps Lock (R inner) | Removed | Your call |

`PrtSc*`: tap for Print Screen, hold for Ctrl+Print Screen.
`BT→/Caps`: tap to switch to the next Bluetooth host (the Orca has 3), hold (half a second) for Caps Lock.

## Layer 1: Num (hold either bottom-corner Num key)

```
NumLk  /  7  8  9  -                   /  7  8  9  -  ▽
=      *  4  5  6  +                   *  4  5  6  +  =
▽      0  1  2  3  .  Bksp         ▽   0  1  2  3  .  ▽
Num ▽  ▽  ▽  ▽  ▽                       ▽  ▽  ▽  ▽  Num
          wheel: fast forward / rewind
```
Left-hand `=` is on the Tab key.

## Layer 2: Nav (hold either inner key)

```
▽  ▽    F7      F8      F9  ▽                PgUp  ▽     PgDn   Prev  Play  Next
▽  ▽    F4      F5      F6  ▽                Home  Up    End    ▽     ▽     ▽
▽  F10  F1/F11  F2/F12  F3  ▽  ▽         ▽   Left  Down  Right  ▽     ▽     ▽
          wheel: brightness
```
PgUp / PgDn, Prev / Play-Pause / Next track are new keys (placed by Daniel): the page and track keys were on the Kyria's right encoder, which the Orca does not have.

## Layer 3: Mouse (new, turns on when the trackball moves)

```
(all transparent except)       H: Back   J: Left click   K: Middle   L: Right click   ;: Forward
```
The Kyria had no pointer, so this layer is new. It needs a line in the board overlay that Keychron's shield will define; see the comment in the keymap.

## Combos

All keep the 250 ms idle rule. Every symbol, bracket and editing combo in the 3x6 blocks stays on the same keys, U + O `()` now needs 500 ms of no typing before it (instead of 250 ms) so it doesn't fire mid-word on "ou". Changes:

| Combo | Kyria keys | Orca keys |
|---|---|---|
| `}` | `,` + `.` | `,` + `.` (unchanged) |

## Thumb wheel

The Orca has one wheel (left). It keeps the Kyria's left knob: volume, fast forward / rewind on Num, brightness on Nav. The right knob's track skip and page up / down moved to Nav keys (above). Steps per turn are unknown until the shield exists.

## Open questions

1. ~~`,` + `.` clash~~ Settled: `}` on `,` + `.`; the `<>` combo is removed.
2. Right thumb: Space/Num (as drafted) or keep Keychron's Backspace there?
3. Your shortcuts are Windows-style (Win+L, Win+V, Ctrl+Z/X/C/V). Will the Orca be used with Windows, or does it need Mac versions?
4. Flashing: until Keychron releases the ZMK board files, this can only go in through Keychron Launcher, which may not support combos and macros. Worth checking when the board ships.
