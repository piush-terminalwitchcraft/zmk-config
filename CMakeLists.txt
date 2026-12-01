# ZMK initializes display listeners with a NULL event. The pinned nice!oled
# revision dereferences that event in several widgets. Apply the small upstream
# source patch during configuration, before any of those sources are compiled.
# This works for both GitHub Actions and local west builds.
if(CONFIG_SHIELD_NICE_OLED)
  if(NOT ZEPHYR_NICE_OLED_MODULE_DIR)
    message(FATAL_ERROR "The pinned zmk-nice-oled module is missing; run west update.")
  endif()
  find_package(Git REQUIRED)
  set(display_patch "${CMAKE_CURRENT_LIST_DIR}/patches/nice-oled-startup.patch")
  execute_process(
    COMMAND "${GIT_EXECUTABLE}" -C "${ZEPHYR_NICE_OLED_MODULE_DIR}"
            apply --check "${display_patch}"
    RESULT_VARIABLE patch_check OUTPUT_QUIET ERROR_QUIET)
  if(patch_check EQUAL 0)
    execute_process(
      COMMAND "${GIT_EXECUTABLE}" -C "${ZEPHYR_NICE_OLED_MODULE_DIR}"
              apply "${display_patch}"
      RESULT_VARIABLE patch_result)
    if(NOT patch_result EQUAL 0)
      message(FATAL_ERROR "Could not apply the nice!oled display startup fix.")
    endif()
    message(STATUS "Applied nice!oled display startup fix")
  else()
    execute_process(
      COMMAND "${GIT_EXECUTABLE}" -C "${ZEPHYR_NICE_OLED_MODULE_DIR}"
              apply --reverse --check "${display_patch}"
      RESULT_VARIABLE reverse_check OUTPUT_QUIET ERROR_QUIET)
    if(NOT reverse_check EQUAL 0)
      message(FATAL_ERROR "nice!oled source differs from the pinned revision; review the startup patch.")
    endif()
    message(STATUS "nice!oled display startup fix already applied")
  endif()
endif()
