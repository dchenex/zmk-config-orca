# ZMK config for the Keychron Orca Echo

My Kyria layout (from [dchenex/zmk-config](https://github.com/dchenex/zmk-config)) ported to the Keychron Orca Echo: a 49-key split with a trackball and a left thumb wheel.

**[View the layout →](https://dchenex.github.io/zmk-config-orca/)** (every layer plus an interactive combo map)

- `config/orca_echo.keymap`: the ZMK keymap (layers QWERTY, Num, Nav, Mouse, plus the symbol/bracket/editing combos).
- `docs/orca-echo-layers.md`: layer-by-layer text diagrams and what moved from the Kyria.
- `docs/index.html`: the source of the [layout page](https://dchenex.github.io/zmk-config-orca/).

## Before building

Keychron has not published a ZMK board/shield for the Orca Echo yet, so this repo has no `build.yaml` or `west.yml`. When the board files are out:

1. Check the key position numbers in the keymap header against Keychron's matrix.
2. Point the trackball's input listener at the Mouse layer (see the auto-mouse comment in the keymap).
3. Set `CONFIG_ZMK_BLE_PROFILE_COUNT=3` if Keychron's config doesn't, so the Bluetooth key cycles the Orca's 3 hosts.
4. Add `build.yaml` / `west.yml` for the Orca board and build with GitHub Actions.
