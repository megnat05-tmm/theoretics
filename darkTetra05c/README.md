# darkTetra05c — Draco Field

A no-dependency local Canvas prototype built around an orbitable 3D radial pathfield. The Draco-derived field has subtle animated vertical relief and asset-derived structure inside each fixed-size cube; player-released orbs, their vectorized paths, and an informational defense estimate layer the match onto the orbital scene.

## Run locally

From this directory, start any static HTTP server, for example:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000/`. If `index.html` is opened directly as a `file://` URL, browsers may block the JSON fetch; the game then switches to its deterministic procedural radial field.

## Controls and match rules

- **Opponent** defaults to CPU. Choose **Local player** for pass-and-play on the same screen.
- On a turn, choose any clickable cell in your fixed-size cube on Shramm tower layers Z0–Z_Shramm_Max (Z3 here) to release a free orb. The orb sprouts a 26-DVI path across the field; its planted seed anchor remains a target for later turns. There is no placement cost.
- A placement raycasts its path only against the opponent's actually placed seed spheres. A distinct seed contact scores one point; empty cells, unplaced cube cells, Draco mesh nodes, and ambient particles never score. A target counts at most once per placement. Either result passes the turn; first to ten seed contacts wins.
- Before placement, hovering a cell previews the path's summed 26-DVI step-length cost, potential contacts with currently placed opposing seeds, and the number of opposing seed paths intersecting the placement position. This is informational only; it spends no resource.
- Drag the main canvas to orbit; scroll to zoom. Camera transforms affect only the view: cube dimensions, placement coordinates, raycast radii, and scoring geometry remain fixed. **Focus my cube** and **Full field** are quick view controls. The separate overview shows both cubes and the complete radial field.
- **Rarefact veil** reveals attractor-organisms that bend ambient and released free-orb motion. **FRACT** is the pinball-style visual knockback when a path hits an opponent's placed seed; the seed anchor remains fixed as a scoring target. Attractors, field geometry, and the visual knockback do not add or remove points. **Reset match** clears scores, planted seeds, and released orbs.

The CPU uses a seeded, legal cube cell and the same placement resolver as a human; it waits briefly between turns. These are explicit prototype rules, not rules inferred from the source game.

## Draco-magnetized orbital flow

Free path particles move through a central vortical field and are advected by a softened dipole-like magnetic field derived from the axes of placed-seed paths. Their local vector marks align with the resulting flow; animated relief and field lines give the Draco-derived radial mesh a slight towered presence. When Rarefact is on, orbiting attractor-organisms bend these free orbs without changing their collision eligibility.

The eight trajectory classes use `kMotif(n) = |3n − 2|` for `n = −2, −1, 0, 1, 2, 3, 4, 5`, yielding `8, 5, 2, 1, 4, 7, 10, 13`. The 1:4:7 lanes are highlighted as harmonics. Ambient particles, released free-orb motion, Rarefact attractors, and field geometry never award points.

On a scored contact, **FRACT** gives the struck seed a short pinball-like visual knockback. The target's world position stays anchored, so it remains in future raycasts and camera zoom/orbit cannot enlarge hitboxes.

## sdphCache

The browser stores derived path data in `localStorage` under the exact key `sdphCache`. Version 3 keeps up to 128 deterministic placement records, keyed by turn, player, cube cell, and a signature of the opposing seeds already placed:

- `theta` contains 26 azimuth/elevation pairs (radians) for each path.
- `graphTurnbasis` contains each segment's nearest 26-neighbor direction, quantized path vertices, seed, placement cell, DVI cost, and distinct placed-seed impact IDs.

The cache survives reloads on the same origin; a repeated placement reuses its saved values. Versions 1 and 2 are ignored and rebuilt so stale cube-orb targets cannot be reused. Match scores and planted seeds are in-memory only. A cache-status line reports counts and storage errors; if browser storage is unavailable, the current game remains playable with an in-memory cache.

This prototype has no multiplayer queue, backend, or online matchmaking. The CPU and local-player modes are the only opponents.

## Draco field data

`assets/pathfield_asset_nodes.json` is the compact 29 KB public node-center sample sourced from `ZZF001a.draco.glb` in the Theoretics pathfield site. The app maps the long z axis across the radial arena, projects the sample into the orbitable field, and adds subtle relief plus nearby mesh edges. It does not download or render the 69 MB GLB. If the asset cannot be fetched or parsed, a deterministic radial point field is used instead.

The “EpDT reference area: 116” badge is a reference benchmark from the pathfield site, not a game score or collision parameter.
