# Android Rendering Notes

This is an architecture note, not a device compatibility guarantee.

## Platform APIs

### RenderEffect

Android's `RenderEffect` can apply effects such as blur to rendered content. It is available from Android 12 / API 31.

Applying a blur to a view's own rendered content is not automatically the same as sampling arbitrary content behind that view. A true backdrop effect needs an appropriate capture or rendering architecture.

### RuntimeShader / AGSL

Android's `RuntimeShader` and Android Graphics Shading Language (AGSL) are available from Android 13 / API 33.

Potential uses include subtle grain, tint and luminance response, edge shading, and combining selected material operations. Shader availability does not solve input texture capture, coordinate spaces, invalidation, or GPU cost.

### Window background blur

Window-level background blur affects window composition under platform-defined conditions. It is not a universal way to blur arbitrary content behind any child view in the same window.

## Compatibility strategy

| Platform level | Research direction |
| --- | --- |
| API 33+ | Evaluate AGSL and platform rendering effects |
| API 31–32 | Evaluate RenderEffect-based options and non-AGSL alternatives |
| API 24–30 | Provide a simpler fallback, such as a translucent surface with tuned contrast and optional preprocessed blur |
| Any version | Preserve readable content and stable touch interaction |

This is a planning guide, not a claim that one implementation has been verified on every API level.

## Existing app integration

Identify whether the target screen uses XML Views, Jetpack Compose, a mixed hierarchy, SurfaceView, TextureView, camera preview, or other independently composed surfaces. These affect what can be captured and blurred. Do not assume a normal view blur pipeline can sample camera or video surfaces correctly.

## Performance rules

- Avoid repeatedly capturing or blurring the entire screen if only a small region needs the effect.
- Reuse intermediate buffers where safe.
- Limit invalidation to changes that affect the glass.
- Avoid large temporary bitmap allocations during scrolling.
- Measure frame pacing, not only average FPS.
- Test on the target device under sustained use.

## Before adding a dependency

1. Check license and attribution requirements.
2. Check maintenance and release history.
3. Compare Kotlin, AGP, Gradle, Compose, and SDK requirements.
4. Check minSdk and fallback behavior.
5. Build a minimal sample before integrating.
6. Record exact tested versions and results.

## Platform references

- RenderEffect: https://developer.android.com/reference/android/graphics/RenderEffect
- RuntimeShader: https://developer.android.com/reference/android/graphics/RuntimeShader
- AGSL guide: https://developer.android.com/develop/ui/views/graphics/agsl
