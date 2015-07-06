# FAQ

## Why are my patches so big?

To produce compact patches Esky requires access to the bsdiff binary diff tool. If this tool is not installed Esky will silently fallback to a whole file mode that produces substantially larger patches (as much as 100x).

## How can I make a patch without using bdist_esky_patch?

The following command will produce an Esky patch from two zip files:

    python -m esky.patch diff -Z <first-zip-file> <second-zip-file> <patch-file>

Incidentally you can test this by running:

    python -m esky.patch patch <target-dir> <patch-file>

There is also a --dry-run option that will print some information about what the patch would do.

## Why does my program run the old version one last time when updating?

After Esky updates your program the new version won't apply until your program next starts, this is by design as you may have used Esky to update in the background or from a user dialog etc. If you want the new version to apply immediately you will need to explicitly restart your app, there is no universally correct way to do this. One possible way is to re-invoke it with execv. First you will need to find the path of your application executable then you can invoke it like this:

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

## How do i include data files in Esky?
    setup(name="MyApp",
        data_files=[('', ['MyApp.xib']),
                    ('files', ['file1', 'file2']),
                    ('img', glob(r'.\img\*.*'))
                   ]
        ...

## Why is Esky not finding frozen versions on my server?
Check firewall/antivirus are not blocking the port/program.

## Why does esky create 2 executables?
Esky uses a bootstrapping mechanism that keeps the app safe in the face of failed or partial updates.

The top level executable is the one you should be running, it does all the business of managing what version to run. Once it has decided what to run it will run the correct version.

## How do i hide the console window?
    from esky.bdist_esky import Executable  
    executables = [Executable('ham.py', icon='spam.ico', gui_only=True)]
    setup(name="hellow world",
        version = '0.1',
        scripts = executables)

## How should my setup file look?
    For the moment just check the tutorials folder