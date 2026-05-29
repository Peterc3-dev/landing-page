# landing-page

An animated, single-page WebGL landing/entry screen for a Linux course
titled "Linux Unlearning — A course for Windows natives."

## What it does

The page is a self-contained `index.html` (HTML + CSS + JavaScript, no build
step). On load it renders a Three.js (r128, loaded from CDN) 3D node grid with
a phosphor-green HUD overlay — scan lines, corner brackets, FPS/node/sector
readouts. A small state machine drives the experience:

```
intro -> flyIn -> courseSelect -> flyToLevel -> (redirect)
                  courseSelect -> flyOut -> intro
```

Clicking "Enter Grid" flies the camera into the scene and reveals two course
nodes ("Level 01 — Linux Unlearning" and "Level 02 — When Things Break").
Clicking a node animates a fly-to transition and then redirects the browser to
the corresponding course page (`linux-course.html` / `linux-level-2.html`).
You can drag to look around and click anywhere to skip transitions.

## Status

Front page only. This repo contains a single file, `index.html`. The course
pages it links to (`linux-course.html`, `linux-level-2.html`) are not in this
repo, so those node clicks will 404 unless served alongside them. Treat this as
the landing/intro screen of a larger course site rather than a finished site.

## Run

No build or dependencies to install — Three.js is pulled from a CDN at runtime,
so an internet connection is needed for the 3D scene to load.

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/
```

## Notes / limitations

- Requires WebGL and an internet connection (CDN-hosted Three.js r128).
- Animation-heavy; performance scales with the device GPU.
- The two course pages linked from the nodes live outside this repo.
