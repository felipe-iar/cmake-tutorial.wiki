## Introduction
The IAR Embedded Workbench IDE classic project format (`*.ewp`) provides internal environment variables such as for "Project directory" (`$PROJ_DIR$`) or for "Product directory" (`$TOOLKIT_DIR$`). These are called "Argument Variables" and they are not automatically propagated to CMake projects.

## Helpful Resources
* [IAR Argument Variables](https://netstorage.iar.com/FileStore/STANDARD/001/002/891/arm/doc/EWARM_IDEGuide.ENU.pdf#page=90)
* [`CMAKE_<lang>_COMPILER`](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER.html)
* [`PROJECT_NAME`](https://cmake.org/cmake/help/latest/variable/PROJECT_NAME.html)
* [`PROJECT_SOURCE_DIR`](https://cmake.org/cmake/help/latest/variable/PROJECT_SOURCE_DIR.html)
* [`cmake_path()`](https://cmake.org/cmake/help/latest/command/cmake_path.html)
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

* Now you can use these variables to reference those paths and resources in your CMake project. For example:
```cmake
project(MyProject C ASM)
# ...
# Get the IAR IDE Argument Variables in CMake
# ...
target_link_options(MyTarget1 PRIVATE --semihosting --config ${TOOLKIT_DIR}/config/generic.icf)
# ...
target_link_options(MyTarget2 PRIVATE --semihosting --config ${PROJ_DIR}/${PROJ_FNAME}.icf)
```

## Summary
It is possible to render almost any desired IAR Argument Variables in a CMake project so that its environment becomes more familiar. 