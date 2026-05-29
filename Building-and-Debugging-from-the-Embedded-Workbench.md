Experimental CMake support was introduced in the IDE v9.3.2, shipped with IAR Embedded Workbench for Arm v9.50.1.

At the time of this writing IDE v9.5.3, shipped with IAR Embedded Workbench for Arm v10.10.1, offers the best GUI-based experience for development, with full support for building and debugging CMake projects, hence this will be the version used in this article.

This article expands the [IAR CMake tutorial](https://github.com/iarsystems/cmake-tutorial).


## Helpful Resources
* [Cross Compiling](https://cmake.org/cmake/help/latest/manual/cmake-toolchains.7.html#cross-compiling)


## Pre-requisites
IAR Embedded Workbench does not ship with CMake itself, requiring manual installation separately. 

Before launching the IDE, install CMake for your platform: https://github.com/kitware/cmake/releases/latest.


## Creating a new CMake project from the IDE templates
From its main menu choose:
* __Project__ → __Add or Create__ → __Create New Project...__.
* The desired project template under "CMake for Arm". For this example, the "Multi-target C project template" will be selected.

<img width="400" height="595" alt="image" src="https://github.com/user-attachments/assets/ef6587d8-ede6-431f-8bf6-387fc983be59" />

* Save the project file as `<project-name>.ewp`.
* Save the workspace as `<workspace-name>.eww`.

This project template brings a couple of CMake targets: one executable and one library.

<img width="408" height="433" alt="image" src="https://github.com/user-attachments/assets/5f3591a0-2071-4682-a5c2-ec95431d94f4" />

This is one of the most appealing aspects of using CMake for modular projects that envision scaling: it is possible to have as many libraries and executables as needed, all managed from a single CMake project.


## Performing Static Analysis
[IAR C-STAT](https://iar.com/cstat) is a static analysis tool for code quality built into the IAR Embedded Workbench.
* Right-click on the project name and choose __Options...__.

![image](https://github.com/user-attachments/assets/e4ae4dd3-9e01-44d3-a2cb-03c9de021865)

* Under __Static Analysis__, choose __Select Checks__.

![image](https://github.com/user-attachments/assets/2d9d9f7a-0195-4a88-9a3c-08977794f213)

Note that "C-STAT specific checks" comes pre-selected. Those checks are unique to C-STAT and tailored to Embedded. It is what IAR believes to be the bare-minimal ruleset to consider when engaging in Embedded Software Development. 

* Enable "Checks based on the MISRA C:2012/2023".
* Click `OK` to close the Options window.
* Right-click on the project name and choose __C-STAT Static Analysis__ → __Analyze project__.

The __C-STAT Messages__ window will show up with a list of detected violations this project contains. Double-clicking on messages will take the code editor to the referred offending line:

![image](https://github.com/user-attachments/assets/011377dc-7d03-4679-897e-f5280d080210)

The IDE offers an optional Language Server Protocol (LSP) for C-STAT. It can be enabled via __Tools__ → __Options__ → __Project__ → __Language Servers__:

![image](https://github.com/user-attachments/assets/8ca62565-6858-4bad-a970-4f0673458300)

Once enabled, this feature delivers dynamic feedback as you type, offering continuous assistance directly within the editor to improve efficiency:

![image](https://github.com/user-attachments/assets/9ebb9bd3-4224-4b0c-a1f6-5bb9c348707c)


## Debugging a project
The project template brings selectable build configuration presets for all the compiler's optimization levels, applicable to all targets in the project:

![image](https://github.com/user-attachments/assets/6047dec2-cc03-452d-bcf2-9fd9463dabf9)

* From the Workspace window, select the "Debug" preset.

* Make sure the "Executable" target is selected as `[Debug Target]`.

* Build and debug the project (__Project__ → __Download and Debug__ (`CTRL` + `D`)).

![image](https://github.com/user-attachments/assets/85ae3365-cf57-4f3d-9e36-625313cf362e)


## Importing an existing CMakeLists.txt
* Clone or download the [cmake-tutorial](https://github.com/iarsystems/cmake-tutorial). [[.zip](https://github.com/iarsystems/cmake-tutorial/archive/refs/heads/master.zip)].
* If you downloaded the zip archive, extract it.
* In the IDE main menu, choose __Project__ → __Add or Create__ → __Create New Project...__.

![image](https://github.com/user-attachments/assets/e71f3cc2-f2c9-4746-a9e3-85958de85923)

* Choose __Import CMakeLists.txt__.

* Navigate to `/path/to/cmake-tutorial/tutorial/CMakeLists.txt`.

* __Open__ it.

* Save the project as `tutorial.ewp`.

* Save the workspace (__File__ → __Save all__).
 
Now you will see that the tutorial project was added to the current workspace, became active, and its executable target is pre-selected as the Debug target.

![image](https://github.com/user-attachments/assets/d86300c7-5ca6-435d-9e42-dcce96c360c9)


## Tweaking CMake
Down the line, you might want to customize both the environment and launch aspects of CMake from the IDE. There are mainly two places you should visit when willing to tweak its default behavior:

### Global scope
From the main menu, access __Tools__ → __Options...__ → __CMake/CMSIS-Toolbox__

![image](https://github.com/user-attachments/assets/a50a18e4-019f-4285-b648-6b49ac686803)

### Project scope
For controlling the CMake environment from the project's scope, access __Project__ → __Options__ → __CMake__ → __CMake__:

![image](https://github.com/user-attachments/assets/03734001-5c07-49da-a5df-50c025df6333)

This page allows overriding the `CC`, `CXX` and `ASM` environment variables, for cross-compiling with the IAR C/C++ Compiler and the IAR Assembler using CMake. This is useful in scenarios where a new IDE feature is desired when working with legacy compiler version.

Associated tools, such as Linker and Librarian, are automatically detected by CMake.