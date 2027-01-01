# blood-vtracer

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-vtracer.svg)](https://bloodpkg.org/pkg/tedin7/blood-vtracer/)

[![CI](https://github.com/tedin7/blood-vtracer/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-vtracer/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure-Blood raster-to-vector contour vectorizer exporting clean standalone **SVG** and millimeter-scaled **ASCII DXF** (`LWPOLYLINE`).

- **Zero runtime capabilities (`caps: []`)**: no filesystem, network, clock, process, random, or FFI access in `vtracer`.
- **Zero `unsafe` code**: neither `src/` nor `wasm/` uses `std.Unsafe`.
- **HashDoS-proof**: flat pixel/component/edge arrays replace hash maps throughout the pipeline.
- **WebAssembly ABI**: sibling `wasm_vtracer` workspace member compiles to a standalone `wasm32-unknown-unknown` `cdylib`.

## Installation

```sh
blood pkg add github:tedin7/blood-vtracer@v0.1.0
```

## Pipeline

1. **Input validation (`config.blood`)** — rejects zero dimensions, `u64` overflow, oversized images (`> 4096` per axis or `> 16,777,216` pixels), short RGBA8 buffers, `max_colors` outside `1..=256`, and negative/non-finite `simplify_epsilon` or non-positive/non-finite `scale_mm_per_px`.
2. **Thresholding / quantization (`quantize.blood`)**:
   - **Binary threshold mode**: opaque pixels (`alpha >= 128`) with luminance `0.299*R + 0.587*G + 0.114*B < threshold` become foreground (`#000000`).
   - **Multi-color median-cut mode**: reduces opaque pixels (`alpha >= 128`) to at most `max_colors` using exact palette fast-path and 256-bin histogram median-cut splitting, ignoring transparent pixels (`alpha < 128`). Images with more than 65,536 opaque pixels are deterministically strided during palette construction and mapped at full resolution afterward.
3. **Region extraction & contour tracing (`trace.blood`)**:
   - 4-connected BFS extracts components and drops regions smaller than `min_area_px`.
   - Directed pixel-edge boundary tracing emits simple closed loops with interior on the right (in Y-down coordinates, outer contours wind clockwise with positive signed area; holes wind counter-clockwise with negative signed area).
   - Corner disambiguation turns left first (hugging the background/hole corner) so diagonal touching holes and holes touching the exterior stay separate simple loops without figure-8 crossings.
   - Consecutive collinear pixel edges are compressed directly into corner vertices before simplification.
4. **Simplification & curve fitting (`geometry.blood`)**:
   - Iterative stack-based Ramer-Douglas-Peucker simplification avoids recursion overflow on large contours.
   - Optional Catmull-Rom cubic Bezier fitting (`smooth_curves: true`) preserves sharp corners (bend angle >= 60°, cosine threshold `0.5`) as crisp `L` segments while fitting smooth tangent-clamped `C` curves elsewhere.
5. **Exporters (`export.blood`)**:
   - **SVG**: standalone `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 W H" width="W" height="H">` with compound `<path fill="#rrggbb" fill-rule="evenodd"/>` elements so holes cut cleanly out of their parent regions. Fixed-point decimal formatting avoids scientific notation (`1e-12`) and `-0`.
   - **DXF**: AutoCAD R2000 (`AC1015`) ASCII DXF with `HEADER` (`$INSUNITS = 4` millimeters), `TABLES` (`LAYER` `0` and `CONTOURS`), and closed `LWPOLYLINE` entities (`70 = 1`) scaled by `scale_mm_per_px` and Y-flipped (`(height - y) * scale_mm_per_px`). Curved segments are subdivided cleanly when `smooth_curves` is enabled.

## Limits

| Parameter | Constraint |
|---|---|
| `width`, `height` | `1..=4096` |
| `width * height` | `<= 16,777,216` (16 MP) |
| `rgba.len()` | `>= width * height * 4` |
| `max_colors` | `1..=256` |
| `simplify_epsilon` | finite, `>= 0.0` |
| `scale_mm_per_px` | finite, `> 0.0` |
| `min_area_px` | `>= 0` (pixels) |

## Blood API

Add the package via `package.blood` (after tagging/publishing, or as a workspace/path dependency):

```blood
let cfg: vtracer.Config = vtracer.Config {
    max_colors: 8,
    use_threshold: false,
    threshold: 128,
    simplify_epsilon: 0.75,
    smooth_curves: true,
    scale_mm_per_px: 0.2645833333,
    min_area_px: 4,
}
let svg: str = vtracer.trace_rgba_to_svg(width, height, rgba_slice, cfg)?
let dxf: str = vtracer.trace_rgba_to_dxf(width, height, rgba_slice, cfg)?
```

Convenience constructors: `vtracer.Config.default()`, `vtracer.Config.binary(threshold)`, and `vtracer.Config.color(max_colors)`.

## WebAssembly ABI (`wasm_vtracer`)

Build:

```sh
blood build wasm_vtracer --target wasm32-unknown-unknown --emit cdylib -o dist/blood_vtracer.wasm
```

Exports:

- `alloc(size: u32) -> u32` — allocates 16-byte-aligned scratch memory in linear memory (`0` on failure or zero size).
- `dealloc(ptr: u32, size: u32)` — frees memory returned by `alloc`.
- `trace_rgba_to_svg(rgba_ptr, rgba_len, width, height, max_colors, threshold, simplify_epsilon, smooth_curves, scale_mm_per_px, min_area_px, out_ptr, out_cap, out_len_ptr, out_len_count) -> i32`
- `trace_rgba_to_dxf(rgba_ptr, rgba_len, width, height, max_colors, threshold, simplify_epsilon, smooth_curves, scale_mm_per_px, min_area_px, out_ptr, out_cap, out_len_ptr, out_len_count) -> i32`

Pass `threshold < 0` for multi-color median-cut quantization or `0..=255` for binary luminance thresholding. Pass `out_len_count = 1` with `out_len_ptr` pointing to a 4-byte `u32` slot.

Return values:

- `0`: success (`*out_len_ptr` contains exact UTF-8 byte length written to `out_ptr`).
- `1`: output buffer too small (`*out_len_ptr` contains the required byte length so the caller can allocate and retry).
- Negative status codes (`-1`..`-9`): invalid dimensions, overflow, oversized image, short input buffer, invalid config, invalid threshold (`> 255`), or internal error.

Note: call `__wasm_call_ctors()` once after instantiation if the module exports it, and refresh typed-array views over `memory.buffer` whenever linear memory grows.

## Development & Tests

```sh
blood check --all-errors
blood test --release vtracer
blood lint
```

## License

MIT — see [LICENSE](LICENSE).

## Disclosures

- Independent community project, not part of Blood.
- Built with AI coding assistance and verified with Blood's typechecker, linter, release unit tests, and WebAssembly build/smoke checks.
