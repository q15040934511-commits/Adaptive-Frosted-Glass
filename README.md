# Adaptive Frosted Glass

自适应磨砂玻璃研究仓库，集中记录 Android 背景采集、细腻漫射、环境感知表面响应、稳定微纹理、渲染架构、兼容性与性能测量。

## 研究目标

- 优先实现可信的背景采样与柔和漫射，保留背景层次。
- 以透明白色磨砂质感为主要视觉方向，避免厚重、彩色或不透明的模糊块。
- 根据背景亮度、颜色和对比度平滑调整表面参数。
- 控制微纹理、边缘高光与阴影，避免闪烁和塑料感。
- 将 Liquid Glass 折射、色散与弹性作为可选实验，不替代基础磨砂效果。
- 记录帧时间、内存、温度和兼容性数据，不用未经测量的数字描述性能。

## 阅读入口

1. [研究报告](docs/RESEARCH_REPORT.md)
2. [开发记忆](docs/DEVELOPMENT_MEMORY.md)
3. [Android 实现蓝图](android/IMPLEMENTATION_BLUEPRINT.md)
4. [背景采集研究](android/BACKDROP_CAPTURE.md)
5. [AGSL 实验](shaders/AGSL_EXPERIMENTS.md)
6. [材质原则](materials/MATERIAL_PRINCIPLES.md)
7. [研究来源](references/SOURCES.md)

## 目录

| 目录 | 内容 |
|---|---|
| `docs/` | 研究问题、决策、证据与分析 |
| `materials/` | 材质模型与视觉评价标准 |
| `android/` | Android API、限制与实现方案 |
| `shaders/` | AGSL 与 GPU 计算实验 |
| `experiments/` | 可复现实验流程与结果 |
| `performance/` | 性能测量与分析 |
| `compatibility/` | Android 版本与设备兼容性 |
| `references/` | 外部项目、官方文档与许可证信息 |

## 证据标记

- **已验证**：在明确记录的环境中完成构建或运行，并保留可复现证据。
- **源码已核对**：已对照源码或官方文档，但尚未在本项目中运行。
- **方案草稿**：设计或代码思路，等待实现。
- **未验证**：行为或性能尚未确认。

## 文档语言

中文为主要维护语言。English、العربية、日本語、한국어版本将按实际完成情况逐步补充；未翻译的内容不会标记为完整多语言支持。技术 API、代码标识符和命令保留原始写法。

## 许可证

本仓库尚未选择项目级开源许可证。第三方项目仍遵循各自许可证。