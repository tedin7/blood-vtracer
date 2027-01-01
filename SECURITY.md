# Security Policy

`tratto` (`vtracer`) is a pure-Blood, zero-capability (`caps: []`), zero-`unsafe` raster-to-vector contour vectorizer.

## Scope & Guarantees

- **Resource bounds:** `validate_input` rejects zero dimensions, `u64` overflow, images larger than `4096` px per axis or `16,777,216` total pixels, short RGBA8 buffers, `max_colors` outside `1..=256`, and non-finite/negative `simplify_epsilon` or non-positive/non-finite `scale_mm_per_px`.
- **HashDoS-proof:** Uses flat pixel/component/edge arrays instead of hash maps.
- **Stack-safe simplification:** Uses iterative stack-based Ramer-Douglas-Peucker simplification to prevent recursion overflow on large contours.
- **Zero capabilities:** No filesystem, network, clock, process, random, or FFI access in `src/`.

## Reporting a Vulnerability

Please report security issues privately via GitHub Security Advisories at:
https://github.com/tedin7/tratto/security/advisories/new
