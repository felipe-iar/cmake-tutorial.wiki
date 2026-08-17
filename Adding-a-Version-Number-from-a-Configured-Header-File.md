This interactive example describes how to set a CMake target's `VERSION` property, automatically configure a header file that contains both integer-formatted and string-formatted preprocessor symbols based on that version, and then consume those symbols from the application code.

## Helpful Resources
* [`VERSION`](https://cmake.org/cmake/help/latest/prop_tgt/VERSION.html#prop_tgt:VERSION)
* [`set_target_properties()`](https://cmake.org/cmake/help/latest/command/set_target_properties.html#command:set_target_properties)
* [`get_property()`](https://cmake.org/cmake/help/latest/command/get_property.html#command:get_property)
* [`string(REGEX MATCH ...)`](https://cmake.org/cmake/help/latest/command/string.html#regex-match)
* [`configure_file()`](https://cmake.org/cmake/help/latest/command/configure_file.html#configure-file)
* [`target_include_directories()`](https://cmake.org/cmake/help/latest/command/target_include_directories.html#target-include-directories)

## Interactive Example
A CMake project example is provided at [examples/version](https://github.com/iarsystems/cmake-tutorial/tree/master/examples/version):

| __Project files__
| -
| `CMakeLists.txt`
| `main.c`
| `version.h.in`

The `main()` function will print the application version information provided by `version.h` (configured by CMake).

## Tasks
- Perform the following tasks on `CMakeLists.txt` (click to show/hide answers):

<details><summary><b>TODO 1: Set the target's <code>VERSION</code> to <code>1.2.3</code></b></summary>

```cmake
set_target_properties(target PROPERTIES
  VERSION 1.2.3
)
```

</details>

<details><summary><b>TODO 2: Expose the target's <code>VERSION</code> to the application</summary>

```cmake
get_target_property(App_VERSION target VERSION)
string(REGEX MATCH "^([0-9]+)\\.([0-9]+)\\.([0-9]+)" _dummy ${App_VERSION})
set(App_VERSION_MAJOR ${CMAKE_MATCH_1})
set(App_VERSION_MINOR ${CMAKE_MATCH_2})
set(App_VERSION_PATCH ${CMAKE_MATCH_3})
```

</details>

<details><summary><b>TODO 3: Configure <code>version.h</code> from <code>version.h.in</code></b></summary>

```cmake
configure_file(
  ${CMAKE_CURRENT_SOURCE_DIR}/version.h.in
  ${CMAKE_CURRENT_BINARY_DIR}/include/version.h
)
```

</details>

</details>

<details><summary><b>TODO 4: Add `build/include` to the target's include directories</b></summary>

```cmake
target_include_directories(version PUBLIC "${CMAKE_CURRENT_BINARY_DIR}/include")
```

</details>

- Perform the following task on <code>version.h.in</code> (click to show/hide answers):

<details><summary><b>TODO 5: Import CMake's version variables as preprocessor-defined symbols</b></summary>

```cmake
#define App_VERSION       "@App_VERSION@"
#define App_VERSION_MAJOR @App_VERSION_MAJOR@
#define App_VERSION_MINOR @App_VERSION_MINOR@
#define App_VERSION_PATCH @App_VERSION_PATCH@
```

</details>

- Finally build and test the project. Refer to the [tutorial](https://github.com/IARSystems/cmake-tutorial#readme) for more information.
```
Test project /home/.../cmake-tutorial/examples/version/build
    Start 1: string-version-test
1/2 Test #1: string-version-test ..............   Passed    0.21 sec
    Start 2: integer-version-test
2/2 Test #2: integer-version-test .............   Passed    0.21 sec

100% tests passed out of 2
```

>[!NOTE]
>Although this example focuses on an executable target, the same concepts apply to library targets.