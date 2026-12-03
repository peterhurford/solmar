# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Solmar is an explorable first-person seaside town: start at the rooftop pool of a 37-floor tower, ride the elevator down, wander beach, marina, lighthouse, coves and hills with Biscuit the dog, and find twelve hidden seashells.

## Running

No build, package manager, linter or tests. Everything is `index.html`: CSS, HUD markup, and one IIFE script on three.js **r128** from cdnjs (keep to r128 APIs, e.g. `convertSRGBToLinear`, `encodings_fragment`). Open the file in a browser, or `python3 -m http.server` and visit `localhost:8000`. Music is synthesized live with Web Audio (`Music`), no audio assets.

Verify changes in a real browser. `window.__solmar` exposes `{ player, elev, elevCall, dog, shells, interacts, scene, cabin }` for scripted checks (teleport by setting `player.x/z/feet`, ride with `elevCall(0|1)`).

## Architecture (index.html, top to bottom)

Order matters: the script runs once, top to bottom, building the scene, then `frame()` loops. `// ---------- name ----------` comments mark sections.

- **World layout.** Sea lies toward −z; beach to z=8, promenade to 12.5, coast road to 21.5, then the city; hills past |x|≈355, mountains past z=330. `shoreZ(x)` and `baseHeight(x,z)` define the terrain analytically; `heightAt` adds the pier deck. Tower rects (`TW`, `POOL`, `PH`, `BAL`, `CAB`) and heights (`FLOOR_G`, `ROOF`, `PH_FLOOR`) are shared constants that geometry, collision and logic all read.
- **Collision is separate from geometry.** Meshes render only; walkability comes from `surf(...)` (walkable rects at a height, into `surfaces`) and `col(...)` (blocking boxes with a vertical span, into `colliders`; `door:` colliders open when the elevator is idle at that level). `groundAt` picks the highest surface within step height; `blocked` tests colliders. A new walkable or solid object needs both a mesh and `surf`/`col` calls.
- **Deterministic randomness.** World placement uses the seeded `rand()`/`pick()`; inserting a `rand()` call shifts every later placement. `Math.random()` is used only for per-frame effects.
- **Geometry helpers.** `add`, `slab` (box by extents), `holedSlab` (cuts `SHAFT_HOLE` so the elevator cabin passes through slabs cleanly), `openBox`, `merge`, `makeInst`/`setInst` (InstancedMesh), `canvasTex` (procedural textures), `lam` (Lambert material from sRGB hex via `C()`).
- **Elevator.** `elev` state machine (`idle → closing → moving → opening`) between `LV[0]` (street) and `LV[1]` (penthouse); `aboard()` decides who rides. Anything spanning the shaft must use `holedSlab` or it shows through the moving cabin.
- **Player.** `player.mode` is `'walk'` or a rest mode (sit, swing, hammock, carousel...) handled by `rest()`/`restUpdate()`/`standUp()`. `updatePlayer` moves, then sets the E-prompt: elevator first, else `nearestInteract()`.
- **"Small delights" extension pattern.** Each feature is a `{ ... }` block that builds its meshes and registers `updaters.push((dt, t) => ...)` for animation and `interacts.push({ at, r, label, act, when?, penalty? })` for E-actions. Use `toast()` for messages and `puff()` for particles (hearts, sparkles, z's, notes). Proximity audio goes in `Music.extras`.
- **Place names.** `placeName()` maps position to the HUD label; it reads `SPOTS`, which is defined near the end (fine, since it runs only from the loop).
- **Rendering.** The shadow camera follows the player, snapped to whole shadow-map texels in light space to stop shimmer. Transparent and cabin meshes skip `receiveShadow`; coplanar faces z-fight, so offset jambs/panels by a few cm rather than sharing faces.
