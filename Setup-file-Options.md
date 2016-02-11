Please see the [tutorial](https://github.com/cloudmatrix/esky/tree/master/tutorial) for some working examples

In general this should be enough to get you started:
```python
from esky import bdist_esky
from distutils.core import setup
setup(    
    name='somename',
    'version'=0,1,    
    scripts=['ascript.py'])
```

After you have a setup file that has the import `from esky import bdist_esky`.
You can run python setup.py bdist_esky --help and bdist_esky_patch --help

Esky is able to detect the freezer you have installed and automatically use that. To explicitly use a freezer:

```python
setup(
    options = {"bdist_esky": {
                "freezer_module":"cxfreeze"
...
)
```

For py2exe you will still need to do `import py2exe`

### Hiding the console window and adding icons
```python
from esky.bdist_esky import Executable  
executables = [Executable('ham.py', icon='spam.ico', gui_only=True)]
setup(
    scripts = executables
    ...)
```

### Including data files in Esky
```python
setup(name="MyApp",
    data_files=[('', ['MyApp.xib']),
                ('files', ['file1', 'file2']),
                ('img', glob(r'.\img\*.*'))
               ]
    ...
    )
```
### Excluding Packages
```python
setup(
    options = { "bdist_esky": {'excludes':['tkinter', 'sys']}},
    ...)
```

### Including Packages
```python
setup(
    options = { "bdist_esky": {'includes':['tkinter', 'sys']}},
    ...)
```

### Including Files in the Zip
```python
setup(
    options={"bdist_esky": {"freezer_options": { "zipIncludes": ['afile.txt']}}},
    ...)
```