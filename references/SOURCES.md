# Upstream Sources and License Register

本文件整理值得研究的上游项目与平台文档。列出某个项目并不代表获得了复制其源代码的许可。正式使用代码或添加依赖之前，必须重新检查上游许可证和当前版本。

## Android Platform Documentation

| Source | 参考价值 | 说明 |
| --- | --- | --- |
| [RenderEffect](https://developer.android.com/reference/android/graphics/RenderEffect) | Android 平台渲染效果 | API 31+ |
| [RuntimeShader](https://developer.android.com/reference/android/graphics/RuntimeShader) | 运行时 Shader API | API 33+ |
| [AGSL guide](https://developer.android.com/develop/ui/views/graphics/agsl) | Shader 语言与使用方式 | 需核对平台限制 |

## Libraries and Research Projects

### compose-glass

- Repository: https://github.com/angelomarzocchi/compose-glass
- 已审阅许可证：Apache-2.0
- 参考价值：面向 Compose 的玻璃材质，包括透明、磨砂和哑光方向，以及 Shader 渲染与降级方案。
- 注意事项：项目 README 记录了较新的工具链和 SDK 基线。未核对具体依赖版本之前，不要假设它能直接适配旧项目。

### Haze

- Repository: https://github.com/chrisbanes/haze
- 参考价值：背景模糊概念与 Compose 集成方式。
- 注意事项：正式采用前，需要检查当前版本要求、支持的 Composable 和平台限制。

### Cloudy

- Repository: https://github.com/skydoves/Cloudy
- 参考价值：Android 模糊和背景相关实现思路。
- 注意事项：核对当前项目的 API 和同窗口背景处理行为，不要仅凭项目名称推断其能力。

### BlurView

- Repository: https://github.com/Dimezis/BlurView
- 已审阅许可证：Apache-2.0
- 参考价值：基于 View 的模糊架构与 Android 集成方式。
- 注意事项：View 层级、渲染表面和 API 支持都会带来限制，它并不适用于所有画面类型。

### Imla

- Repository: https://github.com/desugar-64/imla
- 已审阅许可证：MIT
- 参考价值：GPU 模糊、纹理处理、颗粒和渲染管线方面的实验思路。
- 注意事项：项目将自身描述为实验性、尚未达到正式产品使用状态。应将其作为研究资料，而不是直接作为生产依赖。

### Telegram GlassEngine

- Repository: https://github.com/DrKLO/Telegram
- 参考价值：研究大型 Android 应用代码库中的玻璃质感渲染与边缘效果。
- 许可证注意：Telegram 源代码采用 GPL-2.0。若要将其代码复制到采用不同许可证的项目中，必须先理解相关义务和兼容性。

## Review Policy

正式使用上游代码之前：

1. 打开准确的源文件，确认许可证确实适用于该文件。
2. 保留必要的版权声明和许可证文本。
3. 检查是否存在额外的资源或专利条款。
4. 记录采用的上游提交版本或 Release。
5. 如果许可证兼容性不明确，优先依据公开技术思路独立实现。

## Verification Status

这是一份初步研究登记表。项目状态、Release、许可证文件和兼容性都可能发生变化，正式采用时必须重新核验。本文不构成法律意见。


## Source-Level Case Study Index

| 项目 | 重点源码 | 本仓库对应研究 | 主要研究问题 |
|---|---|---|---|
| [Haze](https://github.com/chrisbanes/haze) | [README](https://github.com/chrisbanes/haze/blob/main/README.md)、[haze-blur](https://github.com/chrisbanes/haze/tree/main/haze-blur)、[haze-glass](https://github.com/chrisbanes/haze/tree/main/haze-glass) | [Project Case Studies](../docs/PROJECT_CASE_STUDIES.md#1-haze--compose-背景采集与材质化效果) | 背景 source、共享状态、Blur 与 Glass 分离 |
| [Cloudy](https://github.com/skydoves/Cloudy) | [README](https://github.com/skydoves/Cloudy/blob/main/README.md) | [Project Case Studies](../docs/PROJECT_CASE_STUDIES.md#2-cloudy--自模糊背景模糊渐进模糊) | Self blur、Backdrop blur、渐进模糊、状态与降级 |
| [BlurView](https://github.com/Dimezis/BlurView) | [PreDrawBlurController.java](https://github.com/Dimezis/BlurView/blob/master/library/src/main/java/eightbitlab/com/blurview/PreDrawBlurController.java)、[BlurView.java](https://github.com/Dimezis/BlurView/blob/master/library/src/main/java/eightbitlab/com/blurview/BlurView.java) | [Project Case Studies](../docs/PROJECT_CASE_STUDIES.md#3-blurview--android-view-层级的背景采集) | View 层级采集、缓冲区复用、Surface 限制 |
| [compose-glass](https://github.com/angelomarzocchi/compose-glass) | [Glass.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/Glass.kt)、[GlassShaders.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/GlassShaders.kt)、[PlainGlass.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/PlainGlass.kt) | [Project Case Studies](../docs/PROJECT_CASE_STUDIES.md#4-compose-glass--边缘折射灯光与交互式光学玻璃) | AGSL、折射、边缘光、灯光、降级 |
| [Imla](https://github.com/desugar-64/imla) | [README](https://github.com/desugar-64/imla/blob/main/README.md)、[BlurMatrixBenchmark.kt](https://github.com/desugar-64/imla/blob/main/benchmark/src/main/java/dev/serhiiyaremych/benchmark/BlurMatrixBenchmark.kt) | [Project Case Studies](../docs/PROJECT_CASE_STUDIES.md#5-imla--自建-gpu-背景管线与多层效果组合) | HardwareBuffer、GPU 复合管线、多层效果和基准测试 |

**注意：**源码路径用于定位研究对象；示例代码是本仓库为解释机制而编写的最小用法，不是上游完整实现的复制。
