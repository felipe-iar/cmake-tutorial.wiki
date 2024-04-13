## Introduction
The IAR driver built into CMake provides different compiler optimization flags depending on the selected build type.

## Helpful Resources
* [Default and Custom Configurations](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html#id38)
* [CMAKE_CONFIGURATION_TYPES](https://cmake.org/cmake/help/latest/variable/CMAKE_CONFIGURATION_TYPES.html#cmake-configuration-types)
* [CMAKE_BUILD_TYPE](https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html#variable:CMAKE_BUILD_TYPE)

## Description
The CMake variable [CMAKE_CONFIGURATION_TYPES](https://cmake.org/cmake/help/latest/variable/CMAKE_CONFIGURATION_TYPES.html#cmake-configuration-types) provides four build configurations and also allows user custom build configurations.

As per CMake 3.28.1, the default build configuration types and their differences are:
| Build configuration | Initial options for the IAR compiler 
| -                   | -
| `Debug`             | `-r`
| `Release`           | `-Oh -DNDEBUG`
| `RelWithDebInfo`    | `-Oh -DNDEBUG -r`
| `MinSizeRel`        | `-Ohz -DNDEBUG`

## Tasks
* Select the desired [CMAKE_BUILD_TYPE](https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html#variable:CMAKE_BUILD_TYPE) at _configure-time_. For example, for building using high optimization for minimal binary size:
```
mkdir build-MinSizeRel
cd build-MinSizeRel
cmake .. -G Ninja --toolchain /path/to/your-iar-toolchain-file.cmake -DCMAKE_BUILD_TYPE=MinSizeRel
```
>[!NOTE]
>When the project is built, the compiler will initially get the selected optimization flags (`-Ohz -DNDEBUG`).

