# Session Handoff — 新对话接手清单

> 新对话/新账号恢复本项目时，按本文件执行，避免重复研究、错误归因或把代码提交到错误仓库。

## 1. 先读这些文件

1. 根目录 PRIVATE_LAB_MEMORY.md
2. docs/DEVELOPMENT_MEMORY.md
3. references/REFERENCE_DEEP_DIVE.md
4. docs/SESSION_HANDOFF.md

## 2. 当前仓库身份

- 仓库：q15040934511-commits/Adaptive-Frosted-Glass
- 用途：私人毛玻璃研究日志与跨对话记忆库。
- 用户将自行把仓库切换为 Private。不要替用户改 visibility。
- 文档正文中文；仓库名和路径英文。
- 不要把它与 Nova Studio、CaptureCap 或 ha-su- 的应用源码仓库混淆。

## 3. 当前研究目标

Adaptive Frosted Glass：真实背景采样 + 细腻漫射 + 环境自适应 + 稳定微纹理 + 克制边缘处理。Liquid Glass 折射是高级实验，不是默认风格。

## 4. 已恢复的早期研究参考

- Haze 2.2.0：d90493dd38a39d32af1fc7e74c50b23cd36e5cbd
- Backdrop 2.0.2：Kyant0/AndroidLiquidGlass，commit 28df770f7a7b4e5aec58b3a27e4e242c72739625
- Telegram Android：commit 4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7，2026-12-08，13.4.6 (7421)
- rdev/liquid-glass-react：Web 端位移图与交互参考

详细源码路径、用途和代码解释见 references/REFERENCE_DEEP_DIVE.md。

## 5. 之前研究留下的陷阱

- RenderEffect 不会自动捕获任意 sibling 的背景。
- Modifier.blur 自模糊不等于 backdrop blur。
- Shader 不能凭空访问 Android 屏幕像素。
- SurfaceView/相机/视频/GL 预览需要专门验证。
- Backdrop 的 5×5 亮度采样只是一种低成本采样示例，且直接使用 sRGB 通道的加权和不是严格线性光度。
- 之前旧案例文档中的部分代码是未经编译的说明性片段；不可当成真实上游源码。
- Haze 2.3.0 已在 2026-12-16 发布，但不能未经兼容性核对直接升级。

## 6. 本次写入的内容

- PRIVATE_LAB_MEMORY.md：项目身份、用户目标、历史参考、证据纪律和恢复顺序。
- docs/DEVELOPMENT_MEMORY.md：开发历史、方向演变、项目边界和未完成事项。
- references/REFERENCE_DEEP_DIVE.md：四个早期核心参考的源码路径、机制、示例代码和逐项解释。
- 本文件：新对话的启动顺序与未完成任务。

## 7. 下一次应该做什么

不要先写一个新的泛泛研究框架。先根据 DEVELOPMENT_MEMORY.md 的 P1：
1. 建立固定背景测试素材和参数矩阵。
2. 用 Backdrop Playground 的机制建立最小对照原型，但先只验证背景输入与 Blur。
3. 对 Haze 2.2.0/2.3.0 做版本与工程兼容性对照。
4. 从 Telegram 学习 capture invalidation 和区域合并，形成我们自己的小型架构草图。
5. 每个实验写明结果、截图、设备、代码 commit 和证据状态。

用户希望助手实际帮助持续推进，不要每次都重新解释“什么是毛玻璃”，也不要只承诺下一步会做。

## 8. 研究记录更新规则

每次新发现都按以下顺序记录：问题；具体网页/仓库/文件/commit；读过的源码；逐行/逐块解释；视觉结果或代码机制；我的判断和原因；对项目的帮助；采用/改造/只参考/否决；测试状态；下一步任务。

**跨对话原则：先读档案，再继续工作；不能因为换对话就重新发明项目方向。**
