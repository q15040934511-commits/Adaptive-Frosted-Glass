# Private Lab Memory

> **跨对话记忆入口。** 这是我们自己的毛玻璃开发日志、研究档案和交接记忆，不是对外产品介绍。新对话或新账号接手，先读本文件，再读 docs/DEVELOPMENT_MEMORY.md、references/REFERENCE_DEEP_DIVE.md 和 docs/SESSION_HANDOFF.md。

## 一句话定位

我们正在研究一套高品质的 **Adaptive Frosted Glass（自适应磨砂玻璃）**。核心是可信的背景采样与细腻漫射，再根据环境控制表面色调、亮度、微纹理和边缘响应。液态折射是可选的高级实验，不是默认风格。

## 用户的真实视觉要求

- 追求高品质、真实、柔和、干净的磨砂质感。
- 玻璃必须能感知背后的背景，不是把背景图片预先模糊后盖一层透明卡片。
- 背景亮度、颜色、对比度变化时，表面应自然响应；响应要平滑，不能闪烁或突然跳变。
- 透明白色玻璃是重要方向，但不接受厚重、彩色、不透明的模糊块。
- 细腻漫射优先；颗粒只在确实改善质感时加入，必须稳定、不闪动。
- 边缘高光、阴影和轮廓要克制，避免塑料感、厚描边和夸张光晕。
- 折射、色散、液态拉伸可以研究，但默认关闭，不能盖过磨砂材质本身。
- 动画需要灵敏、自然、有弹性、可中断；不能为了动画牺牲材质质量或触控反馈。

## 仓库身份

q15040934511-commits/Adaptive-Frosted-Glass 是私人研究档案。它的首要读者是未来重新接手项目的助手。它必须保存我们已经想过、搜过、看过、判断过、试过和否决过的内容，不需要写成对外宣传文案。

用户会自行把仓库改为 Private。助手不得擅自修改仓库可见性、权限或分享设置。当前检查时仓库仍显示 Public。

**文档规则：**仓库名称和路径可以使用英文；面向用户的文档正文必须中文。代码关键字、API、类名、变量名和必要技术标识保留英文。

## 早期研究主线（2026-12-19）

最初探索偏向顶级视觉效果、背景感知、光线响应和折射，也特别提出研究 Telegram 的 UI、动效与玻璃实现。之后方向收敛为自适应磨砂玻璃：先把背景捕获、漫射、表面响应和细腻质感做好，再决定是否加入折射。不能把“研究液态玻璃”误解为“最终界面全部做成 Liquid Glass”。

### 已找回的四个早期核心参考

1. **Haze 2.2.0**：Compose 背景效果基础，研究 Blur、Glass、Tint、Noise、Progressive Blur、Fresnel、边缘光、性能策略和输入来源分离。
2. **Backdrop 2.0.2 / Kyant0/AndroidLiquidGlass**：自定义 Compose/AGSL 液态玻璃库。重点是 AdaptiveLuminanceGlassContent.kt 的 5×5 背景亮度采样、渐变亮度响应、drawBackdrop、blur、colorControls、lens，以及渐进模糊、SDF 和 Shader。
3. **Telegram Android**：产品代码里的背景捕获与多玻璃管理：GlassEngine、GlassCaptureSourceCanvas、GlassSourceRenderNode、liquid_glass_shader.agsl、GlassRimRenderer。历史快照对应 2026-12-08 的 13.4.6 (7421) 更新提交。
4. **rdev/liquid-glass-react**：只作为 Web 端位移图、边缘折射、色差、弹性和交互反馈参考；不能把 SVG/CSS 代码直接搬到 Android。

早期还提出过 **GlassLightField** 概念：从玻璃后方画面提取亮度、对比度、亮区位置/颜色和饱和度，再控制材质响应。这是我们自己的设计概念，不是某个上游库已经提供的类。

## 已确认的技术结论

- **先解决输入，再写 Shader。** Shader 只能处理传入的图像/纹理；它不会凭空读取任意 Android 窗口后方像素。
- **背景采集与玻璃显示必须分层。** 背景 source、玻璃 effect、前景内容不能混为一个层。
- **模糊与染色是两种独立操作。** 模糊负责漫射，Tint 负责表面颜色覆盖；不能用高不透明 Tint 冒充磨砂。
- **自模糊不等于背景模糊。** Modifier.blur、RenderEffect 对当前内容的处理，不自动代表 backdrop sampling。
- **Window blur 不等于局部 View backdrop blur。** 必须根据窗口、UI 层级和设备条件判断。
- **SurfaceView / Camera / Video / GL 内容不能默认能被普通 View 或 Compose capture 捕获。**
- **环境适应不应只看一个中心像素。** 单点容易被图标/高亮误导；采样区域和采样频率要权衡。
- **亮度自适应需要时间平滑和上下限。** 否则背景轻微变化就会造成表面闪烁。
- **性能由面积、采样质量、模糊半径、层数、刷新频率、纹理带宽和同步共同决定。**
- **代码示例必须对应真实上游 API。** 伪示例、猜测 API 或未经核对的项目描述，不能直接作为集成依据。

## 与其他项目的关系（不能混淆）

- 本仓库是独立的毛玻璃研究资料库。
- Nova Studio 是另一个 Android 工作台项目，可作为未来观察和调节玻璃效果的实验宿主；它不是本仓库本身。
- CaptureCap 是另一个 Android 录制项目；早期曾讨论把自适应磨砂方向用于其视觉体验，但研究仓库不是 CaptureCap 源码仓库。
- ha-su- 是相机项目，与本仓库无关。
- 新对话必须确认当前要改的是研究档案还是应用工程，不能把代码提交到错误仓库。

## 仓库现状与纠错（2026-12-20）

- 早期已有研究框架：研究总览、研究报告、Android 渲染、背景采集、AGSL、模糊算法、材质评估、性能、兼容性、实验规范等。
- 上一轮助手新增的 docs/PROJECT_CASE_STUDIES.md 不合格：把 Cloudy、BlurView、compose-glass、Imla 放进案例目录，却没有充分恢复我们早期研究主线，也没有完成足够的源码核对。个别示例只是说明性草稿，不能当作可编译代码。
- 原始四个参考才是当前已恢复的记忆主线。Cloudy、BlurView、compose-glass、Imla 暂列后来候选，待单独核验。
- 本轮新增的源码深读文档固定了 Haze、Backdrop、Telegram 的 tag/commit，并补上源码路径和解释。
- 助手不修改仓库可见性。用户自己切换为 Private。

## 新对话恢复顺序

1. 读 PRIVATE_LAB_MEMORY.md。
2. 读 docs/DEVELOPMENT_MEMORY.md。
3. 读 references/REFERENCE_DEEP_DIVE.md。
4. 读 docs/SESSION_HANDOFF.md。
5. 再根据用户当前指令继续，不要重新发明项目方向。

## 证据纪律

每条记录必须区分：已读源码、已读官方文档、静态推导、已构建、已运行、已测量。不能把“源码已读”写成“已集成”，不能把“代码看起来合理”写成“编译通过”，不能伪造设备实测结果。
