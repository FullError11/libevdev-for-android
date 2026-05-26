cmake_minimum_required(VERSION 3.14)

project(libevdev-for-android LANGUAGES C)

set(LIBEVDEV_PATH ${CMAKE_CURRENT_SOURCE_DIR}/libevdev)
set(LIBEVDEV_AUTOGEN_DIR ${CMAKE_CURRENT_BINARY_DIR}/autogen_for_libevdev)

find_package(Python3 REQUIRED COMPONENTS Interpreter)

find_path(LINUX_INCLUDE_DIR NAMES linux/input.h linux/input-event-codes.h)
if(NOT LINUX_INCLUDE_DIR)
        message(FATAL_ERROR "linux include dir not found")
else()
        message(STATUS "linux include dir: ${LINUX_INCLUDE_DIR}")
endif()
set(INPUT_HEADER_PATH "${LINUX_INCLUDE_DIR}/linux/input.h")
if(NOT EXISTS ${INPUT_HEADER_PATH})
        message(FATAL_ERROR "Header file \"linux/input.h\" is not exists")
endif()
set(INPUT_EVENT_CODES_HEADER_PATH "${LINUX_INCLUDE_DIR}/linux/input-event-codes.h")
if(NOT EXISTS ${INPUT_EVENT_CODES_HEADER_PATH})
        message(FATAL_ERROR "Header file \"linux/input-event-codes.h\" is not exists")
endif()

set(EVENT_NAMES_OUTPUT "${LIBEVDEV_AUTOGEN_DIR}/event-names.h")
add_custom_command(
        OUTPUT ${EVENT_NAMES_OUTPUT}
        COMMAND ${Python3_EXECUTABLE}
                ${LIBEVDEV_PATH}/libevdev/make-event-names.py
                ${INPUT_HEADER_PATH}
                ${INPUT_EVENT_CODES_HEADER_PATH}
                > ${EVENT_NAMES_OUTPUT}
        DEPENDS ${LIBEVDEV_PATH}/libevdev/make-event-names.py
                ${INPUT_HEADER_PATH}
                ${INPUT_EVENT_CODES_HEADER_PATH}
        COMMENT "Generating event-names.h for libevdev-fa"
)
set(CONFIG_OUTPUT "${LIBEVDEV_AUTOGEN_DIR}/config.h")
add_custom_command(
        OUTPUT ${CONFIG_OUTPUT}
        COMMAND touch ${CONFIG_OUTPUT}
        COMMENT "Generating config.h for libevdev-fa"
)

add_custom_target(libevdev-autogen DEPENDS ${EVENT_NAMES_OUTPUT} ${CONFIG_OUTPUT})


add_library(libevdev-fa STATIC
        ${LIBEVDEV_PATH}/libevdev/libevdev.c
        ${LIBEVDEV_PATH}/libevdev/libevdev-names.c
        ${LIBEVDEV_PATH}/libevdev/libevdev-uinput.c
)
add_dependencies(libevdev-fa libevdev-autogen)
target_include_directories(libevdev-fa PUBLIC
        ${LIBEVDEV_PATH}
        ${LIBEVDEV_AUTOGEN_DIR}
)
target_compile_options(libevdev-fa PRIVATE
        -Wno-unused-parameter
        -fvisibility=hidden
        -Wmissing-prototypes
        -Wstrict-prototypes
)
