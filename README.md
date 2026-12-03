# Murmuration — Bird Flocking Simulation

An interactive, single-file simulation of a starling murmuration. Every bird follows only three local rules — separation, alignment and cohesion — and the flock's flowing, ever-changing shape emerges from those interactions alone.

Built with plain HTML, CSS and Canvas 2D. No frameworks, no build step, no external assets.

## Features

- **Boids model** — separation, alignment and cohesion with speed limits, gentle wander, and soft boundary steering.
- **Efficient neighbour lookup** — a uniform spatial grid keeps each frame close to linear in the number of birds, so 1,200 birds stay smooth.
- **Lifelike silhouettes** — each bird is a filled top-view shape with swept wings, feather notches, a forked tail and a slim body. Wing spread is driven by a per-bird flap phase, and size/opacity vary with depth.
- **Clear-sky backdrop** — a daylight blue gradient, a soft horizon glow, and procedurally generated clouds that drift slowly and tile seamlessly.
- **Pointer interaction** — hover to disturb, hold to pull the flock into a vortex, click to send out a scattering shockwave.
- **Live controls** — tune count, separation, alignment, cohesion and speed without reloading; reset everything with one click.
- **Keyboard shortcuts** — `Space` to pause, `S` to hide/show the entire UI.
- **Responsive and accessible** — the control panel reflows on small screens, the canvas and controls carry ARIA labels, and entrance animations respect `prefers-reduced-motion`.

## Quick start

Open the file directly in a browser:

```bash
open index.html
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Input | Action |
| --- | --- |
| Move the pointer | Gently repels nearby birds |
| Press and hold | Attracts birds and spins them into a vortex |
| Quick click / tap | Emits a shockwave that scatters the flock |
| `Space` | Pause or resume the simulation |
| `S` | Hide or show the UI (title, stats, hints, parameter panel) |

## Parameters

| Parameter | Range | Default | Effect |
| --- | --- | --- | --- |
| Count | 80 – 1,200 | 1,200 | Number of birds in the flock |
| Separation | 0.0 – 2.5 | 1.2 | How strongly birds push away from close neighbours |
| Alignment | 0.0 – 2.5 | 1.0 | How strongly birds match their neighbours' heading |
| Cohesion | 0.0 – 2.5 | 1.6 | How strongly birds pull toward the local centre of mass |
| Speed | 1.2 – 6.0 | 3.1 | Base flight speed; also scales the min/max speed limits |

The **Reset** button restores all defaults and rebuilds the flock at the default count.

## How it works

### Flocking rules

For each bird, neighbours are collected from the surrounding grid cells within a perception radius of 72 px:

- **Separation** — steer away from neighbours closer than 19 px, weighted by inverse square distance.
- **Alignment** — steer toward the average velocity of neighbours.
- **Cohesion** — steer toward the average position of neighbours.

Each steering force is clamped before being weighted, the combined acceleration is capped, and velocity is clamped between `0.55 × speed` and `1.4 × speed`. A small random wander keeps the motion organic, and birds inside a 120 px margin are steered back toward the field.

### Rendering

One full-screen canvas is cleared each frame and redrawn in this order:

1. Sky gradient and a soft radial glow near the horizon.
2. A pre-rendered cloud layer, drawn twice at a scrolling offset for seamless drift.
3. Expanding ripple rings from clicks.
4. Bird silhouettes, with alpha and scale based on simulated depth.

The cloud layer is generated once per resize on an offscreen canvas. Puffs that cross the horizontal edges are duplicated on the opposite side, so the layer tiles without a visible seam. Device pixel ratio is capped at 2 to keep fill-rate cost reasonable on high-DPI displays.

## Project structure

```
flocking_birds/
└── index.html    # markup, styles and simulation in one file
```

## Tweaking the simulation

Most constants live near the top of the script:

| Constant | Purpose |
| --- | --- |
| `DEFAULTS` | Initial values for count, separation, alignment, cohesion, speed |
| `PERCEPTION` | Neighbour search radius (also the grid cell size) |
| `SEP_RADIUS` | Radius inside which separation applies |
| `MAX_FORCE` | Maximum steering acceleration per bird |
| `EDGE` | Width of the boundary steering margin |

Sky colours are defined by the linear gradient in `resize()`, cloud placement by the `clouds` array in `buildClouds()`, and bird geometry by `wingPath()` and `drawBird()`.

## Browser support

Tested in current versions of Chrome, Edge, Safari and Firefox. Requires Canvas 2D, `requestAnimationFrame`, pointer events and `backdrop-filter`; layout degrades gracefully where backdrop blur is unavailable.
