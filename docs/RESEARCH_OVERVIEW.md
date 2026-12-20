# Research Overview

## 1. Research question

How can an Android interface create convincing frosted glass that remains readable, stable, responsive, and efficient across devices?

The project focuses on background diffusion, surface response, texture, edge behavior, and rendering cost.

## 2. Working model

Treat the result as a composition of independently tunable layers:

1. **Backdrop capture** — obtain the pixels allowed to appear behind the glass.
2. **Diffusion** — blur or otherwise soften those pixels.
3. **Surface response** — apply a restrained translucent tint and control contrast.
4. **Microtexture** — add subtle, stable grain only when it improves the appearance.
5. **Boundary treatment** — use restrained highlights or soft shading to define the surface.
6. **Content layer** — keep text, icons, and controls legible above the material.

These are conceptual layers, not a requirement for six GPU passes. Combine operations only when quality and performance remain acceptable.

## 3. Design principles

- Frosting should be visible through diffusion, not opacity alone.
- The backdrop should remain recognizable without competing with foreground content.
- Tint should not turn neutral glass into a strongly colored panel.
- Grain should not shimmer, crawl, or dominate the feature.
- Edge highlights should be subtle and consistent.
- Motion should be interruptible and should not delay touch feedback.
- A fallback should preserve hierarchy and readability if blur is unavailable.

## 4. Candidate implementation paths

### Native Android rendering

Investigate platform capabilities such as `RenderEffect` and `RuntimeShader`, with API-level checks. These APIs solve different parts of the problem.

### Jetpack Compose libraries

Study surface APIs, state handling, rendering architecture, and fallback strategy. Check exact version requirements before adding dependencies.

### View-based blur libraries

Useful for existing XML interfaces, but their capture model and compatibility constraints must be checked. Do not assume they blur every kind of surface.

### Custom GPU pipeline

A custom shader or texture pipeline may offer control over grain and surface response, but adds complexity, device variability, and performance risks.

## 5. Evaluation checklist

For every prototype, record device model, Android version, API level, rendering backend, backdrop type, blur settings, tint, grain, frame pacing, memory, thermal behavior, text contrast, and fallback behavior.

## 6. Current conclusions

- A large blur radius alone does not guarantee convincing frosted glass.
- Grain should be restrained and temporally stable.
- Window-level background blur is not a general-purpose child-view backdrop blur.
- Modern rendering APIs require version-aware implementation.
- Third-party libraries are references until license, maintenance, and compatibility are checked.

## 7. Evidence status

This document records design and architecture conclusions from source review. It is not a completed benchmark, device test, or production implementation.
