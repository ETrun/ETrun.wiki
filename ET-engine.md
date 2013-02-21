Unanswered questions:

* why no etded for mac in SCons build script?

## What are the difference bewteen `etded` and `et` binaries?

Both binaries share same source code.
But there is a preprocessor macro called `DEDICATED` to control the build target.
According to SCons build script (SConstruct), `DEDICATED` is only defined when `etded` is built.

Let see what this macro controls or each OS.

### Mac

* `com_dedicated` is ignored in `Sys_ConsoleInput` in `etded`
* bundle is loaded differently in `Sys_LoadDll` and in `Sys_GetGameAPI`, in `et` it is loaded from current Application whereas in `etded` it is loaded from `Wolfenstein ET.app/`
* `DoDrag`, `DoUpdate` are effectless in `etded`
* `Sys_ModifierEvents`, `appEventHandler` behaves a bit differenlty in `et` than in `etded`
* in `serviceEventHandler`, `OMExecuteAppleEventHandler` OSX Service are only handled in `et`
* OpenGL, AGL headers are only included in `et`
* carbon events are used in `etded` to prevent `Hitch warnings` when resizing windows (in `main`)

### Unix

* renderer header files (`tr_local.h`) inclusion and some OpenGL function calls (`GLimp_Shutdown`) are only done in `et`
* in `et`, `Sys_LoadDll` function performs checks on .so files located in `homepath/mod`. It checks value of a cvar called `cl_lastVersion<cgame|ui|qagame>` with the value of a variable string called `version`. If both values match the `<cgame|ui|qagame>` module gets loaded otherwise it is deleted. Then it will look, for `<cgame|ui|qagame>` module in `basepath/etmain` and `homepath/etmain` and copy it to `homepath/mod`. If no .so file was found in `homepath/mod` it does the same in `basepath/mod`
* `etded -v` outputs `Dedicated Server` whereas `et` doesn't
* `etded` inits his own signal handler (`InitSig`) because it doesn't have the one from OpenGL
* `Sys_XTimeToSysTime` is different in `et` and `etded`

### Win32

note: there isn't `homepath` and `basepath` in Windows but only `gamepath`

* in `et`, `Sys_LoadDll` performs check when `qagame` is loaded and client is connected to a pure server
* in `et`, some inputs like `in_` are initialized
