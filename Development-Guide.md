Music Caster was made using Python 3.8 32-bit (older versions used Python 3.6 64-bit). [Python Downloads](https://www.python.org/downloads/).

This document is outdated and is not guaranteed to work.

## Python Installation
If you are installing Python for the first time, make sure that
1. Python is added to PATH (it'll be a checkbox in the installer)
2. `pip` is installed
After installation, check if these two options were selected by going to the terminal (CMD on Windows) and first enter the command `pip` and then `python test`. If you get any "is not recognized" errors, you did not install Python correctly and should try again (you'll have to go to Add or Remove Programs and click modify under Python 3.x.y).

## Setting up 
1. Clone this repository using `git`, a git GUI, or you can download the [master branch](https://github.com/elibroftw/music-caster/archive/master.zip). If you did the latter, you will need to unzip it.
2. Go into the `music-caster` directory.
3. Open up a command prompt within this directory. The way I do this on Windows is `Ctrl + L` -> `wt` -> Enter. Use `cmd` if you don't have [Windows Terminal](https://www.microsoft.com/en-us/p/windows-terminal/9n0dx20hk701#activetab=pivot:overviewtab) installed
5. Use `pip install -r requirements.txt` to install most of the dependencies
4. Install the other two dependencies with either `python build --install` or manually installing the wheels located in `build_files`
6. If you want to run the program you use `python music_caster.py`

## Building
- Try to have the Python scripts folder on PATH
  - Use the command `where python` and copy the path to the directory of `python.exe`.
  - For me, this was `C:\Users\maste\AppData\Local\Programs\Python\Python36\`.
  - Open up File Explorer -> Ctrl + L -> Ctrl + V -> Enter -> Go into `Scripts` -> Win + R -> Enter `rundll32 sysdm.cpl,EditEnvironmentVariables` -> Click PATH for User or System variables and then Edit... -> Go back to File Explorer -> Ctrl + L -> Ctrl + C -> Click New for `Edit environment variable` -> Paste the path into the entry -> Press OK.
- Use `build` in the terminal (CMD) to build Music Caster, a portable version and packaged into a setup.exe
If not on Windows, use `python3 build.py` instead of `build`
On first, build supply the --install flag to ensure all dependencies are installed/upgraded.

You will most likely see "WARNING: could not create an installer" when building.
You can ignore this if you don't plan to create the setup installer yourself.
If you do want to create the setup installer, you will need to install [Inno Setup](https://jrsoftware.org/isdl.php) and make sure that the installation folder is added to PATH before building again.