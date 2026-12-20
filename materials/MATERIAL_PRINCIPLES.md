# Material Principles

## Target appearance

A clean, neutral, high-quality frosted surface:

- Softly diffused background detail
- Gentle light transmission
- Neutral or context-aware tint
- Fine, unobtrusive surface texture
- Natural boundaries
- Clear foreground content

The default direction is bright, restrained, and refined. Strongly colored opaque blur is not the target.

## Material controls

| Control | Intended role | Common failure |
| --- | --- | --- |
| Diffusion / blur | Soften backdrop detail | Excessive blur resembles flat fog |
| Tint | Give the surface a coherent tone | Too much tint hides the backdrop |
| Opacity | Balance content and background | High opacity removes the glass impression |
| Grain | Break up overly smooth gradients | Excess grain looks dirty or noisy |
| Contrast adaptation | Preserve readability | Aggressive adaptation causes color pumping |
| Edge light | Define the surface boundary | Bright rims look plastic |
| Refraction | Optional optical cue | Strong distortion distracts |

## Adaptive behavior

Adaptation should be gradual. Avoid sudden changes when the backdrop moves between bright and dark areas.

Possible inputs include local backdrop luminance and contrast. Clamp adaptation to a narrow, documented range and test text contrast.

## Texture guidance

- Prefer subtle, spatially coherent grain.
- Avoid independent random noise changing every frame.
- If animated texture is explored, measure shimmer.
- Do not use grain to conceal poor blur quality or banding.

## Motion guidance

- Touch feedback should begin immediately.
- Spring-like transitions may be used for selection indicators and surface movement.
- Animations should be interruptible and settle cleanly.
- Avoid continuous expensive rendering when the scene is static.

## Visual review checklist

- Does the background still read as a scene?
- Does the surface look frosted rather than merely translucent?
- Is tint neutral and controlled?
- Is grain almost invisible at normal viewing distance?
- Are edges visible without looking outlined?
- Is text readable on light and dark backdrops?
- Does the effect remain stable during scrolling?
