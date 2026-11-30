# Lattice Shot Peening Coverage Simulator

This simulator models the average interaction of the shot stream with the geometry exposed to the jet: it does not follow each shot individually, but computes, for every facet of the surface, the mean number of impacts it receives from the shot flux of the jet (a Gaussian distribution of straight shot paths, with up to two rebounds as an option), and deduces the coverage from it assuming impacts placed at random (τ = 1 − e^(−λ)).

Dr Régis Kubler, Arts et Métiers Institute of Technology. Developed with the assistance of Claude Opus 5.5 (Anthropic), November 2026, in collaboration with Dr J-P Goulmy from Arts et Métiers Institute of Technology.

Online: https://rkubler.github.io/lattice-coverage/

A nozzle sweeps one face of an architected structure (lattice) along parallel lines (rasters at 0° and 90°, step δ, traverse speed V), as in the flat-part simulator. The page traces the shots through the real geometry given by an STL file and gives the coverage on every facet, its distribution with depth below the peened face, and the effect of the nozzle angles.

## Model

- Shots per second Ṅ = ṁ/(ρ·π·D³/6) per nozzle, dent area at normal impact a₀ = π·r².
- Gaussian jet (σ = ΔX/4). On the plane of the peened face the footprint is ΔX/cos ψ wide across the path and ΔX·√(1 + tan²θ/cos²ψ) long along it; one or two nozzles (θ₁ ≥ 0, θ₂ ≤ 0), tilt ψ of the nozzle plane across the path.
- Shots travel in straight lines parallel to the nozzle axis a = (sin θ, cos θ sin ψ, cos θ cos ψ). All the facets are projected along a on the plane of the face; a depth buffer (pixel 0.05 mm by default) keeps the facet met first by each shot path.
- A facet receives the shots of its visible projected area: λ = Σ (shots per mm² of the plane) × (visible projected area / facet area) × a₀·f(γ), with cos γ = n·a and f = cos γ or cos²γ. Coverage τ = 1 − e^(−λ) (Poisson).
- Results: coverage of the peened face (compared with the flat-part model 1 − e^(−K·n), K = a₀·Ṅ·Σf/(V·δ)), of the reachable surface and of the whole surface; coverage and reachable share versus depth; map of the depth at which the shots land; share of the shots that pass through the structure.
- Not modelled: rebounds (in a lattice many shots bounce on the struts and reach other surfaces), shots stuck in the structure, the spread of the shot sizes, interactions between shots.

## Files

- `index.html`: the simulator (one file, WebGL view written without library).
- `index.html`: the whole simulator, with the default structure embedded (cubic lattice of cylindrical struts with 0.5 mm fillets, 50 × 32 × 50 mm, simplified by vertex clustering at 0.3 mm to 465 666 facets, gzip-compressed and base64-encoded). `lattice_mesh.gz.b64.txt` is the same data as a separate file (kept as a fallback; not required). Any STL file (binary or ASCII) can be loaded in the page; meshes above 500 000 facets are simplified in the browser in the same way.
- Every figure exports as PNG, the charts and every facet (position, normal, area, depth, λ, coverage) as CSV.

Version 1.0 (26 November 2026): first version.
Version 1.1 (26 November 2026): the 3D view no longer depends on WebGL alone (fallback contexts, software renderer when WebGL is missing or lost, recovery from display errors), gzip fallback for older browsers.

Code: MIT licence. Documentation: CC BY 4.0.
Version 1.2 (26 November 2026): the structure is embedded in index.html (no separate file to fetch, which failed in some browsers such as Firefox in the claude.ai viewer); a status message is shown on the 3D view while loading or after an error.
Version 1.3 (26 November 2026): coverage above 100 % (NF L 06-832) for the peened face (mean, min / max, colour map, curve versus rasters), with the base time t_b (98 % of the face dented) and full coverage at 1.25 t_b or t_b.
Version 1.4 (26 November 2026): option with or without rebounds (up to 1 or 2 rebounds): coefficient of restitution eₙ and tangential velocity kept eₜ, rays traced through the structure (uniform grid), dents scaled by the normal velocity at each new impact.
Version 1.5 (26 November 2026): xyz triad in the 3D view (X: 0° raster direction, Y: 90°, Z: normal of the peened face), also in the exported PNG.
Version 1.6 (26 November 2026): sections (cuts) normal to X, Y or Z at any position (z = 0 on the peened face), coloured like the 3D view, with an option to cut the 3D view; exports in PNG and CSV. Buttons pressed while the page recomputes now act after the computation.
Version 1.7 (26 November 2026): the section can show everything behind the cut in a normal (orthographic) view along the axis of the cut, coloured like the 3D view, with the cut material hatched.
Version 1.8 (27 November 2026): protected (masked) faces: any of the faces ±X, ±Y and −Z of the box around the part can be masked; the shots that would enter the structure through a masked face are stopped (shown in the 3D view and on the landing map, with the share of shots stopped).
Version 1.9 (30 November 2026): colour legend under the sections; hovering over a section gives the coverage of the surface cut, or of the surface behind the plane, at that point; the colour legend is drawn under the exported PNG images of the section and of the 3D view.
