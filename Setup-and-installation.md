## Setup and installation

### Obtaining (downloading) memtrain

Use [Git](https://git-scm.com/) to clone the memtrain repository.

HTTPS:

```
> git clone https://github.com/iandorsey00/memtrain
```

SSH:

```
> git clone git@github.com:iandorsey00/memtrain
```

### Important to be done first: Setting PYTHONPATH

Because of the way that memtrain is set up (imports take place across packages), it is necessary to have the `PYTHONPATH` include the directory that memtrain is in. See below for examples on how to set and confirm `PYTHONPATH`.

Windows PowerShell:

```
> $env:PYTHONPATH = 'C:\path\to\memtrain'
> Get-ChildItem Env:PYTHONPATH

Name                           Value
----                           -----
PythonPath                     C:\path\to\memtrain
```

bash:

```
$ export PYTHONPATH="~/dev/memtrain"
$ echo $PYTHONPATH
~/dev/memtrain
```

### Running memtrain

#### Running inside the memtrain source folder

memtrain, a program written in Python, is possibly most easily executed directly within its source folder.

For the graphical user interface (GUI), execute:

```
> python memtrain/memtrain_gui
```

For the command-line interface (CLI), execute:

```
> python memtrain/memtrain_cli
```

#### Creating binaries with PyInstaller

Use PyInstaller to create a one-file executable for memtrain. Unfortunately, these binaries can take a little while to load.

First, navigate to the directory in which you want the executable. For example:

```
> cd C:/Users/User/Desktop
```

_Note that you will still need to set up `PYTHONPATH` in the manner described above. See [Setting PYTHONPATH](#important-to-be-done-first-setting-pythonpath)._

Now, for the GUI, execute:

```
> pyinstaller --onefile --windowed --name "memtrain" C:\path\to\memtrain\memtrain\memtrain_gui\__main__.py
```

For the CLI, execute:

```
> pyinstaller --onefile --name "memtrain" C:\path\to\memtrain\memtrain\memtrain_cli\__main__.py
```

If you will be building binaries for both the GUI and CLI, you may want to adjust the `--name` argument so that the output files are different. `--windowed` hides the command prompt window for the GUI.