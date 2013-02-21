## What are the difference bewteen `etded` and `et` binaries?

Both binaries share same source code.
But there is a preprocessor macro called `DEDICATED` to control the build target.
According to SCons build script (SConstruct), `DEDICATED` is only defined when `etded` is built.

Let see what this macro controls or each OS.

### Mac

* `com_dedicated` is ignored in `Sys_ConsoleInput` in `etded`