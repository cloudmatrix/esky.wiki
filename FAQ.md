# FAQ

## Why are my patches so big?

To produce compact patches Esky requires access to the bsdiff binary diff tool. If this tool is not installed Esky will silently fallback to a whole file mode that produces substantially larger (as much as 100x) patches.

## How can I make patch without using bdist_esky_patch?

The following command will produce an Esky patch of two zip files:

    python -m esky.patch diff -Z <first zip file> <second zip file> <patch file>

## Why does my program run the old version one last time when updating?

After Esky updates your program the new version won't apply until your program next starts, this is by design as you may have used Esky to update in the background or from a user dialog etc. If you want the new version to apply immediately you will need to explicitly restart your app there is no universally correct way to do this. One possible way is to re-invoke it with execv. First you will need to "find the path of your application executable":#appexe then you can invoke it like this:

    def restart_this_app():
        appexe = appexe_from_executable(sys.executable)
        os.execv(appexe,[appexe] + sys.argv[1:])

## <a name="appexe"></a>How do I find the path of my application executable?

Given the value of sys.executable the following helper will give you the path of the application executable:

    import os, sys
    from esky.util import appdir_from_executable

    def appexe_from_executable(exepath):
        appdir = appdir_from_executable(exepath)
        exename = os.path.basename(exepath)
        #  On OSX we might be in a bundle
        if sys.platform == "darwin":
            if os.path.isdir(os.path.join(appdir,"Contents","MacOS")):
                return os.path.join(appdir,"Contents","MacOS",exename)
        return os.path.join(appdir,exename)
