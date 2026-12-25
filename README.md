# AudioZero

A single web page that trims an audio file and converts it to a WAV for the Flipper Zero's **WAV Player** app. Everything runs in the browser, so files are never uploaded.

## Effects

Change the speed (0.5× to 2×), the pitch (up to 12 semitones either way) and add reverb. **Slowed + reverb** and **Sped up** set them in one click. Speed changes pitch too, like a record, unless you untick that option.

## Send files over USB

In Chrome or Edge on a computer, **Send to Flipper** copies the file straight into `/ext/wav_player` on the SD card. Close qFlipper first, since only one program can use the connection. In other browsers, download the WAV and copy it over with qFlipper.

## Put it on GitHub Pages

1. Create a public repository and upload `index.html`.
2. Go to **Settings > Pages**.
3. Under **Source**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two it's live at `https://imkishoresingh.github.io/AudioZero/`.

## Why files are so quiet

WAV Player starts at volume 10, which multiplies the audio by 10 and then squashes whatever is too loud. Normal WAVs distort badly. This page makes files that come out right after that boost, so they sound very quiet anywhere else.

Output: mono, 48 kHz, unsigned 8-bit, 44-byte header.

Unofficial, not affiliated with Flipper Devices.
