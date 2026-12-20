# Shader Research Notes

## Purpose

Explore shader-based controls for frosted surfaces without assuming every effect belongs in a shader.

## Candidate operations

### Luminance-aware tint

Estimate backdrop brightness and make small, bounded adjustments to surface tint or foreground contrast.

- Avoid abrupt thresholds.
- Clamp adaptation to a narrow range.
- Test mixed bright and dark content.
- Verify text contrast.

### Fine grain

A subtle noise term may reduce overly smooth gradients or quantization.

- Keep amplitude low.
- Prefer stable or temporally coherent noise.
- Avoid visible crawling during animation.
- Evaluate at native display resolution.

### Edge response

A soft boundary response can help the material read as a surface. Use a clear geometric mask or boundary, not arbitrary bright outlines.

### Refraction

Refraction is optional. The base material must look convincing without it. Strong displacement or RGB channel separation is outside the default direction.

## Pipeline questions

- Where does the backdrop texture come from?
- Is it captured every frame or updated only when needed?
- What is the coordinate system?
- How are clipping and rounded corners handled?
- Can operations be combined without reducing quality?
- What happens when the shader is unsupported?
- What is the measured GPU cost on target devices?

## AGSL constraints

AGSL is available on Android 13 / API 33 and later. Keep shader code behind API checks and provide a non-AGSL fallback.

A shader cannot access arbitrary window contents by itself. The application must supply the appropriate input data through a supported rendering path.

## Experiment record template

Record experiment ID and date, device/API level, shader revision, input scene, parameters, screenshots, frame pacing, memory observations, visual defects, and the decision to keep, revise, or discard.

No shader implementation is validated until it has been built and tested on a real target.
