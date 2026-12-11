# GARGANTUA

Gargantua is a small browser-based art and graphics project: an interactive, real-time visualization of a supermassive Schwarzschild black hole. It combines relativistic ray tracing, a glowing accretion disk, gravitational lensing, a procedural star field, cinematic camera movement, sound, and a spacecraft-style interface into one self-contained web experience.

The project is named for the black hole in *Interstellar*, but it is an original implementation rather than a recreation of the film's renderer or assets. It is best understood as a visually informed creative experiment—not a research-grade astrophysics simulator.

## What the site contains

The page renders the entire scene live in WebGL. There are no pre-rendered black-hole images or videos.

- A non-rotating Schwarzschild black hole with an event-horizon shadow
- Light paths bent by approximate null-geodesic integration in a GLSL fragment shader
- A procedural accretion disk with turbulence, multiple ray/disk crossings, gravitational redshift, and relativistic Doppler beaming
- A lensed procedural background of stars and Milky Way-like clouds
- Bloom, film grain, vignette, chromatic aberration, and display finishing
- Four camera presets, a looping cinematic flight, manual orbit and zoom controls, and optional auto-rotation
- Standard, high, and cinematic render profiles with adaptive pixel budgets
- A live telemetry HUD and a parameter panel for adjusting the renderer
- An optional two-part soundtrack synchronized with the cinematic sequence
- Mouse, touch, and keyboard controls, plus reduced-motion support

### Controls

| Action | Control |
| --- | --- |
| Orbit | Drag |
| Zoom | Scroll or pinch |
| Camera presets | `1`–`4` |
| Cinematic mode | `C` |
| Auto-rotate | `R` |
| Parameters | `P` |
| Sound | `M` |
| HUD | `H` |

The on-screen flight deck provides the same main controls.

## How it was made

Gargantua is a deliberately simple static site built with plain HTML, CSS, and JavaScript. It has no framework, package manager, build step, backend, or external runtime dependency.

The rendering pipeline uses a vendored copy of Three.js r160. A full-screen WebGL shader advances each viewing ray through a simplified Schwarzschild gravitational field, tests the curved path against the accretion disk and event horizon, and generates the surrounding sky procedurally. Three.js provides the WebGL setup, camera controls, render targets, bloom, and post-processing. A second shader applies the final color treatment and screen effects.

Around that renderer, `js/main.js` implements the camera choreography, quality profiles, saved parameters, audio playback, input handling, responsive resolution limits, and failure recovery. `css/style.css` supplies the responsive mission-control presentation and HUD.

The repository keeps the required Three.js modules and audio files locally so the experience can be served as a portable static folder.

## Run it locally

Because the site uses JavaScript modules, serve the directory over HTTP rather than opening `index.html` directly:

```bash
git clone https://github.com/joshlevi/gargantua.git
cd gargantua
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in a modern browser with WebGL support. Rendering cost varies substantially by screen size, device pixel ratio, and quality setting; use the lower profiles if the cinematic default is too demanding.

## Project structure

```text
index.html          Page structure, HUD, controls, and import map
css/style.css       Visual design and responsive layout
js/main.js          Renderer setup, interaction, camera, audio, and state
js/shaders.js       Ray-tracing and final-composite GLSL shaders
audio/              Intro and looping score
vendor/             Local Three.js runtime and post-processing modules
```

## Why it exists

This is a little project made to explore what a convincing black-hole experience can feel like when everything—ray bending, disk light, stars, camera movement, interface, and sound—runs directly in the browser. It is intentionally compact, inspectable, and easy to host as a static site.
