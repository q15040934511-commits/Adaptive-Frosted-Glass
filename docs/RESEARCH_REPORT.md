# Research Report

[简体中文](RESEARCH_REPORT.md) | [English](../README.en.md)

## 1. Executive Summary

本研究希望建立一套适用于 Android 的自适应磨砂玻璃材质方案。目标不是叠加一块半透明白色矩形，也不是追求夸张的液态折射，而是让背景经过有控制的漫射后仍保留空间信息，同时通过表面色调、对比度管理、微观纹理和边界响应形成可信的玻璃观感。

当前结论属于**资料审阅与架构推导阶段**。本报告代码用于明确技术边界和指导原型开发，不代表已经在目标设备上编译、运行或完成性能测试。

## 2. Research Questions

### 2.1 Material Questions

- 怎样区分背景模糊、半透明染色和具有漫射观感的磨砂表面？
- 背景细节应保留到什么程度，才能表现空间层次并保证文字清晰？
- 颗粒是否改善材质观感？在哪些背景和亮度条件下会适得其反？
- 边缘高光、内阴影和轮廓过渡怎样避免塑料感？

### 2.2 Rendering Questions

- 当前界面使用 XML View、Jetpack Compose，还是混合架构？
- 玻璃区域能否访问后方画面像素？
- 背景是否来自普通 View，或来自 SurfaceView、TextureView、相机预览、视频解码层？
- 目标 Android 版本支持哪些模糊与 Shader API？
- 动态背景变化时，怎样避免每帧重复昂贵的全屏处理？

### 2.3 Quality Questions

- 能否在目标设备上保持稳定帧时间？
- 模糊区域扩大时，GPU 与内存成本如何变化？
- 在浅色、深色、高纹理、纯色和快速运动背景上是否自然？
- 文字对比度、触控反馈和无障碍体验是否受到影响？

## 3. Scope and Non-Goals

**Included:** 背景采集、漫射方案比较、表面色调、自适应对比度、颗粒稳定性、边缘处理、Android 兼容性、性能与可读性测试。

**Not included in the first milestone:** 通用 SDK、真实光线追踪、默认全屏高成本后处理、未经许可复制第三方代码、未经实测宣称适配所有设备。

## 4. Material Model

把材质拆成六个逻辑层。逻辑层不等于六次独立 GPU pass；最终实现可以合并计算。

| Layer | Input | Purpose | Failure mode |
| --- | --- | --- | --- |
| Backdrop | 可访问的背景像素或系统模糊结果 | 建立玻璃后方空间信息 | 无法捕获、内容不同步 |
| Diffusion | Backdrop | 柔化高频细节 | 模糊过强、边缘污染 |
| Surface response | 背景亮度、主题参数 | 控制色调、透明度和对比度 | 颜色过重、背景发灰 |
| Microtexture | 坐标、稳定噪声 | 打破过于数字化的平滑感 | 闪烁、脏污感、条带 |
| Boundary | 形状、边缘距离 | 建立表面边界和层次 | 描边过重、塑料感 |
| Content | 文本、图标、控件 | 保持信息层清晰 | 对比度不足、点击区域被遮挡 |

### 4.1 Backdrop Capture

这是整个问题的先决条件。若玻璃层拿不到后方画面，就不能仅靠 Shader 得到真实 backdrop blur。

必须先确认 UI 树和渲染层级。普通 View 的绘制内容、Window 背景模糊、SurfaceView 和相机预览的像素访问路径并不相同。对于独立 Surface 内容，不能默认普通 View 截图或离屏绘制能得到完整结果。

**决策规则：先证明背景像素来源可靠，再研究模糊算法。** 不要先写 Shader，最后才发现没有可用输入。

### 4.2 Diffusion

模糊负责压低背景高频细节。半径越大并不意味着材质越高级：过强模糊会让背景失去空间线索，过弱模糊又可能让文字和背景竞争。

建议建立四组对照：D0 无模糊；D1 轻度；D2 中度；D3 较强。具体半径不能在未确定像素密度、区域尺寸和实现方式时写成通用标准。实验必须记录单位、缩放比例和目标区域尺寸。

### 4.3 Surface Response

表面响应由颜色、透明度和亮度关系共同决定。应避免在所有背景上使用固定的高不透明白色遮罩。

| Parameter | Meaning | Test policy |
| --- | --- | --- |
| tintColor | 表面基准色 | 中性白、暖白、冷白分别对照 |
| tintAlpha | 表面染色强度 | 从低到高分档，不预设最佳值 |
| contrastCompensation | 前景可读性补偿 | 依据背景亮度和文字颜色评估 |
| saturationControl | 控制背景颜色污染 | 对高饱和背景单独测试 |

自适应逻辑应有上下限和时间平滑，避免背景亮度略微变化就造成界面闪动。

### 4.4 Microtexture

颗粒不是越多越真实。颗粒过强会像灰尘或压缩噪点；逐帧变化的随机噪声会产生 crawling noise。

首轮比较：无颗粒、固定空间噪声、低强度固定空间噪声、随时间变化噪声（负面对照）。正式方向优先考虑空间稳定噪声。颗粒幅度、尺度和颜色均需用真实截图评估。

### 4.5 Boundary Treatment

边缘处理可由外部阴影、内部浅高光和边界过渡构成。它们应服务于材质层次，不应成为明显描边。分别测试仅阴影、仅高光、组合效果、不同圆角，以及深浅背景一致性。

### 4.6 Content Layer

内容层必须位于玻璃材质之上。玻璃不能牺牲文字、图标和交互控件的可读性。测试包括小字号、细字重、图标轮廓、焦点状态和触控命中区域。

## 5. Candidate Rendering Approaches

### A. Window-Level Blur

**用途：**窗口结构和系统条件适合时，使用平台提供的窗口背景模糊能力。

**优势：**减少自行实现完整背景采集管线的工作量；平台可能针对系统合成器优化；适合作为系统能力路线的验证对象。

**限制：**受 Android 版本、设备能力、窗口类型和系统策略影响；不等同于任意 View 的局部 backdrop blur；必须有降级方案。

**状态：Source-reviewed / Proposed；本项目设备尚未验证。**

### B. View Content RenderEffect

RenderEffect 处理的是该 View 自身渲染结果。它可用于研究某个 View 内容的模糊，但不能把它误写成自动模糊这个 View 后面的内容。

```kotlin
@RequiresApi(31)
fun blurOwnViewContent(view: View, radiusPx: Float) {
    require(radiusPx >= 0f)
    view.setRenderEffect(
        RenderEffect.createBlurEffect(
            radiusPx,
            radiusPx,
            Shader.TileMode.CLAMP
        )
    )
}
```

**好处：**API 简洁，适合验证 RenderEffect 对 View 自身内容的影响。

**限制：**它不是通用 backdrop capture 方案；应用到玻璃容器上通常只会模糊容器自己的绘制内容。

### C. Custom Backdrop Pipeline

由应用明确控制背景快照或纹理输入，再通过 GPU 完成缩放、模糊、表面响应和边界合成。

**优势：**控制能力强，可按玻璃区域裁剪和优化。

**成本：**需要解决采集时序、纹理生命周期、同步、内存带宽、旋转和 Surface 内容等问题。这是自由度最高、复杂度也最高的路线。

### D. Compose / Third-Party Libraries

引入依赖前核对维护状态、License、Kotlin/Compose/AGP/compileSdk 版本、最低 Android 版本、背景采集机制和可复现性能数据。不能只凭 README 演示截图判断库是否满足要求。

## 6. Android API Boundaries

| Capability | Platform boundary | Implication |
| --- | --- | --- |
| RenderEffect | Android 12 / API 31 起 | 可用于 View 内容效果，不等于任意 View backdrop blur |
| RuntimeShader / AGSL | Android 13 / API 33 起 | 可研究自定义像素着色，仍需有效输入 |
| Window blur APIs | Android 12 / API 31 起的平台能力 | 受设备、窗口和系统条件约束 |
| Older API levels | 低于对应 API | 需要简化表面或其他兼容路径 |

这些是 API 能力边界，不代表每个厂商设备呈现相同。兼容性必须通过设备矩阵验证。

## 7. Proposed Architecture

1. **Capability layer**：检查系统 API、设备能力和窗口条件。
2. **Backdrop provider**：提供背景输入，可选系统模糊、应用自有纹理或静态背景。
3. **Material renderer**：处理漫射后的表面色调、颗粒和边缘。
4. **Fallback renderer**：无法获得背景输入时提供清晰、低成本替代表面。

模块通过明确参数连接，避免把能力检测、背景采集和视觉参数塞进同一个自定义 View。

## 8. Research Decision Log

| ID | Decision | Reason | Revisit |
| --- | --- | --- | --- |
| D-001 | 先验证背景输入，再选模糊方案 | 没有背景像素就无法实现真实 backdrop | UI 架构确认后 |
| D-002 | 材质拆分为可独立对照参数 | 便于定位视觉问题和性能成本 | 原型阶段 |
| D-003 | 颗粒默认关闭或极弱 | 避免噪点破坏干净质感 | 对照实验表明有益时 |
| D-004 | 保留低版本降级路径 | API 能力存在系统版本差异 | 设备矩阵完善后 |
| D-005 | 不把 RenderEffect 误称 backdrop blur | 两者处理的输入对象不同 | 永久约束 |

## 9. Evidence Status

- **Source-reviewed：**官方 API 边界和上游项目资料作为研究参考。
- **Proposed：**模块划分、参数矩阵和实现路线。
- **Not verified：**代码尚未在本仓库构建；没有设备帧时间、内存、温度或视觉盲测数据。
- **Required next evidence：**确认目标 app 架构、建立最小工程、编译运行基线原型、逐项开启材质效果并记录数据。

## 10. Research Process and Next Milestones

研究过程采用“问题定义 → 前置条件确认 → 候选方案拆解 → 最小原型 → 单变量对照 → 设备测量 → 结论复核”的顺序。

1. 确认目标界面使用 Compose、XML View 或混合架构。
2. 确认玻璃后方是否存在 SurfaceView、TextureView 或相机预览。
3. 创建仅有静态色调的基线界面。
4. 单独验证系统窗口模糊路线。
5. 单独验证 Shader 表面响应。
6. 加入颗粒与边缘处理，并保留关闭开关。
7. 执行视觉、性能和可读性检查。
8. 发布原型源码、构建说明和真实测试结果。

每一步都应记录候选方案、选择理由、未选择方案的代价、证据来源和未解决问题。不得把推测写成实验事实。
