# Smooth Fade

Real crossfade for Pear Desktop 3.12.x, where the official Crossfade plugin
can no longer get a second audio stream (pear-devs/pear-desktop#4775).

## How it works

- **Crossfade mode (default):** a hidden second YouTube Music player
  (`main.ts`, same session) loads the next queue item ~30 s before the end.
  During the last N seconds it fades that song in while the main player fades
  out (equal-power by default). When the main player moves on to the same
  song, it seeks to the helper's position, nudges its playback rate while
  still silent until both are within ~20 ms, then swaps back
  (`crossfade.ts`).
- **Fallback / fade mode:** a GainNode in the app's Web Audio graph fades the
  song out at its end and the next one in (`fader.ts`, math in
  `fade-plan.ts`). Used whenever a crossfade can't be set up: the first song
  after launch (queue not loaded yet), repeat-one, an ad in the helper,
  helper load failure.

Pausing or seeking out of an overlap cancels it; the helper fades out. On
stop/disable/error the gain goes back to 1.

Menu: Mode, Crossfade length, Fade out, Fade in, Fade curve.

Don't combine with the official Crossfade plugin. Equalizer is untested
(pear-devs/pear-desktop#4776).

## Build and install over an existing install (Windows)

`pnpm dist:win` builds an nsis-web stub that downloads the _official_ package,
so build an unpacked app and copy it over the installed one instead:

```bash
pnpm install
pnpm build
pnpm electron-builder --win dir --x64 -p never
```

With YouTube Music closed, back up `%LOCALAPPDATA%\Programs\youtube-music`,
then mirror `pack\win-unpacked` into it, keeping the uninstaller:

```bat
robocopy pack\win-unpacked "%LOCALAPPDATA%\Programs\youtube-music" /MIR /XF "Uninstall YouTube Music.exe"
```

Copy the whole folder, not just `resources\app.asar`: a new Pear release can
bring a new Electron (3.12.0 → 3.12.1 went from Electron 42 to 45), and the
exe embeds the asar's integrity hash.

pnpm 12's Windows shim can be broken after `npm i -g pnpm`; if `pnpm -v`
fails, run `node <npm prefix>\node_modules\pnpm\bin\pnpm.mjs` instead.

Set `options.autoUpdates` to `false` in `%APPDATA%\YouTube Music\config.json`
so an official update doesn't overwrite the build. To roll back, restore the
backed-up folder.
