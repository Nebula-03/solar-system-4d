# 4D Solar System

An interactive, single-file Three.js visualisation featuring real J2000 planetary positions, N-body gravity, a warping spacetime grid, seamless 3D-textured planets and moons, asteroid & Kuiper belts, elliptical comets, Voyager 1 & 2, an animated cosmic timeline from the early Milky Way to today, a true-scale size comparator, a Milky Way galaxy view, relativistic black hole ray-tracing, and an ISS-style orbital view from every planet.

## Run it
1. Keep `index.html` and `three.min.js` together in this folder.
2. Double-click `index.html`, or open it in any modern browser (Chrome, Edge, Firefox, Safari).
   - If a browser blocks local modules/files, serve the folder: `python3 -m http.server 8000` then open http://localhost:8000
3. Works completely offline—Three.js r128 is bundled, and all planets, moons, Sun, galaxy, nebulae, and audio are generated in code.

## Key Features & Controls
- **Real sky & physics:** Starts on **today's real J2000 planetary positions** (NASA/JPL approximate Keplerian elements with real eccentricities and orbital inclinations). Click **Today** anytime to reset to the current date, or use **Pause**, **Reverse**, **Reset**, and the log **Speed** slider. Live date and **Solar/Lunar eclipse alignment** badges appear in the sidebar.
- **Minimize & shortcuts:** Click **−** / **Controls** on the sidebar or Black Holes panel (or press **`H`**). Auto-collapses on narrow/mobile screens.
- **Belts, comets & spacecraft:** Toggle **Spacetime fabric**, **Trails**, **Belts & comets** (Asteroid Belt, Kuiper Belt, Halley/Hale-Bopp/Encke comets with glowing anti-solar tails), and **Voyagers** (Voyager 1 & 2 escape trajectories).
- **Sun colours & prominences:** Four SDO-inspired palettes with animated plasma prominence arcs and a crisp corona.
- **Seamless two-way zoom & click-to-travel:**
  - Hover and click any visible **Sun**, **8 planets**, or **14 moons** to travel to it (**Hold still** keeps focused bodies stationary while zooming; active scroll/pinch/key zooming pauses motion automatically).
  - Keep scrolling **in** past a planet's surface (or click **View from planet**) for the **ISS-style Orbital View** (curved 3D planet horizon, ocean glint, clouds, city lights, Saturn's sweeping rings & ring shadow, own moons, continuous Milky Way dome, spectral stars, and blazing Sun with corona/diffraction spikes). Click any visible Sun/planet/moon right in the sky to travel straight to it, or scroll **out** at `90°` FOV to return to orbit.
  - Zoom **out** past `70 AU` for the **Milky Way Galaxy view** (`0.35–110 kpc`)—right-drag, Shift+drag, WASD/arrows, or double-click any spiral arm/nebula to fly there. A proximity card automatically identifies whatever you zoom near, and zooming all the way in enters the **Solar System** or **Black hole inspector**.
- **Black holes (`Black holes` button):** Real-time Schwarzschild geodesic ray-tracing (Einstein ring, bent back accretion disk, photon ring, Doppler beaming, optional **Lensing grid**, dynamic resolution scaling for mobile/slow GPUs). Switch between **Sgr A\***, **Cygnus X-1**, **Gaia BH1**, and **V616 Mon**, drag to orbit all angles, use inclination presets, and scroll (`3–80 R_s`, keep scrolling out past `78 R_s` to exit).
- **Cosmic timeline (`Time` slider + `Play`):** Press **Play** to animate the ~36 s story from the early Milky Way (`0 Gyr`) through the Solar System's **supernova shockwave**, **collapsing two-tone nebula**, **frost line**, **Sun ignition**, **planet accretion, spin & Keplerian revolution**, **solar wind clearing**, and **debris belts & moons** to today, with a clickable bottom HUD milestone ribbon.
- **Compare sizes & Sound:** Open the **True-Scale Size Comparator** (`Planets`, `Sun & Planets`, `Earth & Moons`, `Sun vs Sgr A*` with Linear/Log toggle) and optional synthesized Web Audio **Sound** (warm major-9th pad with stereo reverb and starlight chimes).

## Files
- `index.html`: the complete app (HTML, CSS, GLSL shaders, procedural textures, Web Audio, and JS).
- `three.min.js`: Three.js r128 (MIT licence).
- `README.md`: documentation and controls.
