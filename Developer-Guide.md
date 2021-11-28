Although Music Caster was made using [Python 3.8 32-bit](https://www.python.org/downloads/), the goal is to update to and use Python 3.10 64-bit.
If you want to build the Updater.exe that's found in Portable.zip, you'll need [Visual Studio 2019](https://visualstudio.microsoft.com/vs/) that includes the MSBuild called in the build process.

Something important to note is that Chromecasts do not support IPv6.

This document may be outdated and is not guaranteed to work.

## Python Installation
If you are installing Python for the first time, make sure that
1. Python is added to PATH (it'll be a checkbox in the installer)
2. `pip` is installed

After installation, check if these two options were selected by going to the terminal (CMD on Windows) and first enter the command `pip` and then `python test`. If you get any "is not recognized" errors, you did not install Python correctly and should try again (you'll have to go to Add or Remove Programs and click modify under Python 3.x.y).

## Setting up 
1. Clone this repository or download the [master branch](https://github.com/elibroftw/music-caster/archive/master.zip) and extract.
2. Go into the `music-caster` directory.
3. Open up a command prompt within this directory. The way I do this on Windows is `Ctrl + L` -> `wt` -> Enter. Type `cmd` instead of `wt` if you don't have [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701#activetab=pivot:overviewtab) installed.
4. Use `cd src && pip install -r requirements.txt --force` to install the dependencies
5. Use `build --dry` to check for any import errors
6. If you want to run the program you can use `py music_caster.py`

## Building
- Use `build` in the terminal (CMD) to build Music Caster, a portable version, and an installer (setup.exe)

You will most likely see "WARNING: could not create an installer" when building.
You can ignore this if you don't plan to create the setup installer yourself.
If you do want to create the setup installer, you will need to install [Inno Setup](https://jrsoftware.org/isdl.php) and make sure that its installation folder is added to PATH before building again.

## Trouble Shooting
- PyInstaller issues? Uninstall Python, remove Python folder from both `Appdata/Local/Python` and `Appdata/Roaming/Python`, and install Python again.
- 3.10 issue 1: https://github.com/pyinstaller/pyinstaller/issues/3777#issuecomment-859506043
- 3.10.0 issue: https://github.com/pyinstaller/pyinstaller/issues/6301#issuecomment-974491206