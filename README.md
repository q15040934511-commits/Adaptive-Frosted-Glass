# Adaptive Frosted Glass

> **私人毛玻璃研究日志 / 跨对话开发记忆库。** 这里记录我们自己的研究过程、代码分析、设计判断、失败原因和下一步任务。不是面向陌生读者的产品介绍。

## 新对话先读

1. [PRIVATE_LAB_MEMORY](PRIVATE_LAB_MEMORY.md) — 项目定位、用户要求、研究主线和恢复入口。
2. [DEVELOPMENT_MEMORY](docs/DEVELOPMENT_MEMORY.md) — 项目历史、设计判断、已知问题和阶段任务。
3. [REFERENCE_DEEP_DIVE](references/REFERENCE_DEEP_DIVE.md) — Haze、Backdrop、Telegram、liquid-glass-react 的源码级研究。
4. [SESSION_HANDOFF](docs/SESSION_HANDOFF.md) — 新对话接手步骤。

## 我们到底要做什么

研究高品质 Adaptive Frosted Glass：真实背景采样、细腻漫射、环境自适应、稳定微纹理和克制边缘响应。透明白色磨砂质感优先。Liquid Glass 折射、色散和弹性只属于高级实验，不能替代基础磨砂。

## 已恢复的早期参考

| 参考 | 版本/快照 | 研究重点 |
|---|---|---|
| Haze | 2.2.0（另记录 2.3.0 更新） | Compose 背景输入、Blur、Glass、Tint、性能 |
| Backdrop / AndroidLiquidGlass | 2.0.2 | 5×5 亮度采样、AGSL、SDF、渐进模糊 |
| Telegram Android | 2026-12-08 commit | 背景捕获、区域合并、缓存失效、边缘 mask |
| liquid-glass-react | 仓库源码快照 | Web 位移图、边缘折射、色差、交互 |

详细来源、commit、源码路径和逐项解释见 REFERENCE_DEEP_DIVE。

## 当前状态

- [x] 恢复早期四个核心研究对象。
- [x] 写入跨对话记忆、开发历史和源码深读。
- [x] 将此前不充分的案例文档降级为历史草稿。
- [ ] 建立固定背景素材和材质参数对照实验。
- [ ] 完成最小背景采集 + Blur 原型。
- [ ] 对比 Haze 2.2.0 与 2.3.0 的工程兼容性。
- [ ] 参考 Telegram 设计自己的 capture 区域合并与失效机制。
- [ ] 在明确设备上构建、运行、测量并记录结果。

## 重要边界

- 本仓库不是 Nova Studio、CaptureCap 或 ha-su- 的源码仓库。
- 用户自行管理仓库是否 Private；助手不修改可见性。
- 正文中文，技术 API 和代码标识符保留英文。
- 所有研究结论都标注证据等级；没有构建/运行/实测就不能声称验证成功。
- 不要为了填满文档而添加未经源码核实的项目、API 或性能数字。
