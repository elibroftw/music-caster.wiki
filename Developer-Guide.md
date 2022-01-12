Although Music Caster was made using [Python 3.10.1 64-bit](https://www.python.org/downloads/release/python-3101/).
If you want to build the Updater.exe that's found in Portable.zip, you'll need to install [Golang](https://go.dev/dl/). 

If you want to build the 32-bit version, you'll need Python 3.8 32-bit and will need to use the `v4-py3.8.9-32-bit` branch.

This document may be outdated and is not guaranteed to work.

## Python Installation
### Windows
Ensure
1. Python is added to the `PATH` environment variable (it'll be a checkbox in the installer)
2. `pip` is installed

### Ubuntu
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.10 python3.10-tk python3.10-distutils python3-pip python3.10-dev gir1.2-appindicator3-0.1 -y
curl -sS https://bootstrap.pypa.io/get-pip.py | python3.10
# pyaudio
sudo apt-get install libasound-dev portaudio19-dev libportaudio2 libportaudiocpp0 -y
# sudo ln -s /usr/lib/python3/dist-packages/gi/_gi.cpython-{38m,310m}-x86_64-linux-gnu.so
cd src && python3.10 -m pip install -r requirements.txt
```

After installation, check if these two options were selected by opening a new terminal (`cmd` or `wt` on Windows) window and enter the command `pip` and then `python --version`. If you get any "is not recognized" errors, you did not add Python and pip to the `PATH` environment variable.

## Setting up 
1. Clone this repository or download the [master branch](https://github.com/elibroftw/music-caster/archive/master.zip) and extract.
2. Go into the `music-caster` directory.
3. Open up a command prompt within this directory. The way I do this on Windows is `Ctrl + L` -> `wt` -> `<<Enter>>`. Type `cmd` instead of `wt` if you don't have [Windows Terminal](https://www.microsoft.com/p/windows-terminal/9n0dx20hk701) installed.
4. Install dependencies by running either `build --dry` or `cd src && pip install -r requirements.txt --user`
5. To run the program with Python, you can use `py music_caster.py`. Supply `-m` or set `DEBUG: true` in `settings.json` if you don't want the GUI to open up on every run.

## Building
- Use `./build.cmd --no-install` in the terminal (pwsh/cmd) to build Music Caster, a portable version, and an installer (setup.exe)

You will most likely see "WARNING: could not create an installer" when building.
You can ignore this if you don't plan to create the setup installer yourself.
If you want to create the setup installer, you will need to install [Inno Setup](https://jrsoftware.org/isdl.php) and make sure that its installation folder is added to PATH before building again (will need to restart the terminal or IDE you were using).

## Trouble Shooting
- PyInstaller issues?
  1. `pip freeze > uninstall.txt`
  2. Run this command twice: `pip uninstall -r uninstall.txt`
  3. `pip install requirements.txt --user`
  4. Delete `uninstall.txt`
- 3.10.0 (not 3.10.1+) issue: https://github.com/pyinstaller/pyinstaller/issues/6301#issuecomment-974491206
- Use `patchelf --set-rpath ./ libvlc.so` for dynamic loading problems on Linux
Something to note is that Chromecasts do not support IPv6 links.