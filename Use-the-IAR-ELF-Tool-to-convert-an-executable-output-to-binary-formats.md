## Introduction
A CMake function can be used to convert an executable (`*.elf` or `*.out`) to binary formats such as Motorola S-Record (`*.srec`, `*.mot`), Intel Hexadecimal format (`*.hex`) and Raw Binary (`*.bin`).

### Applies to
* CMake projects using the IAR C/C++ Compilers with the IAR ILINK technology.

### Tasks
* Add the following [`function()`](https://cmake.org/cmake/help/latest/command/function.html) to the CMake project:
```cmake
# Convert the ELF output to its binary formats
function(iar_elftool TARGET)
  add_custom_command(TARGET ${TARGET}
    POST_BUILD 
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --ihex $<TARGET_FILE:${TARGET}> <TARGET_PROPERTY:${TARGET},NAME>.hex
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --srec $<TARGET_FILE:${TARGET}> <TARGET_PROPERTY:${TARGET},NAME>.srec
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --bin  $<TARGET_FILE:${TARGET}> <TARGET_PROPERTY:${TARGET},NAME>.bin
)
endfunction()
```

* Call the `iar_elftool(<target>)` function replacing `<target>` by the actual executable target. Example:
```cmake
iar_elftool(MyTarget)
```

* Build the target.

* Find `MyTarget.hex`, `MyTarget.srec` and `MyTarget.bin` inside the build sub-directory.

> [!NOTE]
> `${CMAKE_IAR_ELFTOOL}` is automatically detected by CMake. See [Invoking IAR binary utilities](https://github.com/iarsystems/cmake-tutorial/wiki/Invoking-IAR-binary-utilities) for details.
