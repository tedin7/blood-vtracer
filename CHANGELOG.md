# Changelog

All notable changes to `tratto` are documented in this file.

## [Unreleased]

- Added GitHub Pages Bezier Atelier site (`index.html`), looping demo video (`site/demo.mp4`), social/banner graphics, and agent skill (`skills/tratto/SKILL.md`).
- Added `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.0]

- Pure-Blood raster-to-vector contour vectorizer (`vtracer`) with binary threshold and median-cut color quantization.
- 4-connected BFS region extraction, directed pixel-edge tracing with hole disambiguation, iterative RDP simplification, and Catmull-Rom cubic Bezier fitting.
- Standalone SVG (`fill-rule="evenodd"`) and millimeter-scaled AutoCAD R2000 ASCII DXF (`LWPOLYLINE`) exporters.
- Standalone `wasm_vtracer` WebAssembly `cdylib` ABI under `wasm/`.
