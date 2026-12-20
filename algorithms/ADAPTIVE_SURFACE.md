# Adaptive Surface Response

[简体中文](ADAPTIVE_SURFACE.md) | [English](../README.en.md)

## 1. Objective

自适应表面不是简单地根据单个像素决定玻璃变白或变黑。它需要从玻璃区域背景中提取稳定信息，再控制表面色调、透明度和内容对比度。

## 2. Input Statistics

可研究的背景特征：
- 平均亮度；
- 亮度分位数；
- 局部明暗范围；
- 饱和度；
- 高对比边缘密度；
- 背景变化速度。

只用平均亮度可能遗漏局部高亮区域。只采样中心像素则可能被单个图标或高亮点误导。

## 3. Sampling Region

建议以玻璃区域为参考，但避免采集玻璃自身最终合成结果。可将采样区域分为中心、边缘和整体统计，并比较：
- 全区域平均；
- 多点采样；
- 网格采样；
- 低分辨率缩略图统计。

采样越多不一定越好，必须测量成本并检查是否能代表实际视觉。

## 4. Temporal Smoothing

背景亮度会因动画、视频和滚动快速变化。若每帧直接更新表面参数，界面可能闪动。可研究一阶指数平滑：

~~~text
smoothed = previous + alpha * (target - previous)
~~~

其中 alpha 越大，响应越快；越小，变化越平缓。实际 alpha 应由目标刷新率、场景动态和可接受延迟共同决定。上式是设计模型，不是已验证的最佳参数。

还应考虑：
- 参数变化上下限；
- 明暗变化的不同响应速度；
- 快速切换页面时重置状态；
- 低频更新与动态内容的权衡。

## 5. Surface Mapping

将背景统计映射到 tint alpha、tint color、foreground contrast compensation 和 optional edge response。映射应连续、可解释且有边界。不要用大量难以理解的 if/else 规则拼出偶然好看的效果。

## 6. Readability Priority

自适应目标不是让玻璃永远看起来一致，而是在材质风格与内容可读性之间保持稳定。文字、图标和控件的对比度必须单独验证。若表面自适应仍无法保证内容可读，应让内容区域使用独立的稳定底色。

## 7. Pseudocode

~~~kotlin
data class SurfaceState(
    val tintAlpha: Float,
    val contrastBoost: Float
)

fun updateSurface(
    previous: SurfaceState,
    measuredLuminance: Float,
    smoothing: Float
): SurfaceState {
    val targetAlpha = mapLuminanceToTint(measuredLuminance)
    val alpha = smoothing.coerceIn(0f, 1f)
    return SurfaceState(
        tintAlpha = previous.tintAlpha +
            alpha * (targetAlpha - previous.tintAlpha),
        contrastBoost = calculateContrastCompensation(measuredLuminance)
    )
}
~~~

mapLuminanceToTint 和 calculateContrastCompensation 是待设计函数，不能在没有定义输入范围和可读性目标时直接填入任意公式。

## 8. Experiment Plan

- 静态浅色背景；
- 静态深色背景；
- 明暗分区背景；
- 高饱和动态背景；
- 慢速渐变；
- 快速切换背景；
- 长时间滚动页面。

记录表面参数变化曲线、响应延迟、文字对比度和帧时间。

## 9. Failure Modes

- 平均亮度受单个高亮区域影响；
- 参数变化造成闪烁；
- 平滑太强导致背景变化后长时间不适配；
- 色调映射造成灰雾或偏色；
- 内容对比度补偿引入不自然色块；
- 采样与显示不同步。

## 10. Current Status

本文件定义设计空间与验证方法。尚无已验证的映射曲线、平滑常数或设备实测结论。
