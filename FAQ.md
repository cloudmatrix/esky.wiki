# FAQ

## Why are my patches so big?

To produce compact patches Esky requires access to the bsdiff binary diff tool. If this tool is not installed Esky will silently fallback to a whole file mode that produces substantially larger (as much as 100x) patches.

## How can I make patch without using bdist_esky_patch?

The following command will produce an Esky patch of two zip files:

    python -m esky.patch diff -Z <first zip file> <second zip file> <patch file>
