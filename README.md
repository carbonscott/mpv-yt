# mpv-yt

Play YouTube videos with interactive format selection via fzf.

Fetches available video formats from a YouTube URL, lets you pick one with fzf, and plays it in mpv with the best available audio.

## Dependencies

- [mpv](https://mpv.io/)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [fzf](https://github.com/junegunn/fzf)
- bash

## Installation

1. Clone this repo:

   ```sh
   git clone <repo-url>
   cd mpv-yt
   ```

2. Symlink (or copy) the script to somewhere on your `$PATH`:

   ```sh
   ln -s "$(pwd)/mpv-yt" ~/.local/bin/mpv-yt
   ```

3. Make sure it's executable:

   ```sh
   chmod +x mpv-yt
   ```

## Usage

```sh
mpv-yt <youtube-url>
```

You'll be presented with a list of available video formats. Select one with fzf and playback starts in mpv.
