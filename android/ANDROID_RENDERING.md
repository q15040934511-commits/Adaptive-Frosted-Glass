# Android Rendering Notes

本文用于记录 Android 渲染架构研究，不构成设备兼容性保证。

## Platform APIs

### RenderEffect

Android 的 `RenderEffect` 可以对已渲染内容应用模糊等效果，适用版本为 Android 12 / API 31 及以上。

对 View 自身已经渲染的内容应用模糊，并不自动等同于采样该 View 后方的任意画面。真正的背景模糊需要合适的画面采集或渲染架构。

### RuntimeShader / AGSL

Android 的 `RuntimeShader` 和 Android Graphics Shading Language（AGSL）适用于 Android 13 / API 33 及以上。

可研究的用途包括细微颗粒、色调与亮度响应、边缘阴影，以及组合部分材质处理步骤。但 Shader API 本身并不能解决输入纹理采集、坐标空间、刷新时机和 GPU 成本问题。

### Window Background Blur

窗口级背景模糊作用于系统定义条件下的窗口合成效果。它不是一种能够通用于同一窗口中任意子 View 的背景模糊方式。

## Compatibility Strategy

| 系统版本 | 研究方向 |
| --- | --- |
| API 33+ | 评估 AGSL 与平台渲染效果 |
| API 31–32 | 评估基于 RenderEffect 的方案及非 AGSL 替代方式 |
| API 24–30 | 提供更简单的降级方案，例如调整透明表面、对比度，或使用预处理模糊 |
| 所有版本 | 保证内容可读和触控交互稳定 |

这是一份开发规划，并不表示某一种实现已经在所有 API 版本上完成验证。

## Existing App Integration

开始集成前，需要确认目标页面使用的是 XML Views、Jetpack Compose、混合视图层级、SurfaceView、TextureView、相机预览，还是其他独立合成的画面。这些因素会影响画面能否被正确采集和模糊。

不要默认普通 View 模糊管线能够正确采样相机或视频画面。

## Performance Rules

- 如果只需要模糊局部区域，就不要反复采集或模糊整个屏幕。
- 在安全的前提下复用中间缓冲区。
- 只在玻璃效果确实需要更新时触发重绘。
- 滚动过程中避免大量临时 Bitmap 分配。
- 不要只看平均 FPS，还要测量帧时间是否稳定。
- 必须在目标设备上进行持续运行测试。

## Before Adding a Dependency

1. 检查许可证和署名要求。
2. 检查项目维护情况与发布记录。
3. 对比 Kotlin、AGP、Gradle、Compose 和 SDK 要求。
4. 检查 minSdk 与降级行为。
5. 先构建最小示例，再考虑集成。
6. 记录准确的测试版本和结果。

## Platform References

- RenderEffect: https://developer.android.com/reference/android/graphics/RenderEffect
- RuntimeShader: https://developer.android.com/reference/android/graphics/RuntimeShader
- AGSL guide: https://developer.android.com/develop/ui/views/graphics/agsl
