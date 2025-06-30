## Introduction
This interactive example describes how to build the FreeRTOS template example with IAR.

## Helpful Resources
* [Generator Expressions](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html)

## Interactive Example
For this example we will use the FreeRTOS official `cmake_example` project sources from https://github.com/freertos/freertos-kernel and build it for an Arm Cortex-M4 target:

| __Project files__
| -
| [`examples/cmake_example/CMakeLists.txt`](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/main/examples/cmake_example/CMakeLists.txt)
| [`examples/cmake_example/main.c`](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/main/examples/cmake_example/main.c)
| [`examples/template_configuration/FreeRTOSConfig.h`](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/main/examples/template_configuration/FreeRTOSConfig.h)


The `main()` function starts the FreeRTOS Kernel and runs a periodic task. For more information, refer to the [**FreeRTOS Beginners Guide**](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/02-Quick-start-guide).

## Tasks
### Prepare the template by filling the missing information in <code>examples/cmake_example/CMakeLists.txt</code> (click to show/hide answers):

<details><summary><b>TODO 1: Enable Assembly.</b></summary>

```cmake
project(example C ASM)
```

</details>

<details><summary><b>TODO 2: Set the FREERTOS_PORT to the desired target.</b></summary>

```cmake
set(FREERTOS_PORT "IAR_ARM_CM3" CACHE STRING "" FORCE)
```

</details>

<details><summary><b>TODO 3: Compile the library for the desired target CPU.</b></summary>

```cmake
target_compile_options(freertos_kernel PRIVATE
    ### Previous options
    ### IAR C Options
    $<$<COMPILE_LANG_AND_ID:C,IAR>:--cpu=cortex-m4> )
```

</details>

<details><summary><b>TODO 4: Add compiler flag for building the application for the desired target CPU.</b></summary>

```cmake
target_compile_options(${PROJECT_NAME} PRIVATE
    $<$<COMPILE_LANG_AND_ID:C,IAR>:--cpu=cortex-m4> )
```

</details>

<details><summary><b>TODO 5: Add linker flag for enabling Arm semihosting for printf().</b></summary>

```cmake
target_link_options(${PROJECT_NAME} PRIVATE
    $<$<COMPILE_LANG_AND_ID:C,IAR>:--semihosting> )
```

</details>

<details><summary><b>TODO 6: Set C_STANDARD to a compatible value.</b></summary>

In the IAR Compiler, the C_STANDARD is computed automatically by the language standard provided by the compiler.

```cmake
# set_property(TARGET freertos_kernel PROPERTY C_STANDARD 90)
```

</details>

### The template configuration needs to be updated adequately for the desired target. In the <code>examples/template_configuration/FreeRTOSConfig.h</code> perform the following tasks (click to show/hide answers):

<details><summary><b>TODO 1: Update configTICK_TYPE_WIDTH_IN_BITS.</b></summary>

```c
#define configTICK_TYPE_WIDTH_IN_BITS              TICK_TYPE_WIDTH_32_BITS
```

</details>

<details><summary><b>TODO 2: Update configMAX_SYSCALL_INTERRUPT_PRIORITY.</b></summary>

```c
#define configMAX_SYSCALL_INTERRUPT_PRIORITY     5
```

> __NOTES__
>See https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/04-Demos/ARM-Cortex/RTOS-Cortex-M3-M4 for more information.

</details>

- Finally, build and test the project. Refer to the [tutorial](https://github.com/IARSystems/cmake-tutorial#readme) for more information.
