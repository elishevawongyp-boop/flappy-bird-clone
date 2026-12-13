# Pixel Grove

A pixel-art, one-tap flying game inspired by Flappy Bird. Flap a little yellow bird through gaps between trees, grab power-ups, and fly on from day into night.

It's a progressive web app (PWA). You can install it on a phone or computer, and it plays offline.

<img src="icons/icon-512.png" alt="Pixel Grove app icon" width="128">

## How to play

- **Flap:** tap anywhere, click, or press Space, ↑, W or Enter.
- **Mute:** use the speaker button or press M.
- **Score:** you get a point for each tree you pass. The game starts gentle, then speeds up and the gaps narrow until about 40 points.
- **Power-ups** float in some gaps:
  - **Shield** saves you from one crash.
  - **Slow-mo** slows the game for 5 seconds.
  - **Tiny** shrinks the bird for 7 seconds.
- **Medals:** bronze at 10, silver at 20, gold at 30 and platinum at 40. Your best score is saved on your device.
- **Day and night:** sunset arrives around 8 points and night around 11.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game: HTML, CSS and JavaScript in one file, with no build step |
| `manifest.webmanifest` | The app's name, colours, icons and full-screen portrait display |
| `sw.js` | The service worker. It caches the game so it loads offline |
| `icons/` | The app icons: standard, maskable (for Android's shaped icons), Apple touch and favicon |

## Run it locally

Service workers need a web server, so opening the file directly won't work. From this folder, run:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Publish with GitHub Pages

1. In the repo on GitHub, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then pick **main** and **/ (root)**, and save.
3. After a minute the game will be live at `https://<your-username>.github.io/flappy-bird-clone/`.

All paths are relative, so the game also works when it's served from that subfolder.

## Install it

- **Android (Chrome):** tap the orange **Install** button on the start screen, or use the browser menu → **Install app**.
- **iPhone/iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Desktop (Chrome/Edge):** click the install icon in the address bar, or the **Install** button.

## Updating the game

After you change any file, bump `VERSION` in `sw.js` (for example `pixel-grove-v2`). Installed copies will then fetch the new files the next time they're opened online.
