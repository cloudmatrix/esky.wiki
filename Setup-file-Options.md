
### Hiding the console window
    from esky.bdist_esky import Executable  
    executables = [Executable('ham.py', icon='spam.ico', gui_only=True)]
    setup(name="hellow world",
        version = '0.1',
        scripts = executables)

### including data files in Esky?
    setup(name="MyApp",
        data_files=[('', ['MyApp.xib']),
                    ('files', ['file1', 'file2']),
                    ('img', glob(r'.\img\*.*'))
                   ]
        ...
### Excluding Packages
```
setup(
    options = { "bdist_esky": {'excludes':['tkinter', 'sys']}},
    )
```

### Including Packages
```
setup(
    options = { "bdist_esky": {'packages':['tkinter', 'sys']}},
    )
```