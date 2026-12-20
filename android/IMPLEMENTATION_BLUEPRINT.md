# Android Implementation Blueprint

[简体中文](IMPLEMENTATION_BLUEPRINT.md) | [English](../README.en.md)

## 1. Purpose

本文把研究报告转换为可执行的 Android 原型路线。重点是先建立可观察、可切换、可测量的最小实现，而不是一次性写出复杂渲染器。

**Status: Proposed。** 代码为参考片段，尚未在本仓库编译。实现前必须确认 Kotlin、AGP、compileSdk、minSdk、UI 框架和设备版本。

## 2. Required Project Facts

| Field | Required value |
| --- | --- |
| UI framework | XML Views / Jetpack Compose / Hybrid |
| minSdk / compileSdk | 工程真实配置 |
| Kotlin / AGP | 工程真实版本 |
| Window type | Activity / Dialog / other |
| Background source | View / SurfaceView / TextureView / Camera / Video |
| Target device | 完整型号与 Android API |
| Glass shape | 矩形 / 圆角卡片 / 任意轮廓 |
| Update rate | 静态 / 低频变化 / 高频动态 |

缺少这些信息时，不应声称某条实现路线一定适用。

## 3. Proposed Module Layout

```text
app/
  src/main/
    java/<package>/
      glass/
        GlassCapabilities.kt
        GlassConfig.kt
        GlassRenderer.kt
        GlassFallback.kt
        BackdropProvider.kt
```

- GlassCapabilities：系统版本和能力判断。
- GlassConfig：集中管理视觉参数。
- BackdropProvider：定义背景来源，不负责决定材质外观。
- GlassRenderer：将可用输入转换成玻璃表面。
- GlassFallback：无模糊能力时提供可读性优先的替代表面。

## 4. Capability Check

```kotlin
object GlassCapabilities {
    val supportsRenderEffect: Boolean
        get() = Build.VERSION.SDK_INT >= Build.VERSION_CODES.S

    val supportsRuntimeShader: Boolean
        get() = Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU
}
```

### Explanation

- RenderEffect 与 RuntimeShader 的 API 检查分开。
- 能力检查只说明 API 是否存在，不代表厂商设备一定支持期望的窗口效果。
- 窗口模糊还需要检查窗口条件与设备实际表现。
- API 版本判断不能替代实体设备测试。

## 5. Configuration Model

```kotlin
data class GlassConfig(
    val tintAlpha: Float = 0.12f,
    val blurRadiusPx: Float = 18f,
    val grainStrength: Float = 0.0f,
    val edgeHighlight: Float = 0.08f,
    val cornerRadiusPx: Float = 24f
) {
    init {
        require(tintAlpha in 0f..1f)
        require(blurRadiusPx >= 0f)
        require(grainStrength in 0f..1f)
        require(edgeHighlight in 0f..1f)
        require(cornerRadiusPx >= 0f)
    }
}
```

### Explanation

- 参数集中管理，避免不同 View 和 Shader 使用互相矛盾的常量。
- grainStrength 默认 0，先验证无颗粒的基础材质。
- 参数校验避免非法透明度或负半径。
- 示例默认值只是原型起点，不是视觉实验得出的最佳参数。

## 6. View Content Blur: A Narrow Example

```kotlin
@RequiresApi(31)
fun applyOwnContentBlur(view: View, radiusPx: Float) {
    require(radiusPx >= 0f)
    view.setRenderEffect(
        RenderEffect.createBlurEffect(
            radiusPx,
            radiusPx,
            Shader.TileMode.CLAMP
        )
    )
}

@RequiresApi(31)
fun clearOwnContentBlur(view: View) {
    view.setRenderEffect(null)
}
```

### What it does

它用于确认 RenderEffect 的使用方式，并建立一个可开关的实验对象。

### What it does not do

它不会自动取得 View 后方的兄弟 View 或整个窗口画面。不要将函数命名为 applyBackdropBlur，也不要把它当作最终磨砂玻璃实现。

## 7. Backdrop Provider Contract

```kotlin
interface BackdropProvider {
    /**
     * Provides a current backdrop input owned by the application.
     * Document lifecycle, dimensions, color space, update cadence,
     * and whether the content is complete.
     */
    fun currentFrame(): BackdropFrame?
}

data class BackdropFrame(
    val width: Int,
    val height: Int,
    val timestampNanos: Long
)
```

这是接口设计草案，不包含像素缓冲区，因此还不能直接用于渲染。正式实现需要明确纹理或图像资源的所有权、同步、释放时机和线程规则。

## 8. Fallback Strategy

当无法获得真实背景输入时，优先保证界面层次和可读性：

1. 使用低饱和度表面色。
2. 通过透明度和轻微阴影区分层级。
3. 保持文字与图标对比度。
4. 不模拟不存在的背景细节。
5. 在调试页面显示当前渲染路径，便于识别降级状态。

## 9. Implementation Sequence

| Stage | Deliverable | Exit criteria |
| --- | --- | --- |
| A | 静态表面 | 圆角、色调、内容层正常 |
| B | 能力检测 | API 分支可观察且无崩溃 |
| C | 背景输入验证 | 能说明输入来源和更新时间 |
| D | 漫射路线 | 与无模糊基线截图对比 |
| E | 自适应表面 | 背景变化时不明显闪烁 |
| F | 微观纹理 | 可开关、空间稳定、无明显噪点 |
| G | 边界处理 | 浅色与深色背景都自然 |
| H | 性能与兼容性 | 按测试协议记录真实数据 |

## 10. Common Implementation Errors

- 将 View 自身内容模糊误认为背景模糊。
- 每帧创建大量临时 Bitmap，造成 GC 压力。
- 对全屏做高成本处理，却只显示一个小玻璃区域。
- 不处理 SurfaceView 或相机预览的独立 Surface。
- 在 Shader 中使用逐帧随机噪声，造成颗粒闪烁。
- 只在单一背景上调参。
- 把模拟器结果当作所有实体设备的性能结论。
- 忘记恢复 RenderEffect 或释放纹理资源。

## 11. Required Build Record

每次提交原型时附上 Git commit、Android Studio/Gradle/Kotlin 版本、设备型号与 API、构建命令和结果、截图或录屏、崩溃与性能记录，以及证据状态标签。
