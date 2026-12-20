# Experiments

This directory is reserved for reproducible prototypes and evaluation results.

## Rules

- Keep each experiment small and independently testable.
- Record device model, Android version, SDK level, build toolchain, and source revision.
- Include before/after screenshots or recordings when available.
- Record visual quality and performance separately.
- State limitations and failed approaches; do not report untested assumptions as results.

## Suggested first experiments

1. Static frosted panel with a controlled backdrop.
2. Compare blur radius and surface tint independently.
3. Add low-amplitude stable grain and check for shimmer.
4. Test a luminance-aware tint adjustment.
5. Compare a native fallback with a shader-enhanced version.

## Result template

Create one Markdown file per experiment with goal, setup, implementation, parameters, visual observations, performance observations, compatibility, conclusion, and next step.
