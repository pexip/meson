## `has_function_<name>` is read from native files

`compiler.has_function()` used to honour a `has_function_<name>` property only
in a cross file.  It now reads it from the native file too, so a native build
can declare a function unavailable.  This matters on Apple platforms, where an
SDK newer than the deployment target makes a link test find functions that
the oldest supported OS version lacks, such as `pipe2` and `dup3` from the
macOS 27 SDK.
