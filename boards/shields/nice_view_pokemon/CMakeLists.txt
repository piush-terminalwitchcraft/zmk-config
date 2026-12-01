# SPDX-License-Identifier: MIT
if(NOT CONFIG_ZMK_SPLIT OR CONFIG_ZMK_SPLIT_ROLE_CENTRAL)
  message(FATAL_ERROR "nice_view_pokemon is for the peripheral/right half only")
endif()

if(CONFIG_ZMK_DISPLAY AND CONFIG_NICE_VIEW_WIDGET_STATUS)
  zephyr_library_include_directories(${CMAKE_SOURCE_DIR}/include)
  zephyr_library_sources(custom_status_screen.c)
  zephyr_library_sources(widgets/bolt.c widgets/util.c)
  zephyr_library_sources(widgets/pokemon.c widgets/peripheral_status.c)
endif()
