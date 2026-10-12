This article outlines the steps to configure a CMake project, compiled with the IAR C/C++ Compiler, directly from Visual Studio Code on Linux.

## Prerequisites and Required Software
Before starting, ensure you have administrative access to install software and that your system meets the hardware requirements for Arm development (e.g., Ubuntu 24.04 with sufficient RAM).
The following software versions were used in this updated guide. Newer versions should work with minimal changes. Always check the official documentation for compatibility:

| Software | Version | Download Link |
| - | - | - |
| IAR Build Tools for Arm | 10.10.2 or later | [Contact us](https://iar.com/cxarm)
| Microsoft Visual Studio Code | 1.141.0 or later | [Download](https://code.visualstudio.com)
| [IAR Debug Extension for VS Code](https://github.com/IARSystems/iar-vsc-debug) | 1.42.4 or later | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=iarsystems.iar-debug)
| CMake Tools | 1.25.0 or later | [VS Code Marketpace](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)
| CMake | 4.4.0 or later | [Download](https://github.com/Kitware/CMake/releases)

- Install VS Code extensions via the Extensions view (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>X</kbd>) in VS Code.
- Ensure CMake is added to your system's `PATH` environment variable for easy access.
- If using an earlier generation of the IAR Build Tools (BX), adjust paths accordingly, e.g., replace `/opt/iar/cxarm` with `/opt/iarsystems/bxarm`.

A ready-to-use example can be found in here: https://github.com/iarsystems/modern-workflow.

## Step-by-step Procedure
This assumes a fresh setup. We'll create a simple "Hello World" project for an Arm Cortex-M4 device, compile it with the IAR C/C++ Compiler, and debug it using the IAR C-SPY Debugger.

### 1. Set Up Your Project Folder
1. Open Visual Studio Code.
2. Select: `File` → `Open Folder...` (<kbd>Ctrl</kbd>+<kbd>K</kbd>, <kbd>Ctrl</kbd>+<kbd>O</kbd>).
3. Create and select a new empty folder (e.g., `~/hello`). This will be your project directory, referred to as `<proj-dir>`.
> __Note:__ VS Code may prompt you to "trust" the folder's authors. Select "Yes" to enable full features.
4. In the folder, create a file named main.c with the following content:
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
This is a basic loop that prints "Hello world!" 10 times and then spins infinitely, allowing us to test debugging.


### 2. Create the CMakeLists.txt File
Create <proj-dir>/CMakeLists.txt with the following content:
```cmake
cmake_minimum_required(VERSION 4.1.2) # Updated to a more standard minimum; adjust if using older CMake

# Set the project name and languages (add CXX for C++ if needed)
project(example LANGUAGES C)

# Add the executable
add_executable(hello)

# Add source files
target_sources(hello PRIVATE main.c)

# Compiler options (tailor to your target device)
target_compile_options(hello PRIVATE
  --cpu=Cortex-M4
  --fpu=VFPv4_SP
  -e  # Enable IAR Language Extensions
)

# Linker options
target_link_options(hello PRIVATE
  --config "${TOOLKIT_DIR}/config/linker/ST/stm32f407xG.icf"
  --semihosting  # Enable semihosting for printf output
  --map . # Generate a map file for debugging
)
```
This file defines the project, sources, and IAR-specific options. The `${TOOLKIT_DIR}` variable will be set later via CMake kits.

### 3. Configure CMake Tools Extension
Create `<proj-dir>/.vscode/cmake-kits.json` (adjust paths to your IAR installation):
```json
[
  {
    "name": "IAR BXARM",
    "compilers": {
      "C":   "/opt/iarsystems/bxarm/arm/bin/iccarm",
      "CXX": "/opt/iarsystems/bxarm/arm/bin/iccarm",
      "ASM": "/opt/iarsystems/bxarm/arm/bin/iasmarm"
    },
    "cmakeSettings": {
      "CMAKE_BUILD_TYPE": "Debug",
      "TOOLKIT_DIR": "/opt/iarsystems/bxarm/arm",
      "CMAKE_MAKE_PROGRAM": "/opt/iarsystems/bxarm/common/bin/ninja"
    }
  }
]
```
The `cmake-kits.json` file is used by the CMake Tools VS Code extension to define one or more kits (toolchain configurations). You can extend this file by adding new kits or custom settings as needed.
> __Tips__
> * CMake Tools will prefer [Ninja](https://ninja-build.org/) if it is present, unless configured otherwise.
> * If you change the active kit while a project is configured, the project configuration will be re-generated with the chosen kit.

#### Configure the project
1. Press <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>P</kbd> to open the Command Palette.
2. Type and select __CMake: Select Kit__.
3. Choose "IAR BXARM".
4. Then, select __CMake: Configure__ from the palette.
These steps will generate build files in a `build` folder.

### 4. Build the Project
1. Open the Command Palette (<kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>P</kbd>).
2. Select __CMake: Build__.
3. Watch the terminal for build progress. The executable will be in `<proj-dir>/build/hello.elf`

__Output:__
```
[main] Building folder: hello
[build] Starting build
[proc] Executing command: /usr/bin/cmake --build /home/user/hello/build --config Debug --target all --
[build] [1/2  50% :: 0.070] Building C object CMakeFiles/hello.dir/main.c.o
[build] [2/2 100% :: 0.144] Linking C executable hello.elf
[driver] Build completed: 00:00:00.206
[build] Build finished with exit code 0
```


## Enable Accurate Intellisense for the IAR Compiler
Intellisense provides code completion and error checking. The Microsoft C/C++ extension needs IAR-specific macros and keywords.

### Generate a Header File with Predefined Macros 
Run these commands in a terminal (adjust the IAR tools path):
```bash
##### ~/.config/Code/IAR/iccarm_predef.h
mkdir -p ~/.config/Code/IAR
/opt/iarsystems/bxarm/arm/bin/iccarm . --predef_macros=n ~/.config/Code/IAR/iccarm_predef.h
##### C++ with DLIB
# /opt/iarsystems/bxarm/arm/bin/iccarm . --c++ --predef_macros=n ~/.config/Code/IAR/iccarm_predef.h
##### C++ with libc++
# /opt/iarsystems/bxarm/arm/bin/iccarm . --c++ --libc++ --predef_macros=n ~/.config/Code/IAR/iccarm_predef.h


##### ~/.config/Code/IAR/iccarm_keywords.h:
cat << EOF > ~/.config/Code/IAR/iccarm_keywords.h
#define __fp16 float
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
EOF
```
> __Note__ This list is based on IAR C/C++ Compiler for Arm 9.70.1; check the docs for updates.

### Configure VS Code Settings
The following JSON file configures Microsoft Intellisense to work with the IAR C/C++ Compiler for Arm:
```json
{
    // Intellisense settings
    "C_Cpp.default.compilerPath": "/opt/iarsystems/bxarm/arm/bin/iccarm",
    "C_Cpp.default.cStandard": "c17",
    "C_Cpp.default.cppStandard": "c++17",          // use c++20 with libc++
    "C_Cpp.default.intelliSenseMode": "clang-arm",
    "C_Cpp.default.configurationProvider": "ms-vscode.cmake-tools",
    "C_Cpp.default.mergeConfigurations": true,
    "C_Cpp.default.includePath": [
        // "/opt/iarsystems/bxarm/arm/inc/libcpp", // for C++ with libc++
        // "/opt/iarsystems/bxarm/arm/inc/cpp",    // for C++ with DLIB
        "/opt/iarsystems/bxarm/arm/inc/c",
        "/opt/iarsystems/bxarm/arm/inc/c/aarch32"
    ],
    "C_Cpp.default.forcedInclude": [
        "~/.config/Code/IAR/iccarm_predef.h",
        "~/.config/Code/IAR/iccarm_keywords.h"
    ]
}
```
Save the file as Add `~/.config/Code/User/settings.json` (or use VS Code's Settings editor). Alternatively the file can be saved within the project folder's scope at `<proj-dir>/.vscode/settings.json`.

Restart VS Code for changes to take effect. Intellisense should now highlight IAR-specific syntax correctly.

## Debug the Project
Create `<proj-dir>/.vscode/launch.json`:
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
      "workbenchPath": "/opt/iarsystems/bxarm",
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
To debug:
1. In main.c, click the gutter next to `++counter`; to set a breakpoint.
2. Press <kbd>F5</kbd> or go to __Run__ → __Start Debugging__.
3. Use the debug toolbar to step through code, inspect variables, and view console output.

![vscode-on-windows](https://github.com/user-attachments/assets/9dc0bcc8-9e21-4942-b45e-9bfc3c3a5446)

### Hardware Debugging
For real hardware (e.g., STM32 board with J-Link probe), add a new configuration to `launch.json`:
```json
    }, // previous configuration ends here
    {
      "type": "cspy",
      "name": "C-SPY: J-Link",
      "request": "launch", // "attach" also supported
      "program": "${command:cmake.launchTargetPath}",
      "stopOnEntry": true,
      "workbenchPath": "/opt/iarsystems/bxarm",
      "target": "arm",
      "driver": "J-Link",
      "leaveTargetRunning": false,
      "driverOptions": [ // Match your CPU and probe
        "--device=STM32F407VG", 
        "--cpu=Cortex-M4",
        "-p /opt/iarsystems/bxarm/arm/config/debugger/ST/STM32F407VG.ddf",
        "--semihosting",
        "--drv_communication=USB0",
        "--drv_interface=SWD"
      ]
    }
  ]
}
```
For details on each supported attribute, refer to the autocompletion suggestions and tooltips provided directly in the `launch.json` file.

The `driverOptions` attribute accepts C-SPY command-line parameters. For complete reference, see __"The C-SPY command line utility—cspybat"__ in the _IAR Embedded Workbench C-SPY® Debugging Guide_ (PDF).

With the IAR C-SPY Debug extension you can enable flexible workflows, such as one to flash and launch the application in C-SPY, and another to reattach to the running target as needed (`"leaveTargetRunning": true` and `"request": "attach"`).

## Summary
This article described the steps to prepare a CMake project in Visual Studio Code, build it with the IAR C/C++ Compiler and debug it with the IAR C-SPY Debugger on Linux.