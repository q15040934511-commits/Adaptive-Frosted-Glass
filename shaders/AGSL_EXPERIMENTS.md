# AGSL Shader Experiments

[简体中文](AGSL_EXPERIMENTS.md) | [English](../README.en.md)

## 1. Research Objective

研究 AGSL / RuntimeShader 是否适合承担玻璃表面的局部颜色响应、细颗粒和边缘变化。Shader 处理传入的图像或纹理，不会自动捕获屏幕上任意 View 的背景。

**Status: Proposed / Source-reviewed。** 以下代码是研究样例，尚未在本仓库构建。

## 2. Platform Boundary

RuntimeShader 从 Android 13 / API 33 开始提供。低于该版本时必须走其他渲染路径或降级。Shader 可执行不代表背景纹理已经准备好；输入资源、坐标映射、尺寸和生命周期仍由应用负责。

## 3. First Shader: Surface Tint

```agsl
uniform shader backdrop;
uniform float2 resolution;
uniform float4 tintColor;
uniform float tintStrength;

half4 main(float2 coord) {
    half4 base = backdrop.eval(coord);
    half3 tinted = mix(base.rgb, tintColor.rgb, tintStrength);
    return half4(tinted, base.a);
}
```

### Code Analysis

- backdrop 是外部传入的 Shader 输入，不是系统自动生成的背景截图。
- resolution 可作为后续归一化坐标扩展接口；当前最小样例不需要它，因此正式编译版本应删除未使用 uniform。
- tintColor 是表面基准颜色。
- tintStrength 控制染色程度，正式实现应限制在合理区间。
- mix 在输入颜色与表面颜色之间插值。

### Expected Benefit

表面色调可以独立于背景采集和模糊过程调节，方便做 A/B 对照。

### Known Limitation

该样例没有实现模糊、颗粒、边缘光或亮度自适应。它只展示表面颜色混合的基本关系。

## 4. Second Shader: Stable Spatial Grain

```agsl
uniform shader source;
uniform float grainAmount;
uniform float grainScale;

float hash21(float2 p) {
    p = fract(p * float2(123.34, 456.21));
    p += dot(p, p + 45.32);
    return fract(p.x * p.y);
}

half4 main(float2 coord) {
    half4 color = source.eval(coord);
    float2 cell = floor(coord / max(grainScale, 1.0));
    float noise = hash21(cell) - 0.5;
    float adjustment = noise * grainAmount;
    color.rgb = clamp(color.rgb + adjustment, 0.0, 1.0);
    return color;
}
```

### Code Analysis

- 噪声由空间坐标决定，而不是由时间决定，同一位置在连续帧中具有稳定结果。
- grainScale 控制噪声网格尺度。
- grainAmount 控制扰动幅度。
- clamp 限制颜色结果范围。

### Expected Benefit

固定空间噪声可避免逐帧随机噪声造成明显闪烁。

### Known Limitation

该 hash 只是研究样例，不代表最终噪声分布或感知质量。不同设备、缩放比例和色彩空间下仍需检查网格感、条带或色偏。颗粒默认应关闭，只有对照实验确实改善观感时才启用。

## 5. Third Shader: Luminance Probe

```agsl
uniform shader source;

half4 main(float2 coord) {
    half4 color = source.eval(coord);
    float luminance =
        dot(color.rgb, float3(0.2126, 0.7152, 0.0722));
    return half4(half3(luminance), color.a);
}
```

### Purpose

将输入转为灰度亮度视图，便于检查背景亮度分布，后续可用于设计表面响应策略。

### Limitation

它不是完整自适应算法。真正的自适应需要决定采样区域、统计方式、平滑时间常数、上下限和前景文字对比度目标。

## 6. Experiment Matrix

| Experiment | Grain | Tint | Input | Question |
| --- | --- | --- | --- | --- |
| S-00 | Off | Off | 固定背景 | 基线颜色是否正确 |
| S-01 | Off | Low | 固定背景 | 染色是否自然 |
| S-02 | Low stable | Low | 固定背景 | 颗粒是否改善质感 |
| S-03 | Animated | Low | 固定背景 | 负面对照：是否出现闪烁 |
| S-04 | Off | Adaptive | 亮暗切换背景 | 表面是否产生跳变 |
| S-05 | Off | Adaptive | 高饱和背景 | 是否出现明显色污染 |

## 7. Shader Review Checklist

- 输入 Shader 是否始终有效？
- 坐标单位是局部像素、设备像素还是归一化坐标？
- 分辨率变化时是否正确映射？
- 是否存在不必要的重复采样？
- 是否每帧创建或上传大纹理？
- 是否发生边缘越界或采样污染？
- 是否在不同刷新率下稳定？
- 颗粒是否固定在材质坐标系？
- 输出色彩空间和 alpha 处理是否符合合成链要求？

## 8. Next Work

在 API 33+ 最小工程加载 RuntimeShader；使用应用自己拥有的静态纹理作为输入；验证坐标、缩放和颜色输出；再接入动态输入；对比 GPU 帧时间和内存变化；确认路线可行后再增加模糊或更复杂的表面计算。
