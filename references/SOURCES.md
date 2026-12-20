# 研究来源与版本索引

> 本文件是研究导航，不是项目宣传或许可证清单。每个来源的技术价值、代码路径和取舍见 references/REFERENCE_DEEP_DIVE.md。许可证只在准备复用代码时再次核对。

## 一、早期核心参考（2026-12-19 已讨论）

### 1. Haze 2.2.0

- 仓库：https://github.com/chrisbanes/haze
- 固定版本：2.2.0
- tag commit：d90493dd38a39d32af1fc7e74c50b23cd36e5cbd
- README：https://github.com/chrisbanes/haze/blob/2.2.0/README.md
- 架构文档：https://chrisbanes.github.io/haze/2.2.0/architecture/
- Glass 文档：https://chrisbanes.github.io/haze/2.2.0/effects/glass/
- Blur 源码：https://github.com/chrisbanes/haze/blob/2.2.0/haze-blur/src/commonMain/kotlin/dev/chrisbanes/haze/blur/HazeBlur.kt
- GlassStyle 源码：https://github.com/chrisbanes/haze/blob/2.2.0/haze-glass/src/commonMain/kotlin/dev/chrisbanes/haze/glass/GlassStyle.kt
- 研究作用：明确 source 与 effect 输入、Blur 和 Glass 分离、Tint/形状/交互参数、性能策略。
- 版本提醒：2.3.0 于 2026-12-16 发布；是否升级必须先核对目标工程工具链。

### 2. Backdrop 2.0.2 / AndroidLiquidGlass

- 仓库：https://github.com/Kyant0/AndroidLiquidGlass
- 发布版本：https://github.com/Kyant0/AndroidLiquidGlass/releases/tag/2.0.2
- 固定源码 commit：28df770f7a7b4e5aec58b3a27e4e242c72739625
- 文档站：https://kyant.gitbook.io/backdrop
- README：https://github.com/Kyant0/AndroidLiquidGlass/blob/2.0.2/README.md
- Adaptive Luminance：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/AdaptiveLuminanceGlassContent.kt
- Progressive Blur：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/ProgressiveBlurContent.kt
- Glass Playground：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/GlassPlaygroundContent.kt
- 研究作用：5×5 背景亮度采样、亮度驱动的材质参数、drawBackdrop、Blur、ColorMatrix、SDF Lens、渐进模糊。
- 注意：这是偏 Liquid Glass 的参考，不能把其折射作为我们的默认磨砂风格。

### 3. Telegram Android

- 仓库：https://github.com/TelegramMessenger/Telegram-Android
- 历史研究 commit：https://github.com/TelegramMessenger/Telegram-Android/commit/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7
- 对应日期：2026-12-08
- 更新说明：13.4.6 (7421)
- GlassEngine：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/GlassEngine.java
- GlassCaptureSourceCanvas：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/GlassCaptureSourceCanvas.java
- GlassSourceRenderNode：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/source/GlassSourceRenderNode.java
- GlassRimRenderer：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/ui/Components/blur3/drawable/GlassRimRenderer.java
- AGSL Shader：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/res/raw/liquid_glass_shader.agsl
- 研究作用：产品级捕获管理、玻璃区域合并、滚动/内容失效、不同背景 source、下采样、边缘 mask 缓存。
- 注意：它是大型产品内部实现，不是独立可直接接入的库。

### 4. liquid-glass-react

- 仓库：https://github.com/rdev/liquid-glass-react
- README：https://github.com/rdev/liquid-glass-react/blob/master/README.md
- 核心源码：https://github.com/rdev/liquid-glass-react/blob/master/src/index.tsx
- Demo：https://liquid-glass.maxrovensky.com
- 研究作用：SVG displacement map、边缘位移、RGB 色差、中心/边缘分区、鼠标和按压交互弹性。
- 注意：仅作 Web 视觉机制参考，不能把 SVG/CSS 代码直接搬进 Android。

## 二、平台资料

- RenderEffect：https://developer.android.com/reference/android/graphics/RenderEffect
- RuntimeShader：https://developer.android.com/reference/android/graphics/RuntimeShader
- AGSL：https://developer.android.com/develop/ui/views/graphics/agsl
- CSS backdrop-filter：https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter

## 三、后来候选（尚未完成源码审查）

以下项目是在后续整理时才加入候选表，不能与 12 月 19 日的早期核心参考混淆：

- Cloudy：https://github.com/skydoves/Cloudy
- BlurView：https://github.com/Dimezis/BlurView
- compose-glass：https://github.com/angelomarzocchi/compose-glass
- Imla：https://github.com/desugar-64/imla

在逐项核对版本、真实源码、视觉效果、依赖边界和限制之前，不把它们写成已研究完成或建议采用的项目。

## 四、证据说明

- 已读取源码：Haze 2.2.0 的 README、HazeBlur.kt、GlassStyle.kt；Backdrop 2.0.2 的 README、AdaptiveLuminanceGlassContent.kt、ProgressiveBlurContent.kt、GlassPlaygroundContent.kt、DrawBackdropModifier.kt、Blur.kt、ColorFilter.kt、Lens.kt、Shaders.kt；Telegram 的 GlassEngine.java、GlassCaptureSourceCanvas.java、GlassRimRenderer.java、liquid_glass_shader.agsl；liquid-glass-react 的 README 和 src/index.tsx。
- 已读取文档/发布信息：Haze 2.2.0 架构/Glass 文档、Haze 2.3.0 changelog、Backdrop 2.0.2 release。
- 尚未完成：把这些项目集成到我们的应用、在目标设备编译运行、完成帧时间/内存/温度基准。
- 代码解释中的原创简化示例不是上游原码；除非明确注明，不应视为可直接编译的完整实现。
