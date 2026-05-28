Below you will find a table with notes and relevant information about changes to CMake that affects its use with the IAR tools.
| CMake Affected Versions | Issue | Comments
| - | - | -
| [`4.4.0`](https://github.com/Kitware/CMake/releases/tag/v4.4.0) __(*Recommended)__ | [12030](https://gitlab.kitware.com/cmake/cmake/-/merge_requests/12030) | Added C++20 support for iccarm-10.10.1.
| [`4.1.2`](https://github.com/Kitware/CMake/releases/tag/v4.1.2) | [11160](https://gitlab.kitware.com/cmake/cmake/-/merge_requests/11160) | A fix for the persistence of ASM settings was released.
| `4.1.0`-`4.1.1` | [11160](https://gitlab.kitware.com/cmake/cmake/-/merge_requests/11160) | An extraneous regression that affects persistence for ASM settings when __reconfiguring__ a project was introduced. 
| `4.1.0`  | [26844](https://gitlab.kitware.com/cmake/cmake/-/issues/26844) | Native CMake for IAR C-STAT Static Analysis was introduced.
| `3.31.5` | [9723](https://gitlab.kitware.com/cmake/cmake/-/merge_requests/9723) | Improve error message for when using the compiler without license activation.
