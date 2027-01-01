# Contributing to `blood-vtracer`

Thanks for contributing to `blood-vtracer`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/config.blood` | Input validation and `Config` constructors (`default`, `binary`, `color`). |
| `src/quantize.blood` | Binary luminance thresholding and 256-bin histogram median-cut color quantization (strided for >65,536 opaque pixels). |
| `src/trace.blood` | 4-connected BFS region extraction, directed pixel-edge contour tracing, corner disambiguation, and collinear compression. |
| `src/geometry.blood` | Iterative Ramer-Douglas-Peucker simplification and Catmull-Rom cubic Bezier fitting. |
| `src/export.blood` | Standalone SVG (`fill-rule="evenodd"`) and AutoCAD R2000 ASCII DXF (`LWPOLYLINE`, `$INSUNITS = 4` mm) exporters. |
| `wasm/abi.blood` | `wasm32-unknown-unknown` `cdylib` exports (`alloc`, `dealloc`, `trace_rgba_to_svg`, `trace_rgba_to_dxf`). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, HashDoS-proof flat arrays; optional wasm_vtracer cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
