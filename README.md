# Adaptive Frosted Glass

Research and experiments for adaptive frosted-glass materials, Android rendering, shaders, and high-quality glass UI.

> **Project status:** Research foundation. This repository documents design goals, technical options, compatibility constraints, and upstream references. It does not yet claim to contain a production-ready glass renderer.

## Vision

Build a refined, performant, Android-friendly frosted-glass material system that responds naturally to its visual environment.

The primary target is **adaptive frosted glass**, not exaggerated liquid-glass distortion.

### Design priorities

1. **Authentic diffusion** — soften and diffuse the background rather than merely placing a translucent layer over it.
2. **Environmental adaptation** — adjust tint, contrast, and edge treatment according to the backdrop while keeping content readable.
3. **Fine, stable texture** — use subtle grain only where it improves the material; avoid crawling noise.
4. **Natural edges and highlights** — restrained edge light, without heavy outlines or artificial glow.
5. **Performance and compatibility** — provide sensible Android-version fallbacks and avoid unnecessary full-screen rendering.
6. **Clear interaction** — motion should feel responsive and spring-like without distracting from the material.

## Repository structure

| Directory | Purpose |
| --- | --- |
| `docs/` | Research summaries and design principles |
| `materials/` | Material definitions and visual targets |
| `android/` | Android rendering and compatibility notes |
| `shaders/` | Shader concepts and implementation notes |
| `experiments/` | Future prototypes and evaluation records |
| `references/` | Upstream projects, licenses, and source links |

## Current technical direction

- Treat backdrop blur, surface tint, grain, contrast adaptation, and edge treatment as separate controllable layers.
- Evaluate native Android rendering APIs before adopting a third-party dependency.
- Keep API-specific effects behind capability checks and provide graceful fallbacks.
- Prototype and measure before describing any effect as production-ready.

Start with [Research overview](docs/RESEARCH_OVERVIEW.md), [Material principles](materials/MATERIAL_PRINCIPLES.md), and [Android rendering notes](android/ANDROID_RENDERING.md).

## Important scope note

Referenced libraries remain the work of their respective authors and retain their own licenses. See [References and license notes](references/SOURCES.md).

No project-wide open-source license has been selected yet. Until one is added, do not assume that this repository's original contents are licensed for unrestricted reuse.

## Roadmap

- [x] Establish design goals and research structure
- [x] Record initial Android rendering constraints
- [x] Record upstream references and license cautions
- [ ] Build a minimal static frosted-surface prototype
- [ ] Compare blur, tint, grain, and edge treatments independently
- [ ] Measure frame time, memory use, and thermal impact
- [ ] Add Android-version fallbacks and accessibility checks
- [ ] Publish reproducible demos and test results

## Status

Research documentation is being organized. No device compatibility or performance benchmark is claimed until a reproducible test has been run.
