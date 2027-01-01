---
name: tratto
description: Pure-Blood raster-to-vector contour vectorizer (vtracer) supporting binary luminance thresholding, median-cut color quantization, 4-connected BFS region tracing, iterative RDP simplification, and Catmull-Rom cubic Bezier fitting with SVG and mm-scaled ASCII DXF exporters. Use when vectorizing RGBA8 images in Blood with caps: [] or integrating wasm_vtracer.
---

# tratto (`vtracer`)

Zero-capability (`caps: []`), zero-`unsafe`, HashDoS-proof raster-to-vector library for Blood.

## Install

```sh
blood pkg add github:tedin7/tratto@v0.1.0
```

Inspect live signatures with:

```sh
blood map --sig
```

## Core API (`namespace vtracer`)

```blood
let cfg = vtracer.Config {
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

| Helper | Purpose |
| --- | --- |
| `vtracer.Config.default()` | Default multi-color settings |
| `vtracer.Config.binary(threshold)` | Foreground luminance thresholding (`0..=255`) |
| `vtracer.Config.color(max_colors)` | Median-cut quantization (`1..=256` colors) |
| `vtracer.trace_rgba(w, h, rgba, cfg)?` | Returns raw `VectorImage` geometry |
| `vtracer.export_svg(img)?` | Standalone `<svg>` with `fill-rule="evenodd"` holes |
| `vtracer.export_dxf(img)?` | AutoCAD R2000 (`AC1015`) closed `LWPOLYLINE` DXF |
| `vtracer.simplify_closed_rdp(pts, eps)` | Iterative stack-safe RDP simplification |
| `vtracer.fit_cubic_loop(pts, corner_cos)` | Catmull-Rom cubic Bezier fitting (sharp corner >= 60°) |

## Limits

- `width`, `height`: `1..=4096`, total pixels `<= 16,777,216` (16 MP)
- `max_colors`: `1..=256`, `rgba.len() >= width * height * 4`
- `simplify_epsilon`: finite `>= 0.0`, `scale_mm_per_px`: finite `> 0.0`

## WebAssembly (`wasm_vtracer`)

Build with `blood build wasm_vtracer --target wasm32-unknown-unknown --emit cdylib -o dist/blood_vtracer.wasm`. Pass `threshold < 0` for median-cut color mode or `0..=255` for binary mode.

## Verify Changes

```sh
blood check --all-errors
blood test --release vtracer
blood lint
```
