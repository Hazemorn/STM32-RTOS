cmake_minimum_required(VERSION 3.23)

set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(TOOLCHAIN_PREFIX arm-none-eabi-)
set(CMAKE_C_COMPILER   ${TOOLCHAIN_PREFIX}gcc)
set(CMAKE_CXX_COMPILER ${TOOLCHAIN_PREFIX}g++)
set(CMAKE_ASM_COMPILER ${TOOLCHAIN_PREFIX}gcc)
set(CMAKE_OBJCOPY      ${TOOLCHAIN_PREFIX}objcopy)
set(CMAKE_SIZE         ${TOOLCHAIN_PREFIX}size)

set(MCU_FLAGS "-mcpu=cortex-m3 -mthumb")
set(COMMON_FLAGS "${MCU_FLAGS} -ffunction-sections -fdata-sections -Wall")
set(CMAKE_C_FLAGS_INIT   "${COMMON_FLAGS}")
set(CMAKE_CXX_FLAGS_INIT "${COMMON_FLAGS}")
set(CMAKE_ASM_FLAGS_INIT "${MCU_FLAGS}")
set(CMAKE_EXE_LINKER_FLAGS_INIT "${MCU_FLAGS} --specs=nano.specs --specs=nosys.specs")
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)

project(game2048 C ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_library(freertos STATIC
    middlewares/FreeRTOS/src/croutine.c
    middlewares/FreeRTOS/src/event_groups.c
    middlewares/FreeRTOS/src/queue.c
    middlewares/FreeRTOS/src/stream_buffer.c
    middlewares/FreeRTOS/src/tasks.c
    middlewares/FreeRTOS/src/list.c
    middlewares/FreeRTOS/src/timers.c
    middlewares/FreeRTOS/portable/GCC/ARM_CM3/port.c
    middlewares/FreeRTOS/portable/MemMang/heap_4.c
)

target_include_directories(freertos PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/middlewares/FreeRTOS/include
    ${CMAKE_CURRENT_SOURCE_DIR}/middlewares/FreeRTOS/portable/GCC/ARM_CM3
    ${CMAKE_CURRENT_SOURCE_DIR}/config
)

add_executable(gameRTOS.elf)

target_compile_definitions(gameRTOS.elf PRIVATE
    STM32F103xB
)

target_include_directories(gameRTOS.elf PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/core/inc
    ${CMAKE_CURRENT_SOURCE_DIR}/drivers/CMSIS/core
    ${CMAKE_CURRENT_SOURCE_DIR}/drivers/CMSIS/device
    ${CMAKE_CURRENT_SOURCE_DIR}/drivers/STM32F1xx_LL_Driver/inc
)

target_sources(gameRTOS.elf PRIVATE
    core/src/main.c
    core/src/stm32f1xx_it.c
    drivers/CMSIS/device/system_stm32f1xx.c
    drivers/CMSIS/device/startup_stm32f103xb.s
    drivers/STM32F1xx_LL_Driver/src/stm32f1xx_ll_gpio.c
    drivers/STM32F1xx_LL_Driver/src/stm32f1xx_ll_rcc.c
    drivers/STM32F1xx_LL_Driver/src/stm32f1xx_ll_utils.c
)

target_link_options(gameRTOS.elf PRIVATE
    -T${CMAKE_CURRENT_SOURCE_DIR}/linker/STM32F103xx_FLASH.ld
    -Wl,-Map=${CMAKE_CURRENT_BINARY_DIR}/gameRTOS.map
    -Wl,--gc-sections
)

target_link_libraries(gameRTOS.elf PRIVATE freertos)
