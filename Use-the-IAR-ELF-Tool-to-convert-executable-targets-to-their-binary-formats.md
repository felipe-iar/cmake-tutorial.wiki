## Introduction
A CMake function can be used to convert executable target (`*.elf` or `*.out`) to binary formats such as Motorola S-Record (`*.srec`, `*.mot`), Intel Hexadecimal format (`*.hex`) and Raw Binary (`*.bin`).

### Applies to
* CMake projects using the IAR C/C++ Compilers with the IAR ILINK technology.

### Helpful Resources
* [`$<TARGET_FILE:tgt>`](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html#genex:TARGET_FILE)
* [`$<TARGET_PROPERTY:tgt,prop>`](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html#genex:TARGET_PROPERTY)
* [`add_custom_command()`](https://cmake.org/cmake/help/latest/command/add_custom_command.html#command:add_custom_command)
* [`function()`](https://cmake.org/cmake/help/latest/command/function.html)

### Tasks
* Add the following `function()` to the CMake project:
```cmake
# Convert the ELF output to its binary formats
function(iar_elftool tgt)
  add_custom_command(TARGET ${tgt}
    POST_BUILD 
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --ihex $<TARGET_FILE:${tgt}> <TARGET_PROPERTY:${tgt},NAME>.hex
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --srec $<TARGET_FILE:${tgt}> <TARGET_PROPERTY:${tgt},NAME>.srec
    COMMAND ${CMAKE_IAR_ELFTOOL} --silent --bin  $<TARGET_FILE:${tgt}> <TARGET_PROPERTY:${tgt},NAME>.bin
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
