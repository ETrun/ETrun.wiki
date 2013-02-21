## What are the difference bewteen `etded` and `et` binaries?

Both binaries share same source code.
But there is a preprocessor macro called `DEDICATED` to control the build target.
According to SCons build script (SConstruct), it can take following values:
> 	0 - client

> 	1 - dedicated server

> 	2 - both (default)

