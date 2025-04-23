## Introduction
CMake projects can be built and debugged directly from the IAR Embedded Workbench IDE according to the table below.

| Product | Product Version | Shared Components<br>Version | Release Date | Comment |
| - | - | - | - | -
| IAR Embedded Workbench for Arm | [v9.60.2](https://updates.iar.com/?product=EWARM&version=9.60) | v9.3.5.864 | September 3, 2024 | CMake oficially supported for importing, building, analyzing, and debugging projects directly from within the IAR Embedded Workbench IDE.
| IAR Embedded Workbench for Arm | [v9.50.1](https://updates.iar.com/?product=EWARM&version=9.50) | v9.3.2.391 | December 7, 2023 | Initial experimental CMake support in the IAR Embedded Workbench IDE. 

 
## Helpful Resources
* [Cross Compiling](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling)

## Description
For using CMake projects with the IDE you will need CMake version 3.26 or later. It has to be installed separately, before launching the IDE.

The IDE does not require a toolchain file. This is automatically handled by the IDE.

## Procedure
### Creating a new CMake project from the IDE
* Choose __Project__ → __Create New Project__ in the main menu.
* Choose the __CMake for Arm__ "Tool chain".
* Finally choose the desired "Project template" (e.g., `CMake`).

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/55011f10-0b6c-41cb-989d-5eb7a769b3fb)

* Save the project file as `<project-name>.ewp`.
* Save the workspace as `<workspace-name>.eww`.

Notice that the CMake template project comes with a `main.c` source and a `CMakeLists.txt` project:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/ebfc22b4-c017-4f0c-be1c-5404f7fd4f1e)

* Choose a build configuration containing debug information:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/09a6478b-2f0e-471c-8601-465ec0e97467)

* Build and Debug the project with the IAR C-SPY Simulator (__Project__ → __Download and Debug__ (`CTRL` + `D`)).

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/3bcd111c-aaea-4878-a27a-62041a684788)

### Opening an existing CMake project from the IDE
The `Tutorial` project from the cmake-tutorial repository will be used:
* Choose __Project__ → __Create New Project__ in the main menu.
* Choose the __CMake for Arm__ "Tool chain".
* Choose __Import CMakeLists.txt__.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/421a5d11-d964-4d92-9f00-ebddea89f701)

* Nagivate to an existing project's top-level CMakeLists.txt (e.g., `/path/to/cmake-tutorial/tutorial/CMakeLists.txt`) and __Open__ it.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/5cea2bba-f3c2-4949-b643-4ca104e7b2a8)

* Save the project file as `tutorial.ewp`.

* Make sure a build configuration containing debug information is selected:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/f6a3bb20-4222-448b-9047-cb309e4cc2ae)

* Build and Debug the project with the IAR C-SPY Simulator (__Project__ → __Download and Debug__ (`CTRL` + `D`)).
* Save the workspace as `tutorial.eww`.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/211f1b38-3af5-4f10-9f12-2eeec27bc347)

### Analyzing the project with the IAR C-STAT
[IAR C-STAT](https://iar.com/cstat) is a code quality analysis add-on that can be enabled for the __IAR Embedded Workbench__ or for the __IAR Build Tools__.
* Terminate the debugging session (__Debug__ → __Stop Debugging__ (`CTRL` + `SHIFT` + `D`)).
* Right-click on the project name and choose __Options...__.
* In the project options, under __Static Analysis__, choose __Select C-STAT Checks__.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/4491021f-49d2-44b8-9fb6-21de52187e02)

* Enable __MISRAC2012__ and close the window by clicking `OK`.
* Click `OK` once more to close the __Options for node "tutorial"__ window.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/c43b6544-9a82-4f05-a212-4b7ac8eccfb3)

* Right-click on the project name and choose __C-STAT Static Analysis__ → __Analyze project__.

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/f2d90e48-2f0c-4e8d-be85-bd11c8eefd77)

The __C-STAT Messages__ window will show up with a list of detected MISRA C violations this project contains. Double clicking on each message will take the code editor to the offending line:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/e90d2996-2b0e-4b17-856b-0d5564987aeb)

* Select any of the messages and hit `F1` for online help with the full description for the violation:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/101e66ac-1a58-4e69-b6cc-d02cca6a5170)


## Tweaking CMake tool configurations
You can find a new options page dedicated to the CMake configuration details, under __Project__ → __Options__ → __CMake/CMSIS-Toolbox__ → __CMake__:

![image](https://github.com/IARSystems/cmake-tutorial/assets/54443595/dcb61591-9364-45e5-bee3-1acbc791638e)

The "Override tools in env" frame allows you to set `CC`, `CXX` and `ASM` to use earlier versions of the IAR C/C++ Compiler while still using the current IDE and its debugger.

>[!IMPORTANT]
>When overriding the tools using these environment variables, CMake automatically switches to the corresponding linker found in the same path as the selected compiler.


## Summary
Starting from IAR Embedded Workbench for Arm version 9.50.1, it is possible to build, analyze and debug CMake projects directly from the IDE.