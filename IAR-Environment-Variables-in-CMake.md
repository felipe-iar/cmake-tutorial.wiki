## Introduction
The IAR Embedded Workbench IDE classic project format (`*.ewp`) provides internal environment variables such as for "Project directory" (`$PROJ_DIR$`) or for "Product directory" (`$TOOLKIT_DIR$`). These are called "Argument Variables" and they are not automatically propagated to CMake projects.

## Helpful Resources
* [IAR Argument Variables](https://netstorage.iar.com/FileStore/STANDARD/001/002/891/arm/doc/EWARM_IDEGuide.ENU.pdf#page=90)
* [`CMAKE_<lang>_COMPILER`](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER.html)
* [`CMAKE_COMMAND`](https://cmake.org/cmake/help/latest/variable/CMAKE_COMMAND.html)
* [`PROJECT_NAME`](https://cmake.org/cmake/help/latest/variable/PROJECT_NAME.html)
* [`PROJECT_SOURCE_DIR`](https://cmake.org/cmake/help/latest/variable/PROJECT_SOURCE_DIR.html)
* [`add_custom_target()`](https://cmake.org/cmake/help/latest/command/add_custom_target.html)
* [`cmake_path()`](https://cmake.org/cmake/help/latest/command/cmake_path.html)
* [`message()`](https://cmake.org/cmake/help/latest/command/message.html)
* [`set()`](https://cmake.org/cmake/help/latest/command/set.html#set)


## Description
In your `CMakeLists.txt` use the following CMake commands after `project()` to get the corresponding IAR IDE Argument Variables counterparts, assuming that the project is using the `C` language:
```cmake
# Get the IAR IDE Argument Variables in CMake
cmake_path(GET CMAKE_C_COMPILER PARENT_PATH COMPILER_DIR)
cmake_path(GET COMPILER_DIR PARENT_PATH TOOLKIT_DIR)
cmake_path(GET TOOLKIT_DIR PARENT_PATH EW_DIR)
set(PROJ_DIR "${PROJECT_SOURCE_DIR}")
set(PROJ_FNAME ${PROJECT_NAME})
```

>[!NOTE]
>Referencing CMake Variables differs syntactically from referencing IAR Argument Variables:
>| __IAR Argument Variable__ | __CMake Variable__ |
>| ------------------------- | ------------------ |
>| `$VARIABLE_NAME$`         | `${VARIABLE_NAME}` |

### Example

Now you can use these variables to reference those paths and resources in your CMake project. For example:
```cmake
project(MyProject C ASM)
# ...
# Get the IAR IDE Argument Variables in CMake
# ...
target_link_options(MyTarget1 PRIVATE --semihosting --config=${TOOLKIT_DIR}/config/generic.icf)
# ...
target_link_options(MyTarget2 PRIVATE --vfe --map=. --config=${PROJ_DIR}/${PROJ_FNAME}.icf)
```

## Target-oriented Argument Variables
CMake offers target-oriented [Generator Expressions](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html) for accessing [Target Artifacts](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html#target-artifacts) information. For example, when using with a target named `tgt`:
```cmake
set(TARGET_DIR $<TARGET_FILE_DIR:tgt>)
set(TARGET_PATH $<TARGET_FILE:tgt>)
```
These can be consumed directly by target-oriented commands such as [`target_compile_options()`](https://cmake.org/cmake/help/latest/command/target_compile_options.html), [`target_compile_definitions()`](https://cmake.org/cmake/help/latest/command/target_compile_definitions.html) or [`target_link_options()`](https://cmake.org/cmake/help/latest/command/target_link_options.html).

>[!TIP]
>It is not possible to access the output of generator expressions at configure-time (e.g., via `message()`). One trick for debugging such expressions at build time is to rely on `add_custom_target()`:
>```cmake
>add_custom_target(genex-tgt-dir COMMAND ${CMAKE_COMMAND} -E echo "${TARGET_DIR}")
>add_custom_target(genex-tgt-path COMMAND ${CMAKE_COMMAND} -E echo "${TARGET_PATH}")
>```
>Then, build with `cmake --build ... --target genex-tgt-dir` and `cmake --build ... --target genex-tgt-path` to print the result.

## Summary
It is possible to render almost any desired IAR Argument Variables in a CMake project so that its environment becomes more familiar. 