if(CONFIG_SHIELD_TORABO_TSUKI_LP_LEFT OR CONFIG_SHIELD_TORABO_TSUKI_LP_RIGHT)
  zephyr_library()
  zephyr_include_directories(${APPLICATION_SOURCE_DIR}/include)
  zephyr_library_sources(
    src/board.c
    src/mini_trackpad_init_reg.c
  )
  target_include_directories(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/include)
  target_sources(app PRIVATE
    src/input_processor_trackball_accel.c
    src/studio_ble_prospector_bridge.c
  )
  if(CONFIG_PAW3222)
    target_sources(app PRIVATE src/paw3222.c)
  endif()
endif()