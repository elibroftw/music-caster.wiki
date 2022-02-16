## Usage
When command-line arguments are used, Music Caster does not check for updates and thus will not auto-update. This ensures that using command-line arguments does what you want immediately without delays or restarts. There is an option to auto update from the command line if you value updates over responsiveness. 
```
usage: "Music Caster" [-h] [--debug] [--queue] [--playnext] [--update] [--exit] [--version] [uris [uris ...]]

Music Caster

positional arguments:
  uris                  list of files/dirs/playlists/urls to play/queue

optional arguments:
  -h, --help            show this help message and exit
  --debug, -d           allows > 1 instance + no info sent
  --queue, -q           paths are queued
  --playnext, -n        paths are added to next up
  --urlprotocol, -p     launched using uri protocol
  --update, -u          allow updating
  --exit, -x            try to exit all running instances (including self)
  --minimized, -m       start minimized to tray
  --version, -v         returns the version
  --resume-playback, -r
                        play if tracks in queue
  --start-playing       resume or shuffle play all
```
## Example
```bash
"Music Caster.exe" -q "C:\Users\maste\Music" "E:\Music\Adam K & Soha - Twilight.mp3" "favourite playlist" -m
```