# Folio — Story & Video Studio

A mobile-first PWA that turns a prompt into an illustrated 5-scene story, then renders it as a downloadable short film (~30s, 9:16 vertical, with procedural ambient audio).

## What's inside

- `index.html` — the entire app (HTML + CSS + JS in one file)
- `manifest.json` — PWA manifest (installable, standalone, portrait)
- `sw.js` — service worker for offline shell caching
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — app icons

## Two ways to use it

**Demo mode (no key needed):** tap "Try demo" on the home screen. Renders a pre-written lighthouse story end-to-end — same pipeline, just skips the API call.

**Your own prompt:** tap the cog (top right), paste an Anthropic API key, save. Then type any seed and hit "Generate". The app calls Claude twice — once for the story structure, once (in parallel × 5) for per-scene SVG illustrations — and renders the video locally in your browser. The key lives only in your device's localStorage; it never leaves your browser except in calls to api.anthropic.com.

## Running it

The app is a static site. Any HTTPS host works:

- **Netlify/Vercel:** drag-drop this folder
- **GitHub Pages:** push to a repo, enable Pages
- **Local dev:** `python3 -m http.server 8000` then open `http://localhost:8000` (PWA install prompts require HTTPS, but everything else works on localhost)

To install as an app: open it on mobile Safari/Chrome → Share/menu → "Add to Home Screen".

## How the video works

Canvas (720×1280) + `captureStream(30fps)` piped to `MediaRecorder`. Audio is procedurally generated per scene via Web Audio — chord stacks chosen from the scene's mood (serene/tense/joyful/etc.), a slow filter sweep, and an LFO for movement. Output is `.webm` (VP9 + Opus) on Chrome/Firefox, `.mp4` (H.264) on Safari.

## Notes

- API model used: `claude-sonnet-4-6`
- Browser-direct API calls use the `anthropic-dangerous-direct-browser-access` header
- Fonts: Fraunces (display + body italics) and JetBrains Mono (UI labels), loaded from Google Fonts
- All rendering is client-side — nothing is uploaded anywhere except your own API calls to Anthropic
