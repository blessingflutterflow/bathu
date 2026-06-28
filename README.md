# BATHU — Sneaker Hero

Authored landing-page hero for **Bathu**, fusing a frame-scrub product orbit, a logo overture, and luxury type.

## Stack
- Single-file static site (`index.html`) — no build step
- [GSAP](https://gsap.com/) + ScrollTrigger for motion
- Pinned **frame-scrub hero** (121-frame JPG sequence drawn to canvas) — the shoe orbits as you scroll
- `hero-static.html` — a standalone static-hero variant (served at `/hero-static`)

## Assets
- `assets/frames/f_001.jpg … f_121.jpg` — hero orbit scrub sequence
- `assets/logo.svg` — wordmark
- `assets/shoe.png` — static hero shoe (used by `hero-static.html`)
- `assets/orbit.mp4` — source video master (git-ignored; the live page uses the JPG frames)

## Run locally
```bash
python -m http.server 8124
# open http://127.0.0.1:8124
```

## Deploy
Static, zero-build. Deployed on Vercel (`vercel --prod`).
