This article will demonstrate the steps required for setting up a CMake project for an Arm Cortex-M4 device, built with the IAR C/C++ Compiler, from Visual Studio Code on Windows.

## Required software
Below you will find the software and their versions used in this guide. Newer versions might work with little or no modification(s).

| Software | Version | Link |
| - | - | - |
| [IAR Embedded Workbench for Arm](https://iar.com/ewarm) | 9.70.1 | [link](https://www.iar.com/embedded-development-tools/free-trials/)
| Microsoft Visual Studio Code | 1.105.1 | [link](https://code.visualstudio.com)
| [IAR Debug Extension](https://github.com/IARSystems/iar-vsc-debug) | 1.42.1 | [link](https://marketplace.visualstudio.com/items?itemName=iarsystems.iar-debug)
| Microsoft C/C++ Extension Pack | 1.3.1 | [link](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)
| CMake | 4.1.2 | [link](https://github.com/Kitware/CMake/releases)

## Procedure
This demonstration assumes all the required software installed with their defaults and ready to use.

- In Visual Studio Code, select: `File` → `Open Folder...` (<kbd>Ctrl</kbd>+<kbd>K</kbd>, <kbd>Ctrl</kbd>+<kbd>O</kbd>).
> __Note__
> VSCode will ask you if you _trust the authors_ of the files in the opened folder.

- Create a new empty folder. (e.g., "`hello`"). This folder will be referred to as `<proj-dir>` from now on.
  
- Create a `<proj-dir>/main.c` source file with the following content:
```c
#include <intrinsics.h>
#include <stdio.h>
#include <stdint.h>

__root uint_fast8_t counter = 0;

void main() {
   while (counter < 10) {
     printf("Hello world! %u\n", counter);
     ++counter;
   }
   for(;;) {
      ++counter;
   }
}
```

### Creating the CMakeLists
- Create a `<proj-dir>/CMakeLists.txt` file with the following content:
```cmake
cmake_minimum_required(VERSION 4.1.2)

# Set the project name and its required languages (ASM, C and/or CXX)
project(example LANGUAGES C)

# Add an executable named "hello"
add_executable(hello)

# Add "hello" source file(s)
target_sources(hello PRIVATE main.c)

# Set the compiler options for "hello"
target_compile_options(hello PRIVATE
  --cpu Cortex-M4
  -e
)

# Set the linker options for "hello"
target_link_options(hello PRIVATE
  --config "${TOOLKIT_DIR}/config/linker/ST/stm32f407xG.icf"
  --semihosting
  --map .
)
```

### Configuring the CMake Tools extension
* Create a `<proj-dir>/.vscode/cmake-kits.json` file with the following content (adjusting the paths as needed):
```json
[
  {
    "name": "IAR EWARM",
    "compilers": {
      "C":   "C:/iar/ewarm-9.70.1/arm/bin/iccarm.exe",
      "CXX": "C:/iar/ewarm-9.70.1/arm/bin/iccarm.exe",
      "ASM": "C:/iar/ewarm-9.70.1/arm/bin/iasmarm.exe"
    },
    "cmakeSettings": {
      "CMAKE_BUILD_TYPE": "Debug",
      "TOOLKIT_DIR": "C:/iar/ewarm-9.70.1/arm",
      "CMAKE_MAKE_PROGRAM": "C:/iar/ewarm-9.70.1/common/bin/ninja.exe"
    }
  }
]
```
> __Note__
> * CMake Tools will prefer [Ninja](https://ninja-build.org/) if it is present, unless configured otherwise.
> * If you change the active kit while a project is configured, the project configuration will be re-generated with the chosen kit.

### Building the project
- Invoke the palette (<kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>P</kbd>).
   - Perform __CMake: Configure__.
   - Select __IAR EWARM__ from the drop-down list.
- Invoke the palette 
   - Perform __CMake: Build__.


## Enabling Intellisense for the IAR C/C++ Compiler for Arm in Visual Studio Code 
In order to get accurate results, Intellisense needs: 
- the compiler's internal macros
- the compiler's keywords

For consistency, we will create two header files containing such information.
### `%APPDATA%/Code/IAR/iccarm_predef.h`
This header file can be generated with the following command:
```
mkdir %APPDATA%/Code/IAR
"C:/iar/ewarm-9.70.1/arm/bin/iccarm.exe" . --predef_macros=n %APPDATA%/Code/IAR/iccarm_predef.h
```
> __Note__ use the `--c++` option in the previous command for pure C++ projects.

### `%APPDATA%/Code/IAR/iccarm_keywords.h`
Create this header file with the following contents:
```c
#define __fp16 float,
#define __constrange(...)
#define __c99_generic(...)
#define __spec_string
#define __data
#define __func__ ""
#define __alignof__(a) 1
#define __ALIGNOF__ __alignof__
#define __section_begin(...) ((void*)0)
#define __section_end(...) ((void*)0)
#define __section_size(...) ((size_t)0)
#define __segment_begin(...) ((void*)0)
#define __segment_end(...) ((void*)0)
#define __segment_size(...) ((size_t)0)
#define __DATA_MEMORY_LIST1__()
#define __absolute
#define __arm
#define __big_endian 
#define __cmse_nonsecure_call
#define __cmse_nonsecure_entry
#define __exception
#define __fiq
#define __interwork
#define __intrinsic
#define __irq
#define __little_endian
#define __naked
#define __no_alloc
#define __no_alloc16
#define __no_alloc_str
#define __no_alloc_str16
#define __nested
#define __no_init
#define __noreturn
#define __nounwind
#define __packed
#define __pcrel
#define __ramfunc
#define __root
#define __ro_placement
#define __sbrel
#define __stackless
#define __svc
#define __swi
#define __task
#define __thumb
#define __weak
```
> __Note__ Keywords available as per IAR C/C++ Compiler for Arm 9.70.1

### `%APPDATA%/Code/User/settings.json`
The following JSON file configures Microsoft Intellisense to work with the IAR C/C++ Compiler for Arm:
```json
{
    // Intellisense settings
    "C_Cpp.default.compilerPath": "",
    "C_Cpp.default.cStandard": "c17",
    "C_Cpp.default.cppStandard": "c++17",
    "C_Cpp.default.intelliSenseMode": "clang-arm",
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
    "C_Cpp.default.mergeConfigurations": true,
    "C_Cpp.default.systemIncludePath": [
        "C:/iar/ewarm-9.70.1/arm/inc/c",
        "C:/iar/ewarm-9.70.1/arm/inc/c/aarch32"
    ],
    "C_Cpp.default.forcedInclude": [
        "${env:APPDATA}/Code/IAR/iccarm_predef.h",
        "${env:APPDATA}/Code/IAR/iccarm_keywords.h"
    ],
    // CMake settings
    "cmake.enabledOutputParsers": [
        "iar",
        "cmake"
    ]
}
```

## Debugging the project
Now we need to setup the launch configuration for the IAR C-SPY Debugger at `<proj-dir>/.vscode/launch.json`:
```json
{
    "version": "0.2.0",
    "configurations": [
      {
        "type": "cspy",
        "name": "C-SPY: Simulator",
        "request": "launch",
        "program": "${command:cmake.launchTargetPath}",
        "stopOnEntry": true,
        "workbenchPath": "C:/iar/ewarm-9.70.1",
        "target": "arm",
        "driver": "Simulator",
        "driverOptions": [
          "--cpu=Cortex-M4",
          "--semihosting"
        ]
      }
    ]
  }
```

Once the executable was built:
- In `main.c`, click on the left curb of the line which increments the counter (`++counter;`) to set a breakpoint.
- Go to __Run__ → __Start Debugging__ (<kbd>F5</kbd>) to start the debugging session.

![vscode-on-windows](https://github.com/user-attachments/assets/9dc0bcc8-9e21-4942-b45e-9bfc3c3a5446)

## Summary
This article described the steps to prepare a CMake project in Visual Studio Code, build it with the IAR Embedded Workbench or the IAR Build Tools and debug it with the IAR C-SPY Debugger.
