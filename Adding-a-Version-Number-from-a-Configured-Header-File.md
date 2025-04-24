## Introduction
This interactive example describes how to consume the `project()`'s version in your source code. This example will print out the project version.

## Helpful Resources
* [`<PROJECT_NAME>_VERSION`](https://cmake.org/cmake/help/latest/variable/PROJECT-NAME_VERSION.html#variable:%3CPROJECT-NAME%3E_VERSION)
* [`configure_file()`](https://cmake.org/cmake/help/latest/command/configure_file.html#configure-file)
* [`target_include_directories()`](https://cmake.org/cmake/help/latest/command/target_include_directories.html#target-include-directories)

## Interactive Example
A CMake project example is provided at [examples/version](https://github.com/iarsystems/cmake-tutorial/tree/master/examples/version):

| __Project files__
| -
| `CMakeLists.txt`
| `version.h.in`
| `main.c`

The `main()` function will print out the project version taken from `version.h`, provided by CMake at _configure-time_.

## Tasks
- Perform the following tasks on `CMakeLists.txt` (click to show/hide answers):

<details><summary><b>TODO 1: Add the <code>project()</code>'s <code>VERSION</code> and set it to <code>2.7.1</code></b></summary>

```cmake
project(Project LANGUAGES C VERSION 2.7.1)
```

</details>

<details><summary><b>TODO 2: Configure <code>version.h.in</code> to generate <code>version.h</code></b></summary>

```cmake
configure_file(version.h.in version.h)
```

</details>

</details>

<details><summary><b>TODO 3: Add the Project Binary Directory to the target's include directories</b></summary>

```cmake
target_include_directories(version PUBLIC "${PROJECT_BINARY_DIR}")
```

</details>

- Perform the following task on <code>version.h.in</code> (click to show/hide answers):

<details><summary><b>TODO 4: Define the C macros with the CMake placeholders for version</b></summary>

```cmake
#define Project_VERSION_MAJOR @Project_VERSION_MAJOR@
#define Project_VERSION_MINOR @Project_VERSION_MINOR@
#define Project_VERSION_PATCH @Project_VERSION_PATCH@
```

</details>

- Finally build and test the project. Refer to the [tutorial](https://github.com/IARSystems/cmake-tutorial#readme) for more information.
