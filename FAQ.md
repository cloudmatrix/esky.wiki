# FAQ

## Why are my patches so big?

To produce compact patches Esky requires access to the bsdiff binary diff tool. If this tool is not installed Esky will silently fallback to a whole file mode that produces substantially larger (as much as 100x) patches.