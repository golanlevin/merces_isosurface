# Merce's Isosurface (2009), three.js port (2026)

Golan Levin, 2009/2026. Motion capture data: Cunningham Foundation and OpenEnded Group.
Port of the openFrameworks app in [`../merces_isosurface_openframeworks_2009/apps/golan/golan_loops/`](../merces_isosurface_openframeworks_2009/apps/golan/golan_loops/).

## Run

The page loads the BVH files with `fetch`, so serve the folder over http:

    cd merces_isosurface_2026
    python3 -m http.server 8000

then open <http://localhost:8000/>, or <http://localhost:8000/frame.html> for the piece in a
fixed 1280×720 frame (scaled down if the window is smaller). No build step. The only
dependency is three.js r188, included in `lib/three/`, so it works offline.

## Controls

| key / URL         | effect                                                     |
|-------------------|------------------------------------------------------------|
| space             | pause for 10 seconds (press again to resume early); drag still spins the form |
| `1`, `?mode=16x9` | 16:9 frame, letterboxed in the window                      |
| `2` (default)     | fill the browser window                                    |
| `f`               | toggle full screen (works with either mode)                |
| `h`, `?` button   | about/help panel (lower right)                             |
| drag              | spin the form about its vertical axis (as in the original) |

Playback runs at exactly 60 frames per second on any display: even frames show the real
mocap data, and odd frames show joints interpolated halfway between the current and the
next real frame, so the mocap advances at its recorded rate of 30 real frames per second.
The original's per-frame smoothing (loop-seam blur, mouse easing) assumed 30 fps; its
constants are adjusted so it behaves the same over time at 60 fps. The isosurface grid is
fixed at 128³ (the original used 120³).

## Files

- `js/bvh.js` — literal port of the original BVH parser and forward kinematics
  (`bvh.cpp`, `testApp::recursiveDraw`), quirky matrix conventions included.
- `js/metaballs.js` — port of `CMetaballs`: 1/r² field, threshold 100, 128³ grid on
  [-1,1]³, surface-following marching cubes, analytic normals.
- `js/mcTables.js` — marching-cubes tables, generated from the original `MarchingCubes.cpp`.
- `js/main.js` — the app (`testApp.cpp`): openFrameworks camera, lighting, drop shadow,
  loop-seam smoothing, breathing masses, slow rotations.
- `data/` — copies of `lwrist.bvh.txt` and `rwrist.bvh.txt`.

## Differences from the original

- **Frame rate.** The original advanced one mocap frame per drawn frame, with no frame cap.
  The port plays the capture at its recorded 30 fps (819 frames ≈ 27.3 s per loop), drawn at
  60 fps with interpolated in-between frames.
  The slow rotations and breathing masses follow the same frame clock, so pausing
  freezes everything and resuming continues seamlessly.
- **Centering.** The original centered the data on a running average that it built during the
  first pass through the loop, so the form drifted into place the first time through. The
  port computes that final value at load time and starts as the original looked once settled.
  It also starts the joints at their first-frame positions, not at the origin.
- **Shadow.** Rendered on the GPU rather than by reading back the depth buffer, and from a
  1/4-resolution silhouette rather than the original's 1/8, so its edge is steadier as the
  form moves. The blur is scaled to match (41 taps, σ = 7, versus the original's 21 taps,
  σ = 3.5, at 1/8), as is the plane it is drawn on, so the shadow has the original's size
  and softness. It is blended the same way. The −200 px depth offset of the shadow plane is
  scaled with window height (relative to the original 1280×800) so the shadow keeps its
  proportions at any size.
- **Lighting** uses the original's material and light values, reproduced in a small shader,
  but is evaluated per pixel (Phong) rather than per vertex (Gouraud, as fixed-function
  OpenGL did), for smoother gradients and a cleaner silhouette rim. Color management is
  turned off, so pixel values match what OpenGL wrote.
- **Dithering.** The form and its shadow add a tiny fixed per-pixel noise (at most half an
  8-bit step) to break up banding in their very gentle gradients. It is invisible at normal
  contrast.
