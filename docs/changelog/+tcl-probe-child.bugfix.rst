With ``TCL_LIBRARY`` set, :class:`~python_discovery.PythonInfo` no longer loads Tcl into the calling process outside
Windows, so the caller's later child processes can no longer hang on macOS before ``exec``.
