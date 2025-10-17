This interactive example describes the configuration details for when, in a CMake project, an executable target make use of an user library.

## Helpful Resources
* [`add_library()`](https://cmake.org/cmake/help/latest/command/add_library.html#command:add_library)
* [`add_subdirectory()`](https://cmake.org/cmake/help/latest/command/add_subdirectory.html#command:add_subdirectory)
* [`target_include_directories()`](https://cmake.org/cmake/help/latest/command/target_include_directories.html#command:target_include_directories)
* [`target_link_libraries()`](https://cmake.org/cmake/help/latest/command/target_link_libraries.html#command:target_link_libraries)


## Interactive Example
When a project complexity increases, it might make sense to break down the complexity into multiple targets such as an executable along one or more user libraries. In such cases, organizing libraries in subdirectories is a good practice. These subdirectories usually contain their own `CMakeLists.txt` which are later consumed by an executable target. A CMake project example like this is provided at [examples/libs](https://github.com/iarsystems/cmake-tutorial/tree/master/examples/libs):

| __Project files__
| -
| `lib/inc/crc32.h`
| `lib/src/crc32.c`
| `lib/CMakeLists.txt`
| `CMakeLists.txt`
| `main.c`

The `main()` function uses the library's `crc32()` function.

## Tasks
- Prepare the library by filling the missing information in `lib/CMakeLists.txt` (click to show/hide answers):

<details><summary><b>TODO 1: Add the <code>lib</code> library target</b></summary>

```cmake
add_library(lib)
```

>__Note__
>When creating targeted libraries using `add_library()`, CMake will automatically detect the corresponding IAR Archive Tool (`<target>/bin/iarchive`) during the configuration phase.

</details>

<details><summary><b>TODO 2: Configure the <code>lib</code> library sources</b></summary>

```cmake
target_sources(lib PRIVATE src/crc32.c)
```

</details>

<details><summary><b>TODO 3: Using the <code>PUBLIC</code> scope, expose the <code>lib</code> headers (inc) to other targets</b></summary>

```cmake
target_include_directories(lib PUBLIC inc)
```

</details>

- In the application's <code>CMakeLists.txt</code> perform the following tasks (click to show/hide answers):

<details><summary><b>TODO 4: Add the <code>lib</code> subdirectory (contains the <code>lib</code> target)</b></summary>

```cmake
add_subdirectory(lib)
```

</details>

<details><summary><b>TODO 5: Link the <code>lib</code> library target against the <code>libs</code> executable target</b></summary>

```cmake
target_link_libraries(libs lib)
```

</details>

- Finally, build and test the project. Refer to the [tutorial](https://github.com/IARSystems/cmake-tutorial#readme) for more information.