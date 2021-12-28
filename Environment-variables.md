Useful environment variables:

`NO_PM_PRELOAD=1`  Disables the preload plugin from filtering calls [???, i.e. the original, unpatched files are executed???]

`PM_PRELOAD_DEBUG=1`  Enables additional output to stderr for the preload plugin

`DISABLE_MANGLING=1` Disables conversion from/to 32 or 64bit library paths in the `pm_apply` script. Used internally by the PM daemon to pass the configuration to disable this to the script environment.