# Kyra — a reusable UOW campus world

## Vision

Build an accurate, beautiful, walkable digital version of the Wollongong campus first. The campus is a reusable world, not a skating game: walking and exploration are worthwhile on their own. Optional experiences (skating, orientation, educational activities and future games) use the same underlying geography, without changing it. Browser first; a later Unreal version can consume the same spatial data and authored assets.

The existing [Field Notes prototype](https://woeman.github.io/wollongong/) is the starting reference. Its layout is OSM-based, but its building heights, facades and terrain are approximate. Preserve the existing playable HTML and story while developing the new foundation separately.

## Four layers and one spatial contract

| Layer | Responsibility |
| --- | --- |
| World data | Real building footprints, paths, terrain, water, boundaries, named landmarks and stable IDs; source, licence, date and confidence per dataset. |
| Environment assets | Reusable buildings, vegetation, surfaces, stairs, bridges, street furniture and authored materials; separate render and collision geometry. |
| Movement | Walking, camera, collision and surface queries; keyboard WASD/IJKL (no mouse required), jump/run and standard gamepad input. |
| Experiences | Optional modules referencing stable world IDs: explorer, skate, orientation, learning and later games. No game-specific logic baked into geography. |

**One world metre equals one real metre.** Choose and document a surveyed or map-derived fixed origin near the Library entrance, rather than guessing coordinates. Use GDA2020 / MGA Zone 56 (EPSG:7856) for projected source data where appropriate; verify each dataset's CRS and vertical datum first. Record the origin, east/north/up conversion, handedness and vertical offset in one versioned transform. Browser and Unreal adapters use the same transform, with Unreal converting metres to centimetres at its boundary. Never silently scale individual layers. A ten-metre reference strip and known landmark pairs must agree after import/export. Separate ground terrain from bridge decks, steps, curbs and other walkable surfaces.

## First milestone — one connected walking route

Library (Building 16) → central Duck Pond Lawn → UniBar (Building 12). Make it recognisable from eye level, with accurate grade, paths, building positions, water edge, entrances and collisions. Start with measured geometry, not decorative texture. Use a small low-detail campus context around the route, then polish the walk with trees, shadow, architecture and light. McKinnon Lawn and its separate pond are a later named comparison, not an expansion of this milestone.

Use OSM under its applicable ODbL terms, and look for the official campus-area elevation/LiDAR tiles via [ELVIS](https://elevation.fsdf.org.au/). Verify coverage, datum, release date and reuse conditions. If the finer tile is unavailable, [Geoscience Australia's 5 m Wollongong Coast DEM](https://researchdata.edu.au/wollongong-coast-digital-elevation-model/3613023) (CC BY 4.0) is a candidate for broad relief only; clip and check coverage before using it. Do not copy proprietary university 3D maps, Google imagery, or protected game assets. Use original, consent-aware campus reference photos; do not upload identifiable people or restricted areas. This is an independent, unofficial project.

## Suggested repo boundaries

- `world/`: source manifest, origin/transform, normalized GeoJSON or equivalent, terrain and landmark IDs.
- `assets/`: original or properly licensed GLB models, materials and collision proxies; per-asset provenance.
- `engine/`: browser loading, rendering, shared surface/collision queries and movement adapters.
- `experiences/`: independent explorer mode first, skating later; no duplicated campus.
- `research/`: sourced public history and educational content, separate from geometry.
- `tests/`: coordinate/scale fixtures, route/collision/input checks and repeatable gameplay evidence.

These are proposed interfaces, not directories that already exist. Keep the old public entry point intact until a replacement is approved and tested.

## Roles and practical handoff

- Antigravity: build the measured world foundation in an isolated branch; adapt the existing browser renderer and walk controls rather than restarting.
- Claude: review spatial architecture, interfaces and integration, then help with game rules.
- ChatGPT/Dot: visual direction, original environment art, animation and actual gameplay comparisons.
- Grok (optional): sourced landmark names, campus history and educational ideas; keep claims and hypotheses separate. No geometry edits or invented measurements.
- Human field capture: photographs of public exteriors, path junctions, grades, stairs, ledges and rails. Record approximate position, looking direction and a few safe measurements; label estimates. No need to capture every building to start.

## Copy-ready Antigravity brief

Read this file and the existing README and HTML. Work from main in a new branch for Kyra's walking foundation. Do not replace or publish the existing Field Notes playable. Create the documented coordinate/asset contract and source manifest, obtain and verify licensed map and elevation data, and build a browser preview of the Library–Duck Pond–UniBar route. Preserve WASD/IJKL; add standard gamepad walking/look controls if available. Build in true metres and test a ten-metre strip, landmarks, slope/steps, water-edge/bridge collisions and route completion at normal walking speed. Return a runnable preview, source manifests, screenshots from actual gameplay and a short report marking measured, inferred and missing data. Do not add skating, new story, mini-games or Unreal work yet. No merge until reviewed. Prioritise geometric accuracy and a coherent walk over expanding the map.

## Copy-ready Grok brief (optional)

Research the Library, central Duck Pond, UniBar and McKinnon Lawn using official public sources. Return a short table with name, documented location, historical/context fact, source URL and confidence; separate current facts from historical claims. Suggest three lightweight learning experiences that could use the accurate campus without changing its geometry. No invented dimensions, no external asset scraping, no code, no new game systems. Pass results to the campus project for review.

## Definition of ready

A separate browser build lets the player walk the signature route with no unexplained barriers, visible scale errors or terrain discontinuities. The landmarks read at human eye level. The spatial transform and asset provenance are documented, and actual tested keyboard/gamepad inputs are distinguished from simulated checks. The existing story build still works. Skating follows only after this foundation is approved; it can reuse the original Skate Lab gesture logic with separate per-mode controls and a centre/reset gate, rather than importing its renderer.
