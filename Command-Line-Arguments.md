## Usage
When command-line arguments are used, Music Caster does not check for updates and so will not update. This is to ensure that when you use command-line arguments you get what you want and won't have to wait for an update to complete.
```
Usage: "Music Caster" [--queue] [paths [paths ...]]

Music Caster

positional arguments:
  uris                  list of files/dirs/playlists/urls to play/queue

optional arguments:
  -h, --help            show this help message and exit
  --debug, -d           allows > 1 instance + no info sent
  --queue, -q           supplied paths are queued
  --update, -u          allow auto-update even if command line arguments are passed and settings['auto_update'] = False
  --exit, -x            exits any existing instance (including self)
  --version, -v         returns the version
```
## Example
```bash
"Music Caster.exe" -q "C:\Users\maste\Music" "E:\Music\Adam K & Soha - Twilight.mp3" "favourite playlist"
```