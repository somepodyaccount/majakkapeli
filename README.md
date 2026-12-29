# Majakanvartija

First-person browser graphics prototype for a medieval lighthouse keeper. This version is the stone room only: walk, look, and preview the painted dusk lighting. Gameplay is not built yet.

On-screen text is in Finnish.

## Run

Three.js is vendored in `vendor/`, so no build step is required. Paths are relative and can later be served from GitHub Pages.

```bash
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/`.

```bash
npm start
```

After updating Three.js: `npm install` and `npm run vendor`.

## Controls

- WASD or arrows: move
- Mouse: look (click the view to lock the pointer)
- Esc: release the mouse
- Phone: left stick moves, right side of the screen looks

`?debug=1` shows frame rate, triangle count, and draw calls.

## Graphics code

| File | Role |
| --- | --- |
| `js/main.js` | Startup, renderer, frame loop |
| `js/config.js` | Room size, window, movement, pixel-ratio cap |
| `js/textures.js` | Runtime-painted stone, wood, sky, and sea textures |
| `js/materials.js` | Shared Lambert materials |
| `js/room.js` | Round stone room, window, fireplace, spiral stairs |
| `js/exterior.js` | Sea, dusk sky, distant castle |
| `js/props.js` | Loose props, each its own `Group` |
| `js/lighting.js` | Lights and `setTimeOfDay(t)` for a later day cycle |
| `js/fire.js` | Cheap flame cards |
| `js/player.js` | First-person camera and WASD |
| `js/collision.js` | Simple circle collision |
| `js/touch.js` | Touch controls |
| `js/geom.js` | Geometry merging to keep draw calls down |

## For later gameplay

Every loose prop is its own group in the scene. `userData` has `kind`, `pickup`, `movable`, and `radius`. Move a prop by changing its group `position`.

A day cycle can call `lighting.setTimeOfDay(t)`, where `t` is 0–1 (0 midnight, 0.5 noon, 0.78 dusk). Candle and fire lights stay warm.

`window.__majaka` exposes the scene, camera, prop list, and `stats()`.
