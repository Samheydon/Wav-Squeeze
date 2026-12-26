# WAV Squeeze

A web page that turns a batch of WAV files into much smaller MP4s. It runs entirely in your browser, so nothing is uploaded.

## Put it online with GitHub Pages

1. Create a new public repository on GitHub.
2. Choose **Add file > Upload files**, add all six files (`index.html`, `ffmpeg.js`, `814.ffmpeg.js`, `ffmpeg-core.js`, `ffmpeg-core.bin`, `README.md`) with their names unchanged, and commit.
3. Go to **Settings > Pages**, set the branch to `main` and the folder to `/ (root)`, and save.
4. After a minute or two, your app is at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Run it on your computer

```
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly won't work, because browsers block parts of the app on `file://` pages.

## What it does

- Encodes the sound as AAC in an audio-only MP4. The default is 192 kbps for stereo, about 14% of a CD-quality WAV.
- Caps the bitrate at 28% of the original's, so low-quality WAVs also end up under a third of their size. Clips only a fraction of a second long can miss that, because an MP4 has a small fixed overhead.
- Converts one file at a time, and the results stay in memory until you close or clear the page.

AAC is lossy: it discards detail that is hard to hear, and converting back doesn't restore it. Keep the WAVs of anything you still plan to edit or master.

## Licences

Bundled: [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) (`ffmpeg.js` and `814.ffmpeg.js` MIT; `ffmpeg-core.*` GPL-2.0-or-later).
