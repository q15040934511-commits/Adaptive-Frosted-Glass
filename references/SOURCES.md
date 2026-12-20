# Upstream Sources and License Register

This file lists projects and platform documentation worth studying. It is not permission to copy their source code. Re-check the upstream license and current version before using code or adding a dependency.

## Android platform documentation

| Source | Why it matters | Notes |
| --- | --- | --- |
| [RenderEffect](https://developer.android.com/reference/android/graphics/RenderEffect) | Platform rendering effects | API 31+ |
| [RuntimeShader](https://developer.android.com/reference/android/graphics/RuntimeShader) | Runtime shader API | API 33+ |
| [AGSL guide](https://developer.android.com/develop/ui/views/graphics/agsl) | Shader language and usage | Check platform constraints |

## Libraries and research projects

### compose-glass

- Repository: https://github.com/angelomarzocchi/compose-glass
- Reviewed license: Apache-2.0
- Relevance: Compose-oriented glass materials, including clear, frosted, and matte directions, shader-based rendering, and fallback considerations.
- Caution: Its README documents a modern toolchain and SDK baseline. Do not assume it fits an older project without checking exact dependency versions.

### Haze

- Repository: https://github.com/chrisbanes/haze
- Relevance: Backdrop blur concepts and Compose integration.
- Caution: Review current version requirements, supported composables, and platform limitations before adoption.

### Cloudy

- Repository: https://github.com/skydoves/Cloudy
- Relevance: Android blur and backdrop-related implementation patterns.
- Caution: Verify the current project's API and same-window backdrop behavior; do not infer capabilities from its name.

### BlurView

- Repository: https://github.com/Dimezis/BlurView
- Reviewed license: Apache-2.0
- Relevance: View-based blur architecture and Android integration.
- Caution: View hierarchy, rendering surfaces, and API support impose constraints. It is not universal for every surface type.

### Imla

- Repository: https://github.com/desugar-64/imla
- Reviewed license: MIT
- Relevance: Experimental ideas around GPU blur, texture handling, grain, and rendering pipelines.
- Caution: The project describes itself as experimental / not production-ready. Treat it as research material, not a production dependency.

### Telegram GlassEngine

- Repository: https://github.com/DrKLO/Telegram
- Relevance: Research into glass-like rendering and edge effects in a large Android application codebase.
- License caution: Telegram's source is GPL-2.0. Do not copy code into a differently licensed project without understanding the obligations and compatibility.

## Review policy

Before using upstream code:
1. Open the exact source file and confirm the license applies.
2. Preserve required copyright and license notices.
3. Check for additional asset or patent terms.
4. Record the upstream commit or release used.
5. Prefer independent implementations based on documented concepts when license compatibility is unclear.

## Verification status

This is an initial research register. Project state, releases, license files, and compatibility can change. Re-verify at adoption time. These notes are not legal advice.
