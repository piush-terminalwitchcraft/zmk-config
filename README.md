# Corne Caramel: display and wireless diagnosis

These builds replace the custom Pokémon/Bongo Cat module with ZMK's built-in
status screen. The reported pixel dots are not valid status output. Removing
custom rendering lets us test the display driver without animation code.
Caramel letters, layers and Bluetooth shortcuts are unchanged.

## Build and flash

Push this commit to trigger **Actions → Build ZMK firmware**. Download the
`firmware` artifact from the successful run for this commit. Old animation
artifacts will not include these changes.

| File | Destination |
| --- | --- |
| `corne-left-status-oled-128x32.uf2` | Left, 128×32 test |
| `corne-right-status-oled-128x32.uf2` | Right, 128×32 test |
| `corne-left-status-oled-128x64.uf2` | Left, 128×64 test |
| `corne-right-status-oled-128x64.uf2` | Right, 128×64 test |
| `settings-reset-nice-nano-v2.uf2` | Both halves, only when clearing saved bonds |

Double-tap reset and copy one matching UF2 onto each half's bootloader drive.
The board reboots after accepting a UF2; a late copy/disconnection error alone
is not proof of failure. Use the same resolution pair from the same Actions run.
The display should show battery/connection indicators; the left also shows layer
and WPM, while the right shows its connection to the left. Display idle blanking
and deep sleep are temporarily disabled, so battery consumption will be higher.

Both variants still assume SSD1306, I2C address 0x3c, standard Corne wiring and
nice!nano v2. The hardware model is not confirmed. If plain status is still
scrambled at both resolutions, inspect the USB logs before changing more settings.
A nice!nano v1 needs a different board build: v1/v2 external-power GPIO polarities
are opposite. The generic bootloader ID alone cannot distinguish them.

## Separate connection failure from battery power failure

1. Power each half through its own USB cable, switches ON. Leave any inter-half
   TRRS cable disconnected. The existing configuration uses BLE between halves.
2. Hold Lower (middle left thumb / triangle) and tap J to select **Bluetooth**
   output, even while USB supplies power. Test keys on both halves.
3. Unplug USB from the right half and test its keys again. Then unplug the left
   and test again. Test typing, not only the display or a cached battery reading.
4. If input stops only when a cable is removed, investigate charging, battery
   connection and the power switch on that half. Each half needs its own power.
5. If only the left types even with both halves powered, reset split bonds:
   flash settings-reset to both halves before flashing either normal firmware;
   then flash the matching left/right images and restart both together. Forget
   the old host pairing and pair Corne again. Reset erases saved settings.

Corne appearing and connecting proves the left advertises to the host; it does
not prove the right is connected or either battery is powering its half.
Bluetooth settings displaying 100% is not a substitute for the unplugged typing
test. Do not assume the radio is disabled because the OLED is blank.

## USB diagnostic logs

All normal builds include ZMK's `zmk-usb-logging` snippet. After flashing, boot
normally (not the UF2 bootloader), connect one half by USB, and identify its
serial device with `ls -l /dev/serial/by-id/` or `ls /dev/ttyACM*`.
Open that port with a serial terminal at 115200 baud. On Arch, if `screen` is
installed, for example: `screen /dev/ttyACM0 115200`. Use the actual device name.
Capture each half separately, including startup/reconnection and display/I2C or
split connection errors. Sharing those logs will help identify the remaining
hardware/driver issue. Compiling alone does not establish hardware compatibility.

## Controls

```text
Tab    W L Y P B       Z F O U '   Backspace
Shift  C R S T G       M N E I A   Shift
Ctrl   Q J V D K       X H / , .   Escape
       GUI Lower Space   Enter Raise AltGr
```

Hold the middle left thumb for Lower (numbers, navigation and Bluetooth), and
middle right thumb for Raise (symbols and F1–F12).

| Shortcut | Action |
| --- | --- |
| Lower + C / R / S / T / G | Select host profile 0 / 1 / 2 / 3 / 4 |
| Lower + Q | Clear selected host pairing; does not clear split bonds |
| Lower + J | Prefer Bluetooth output |
| Lower + V | Prefer USB output |

ZMK and its GitHub build workflow remain pinned to v0.3.0. The animation module
and its startup patch are removed from this diagnostic version; earlier commits
retain them. Local checks do not replace the GitHub firmware build or hardware tests.
