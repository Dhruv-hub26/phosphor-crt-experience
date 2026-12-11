# PHOSPHOR — Compiling Culture

[![Live Demo](https://img.shields.io/badge/Live%20Demo-phosphor--crt--experiencee.vercel.app-ff8a3d?style=for-the-badge)](https://phosphor-crt-experiencee.vercel.app/)

**[Explore the live deployment →](https://phosphor-crt-experiencee.vercel.app/)**

## Project Overview

**PHOSPHOR** is an interactive, single-file three-section landing page for a fictional creative community *"powered by the open creative web"*. Styled like a dark retro hacker workshop at night, it pairs graphite-black surfaces, warm phosphor orange, and cream monospace typography (`Sometype Mono`) with a cinematic CRT-dive sequence, a scroll-reactive 3D retro computer, and a 3D poster showcase.

## Key Features

- **Boot Loader & Binary Scramble Reveals**: A 25-segment skewed orange boot loader transitions into the hero while every text reveal decodes through `0` and `1` characters via `GSAP` and `ScrambleTextPlugin` (including hover re-decoding and a binary-scrambled dropdown menu).
- **Seamless CRT-Dive & Reverse Zoom-Out**: Clicking, scrolling, pressing `Enter`/`Space`, or waiting triggers a full-bleed camera push into a flickering workshop CRT monitor—complete with live cover-mapped CRT boot text—that cross-fades into a scanlined phosphor stage. Scrolling back up at the top reverses the zoom-out cleanly back to the looping hero.
- **Sticky 3D Retro Workstation**: Built with `Three.js` (`GLTFLoader` + `MeshoptDecoder` + `RoomEnvironment`), featuring a curved, live 640×400 procedural phosphor canvas screen (`load`, `logo`, and `coin` modes with scanlines, vignette, and mode-switch glitches), an animated floppy disk insertion, and a top-mounted coin drop triggered by scroll progress.
- **Direction-Aware Marquee & 3D Poster Carousel**: A "Source Credits" section featuring a scroll-direction-flipping infinite marquee and a `Flickity` carousel with a 3D perspective/scale/rotation transformer, click selection, and rate-limited wheel stepping.
- **Smooth Inertial Scrolling & Responsive Split Layout**: Powered by `Lenis` synchronized with `GSAP ScrollTrigger`, adapting seamlessly from desktop sticky split panels to a mobile top-3D / bottom-horizontal-track split (`<= 990px`), with `prefers-reduced-motion` support.

## Tech Stack

- **HTML5 & CSS3** (single-file architecture with embedded base64 `Sometype Mono` WOFF2 font)
- **Vanilla JavaScript** (ES Modules + import map)
- **Three.js** (`0.169.0`) — 3D GLB workstation, `MeshoptDecoder`, procedural CRT canvas texture, and lighting
- **GSAP** (`3.13.0`) — `ScrollTrigger` and `ScrambleTextPlugin`
- **Lenis** (`1.2.3`) — Smooth inertial scrolling
- **Flickity** (`2.2.1`) — Touch/drag/wheel poster carousel

## How to Run Locally

Because the page uses ES Modules (`<script type="module">` with an import map) and fetches external media/model assets, it must be served over HTTP rather than opened directly via `file://`.

From the project root directory, start a local static server:

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173` in your browser.

## Project Structure

```text
.
├── .gitignore
├── README.md
└── index.html
```
