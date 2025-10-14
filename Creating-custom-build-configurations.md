CMake brings a number of standard build configurations ([`Debug`](Selecting-build-types), [`Release`](Selecting-build-types), [`RelWithDebInfo`](Selecting-build-types) and [`MinSizeRel`](Selecting-build-types)). However there are cases in which the optimization objective is towards the maximum possible speed. In that case, it is necessary to create a custom build configuration. While this interactive example was tailored to work with the IAR C/C++ Compiler for Arm, it can easily ported to other architectures.
## Helpful Resources
* [build configurations](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html#build-configurations)
* [`CMAKE_MODULE_PATH`](https://cmake.org/cmake/help/latest/variable/CMAKE_MODULE_PATH.html)
* [`include()`](https://cmake.org/cmake/help/latest/command/include.html#command:include)

## Interactive example
A CMake project example is provided at [examples/custom](https://github.com/iarsystems/cmake-tutorial/tree/master/examples/custom):

| __Project files__
| -
| `CMakeLists.txt`
| `iar-cspysim.cmake`
| `iar-custom.cmake`
| `sqrt.c`
| `sqrtf.c`
| `systick.mac`

The goal of this interactive example is to use 2 custom build configurations created in `iar-custom.cmake`, configure the project, build the project using different configurations and finally execute simulated tests for multiple configurations.

## Tasks
- Perform the following tasks (click to show/hide answers):

<details>
<summary><b>TODO 1: Include the CMake modules to the project</b></summary>

On the `CMakeLists.txt` project file:

```cmake
list(APPEND CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR})
include(iar-cspysim)
include(iar-custom)
```

- Save the file.

> __NOTES__
> - The `iar-custom.cmake` module creates two new custom build configurations for the CMake project: `HighSpeed` and `MaxSpeed`. Inspect the contents of the module for details on their configuration flags.

</details>

<details>

<summary><b>TODO 2: Configure the project</b></summary>

- Configure the project for using the "Ninja Multi-Config" generator:

```bash
cmake -Bbuild -G"Ninja Multi-Config" [--toolchain /path/to/iar-toolchain-file.cmake]
```

> __NOTES__
> - CMake uses the host platform's default compiler. When [cross-compiling](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling) embedded applications, the compiler must be specified (e.g., through environment variables or a toolchain file). See [Enabling the IAR Compiler](https://github.com/iarsystems/cmake-tutorial#enabling-the-iar-compiler) in the [cmake-tutorial](https://github.com/iarsystems/cmake-tutorial) for other alternatives.

</details>

<details>

<summary><b>TODO 3: Build all configurations</b></summary>

- With the project configured, build each existing build configuration:

```bash
cmake --build build --config Debug
cmake --build build --config Release
cmake --build build --config RelWithDebInfo
cmake --build build --config MinSizeRel
cmake --build build --config HighSpeed
cmake --build build --config MaxSpeed
```

> __NOTES__
> - You can, instead build with `--verbose` in case you want to see details about the command lines CMake generated for each build configuration.

</details>

<details>

<summary><b>TODO 4: Test each configuration</b></summary>

- With all build configurations built, you can test them with CTest:

```bash
ctest --test-dir build -C debug --verbose
ctest --test-dir build -C maxspeed --verbose
```

> __NOTES__
> - The C-SPY simulator provides sampled rough estimates and should not replace actual hardware for cycle-accurate measurements.

</details>

## Summary
This interactive example covered the basics on how to create custom build configurations in CMake. Now you can make use of the `*.cmake` modules on your projects whenever they require custom configurations, not covered by CMake's defaults.

## Related Articles
* [Selecting build types](Selecting-build-types)
* [IAR Compiler options in a CMake project](IAR-Compiler-options-in-a-CMake-project)
* [Using Ninja Multi-Config](Using-Ninja-Multi‐Config)