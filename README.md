# Aether Alchemist: Living Matter

A generative art studio that runs on the GPU in the browser (WebGL). Pick a "universe" (Liquid Ink, Alien Coral, Plasma Bloom, Prismatic, Glitch Storm, or Image Alchemy for transforming a photo), then shape it with fluid, growth, trail, prism and glitch controls. With the microphone on, the visuals react to sound.

**Live:** https://alchemist-image-studio.vercel.app

- Single-file app: `index.html`. Installable as a PWA (`manifest.json`, `sw.js`, `icon.svg`).
- Export a still image or the current settings, and save settings to reuse.
- Everything runs locally. The app makes no network requests; images and audio stay on your device.

## Run locally

```bash
python3 -m http.server 8080
```

Open http://localhost:8080. The microphone requires `localhost` or HTTPS; the GPU effects need WebGL.
