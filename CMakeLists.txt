cmake_minimum_required(VERSION 3.16)
project(ovms3 LANGUAGES C CXX)

# 1) Sources
set(SRCS
  ovms_malloc.c
  buffered_shell.cpp
  console_async.cpp
  glob_match.cpp
  log_buffers.cpp
  metrics_standard.cpp
  ovms.cpp
  ovms_boot.cpp
  ovms_command.cpp
  ovms_config.cpp
  ovms_console.cpp
  ovms_events.cpp
  ovms_housekeeping.cpp
  ovms_led.cpp
  ovms_main.cpp
  ovms_metrics.cpp
  ovms_module.cpp
  ovms_mutex.cpp
  ovms_netmanager.cpp
  ovms_notify.cpp
  ovms_peripherals.cpp
  ovms_semaphore.cpp
  ovms_shell.cpp
  ovms_time.cpp
  ovms_timer.cpp
  ovms_utils.cpp
  ovms_version.cpp
  ovms_vfs.cpp
  string_writer.cpp
  task_base.cpp
  terminal.cpp
  test_framework.cpp
)

# 2) Build a standard static library
add_library(ovms3 STATIC ${SRCS})
target_include_directories(ovms3 PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
set_property(TARGET ovms3 PROPERTY CXX_STANDARD 17)
set_property(TARGET ovms3 PROPERTY C_STANDARD 11)

# 3) Optional: PSRAM cache workaround as a normal CMake option
option(CONFIG_SPIRAM_CACHE_WORKAROUND "Enable PSRAM cache issue workaround" OFF)
if(CONFIG_SPIRAM_CACHE_WORKAROUND)
  target_compile_options(ovms3 PUBLIC -mfix-esp32-psram-cache-issue)
endif()

# 4) Keep your git version define (OVMS_VERSION)
execute_process(
  COMMAND git -C ${CMAKE_CURRENT_SOURCE_DIR} describe --always --tags --dirty
  OUTPUT_VARIABLE OVMS_VERSION
  OUTPUT_STRIP_TRAILING_WHITESPACE
  ERROR_QUIET
)
if(OVMS_VERSION)
  target_compile_definitions(ovms3 PUBLIC OVMS_VERSION="${OVMS_VERSION}")
endif()

# 5) Things that ONLY apply when linking a final firmware/app (not to a static lib):
#    - WHOLE_ARCHIVE
#    - custom linker script (ovms_boot.ld)
#    - panic handler wrap
#
# Example if you later add an app target:
#
# add_executable(ovms3_app main.cpp)
# target_link_libraries(ovms3_app PRIVATE ovms3)
# target_link_options(ovms3_app PRIVATE
#   -Wl,--whole-archive $<TARGET_FILE:ovms3> -Wl,--no-whole-archive
#   -Wl,-T${CMAKE_CURRENT_SOURCE_DIR}/ovms_boot.ld
#   -Wl,--wrap=esp_panic_handler
# )
