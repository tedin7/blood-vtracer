# Roadmap — `blood-vtracer`

> Pure-Blood raster-to-vector contour vectorizer exporting standalone SVG and millimeter-scaled ASCII DXF (plus WebAssembly cdylib).

## What It Does Today

- Pure-Blood pipeline from RGBA8 pixels to SVG and DXF with zero HashMaps (HashDoS-proof flat arrays).
- Proper hole cutting (`fill-rule="evenodd"`) and sharp-corner preservation (bend angle `>= 60°`).
- Bounded dimensions (`1..=4096` per axis, `<= 16 MP`), strict float/config validation, and standalone WASM `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, HashDoS-proof flat arrays; optional wasm_vtracer cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/config.blood` | Input validation and `Config` constructors (`default`, `binary`, `color`). |
| `src/quantize.blood` | Binary luminance thresholding and 256-bin histogram median-cut color quantization (strided for >65,536 opaque pixels). |
| `src/trace.blood` | 4-connected BFS region extraction, directed pixel-edge contour tracing, corner disambiguation, and collinear compression. |
| `src/geometry.blood` | Iterative Ramer-Douglas-Peucker simplification and Catmull-Rom cubic Bezier fitting. |
| `src/export.blood` | Standalone SVG (`fill-rule="evenodd"`) and AutoCAD R2000 ASCII DXF (`LWPOLYLINE`, `$INSUNITS = 4` mm) exporters. |
| `wasm/abi.blood` | `wasm32-unknown-unknown` `cdylib` exports (`alloc`, `dealloc`, `trace_rgba_to_svg`, `trace_rgba_to_dxf`). |

## How We're Expanding It

### Layered / Stacked Output Modes

- Add optional stacked vs cutout path layering for multi-color SVG exports (reduces hairline seams between adjacent shapes in some renderers).

### CLI & Format Helpers

- Optional example converting PNG/BMP via `pkg/image` to SVG/DXF while keeping core `vtracer` dependency-free (`caps: []`).

### Curve Fidelity & Diagnostics

- Add configurable corner angle threshold and SVG precision digits in `Config`, plus benchmark fixtures comparing node count vs IoU.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-vtracer/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-vtracer/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
