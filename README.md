# Corne Caramel + nice!view / Pokémon

The owner confirmed that the original screens matched the profile circles and
landscape artwork pictured in [TerminalWitchcraft/zmk-config-corne](https://github.com/TerminalWitchcraft/zmk-config-corne).
That repository's [build matrix](https://github.com/TerminalWitchcraft/zmk-config-corne/blob/e5350b91a284db64c3ba6f9f661e3f8f6b6e0227/build.yaml)
includes `nice_nano_v2` with `corne_left/right nice_view_adapter nice_view`.
This configuration uses those nice!view variants, with display support explicitly
enabled (the reference repository's shared config disables displays).

The earlier SSD1306 128×32/128×64 OLED trials used the wrong display interface.
nice!view uses the `sharp,ls0xx` SPI driver and a 160×68 panel. The adapter supplies
the nice!nano SPI pin mapping and disables the Corne's OLED I2C bus. There are no
OLED geometry overrides. An optional local shield adds Pokémon animation using
the same display driver and pin mapping as the working stock build.

## Expected screens

- Left: battery, output status, WPM graph, Bluetooth profile circles and layer.
- Right: battery/connection status and stock landscape artwork. ZMK chooses
  either mountain or balloon artwork at startup; the exact picture can vary.
- Optional right Pokémon build: the same battery/connection status, with a
  32-frame Pokémon Gold animation replacing the landscape. The left stays stock.

The stock nice!view shield provides a custom screen, so
`CONFIG_ZMK_DISPLAY_STATUS_SCREEN_CUSTOM=y` is intentional. Do not replace it with
`BUILT_IN`, which selects ZMK's generic display layout instead.

## Build and flash

Push to GitHub and wait for **Actions → Build ZMK firmware** to succeed. Download
and unzip the `firmware` artifact from that run. Use these files, not earlier
files with `oled`, `128x32`, `128x64` or `status` in their names:

| File | Destination |
| --- | --- |
| `corne-left-caramel-niceview.uf2` | Left half |
| `corne-right-caramel-niceview.uf2` | Right half |
| `corne-right-caramel-niceview-pokemon.uf2` | Right half, optional Pokémon animation |
| `settings-reset-nice-nano-v2.uf2` | Either half, only when intentionally clearing settings |

Connect one half by USB, double-tap reset, and copy its UF2 onto the mounted
bootloader drive. It will reboot and the drive will disappear. Repeat for the
other half. Keep existing pairings: a settings reset is unnecessary for changing
the display driver when the two halves already communicate.

A late copy error caused by the reboot can be normal. Test the resulting keyboard
rather than treating that message alone as proof of failure. Do not delete
CURRENT.UF2 or copy multiple firmware files to the drive at once.

## Pokémon option and rollback

Use `corne-left-caramel-niceview.uf2` with
`corne-right-caramel-niceview-pokemon.uf2`. If the current stock left firmware is
already working, only the right half needs reflashing. Do **not** flash
`settings-reset` for this display change; retain the existing host and split bonds.
To revert the animation, flash `corne-right-caramel-niceview.uf2` on the right.

The optional shield is a small adaptation of ZMK's stock nice!view peripheral
widget. It retains the Sharp LS0xx driver, SPI wiring, battery and connection
widgets. It doesn't change the Caramel keymap, radio settings, USB output or sleep
timeout. The animation runs at four frames per second while the right half is
active and holds its last frame while idle. Right-half key activity resumes it.
Animations add display/CPU activity, so battery runtime may be shorter than stock.
The unresolved loss of power when unplugging USB requires a separate hardware check.

Preview the artwork in the upstream
[nice!view Press Start gallery](https://github.com/Ziembski/nice-view-press-start#gallery).
Only its Pokémon Gold sequence is used here, not its Wild Gunmen animation or
display implementation. Source revisions and licenses are in
[the local shield README](boards/shields/nice_view_pokemon/README.md).
Compilation in GitHub Actions checks build compatibility; display behavior still
needs testing on the physical keyboard. No firmware is guaranteed bug-free.

## Bluetooth and power

Testing established that both halves type over Bluetooth when separately powered
by USB, but input stops on one/both halves when USB is removed. Host Bluetooth and
the wireless split can work; the battery-power problem remains unverified on the
physical keyboard. Charge each half through its own USB connection with its switch
ON and test typing after unplugging each half separately. A cached 100% reading
or retained nice!view image does not prove that the battery is powering the board.
If a half still fails unplugged, check that half's battery connection, switch,
battery and charging circuitry. Display-driver changes cannot repair those.

## Caramel controls

```text
Tab    W L Y P B       Z F O U '   Backspace
Shift  C R S T G       M N E I A   Shift
Ctrl   Q J V D K       X H / , .   Escape
       GUI Lower Space   Enter Raise AltGr
```

Lower is the middle left thumb (triangle keycap); Raise is the middle right thumb.
The following shortcuts use base-layer letter positions:

| Shortcut | Action |
| --- | --- |
| Lower + C / R / S / T / G | Select host profile 0 / 1 / 2 / 3 / 4 |
| Lower + Q | Clear selected host pairing, not the split bond |
| Lower + J | Prefer Bluetooth output, including with USB connected |
| Lower + V | Prefer USB output |

ZMK and the GitHub build workflow remain pinned to v0.3.0. The Caramel keymap is
unchanged. USB diagnostic logging is removed for normal operation. Sleep resumes
after 15 minutes; the display can retain its last image while sleeping.
