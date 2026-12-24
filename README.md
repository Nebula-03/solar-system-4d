# 4D Solar System

An interactive Three.js visualisation: N-body gravity, a warping spacetime grid, moons, a time slider from the Sun's birth to today, real orbital speeds, and a Milky Way galaxy view.

## Run it
1. Keep all files in this folder together (`index.html` and `three.min.js`).
2. Double-click `index.html`, or open it in a modern browser (Chrome, Edge, Firefox, Safari).
   - If a browser blocks it, serve the folder instead: `python3 -m http.server 8000` then open http://localhost:8000
3. No internet connection is needed; Three.js r128 is bundled.

## Controls
- Drag to orbit, scroll or pinch to zoom, `+` / `-` keys zoom in and out.
- Speed slider (negative speeds run backward), Pause, Reverse, Reset.
- Spacetime fabric and Trails toggles; Sun colour menu.
- Real speeds: true orbital speeds in km/s for planets and moons.
- Time slider: from the Sun's birth to now, following the formation chronology. Press Now to return to the live simulation.
- Galaxy view: the Milky Way, with the Sun and the Solar System orbiting its centre.

## Files
- `index.html`: the whole app (HTML, CSS, JavaScript).
- `three.min.js`: Three.js r128 (MIT licence).

No image files are used: all planet, Sun and galaxy surfaces are generated in code.
