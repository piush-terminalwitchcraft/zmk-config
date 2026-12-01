# nice!view Pokémon peripheral

This shield is for `corne_right nice_view_adapter nice_view_pokemon` with ZMK
v0.3.0 and nice!nano v2. It deliberately rejects central/non-split builds. Use the
stock `nice_view` shield on the left. Never include both display shields in one
build.

The overlay and the status drawing helpers are copied from the stock ZMK
nice!view shield. Only the peripheral artwork and its timer are changed. The
140×68 image occupies the stock artwork region of the 160×68 display, leaving
20 pixels for the rotated battery/connection status. All LVGL animation updates
run on the display work queue. Frame zero is shown immediately. Idle stops frame
advancement without modifying ZMK's activity state or its normal sleep timeout.

`CONFIG_NICE_VIEW_POKEMON_FRAME_MS` defaults to 250 (four frames per second), with
a supported range of 100–5000 milliseconds. This affects only the Pokémon build.
Images are constant flash data: 32 × 1232 bytes plus descriptors, with no decoded
full-frame animation buffer allocated on the heap. The timer is removed when its
widget is deleted.

## Sources

- Display widget, overlay and helpers: [ZMK v0.3.0 nice!view](https://github.com/zmkfirmware/zmk/tree/v0.3.0/app/boards/shields/nice_view).
  Copyright The ZMK Contributors; see `LICENSE.zmk` (MIT).
- Pokémon Gold animation: [`animation1_0.c` through `animation1_31.c` from
  Ziembski/nice-view-press-start](https://github.com/Ziembski/nice-view-press-start/tree/6892f92550d3eecd1d6c8b441f4c441b2e5ec1d4/boards/shields/nice_view_press_start/src/images).
  Copyright (c) 2025 Ziembski; see `LICENSE.press-start` (MIT).
  Frame data/descriptors are unchanged; includes are consolidated and a frame
  pointer table is added in `widgets/pokemon.c`.

Pokémon and the original game artwork belong to their respective owners; the
upstream code license does not transfer ownership of those characters/artwork.

No external animation module is fetched during builds. The normal stock right
firmware is also built as a rollback option. Changing between these firmware
variants does not require a settings reset.
