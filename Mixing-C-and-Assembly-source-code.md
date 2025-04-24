## Introduction
This interactive example describes the configuration details for when, in a CMake project, a target is comprised of C sources (`*.c`) and Assembly sources (`*.s`).

## Helpful Resources
* [`project()`](https://cmake.org/cmake/help/latest/command/project.html#command:project)
* [`target_sources()`](https://cmake.org/cmake/help/latest/command/target_sources.html#command:target_sources)

## Interactive Example
A CMake project example is provided at [examples/mix](https://github.com/iarsystems/cmake-tutorial/tree/master/examples/mix):

| __Project files__
| -
| `CMakeLists.txt`
| `fun.h`
| `fun.s`
| `main.c`

The public function `fun()` in `fun.s` returns `42` and is consumed by the application's `main()` function. 

## Tasks
- Perform the following tasks on `CMakeLists.txt` (click to show/hide answers):

<details><summary><b>TODO 1: Enable Assembly for the project</b></summary>

```
project(Mix LANGUAGES C ASM)
```

</details>

<details><summary><b>TODO 2: Add <code>fun.s</code> source to the <code>mix</code> target in the <code>CMakeLists.txt</code></b></summary>

```
target_sources(mix PRIVATE 
                   main.c
                   fun.s)
```

</details>

- Finally build and test the project. Refer to the [tutorial](https://github.com/IARSystems/cmake-tutorial#readme) for more information.
