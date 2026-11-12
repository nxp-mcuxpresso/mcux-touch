# SPDX-License-Identifier: Apache-2.0

cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(frdm_touch)

# Remove Freemaster
add_compile_definitions(NT_FREEMASTER_SUPPORT=0)

set(LIB_DIR ${ZEPHYR_BASE}/../modules/lib/nxp_touch)
set(SDK_DIR ${ZEPHYR_BASE}/../modules/hal/nxp/mcux/mcux-sdk-ng)
set(SDK_DRV_DIR ${ZEPHYR_BASE}/../modules/hal/nxp/mcux/mcux-sdk-ng/drivers)

set(TSI_VERSION 5)

# target_include_directories(app PRIVATE src/)
target_include_directories(app PRIVATE src/boards)

# Include board specific files
if((CONFIG_BOARD STREQUAL frdm_ke15z))
    set(BOARD_DIR  ${CMAKE_CURRENT_SOURCE_DIR}/src/boards/frdm_ke15z)

elseif((CONFIG_BOARD STREQUAL frdm_ke16z))
    set(BOARD_DIR  ${CMAKE_CURRENT_SOURCE_DIR}/src/boards/frdm_ke16z)

elseif((CONFIG_BOARD STREQUAL frdm_ke17z))
    set(BOARD_DIR  ${CMAKE_CURRENT_SOURCE_DIR}/src/boards/frdm_ke17z)

elseif((CONFIG_BOARD STREQUAL frdm_ke17z512))
    set(BOARD_DIR  ${CMAKE_CURRENT_SOURCE_DIR}/src/boards/frdm_ke17z512)

elseif((CONFIG_BOARD STREQUAL frdm_mcxa577))
    set(BOARD_DIR  ${CMAKE_CURRENT_SOURCE_DIR}/src/boards/frdm_mcxa577)
    set(TSI_VERSION 6)

else()
    message(FATAL_ERROR "Board is not supported by nxp_touch library module!")
endif()

# target_sources(app PRIVATE
#     src/main.c
#     src/main.h
# )

# Board specific config files
target_include_directories(app PRIVATE ${BOARD_DIR})

target_sources(app PRIVATE
    ${BOARD_DIR}/main.c
    ${BOARD_DIR}/board.h
    ${BOARD_DIR}/nt_setup.h
    ${BOARD_DIR}/nt_setup.c
)

# Not all board variants ship a main.h (e.g. frdm_mcxa577 does not), so only
# add it to the source list when the file actually exists for this board.
if(EXISTS ${BOARD_DIR}/main.h)
    target_sources(app PRIVATE ${BOARD_DIR}/main.h)
endif()


target_include_directories(app PRIVATE
    ${LIB_DIR}/source/controls
    ${LIB_DIR}/source/electrodes
    ${LIB_DIR}/source/filters
    ${LIB_DIR}/source/keydetectors
    ${LIB_DIR}/source/modules
    ${LIB_DIR}/source/system
    ${LIB_DIR}/source/safety
    ${LIB_DIR}/source/xtalk
    ${LIB_DIR}/source/drivers/tsi
    ${LIB_DIR}/include
    ${BOARD_DIR}/
)


# touch middleware files
target_sources(app PRIVATE
${LIB_DIR}/source/controls/nt_control_arotary.c
${LIB_DIR}/source/controls/nt_control_aslider.c
${LIB_DIR}/source/controls/nt_control_keypad.c
${LIB_DIR}/source/controls/nt_control_matrix.c
${LIB_DIR}/source/controls/nt_control_proxi.c
${LIB_DIR}/source/controls/nt_control_rotary.c
${LIB_DIR}/source/controls/nt_control_slider.c
${LIB_DIR}/source/controls/nt_controls.c
${LIB_DIR}/source/electrodes/nt_electrodes.c
${LIB_DIR}/source/filters/nt_filters.c
${LIB_DIR}/source/keydetectors/nt_keydetector_afid.c
${LIB_DIR}/source/keydetectors/nt_keydetector_safa.c
${LIB_DIR}/source/keydetectors/nt_keydetector_usafa.c
${LIB_DIR}/source/keydetectors/nt_keydetector_mbw.c
${LIB_DIR}/source/modules/nt_module_gpio.c
${LIB_DIR}/source/modules/nt_module_gpioint.c
${LIB_DIR}/source/modules/nt_module_tsi.c
${LIB_DIR}/source/modules/nt_modules.c
${LIB_DIR}/source/nt.c
${LIB_DIR}/source/system/nt_system.c
${LIB_DIR}/source/system/nt_system_frmstr.c
${LIB_DIR}/source/system/nt_system_mem.c
${LIB_DIR}/source/xtalk/nt_xtalk.c
${LIB_DIR}/source/safety/nt_safety_gpio.c
${LIB_DIR}/source/safety/nt_safety_crc.c
${LIB_DIR}/source/safety/nt_safety.c

${LIB_DIR}/source/drivers/tsi/nt_drv_tsi_common.c
${LIB_DIR}/source/drivers/tsi/nt_drv_tsi_driver.c

${SDK_DRV_DIR}/crc/fsl_crc.c
${SDK_DRV_DIR}/gpio/fsl_gpio.c
)

# TSI version specific sources, selected by TSI_VERSION
target_sources(app PRIVATE
    ${LIB_DIR}/source/drivers/tsi/nt_drv_tsi_v${TSI_VERSION}_driver_specific.c
    ${LIB_DIR}/source/drivers/tsi/nt_drv_tsi_v${TSI_VERSION}_driver_specific.h
    ${SDK_DRV_DIR}/tsi/tsi_v${TSI_VERSION}/fsl_tsi_v${TSI_VERSION}.c
)

if(TSI_VERSION EQUAL 5)
    target_sources(app PRIVATE
        ${SDK_DRV_DIR}/ftm/fsl_ftm.c
        ${SDK_DRV_DIR}/lpit/fsl_lpit.c
    )
    include_directories(app PRIVATE ${SDK_DIR}/drivers/ftm)
endif()

#------------------- ADD HAL SDK drivers -------------------------------------------------
include_directories(app PRIVATE ${SDK_DIR}/drivers/tsi/tsi_v${TSI_VERSION})
include_directories(app PRIVATE ${SDK_DIR}/drivers/crc)
include_directories(app PRIVATE ${SDK_DIR}/drivers/gpio)

# Device-specific include directories must match the selected board/CPU.
# Adding the wrong device tree (e.g. MCXA577) unconditionally causes the
# compiler to resolve fsl_device_registers.h / peripheral headers against
# the wrong SoC, leading to "No valid CPU defined!" and missing symbol errors.
if((CONFIG_BOARD STREQUAL frdm_ke15z))
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE15Z7)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE15Z7/drivers)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/periph6)

elseif((CONFIG_BOARD STREQUAL frdm_ke16z))
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE16Z4)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE16Z4/drivers)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/periph3)

elseif((CONFIG_BOARD STREQUAL frdm_ke17z))
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE17Z7)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE17Z7/drivers)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/periph7)

elseif((CONFIG_BOARD STREQUAL frdm_ke17z512))
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE17Z9)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/MKE17Z9/drivers)
    include_directories(app PRIVATE ${SDK_DIR}/devices/Kinetis/KE/periph9)

elseif((CONFIG_BOARD STREQUAL frdm_mcxa577))
    include_directories(app PRIVATE ${SDK_DIR}/devices/MCX/MCXA/MCXA577)
    include_directories(app PRIVATE ${SDK_DIR}/devices/MCX/MCXA/MCXA577/drivers)
    include_directories(app PRIVATE ${SDK_DIR}/devices/MCX/MCXA/periph4)
endif()


#------------------- ADD application Source files -----------------------------------------
include_directories(app PRIVATE src)


# target_sources(app PRIVATE 
#                     src/main.c
# #                   src/nt_setup.c
# )
