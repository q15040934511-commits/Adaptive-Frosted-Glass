# Adaptive Frosted Glass

[私人研究记忆入口](PRIVATE_LAB_MEMORY.md)

面向 Android 的自适应磨砂玻璃材质研究项目，关注真实的背景漫射、环境自适应、细腻纹理、渲染性能与高品质界面体验。

> **项目状态：研究基础阶段。** 当前仓库整理了设计目标、技术路线、兼容性约束和上游参考资料，尚未提供可用于正式产品的完整玻璃渲染器。

## Vision

构建一套细腻、自然、高性能且适配不同 Android 设备的磨砂玻璃材质方案，使玻璃表面能够根据周围画面自然调整。

项目的核心方向是 **Adaptive Frosted Glass（自适应磨砂玻璃）**，而不是夸张的液态折射效果。

### Design Priorities

1. **真实漫射**：让背景细节经过柔和扩散，而不是简单叠加一层半透明颜色。
2. **环境自适应**：根据背景亮度和对比度调整色调与边缘表现，同时保证文字清晰。
3. **稳定的细腻纹理**：只在确实改善质感时加入微弱颗粒，避免噪点闪烁。
4. **自然的边缘与高光**：用克制的边缘光塑造玻璃，不使用厚重描边或夸张光晕。
5. **性能与兼容性**：为不同 Android 版本设计合理的降级方案，避免不必要的全屏渲染。
6. **自然交互**：动画应灵敏、有弹性且可中断，不能影响触控反馈。

## 私人开发记忆

- [PRIVATE_LAB_MEMORY](PRIVATE_LAB_MEMORY.md)：新对话必须先读的项目恢复入口。
- [DEVELOPMENT_MEMORY](docs/DEVELOPMENT_MEMORY.md)：历史、设计决策、项目边界和未完成事项。
- [REFERENCE_DEEP_DIVE](references/REFERENCE_DEEP_DIVE.md)：Haze、Backdrop、Telegram、liquid-glass-react 的源码级研究记录。
- [SESSION_HANDOFF](docs/SESSION_HANDOFF.md)：新对话接手清单。

> 本仓库是我们的私人研究日志与开发记忆，不是对外宣传文档。

## Full Research Documentation

本仓库现已增加完整研究报告、Android 实现蓝图、AGSL Shader 研究样例和可复现实验测试规范。建议按以下顺序阅读：

1. [Research Report](docs/RESEARCH_REPORT.md)：研究问题、材质模型、候选方案、技术决策与研究过程。
2. [Implementation Blueprint](android/IMPLEMENTATION_BLUEPRINT.md)：模块划分、Kotlin 参考代码、代码解释、降级策略和实施阶段。
3. [AGSL Shader Experiments](shaders/AGSL_EXPERIMENTS.md)：表面染色、稳定颗粒、亮度探针的 Shader 样例及局限。
4. [Reproducible Test Protocol](experiments/TEST_PROTOCOL.md)：测试场景、变量矩阵、性能指标、可读性检查和结果模板。

**证据状态说明：**上述代码样例尚未在目标 Android 工程中构建；它们是研究样例，不应被当作已经验证的产品代码。所有真实设备数据必须在实验后填写。

## Repository Structure

| Directory | 内容 |
| --- | --- |
| `docs/` | 研究总览与设计方向 |
| `materials/` | 材质定义与视觉标准 |
| `android/` | Android 渲染方式与兼容性记录 |
| `shaders/` | 着色器研究与实现笔记 |
| `experiments/` | 后续原型与测试记录 |
| `references/` | 上游项目、许可证与资料来源 |

## Technical Direction

- 将背景模糊、表面色调、颗粒、对比度自适应和边缘处理视为可独立调节的组成部分。
- 优先研究 Android 原生渲染能力，再决定是否引入第三方依赖。
- 对依赖系统版本的效果进行能力检查，并提供平稳的降级表现。
- 先制作原型并进行测量，再讨论是否达到正式产品使用标准。

建议从 [Research Overview](docs/RESEARCH_OVERVIEW.md)、[Material Principles](materials/MATERIAL_PRINCIPLES.md) 和 [Android Rendering Notes](android/ANDROID_RENDERING.md) 开始阅读。

## Scope and Licensing

这里引用的第三方项目仍归各自作者所有，并遵循其对应许可证。请查看 [Sources and License Register](references/SOURCES.md)。

本仓库尚未选择项目级开源许可证。在正式添加许可证之前，请不要默认本仓库原创内容可以被任意复制或再发布。

## Roadmap

- [x] 建立设计目标与研究目录
- [x] 整理初步 Android 渲染限制
- [x] 记录上游参考项目与许可证注意事项
- [ ] 制作最小化静态磨砂表面原型
- [ ] 分别比较模糊、色调、颗粒与边缘效果
- [ ] 测量帧耗时、内存占用与持续运行时的温度表现
- [ ] 补充 Android 版本降级方案与无障碍检查
- [ ] 发布可复现的 Demo 和测试结果

## Current Status

目前完成的是研究文档整理。尚未完成真实设备兼容性测试或性能基准测试，因此不会将任何效果描述为已经通过设备验证。


## Complete Research Library

本仓库按研究流程组织，不是单篇简介。建议从研究方法开始，再阅读架构、算法、材质、性能与实验规范。

### Research Process
- [Research Methodology](docs/RESEARCH_METHOD.md)：从需求定义到结论复核的完整研究流程、研究假设、决策记录与研究诚信规则。
- [Research Report](docs/RESEARCH_REPORT.md)：核心研究报告，解释研究问题、材质模型、候选路线和技术边界。
- [Decision Matrix](docs/DECISION_MATRIX.md)：Window blur、RenderEffect、自建背景管线与第三方库的逐项比较。
- [Failure Analysis](docs/FAILURE_ANALYSIS.md)：失败模式、风险、排查顺序与回归规范。
- [Glossary](docs/GLOSSARY.md)：关键图形学与 Android 渲染术语。

### Algorithms and Material
- [Blur Algorithms](algorithms/BLUR_ALGORITHMS.md)：Box、Gaussian、Separable、Downsample/Upsample、边界与色彩空间研究。
- [Adaptive Surface](algorithms/ADAPTIVE_SURFACE.md)：亮度采样、自适应映射、时间平滑与可读性保护。
- [Material Evaluation](materials/MATERIAL_EVALUATION.md)：漫射、色调、透明度、颗粒、边缘与动态稳定性的评价框架。
- [Material Principles](materials/MATERIAL_PRINCIPLES.md)：材质分层与基本原则。

### Android Engineering
- [Implementation Blueprint](android/IMPLEMENTATION_BLUEPRINT.md)：模块结构、Kotlin 示例、代码解释与实施阶段。
- [Backdrop Capture](android/BACKDROP_CAPTURE.md)：View、SurfaceView、TextureView、相机和视频背景的采集边界。
- [Android Rendering](android/ANDROID_RENDERING.md)：Android 图形 API 和渲染路径。
- [AGSL Experiments](shaders/AGSL_EXPERIMENTS.md)：Shader 样例、输入条件、代码解释和实验设计。

### Validation and Delivery
- [Performance Model](performance/PERFORMANCE_MODEL.md)：像素面积、模糊、纹理带宽、同步和内存生命周期分析。
- [Compatibility Matrix](compatibility/COMPATIBILITY_MATRIX.md)：API 能力边界、设备矩阵与降级等级。
- [Test Protocol](experiments/TEST_PROTOCOL.md)：可复现实验步骤、视觉对照组、性能与可读性测试。
- [Research Roadmap](ROADMAP.md)：从资料研究到 Android Demo 和实测发布的阶段计划。
- [Reference Review](references/REFERENCE_REVIEW.md)：第三方项目的源码、许可证和维护状态审查规则。
- [Sources](references/SOURCES.md)：外部资料入口。

## Research Status

当前已完成的是研究框架、技术分析文档和待验证代码样例。Android Demo、背景采集可行性、Shader 编译、实体设备视觉测试与性能测试仍在待办阶段。仓库不会用虚构数据填充测试结果。
