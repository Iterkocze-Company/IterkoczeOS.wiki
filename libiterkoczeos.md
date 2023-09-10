libiterkoczeos is the main system's library for os-specific features.

The original library is written in C, thus it can be used natively in C and C++ projects. To do so, include `libiterkoczeos.h` located in `/usr/include` 

and link using `-literkoczeos`

Currently available bindings:
- Python, `import libiterkoczeospy`
- C#, `dotnet add package Iterkocze.Libiterkoczeos --no-restore` `using Iterkocze.LibiterkoczeOS`

# API

`GetSystemUser()`

`GetSystemVersion()`

`IsVM()`
