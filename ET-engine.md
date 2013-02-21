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
