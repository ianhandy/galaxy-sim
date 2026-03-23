# Galaxy Simulator

Interactive WebGL 2 spiral galaxy simulator with density wave theory, Keplerian orbital mechanics, and real-time bloom post-processing.

## Features

- **WebGL 2** point sprite rendering with additive blending
- **Keplerian rotation** — inner stars orbit faster than outer stars
- **8 presets**: Milky Way, Andromeda, Whirlpool, Barred Spiral, Elliptical, Ring Galaxy, Dwarf Irregular, Galaxy Collision
- **5 color palettes**: FunForrest, Cosmic, Ember, Ocean, Violet
- **Bloom post-processing** with Gaussian blur
- **Background starfield** with twinkling
- **Nebula clouds** along spiral arms
- **Interactive camera**: drag to orbit, scroll to zoom, pinch on mobile
- **Random galaxy generator**
- **PNG export**
- **Keyboard shortcuts**: 1-8 presets, Space pause, R random, P panel, E export, ? help
- **Touch support** with pinch-to-zoom

## Controls

| Input | Action |
|-------|--------|
| Drag | Rotate view |
| Scroll / Pinch | Zoom |
| Space | Pause / resume |
| 1-8 | Switch presets |
| R | Random galaxy |
| P | Toggle panel |
| E | Export PNG |
| ? | Help overlay |

## Tech

Single HTML file. WebGL 2, GLSL vertex/fragment shaders. No dependencies.

Galaxy structure computed on CPU (logarithmic spiral arms, Gaussian spread, core bulge). Keplerian rotation computed in vertex shader from polar coordinates — no per-frame CPU buffer updates. Bloom via two-pass Gaussian blur on half-res FBOs with composite pass.

## License

MIT
