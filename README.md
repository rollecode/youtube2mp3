# youtube2mp3

A simple bash script for *nixers who sometimes need a song quickly in mp3 format, for example for a ringtone or a morning alarm. Works with YouTube and every other site [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports.

## Requirements

macOS with [Homebrew](https://brew.sh), or Linux with apt, dnf, pacman or zypper. Everything else installs itself on the first run:

- [yt-dlp](https://github.com/yt-dlp/yt-dlp), checked against the latest release on every run and updated when behind
- [ffmpeg](https://ffmpeg.org/) for converting and tagging
- [Deno](https://deno.com/), the JavaScript runtime yt-dlp needs for YouTube (Node is used instead if you already have it)

On Linux without Homebrew, yt-dlp and Deno go to `~/.local/bin`.

## Installation

```sh
git clone https://github.com/rollecode/youtube2mp3.git
ln -s "$PWD/youtube2mp3/youtube2mp3" ~/.local/bin/youtube2mp3
```

Any directory in your `PATH` works, `/usr/local/bin` included.

## Usage

```
$ youtube2mp3 https://www.youtube.com/watch?v=jNQXAC9IVRw
[?] Save to ~/Music? Otherwise the current directory [y/N] n
[?] Artist (Enter to use the video's): jawed
[?] Title (Enter to use the video's): Me at the zoo
[+] Downloading and converting to mp3
...
[!] All done! Enjoy ./jawed - Me at the zoo.mp3
```

The file is named `Artist - Title.mp3`, tagged, and gets the video thumbnail as cover art.

Update with `cd /path/to/youtube2mp3 && git pull`.
