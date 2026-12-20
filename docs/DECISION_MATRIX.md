# Rendering Approach Decision Matrix

[简体中文](DECISION_MATRIX.md) | [English](../README.en.md)

## 1. Purpose

本文比较 Android 自适应磨砂玻璃的主要实现路线。它是方案评估框架，不是脱离目标工程的绝对排名。真实选择取决于应用层级、背景来源、系统版本和设备表现。

## 2. Candidate A — Window-Level Blur

### Mechanism

通过 Android 窗口层能力请求系统对窗口后方内容进行模糊。它发生在窗口合成相关路径，不等同于任意 View 对其后方兄弟 View 做局部采样。

### Advantages

- 由平台负责一部分合成与模糊工作。
- 应用不一定需要自行复制整张背景位图。
- 适合窗口层级与系统支持条件匹配的场景。
- 自定义代码量可能低于完整自建管线。

### Costs and Risks

- 受 Android API 版本、设备能力、窗口类型和系统策略影响。
- 不能默认每台设备都呈现相同结果。
- 玻璃区域局部控制能力与自定义 Shader 不同。
- 必须设计不支持时的 fallback。

### Best Fit

目标界面适合窗口层级模糊、最低系统版本允许、且实际设备测试结果良好时。

## 3. Candidate B — RenderEffect on View Content

### Mechanism

RenderEffect 作用于设置它的 View 渲染结果。它可模糊该 View 自身内容。

### Advantages

- API 使用路径较直接。
- 适合局部验证 blur 的视觉与性能影响。
- 不需要先建立通用 Shader 框架。

### Fundamental Limitation

如果 View 只是一个透明容器，RenderEffect 不会因此自动读取它后面的其他 View。把它当作 backdrop blur 是概念错误。

### Best Fit

需要处理某个 View 自己绘制的图像或内容时；不是完整玻璃背景采集的默认方案。

## 4. Candidate C — App-Owned Backdrop Pipeline

### Mechanism

应用明确获得背景图像或纹理，按玻璃区域进行采样、缩放、模糊和表面合成。

### Advantages

- 背景输入和材质计算可控。
- 可按区域裁剪，避免无意义全屏处理。
- 可独立实验不同模糊、色调、颗粒和边缘算法。
- 可建立一致的跨页面视觉系统。

### Costs and Risks

- 背景捕获可能遗漏独立 Surface。
- 可能引入复制、纹理上传和内存带宽开销。
- 必须管理帧同步、资源生命周期、旋转和尺寸变化。
- 需要处理捕获递归和更新延迟。
- 需要更完整的 GPU 调试与设备测试。

### Best Fit

应用掌握背景来源、需要高度可控局部效果、并且有能力承担维护成本时。

## 5. Candidate D — Third-Party Library

### Review Requirements

每个依赖必须检查：
1. License 和再分发条件；
2. 最近维护时间与 issue 状态；
3. 支持的 API 与最低系统版本；
4. Compose、Kotlin、AGP 版本要求；
5. 背景输入究竟来自哪里；
6. SurfaceView / TextureView 的限制；
7. 是否支持局部区域；
8. 是否有可复现的性能测试；
9. 是否能移除依赖并保留数据和 UI；
10. 是否引入不必要的传递依赖。

不能只依据展示 GIF 或 README 里的“glass”标签判断适用性。

## 6. Comparative Matrix

| Criterion | Window blur | RenderEffect | App pipeline | Library |
| --- | --- | --- | --- | --- |
| Backdrop access | 平台窗口条件 | 不自动提供 | 应用负责 | 取决于实现 |
| Fine control | 中等 | 对自身内容 | 高 | 取决于库 |
| Compatibility | 平台相关 | API 31+ | 自行设计 | 取决于库 |
| Engineering cost | 低至中 | 低 | 高 | 中 |
| Surface complexity | 系统合成条件 | 不自动解决 | 必须专项处理 | 必须查证 |
| Custom shader | 不一定 | 可组合 | 可选 | 取决于库 |
| Fallback | 必须 | 必须 | 必须 | 必须 |

## 7. Selection Procedure

1. 若目标背景属于系统窗口后方，先验证窗口模糊。
2. 若要模糊的只是 View 自身内容，评估 RenderEffect。
3. 若要局部 backdrop 且应用能可靠提供背景纹理，评估自建管线。
4. 若考虑第三方库，先审许可证、输入机制与兼容性。
5. 在同一设备和同一背景场景中比较视觉、性能、维护成本。
6. 保留失败路线的记录，避免后续重复踩坑。

## 8. Current Project Position

当前不宣布任何路线为最终实现。优先级是确认目标 app 的 UI 技术栈与背景内容来源，然后做最小验证。没有这两项信息，直接决定自建 Shader 或引入库都过早。
