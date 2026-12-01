# Corne Caramel + OLED animation trials

Hardware: Corne 3x6 with three thumb keys per half. The owner confirmed OLED
screens but their resolution and controller are unknown. This trial assumes
**SSD1306, I2C address 0x3c, standard Corne wiring and nice!nano v2**.
The bootloader's generic nice!nano ID does not confirm the controller revision.

## Displays and build

Two commits add **128×32** and **128×64 OLED** trial builds. The latest commit
builds both resolutions for both halves plus one settings-reset UF2, so there is
no need to switch commits to download both. They use `nice_oled`, with no
nice!view adapter or e-paper shield.
The geometry shield sets both the display's hardware dimensions and the custom
screen's canvas size. The left display has WPM-reactive Bongo Cat and the right
has the Pokémon loop. The narrow 32-pixel panel uses the module's cropped framing
for the larger character sprites. See the [module gallery](https://github.com/mctechnology17/zmk-nice-oled#gallery).

Push to GitHub to trigger **Actions → Build ZMK firmware**. When the build succeeds,
download and unzip its `firmware` artifact. All normal firmware files from a run
use the same Caramel keymap and dependencies.

| File | Destination |
| --- | --- |
| `corne-left-caramel-oled-128x32.uf2` | Left half, 128×32 trial |
| `corne-right-caramel-oled-128x32.uf2` | Right half, 128×32 trial |
| `corne-left-caramel-oled-128x64.uf2` | Left half, 128×64 trial |
| `corne-right-caramel-oled-128x64.uf2` | Right half, 128×64 trial |
| `settings-reset-nice-nano-v2.uf2` | Both halves, once to clear old bonds |

## Flashing and pairing

1. Double-tap reset and copy the settings-reset UF2 onto the mounted bootloader
   drive of **each half**, letting it reboot. This erases saved pairings/settings.
2. Double-tap reset again and flash the matching left/right normal UF2 files.
3. Power both halves off and on together. Forget the old Corne pairing on the
   computer, press **Lower + C** for Bluetooth profile 0, then pair **Corne**.
   Only the left half pairs with the computer; the halves pair with each other.
4. Use **Lower + J** to select Bluetooth output when testing while USB is connected.

Try the 128×32 pair first, then the 128×64 pair if the display is blank, scrambled
or cut off. Always flash left firmware to the left half and right firmware to the
right half. Once split pairing works, changing only the OLED resolution does not
require another settings reset. The 128×64 trial also changes the multiplex ratio
and COM pin configuration; this is more than a canvas-size change.

On Linux use the bootloader drive shown in the file manager. If mounting manually,
identify it with `lsblk -o NAME,LABEL,SIZE,FSTYPE,MOUNTPOINTS` each time rather than
assuming `/dev/sdb`. The drive normally disappears after accepting the UF2.

If keys work but the screen stays blank, the assumed driver, address or wiring may
be wrong. A different resolution cannot fix those. If USB works but battery power
does not, check battery charge, switches and connections.

## Keymap

```text
Tab    W L Y P B       Z F O U '   Backspace
Shift  C R S T G       M N E I A   Shift
Ctrl   Q J V D K       X H / , .   Escape
       GUI Lower Space   Enter Raise AltGr
```

Hold the middle left thumb for Lower: numbers, navigation and Bluetooth.
Hold the middle right thumb for Raise: symbols and F1–F12.
These shortcuts refer to the base-layer letters and work on the left half alone:

| Shortcut | Action |
| --- | --- |
| Lower + C / R / S / T / G | Select Bluetooth profile 0 / 1 / 2 / 3 / 4 |
| Lower + Q | Clear the selected host pairing (not the split bond) |
| Lower + J | Prefer Bluetooth output |
| Lower + V | Prefer USB output |

## Configuration and startup fix

`config/corne.conf` is shared; `corne_left.conf` and `corne_right.conf` select the
animations. ZMK 0.3.0 and the display module revision are pinned in `config/west.yml`.
The module's display listeners need to handle ZMK's initial NULL event. The root
`CMakeLists.txt` applies `patches/nice-oled-startup.patch` automatically, registered
through `zephyr/module.yml`. Keep these files with the config. Repeated builds
accept an already-applied patch; incompatible module changes stop configuration.

Firmware compilation runs in GitHub Actions. Local checks cover YAML, key bindings,
configuration and startup callbacks, not the physical keyboard.
