# Reference Deep Dive — 源码级研究记录

> **本文件记录我们真正研究过的早期核心参考。** 代码示例标明来源和性质。为避免把上游实现误当成我们的代码，以下以关键 API 名称、自写最小等价示例和逐项解释为主；上游源码只引用必要标识符。

## 0. 四个项目不是四种同类玻璃

- Haze：Compose 视觉效果框架，既有普通背景 Blur，也有更复杂的 refraction Glass。
- Backdrop：自定义 Compose/AGSL 液态玻璃效果库，提供背景绘制、滤镜、模糊、镜头折射和实验目录。
- Telegram Android：真实产品内部的 View/RenderNode 背景采集和玻璃绘制系统，重点是工程架构。
- liquid-glass-react：浏览器 SVG displacement filter 和 CSS backdrop blur 的组合，重点是视觉机制和交互。

它们解决的问题不同，不能简单按“谁的毛玻璃更好看”排名。

---

## 1. Haze 2.2.0 — Compose 背景采集与效果系统

### 1.1 固定研究版本

- 仓库：https://github.com/chrisbanes/haze
- 研究 tag：2.2.0
- tag commit：d90493dd38a39d32af1fc7e74c50b23cd36e5cbd
- README：https://github.com/chrisbanes/haze/blob/2.2.0/README.md
- Blur API 源码：https://github.com/chrisbanes/haze/blob/2.2.0/haze-blur/src/commonMain/kotlin/dev/chrisbanes/haze/blur/HazeBlur.kt
- GlassStyle 源码：https://github.com/chrisbanes/haze/blob/2.2.0/haze-glass/src/commonMain/kotlin/dev/chrisbanes/haze/glass/GlassStyle.kt
- Glass 文档：https://chrisbanes.github.io/haze/2.2.0/effects/glass/
- Architecture：https://chrisbanes.github.io/haze/2.2.0/architecture/

### 1.2 它解决什么问题

Haze 把 Compose 中的视觉效果拆成：
- haze：背景来源采集和效果基础设施；
- haze-blur：对明确输入执行 Blur；
- haze-glass：包含折射、深度模糊、Tint、Lighting、Highlights 等的 Glass；
- 可选的 material/material3 样式模块。

**最重要的概念是输入明确化。** HazeInput.Sources(state) 表示读取登记的背景源；HazeInput.Content 表示模糊 modifier 自身内容。两者不可混淆。

### 1.3 官方 README 的最小 Blur 用法（按 2.2.0 tag 核对）

下面是根据 Haze 2.2.0 官方 README 结构整理的最小示例：

~~~kotlin
val hazeState = rememberHazeState()
val blurStyle = remember {
    HazeBlurStyle { blurRadius(20.dp) }
}

Box {
    Image(
        painter = painter,
        contentDescription = null,
        modifier = Modifier.hazeSource(hazeState)
    )
    Box(
        Modifier.matchParentSize().hazeBlur(
            input = HazeInput.Sources(hazeState),
            style = blurStyle
        )
    )
}
~~~

### 1.4 逐行理解

| 代码 | 实际职责 | 为什么重要 |
|---|---|---|
| rememberHazeState() | 建立可被 source 和 effect 共同引用的状态 | 不靠玻璃层自己猜背景在哪里 |
| HazeBlurStyle { ... } | 描述 Blur 参数，不持有渲染器运行状态 | 参数配置与渲染资源分离 |
| blurRadius(20.dp) | 设置模糊半径 | 控制细节扩散；数值不是跨设备绝对视觉标准 |
| Modifier.hazeSource(hazeState) | 把图片所在层登记为背景来源 | 指定可被采集的内容 |
| matchParentSize() | 让效果层覆盖父容器相同区域 | 使对照示例中背景和显示层坐标一致 |
| HazeInput.Sources(hazeState) | 明确读取登记的 source | 避免错误地模糊效果层自身 |
| hazeBlur(...) | 在目标区域呈现模糊后的 source | 得到背景漫射结果 |

这个示例用于理解 source/effect 关系，不是最终 UI 布局，也没有在我们的 app 工程里编译。

### 1.5 Haze 2.2.0 的 Glass 方向

官方 README 给出的核心形态：

~~~kotlin
Modifier.hazeGlass(
    input = HazeInput.Sources(hazeState),
    style = GlassStyle.regular.then {
        tint(Color.White.copy(alpha = 0.16f))
        shape(RoundedCornerShape(20.dp))
    }
)
~~~

逐项解释：
- hazeGlass：选择 Glass 渲染路径，不是单纯 Blur。
- input：仍明确指定背景输入。
- GlassStyle.regular：从预设材质开始。
- then { ... }：在基础样式后叠加自定义参数，后写的值覆盖先写的值。
- tint(...)：设置玻璃表面染色，不等同于模糊。
- shape(...)：玻璃形状，同时影响裁切和边缘相关计算。

**研究判断：**不能因为 Haze 有 Glass 就把最终材质直接定为 Liquid Glass。先比较 Blur 路径是否足以达到目标磨砂质感，再单独测试 Glass 的折射和光照。

### 1.6 重要源码设计

Haze 2.2.0 的 Modifier.hazeBlur 接受 HazeInput、HazeBlurStyle、HazePerformanceMode 和 layer bounds 扩展选项。源码注释强调每个 modifier node 拥有自己的 Blur runtime、缓存和生命周期资源；Style 本身是可共享的配置序列。

启发：
1. 参数配置对象不要持有可变 GPU 资源。
2. 背景输入、效果配置、性能策略分别表达。
3. 多个玻璃层共享样式，不代表它们一定共享 renderer。
4. 性能策略必须显式可观察，不要只有一个模糊半径滑块。

### 1.7 版本提醒：2.3.0 已经出现

截至 2026-12-20，Haze changelog 显示 2.3.0 于 2026-12-16 发布；其中包含 Android API/compile SDK 要求调整，以及 Progressive Blur 和多层 Glass 性能优化。保留 2.2.0 作为 12 月 19 日研究时的历史快照。是否采用 2.3.0，要先对照目标工程的 Kotlin、Compose、AGP 和 compileSdk，不能直接升级。

---

## 2. Backdrop 2.0.2 — 背景感知、亮度采样与 AGSL 光学玻璃

### 2.1 固定研究版本

- 仓库：https://github.com/Kyant0/AndroidLiquidGlass
- 发布版本：2.0.2
- release 页面：https://github.com/Kyant0/AndroidLiquidGlass/releases/tag/2.0.2
- 研究 commit：28df770f7a7b4e5aec58b3a27e4e242c72739625
- README：https://github.com/Kyant0/AndroidLiquidGlass/blob/2.0.2/README.md
- 文档站：https://kyant.gitbook.io/backdrop
- 背景绘制 modifier：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/backdrop/src/commonMain/kotlin/com/kyant/backdrop/DrawBackdropModifier.kt
- Blur：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/backdrop/src/commonMain/kotlin/com/kyant/backdrop/effects/Blur.kt
- ColorFilter：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/backdrop/src/commonMain/kotlin/com/kyant/backdrop/effects/ColorFilter.kt
- Lens：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/backdrop/src/commonMain/kotlin/com/kyant/backdrop/effects/Lens.kt
- 自适应亮度示例：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/AdaptiveLuminanceGlassContent.kt
- 渐进模糊示例：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/ProgressiveBlurContent.kt
- 玻璃 Playground：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/app/src/commonMain/kotlin/com/kyant/backdrop/catalog/destinations/GlassPlaygroundContent.kt
- Shader：https://github.com/Kyant0/AndroidLiquidGlass/blob/28df770f7a7b4e5aec58b3a27e4e242c72739625/backdrop/src/commonMain/kotlin/com/kyant/backdrop/internal/Shaders.kt

### 2.2 最值得记住的示例：AdaptiveLuminanceGlassContent

这段源码不是“玻璃自动识别环境”的魔法 API。它是明确流程：
1. 录制一个 GraphicsLayer；
2. 转成 ImageBitmap；
3. 缩小为 5×5；
4. 读取 25 个像素；
5. 按亮度权重算平均值；
6. 用动画把亮度和前景文字颜色平滑过渡；
7. 把亮度映射到 brightness、contrast、saturation 和 blur 参数；
8. 再叠加 lens 效果。

核心采样计算的等价写法：

~~~kotlin
val thumbnail = capturedImage.scale(5, 5)
val pixels = IntArray(25)
thumbnail.readPixels(pixels)

val averageLuminance = pixels.sumOf { color ->
    val r = ((color shr 16) and 0xFF) / 255.0
    val g = ((color shr 8) and 0xFF) / 255.0
    val b = (color and 0xFF) / 255.0
    0.2126 * r + 0.7152 * g + 0.0722 * b
} / pixels.size
~~~

### 2.3 逐行解释采样代码

- scale(5, 5)：把完整捕获图压缩成 5×5 小图。只需读取 25 个样本，成本低；缺点是空间信息很粗。
- IntArray(25)：为 25 个像素预留缓冲区。
- readPixels(pixels)：把小图像素读入数组。读回像素可能涉及 GPU/CPU 同步，真实成本必须测量。
- color shr 16 and 0xFF：提取红色通道。
- color shr 8 and 0xFF：提取绿色通道。
- color and 0xFF：提取蓝色通道。
- /255.0：把 0–255 通道范围归一化到 0–1。
- 0.2126 / 0.7152 / 0.0722：常见 Rec.709 线性亮度权重。注意源代码直接归一化 sRGB 编码通道；严格物理亮度应先做 sRGB 线性化。这个示例适合作为感知响应基线，不应当作精确光度测量。
- / pixels.size：对 25 个样本求平均。它忽略亮区具体位置，后续可比较分区统计、分位数或亮度直方图。

### 2.4 从亮度到材质参数

上游示例把平均亮度做非线性映射，再调 brightness、contrast、saturation 和 blur。核心启发是“环境特征 -> 平滑参数映射 -> 材质渲染”。

我们自己的实验可以先用可控映射：

~~~kotlin
val t = ((averageLuminance - 0.35f) / 0.30f).coerceIn(0f, 1f)
val targetTintAlpha = lerp(0.10f, 0.20f, t)
val targetBlurDp = lerp(14f, 20f, t)
~~~

逐行解释：
- averageLuminance 是背景采样结果，不是屏幕亮度传感器读数。
- 0.35f 和 0.30f 是实验阈值，不是通用标准。
- coerceIn(0f, 1f) 限制响应区间，避免极端值。
- lerp 让参数连续变化，避免阈值跳变。
- targetTintAlpha 与 targetBlurDp 是独立控制量；实验应分别开关，确认变化是否改善视觉。

接着需要时间平滑，例如把目标值送入 Animatable 或低通滤波器。不能每次采样都立即硬切。

### 2.5 Backdrop 的背景与玻璃代码结构

Backdrop 的核心入口是 drawBackdrop(backdrop, shape, effects, ...)：
- backdrop：背景来源对象；
- shape：玻璃区域的几何形状；
- effects：对背景输入施加的处理链；
- highlight / shadow：额外的表面边缘和阴影；
- layerBlock：可动画的图层变换；
- onDrawBackdrop：控制背景绘制/记录时机。

这些参数由 Backdrop 库自己的实现解释，不能误写成 Android 通用 API。

### 2.6 Blur 代码的实际意义

Backdrop 的 blur(radius, edgeTreatment) 会在平台支持 RenderEffect 的情况下，把 BlurEffect 接入当前 effect 链；半径小于等于零时不添加模糊。若效果链已有内容或边界处理要求更大 padding，会扩大处理边界。

- 半径：决定背景细节扩散程度；
- TileMode：决定采样边界外像素如何处理；
- padding：给边缘滤镜留出额外输入范围，减少裁切/边缘缺失；
- effect 链：多个效果按顺序组合，顺序改变可能改变最终颜色和形状。

### 2.7 ColorControls 代码的实际意义

源码把 brightness、contrast、saturation 转换为 ColorMatrix：
- brightness 改变整体明暗偏移；
- contrast 改变像素相对中间灰的距离；
- saturation 改变颜色偏离灰度的程度；
- vibrancy() 是把 saturation 提高到 1.5 的快捷方式。

vibrancy() 会让背景颜色更鲜明，不一定符合中性磨砂方向。它应当是独立实验开关，而不是默认值。

### 2.8 Lens / SDF 折射代码

Backdrop 的 Lens 使用圆角矩形 Signed Distance Field（SDF）计算像素到边界的距离，再根据边缘距离、折射高度、折射量和形状梯度偏移背景采样坐标。

最小概念示例（本仓库原创简化表达，不是上游代码）：

~~~glsl
float distanceToEdge = roundedRectSdf(coord, halfSize, cornerRadius);
float edgeDepth = clamp(-distanceToEdge / refractionHeight, 0.0, 1.0);
float bend = circleMap(edgeDepth) * refractionAmount;
float2 sampleCoord = coord + normalFromSdf(coord) * bend;
half4 color = content.eval(sampleCoord);
~~~

逐行解释：
- roundedRectSdf：计算当前像素相对圆角矩形边界的位置；正负号约定由实现决定。
- edgeDepth：把距边缘距离归一化为 0–1。
- circleMap：把线性边缘距离映射为弧形透镜变化曲线。
- refractionAmount：控制背景采样偏移的最大程度。
- normalFromSdf：从距离场梯度得到边缘方向。
- content.eval(sampleCoord)：从输入纹理的偏移位置取样，让背景线条看起来发生弯曲。

这是不同于 blur 的光学操作。它不负责磨砂，而负责让背景像经过透镜一样偏移。基础材质应先关闭 Lens，单独看漫射是否达标。

### 2.9 Progressive Blur 的研究价值

Backdrop 的渐进模糊示例先做 Blur，再用 RuntimeShader 对结果施加空间 Alpha Mask。不同坐标位置对应不同模糊和 Tint 可见程度。关键思想是“同样的模糊半径 + 不同空间遮罩 = 不同视觉过渡”，不是另一种 Blur 算法。

适用场景：顶部导航与滚动内容融合、玻璃卡片边缘自然消失、照片背景中的局部过渡。

### 2.10 对我们的取舍

值得研究：背景采集和玻璃效果分离、亮度采样与平滑参数映射、ColorMatrix 控制、SDF 形状和边缘折射、渐进模糊遮罩、可交互 Playground。

暂不照搬：默认强折射、强色散、单一 5×5 平均亮度作为最终算法、未测量就照搬 GPU/CPU 读回频率、直接把它作为最终磨砂材质。

---

## 3. Telegram Android — 产品级背景捕获与玻璃渲染架构

### 3.1 历史快照

- 仓库：https://github.com/TelegramMessenger/Telegram-Android
- 历史研究提交：4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7
- 提交日期：2026-12-08
- 提交说明：更新到 13.4.6 (7421)
- GlassEngine.java：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/GlassEngine.java
- GlassCaptureSourceCanvas.java：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/GlassCaptureSourceCanvas.java
- GlassSourceRenderNode.java：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/utils/glass/source/GlassSourceRenderNode.java
- GlassRimRenderer.java：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/java/org/telegram/ui/Components/blur3/drawable/GlassRimRenderer.java
- liquid_glass_shader.agsl：https://github.com/TelegramMessenger/Telegram-Android/blob/4a0740dc2a41e53bbb563eee9dafdcf3999bb8d7/TMessagesProj/src/main/res/raw/liquid_glass_shader.agsl

### 3.2 GlassEngine：不是画图，而是协调器

GlassEngine 管理：
- 注册和注销玻璃 Drawable；
- 玻璃在根 View 中的位置；
- 根 View 的绘制监听；
- RecyclerView、ViewPager、ScrollView 的滚动变化；
- 子 View attach/detach 导致的背景变化；
- 主题和轻量模式变化；
- 哪些玻璃区域可以共用一次背景捕获。

源码注释明确提出：并排玻璃共享一次 capture；垂直相距较远的玻璃（例如 header 与 tabs）可以分开捕获。

**性能启发：按空间位置合并采集区域，而不是每个玻璃组件都独立抓取整屏。**

### 3.3 自写伪代码：玻璃区域与缓存失效

~~~kotlin
data class GlassRegion(val bounds: RectF, val visible: Boolean)

fun onContentChanged(reason: ChangeReason) {
    when (reason) {
        Scroll, ChildAttached, ChildDetached, ThemeChanged ->
            captureCache.invalidate()
    }
}
~~~

逐行解释：
- GlassRegion：记录玻璃区域位置和可见性；真实工程还需要 view identity、z-order、变换和裁切信息。
- onContentChanged：把背景内容变化统一进入失效处理。
- Scroll：滚动会改变玻璃后方显示的内容。
- ChildAttached/Detached：列表加载、回收、分页会改变背景，即使没有明显滚动。
- ThemeChanged：主题变化可能改变背景颜色和边缘响应。
- invalidate()：标记旧 capture 不再可信，后续绘制时重新生成。

这段是我们的架构伪代码，不是 Telegram 原始源码。

### 3.4 GlassCaptureSourceCanvas：多种背景来源

源码里有四类 SourceIndex：BLURRED、GLASS、FROSTED_GLASS、FROSTED_FILTERED。它们不是四款不同材质，而是同一背景捕获系统生成的不同处理结果。FROSTED_FILTERED 允许额外颜色过滤，例如对按钮背后的背景做压暗。

源码还区分下采样倍率：
- GLASS_DOWNSAMPLE = 5
- FROSTED_GLASS_DOWNSAMPLE = 10

倍率越大，输入图越小，通常成本越低，但细节损失越多。必须看后续使用位置，不能只看到常量就推断最终画质。

### 3.5 GlassRimRenderer：边缘不是一圈普通描边

它把边缘拆为四个 layer：
- TOP：顶部弯月形高光；
- BOTTOM：底部弯月形暗部/高光层；
- RING：外侧环形边界；
- STROKE：内部细线。

每种几何形状预先烘焙成 Bitmap/NinePatch，并放入 LruCache；颜色和透明度在绘制时再应用。这样形状缓存可被多个玻璃复用，主题颜色变化不需要重新烘焙几何。

### 3.6 自写简化边缘层模型

~~~kotlin
enum class RimLayer { Top, Bottom, Ring, InnerStroke }

fun drawRim(shape: Shape, style: RimStyle) {
    val masks = rimMaskCache.getOrCreate(shape, style.geometry)
    drawTintedMasks(masks, style.colors, style.alpha)
}
~~~

逐行解释：
- RimLayer：明确边缘由哪些独立层组成。
- shape：决定圆角/轮廓几何。
- style：提供颜色、宽度、透明度等可变外观。
- rimMaskCache：缓存与颜色无关的几何遮罩。
- drawTintedMasks：每次绘制时再应用颜色与 alpha，避免颜色变化造成重复几何计算。

这是根据 Telegram 缓存思想写的概念代码，不是可直接运行的实现。

### 3.7 AGSL Shader：SDF + 折射

Telegram 的 liquid_glass_shader.agsl 输入一个 uniform shader img，通过圆角矩形 SDF 推导边缘法线，再根据折射率、厚度、强度计算新的 UV，最后从 img 采样。

核心变量：
- img：已经准备好的背景纹理输入，不是系统屏幕访问权限。
- center / size：玻璃区域的位置与尺寸。
- radius：四角圆角半径。
- thickness：折射边缘带的厚度。
- refract_index：折射率参数。
- refract_intensity：折射偏移强度。
- foreground_color_premultiplied：玻璃前景/表面颜色，使用预乘 Alpha 约定。
- sdfRect：计算圆角矩形有符号距离。
- normal：由相邻距离差估算边界法线。
- refract(...)：按折射关系计算方向。
- uv += ...：偏移背景采样坐标。
- clamp(...)：限制采样位置，避免跑出允许的玻璃区域。
- img.eval(uv)：取样后方纹理，产生边缘弯曲。

### 3.8 对我们的取舍

强烈值得借鉴：GlassEngine 集中管理、capture 区域合并、滚动/内容/主题失效机制、多种 source 输出、不同效果不同 downsample、Rim mask 几何缓存。

只作高级参考：完整折射 Shader、Telegram 特定 View 树和 RecyclerView 集成、Telegram 内部 Blur3 管线。

不应直接照搬：Telegram 内部依赖和大量项目耦合代码；未确认完整许可与依赖边界就复制整段实现；认为 Android RenderNode 可捕获任意 Surface。

---

## 4. liquid-glass-react — Web 位移图与边缘折射参考

### 4.1 项目入口

- 仓库：https://github.com/rdev/liquid-glass-react
- README：https://github.com/rdev/liquid-glass-react/blob/master/README.md
- 核心源码：https://github.com/rdev/liquid-glass-react/blob/master/src/index.tsx
- Demo：https://liquid-glass.maxrovensky.com

### 4.2 它的实现方式

它不是普通 backdrop-filter: blur()。主要路线：
1. 生成 displacement map；
2. 用 SVG Filter 的 feDisplacementMap 偏移背景采样；
3. 分别处理 R/G/B 通道；
4. 合成产生色差；
5. 用边缘 mask 把色差限制在玻璃边缘；
6. 中心区域保持更干净；
7. 另加 CSS backdrop-filter 做 blur 和 saturation；
8. 鼠标/按压事件改变组件交互状态。

### 4.3 关键参数

| 参数 | 影响 | 我们如何看待 |
|---|---|---|
| displacementScale | 背景位移幅度 | 决定折射强度，过大会明显扭曲 |
| blurAmount | 背景模糊程度 | 需和位移独立调节 |
| saturation | 背景色彩饱和度 | 默认值较高时容易偏艳 |
| aberrationIntensity | RGB 色差强度 | 仅作为高级效果，默认低/关闭 |
| elasticity | 鼠标/按压交互弹性 | 可参考响应曲线，不直接搬 CSS 动画 |
| mode | standard/polar/prominent/shader 位移模式 | 不同 displacement map，不是不同磨砂材质 |

### 4.4 自写最小 CSS 玻璃基底

~~~css
.glass {
  background: rgb(255 255 255 / 14%);
  -webkit-backdrop-filter: blur(18px) saturate(115%);
  backdrop-filter: blur(18px) saturate(115%);
  border: 1px solid rgb(255 255 255 / 24%);
}
~~~

逐行解释：
- background：给玻璃表面加轻微染色；它本身不做模糊。
- -webkit-backdrop-filter：为使用 WebKit 前缀的浏览器声明背景滤镜。
- backdrop-filter：对元素背后可见内容做模糊和饱和度调整；不是模糊玻璃内部文字。
- blur(18px)：控制背景漫射强度。
- saturate(115%)：轻微增强透过玻璃看到的色彩；若颜色过艳应降低或设为 100%。
- border：仅用细线界定边缘，不应做成厚重白框。

### 4.5 为什么不能直接搬到 Android

SVG Filter 的 feDisplacementMap、浏览器合成层和 CSS backdrop-filter 与 Android Compose/AGSL 不是同一套 API。可借鉴位移图、边缘 mask、通道分离和交互弹性；实现必须在 Android Shader/纹理输入链路中重新设计。

### 4.6 对我们的取舍

借鉴：边缘位移和中心区域分离、多种位移图对比、把 blur/saturation/dispersion/elasticity 分开控制、鼠标/按压状态反馈。

避免：高饱和与强色差作为默认效果；把 Web demo 当作 Android 性能证据；把液态折射误认为真实磨砂。

---

## 5. 我们自己的材质方向：从研究到可验证预设

这些名称是本项目内部预设，不是上游项目产品名称。

| 内部预设 | 独立组成 | 目的 | 当前优先级 |
|---|---|---|---|
| Neutral Frost | 背景漫射 + 极轻中性色调 | 最自然的基础磨砂 | P0 |
| Soft White Glass | 中等漫射 + 低强度白色 Tint | 轻盈明亮的透明白玻璃 | P0 |
| Adaptive Frost | 漫射 + 环境亮度/对比度响应 | 随背景变化但不跳变 | P1 |
| Fine Grain Frost | 漫射 + 稳定低强度噪声 | 减少数字化平滑感 | P1 |
| Progressive Frost | 空间遮罩控制漫射强度 | 自然淡出和页面融合 | P1 |
| Edge-lit Frost | 漫射 + 极细边缘光 + 柔和阴影 | 轻微厚度与层次 | P2 |
| Optical Lens | SDF 折射 + 可选色差 | 液态光学实验 | P3 |

## 6. 统一实验记录格式

每个实验记录：实验 ID/日期/commit；设备、Android 版本、分辨率、刷新率；背景类型和原图；玻璃尺寸、圆角、位置；Blur 半径和采样倍率；Tint 颜色与 alpha；Saturation、Noise、Rim、Refraction；是否启用自适应亮度；视觉观察；平均帧时间、P90/P95、GPU/CPU、内存、温度；证据状态；保留/调整/否决决策。

## 7. 不能忘记的关键结论

1. 背景采样是第一道门槛。
2. 漫射是磨砂感核心，不是透明白色覆盖层。
3. 自适应亮度是参数控制，不是自动光线追踪。
4. 5×5 采样是低成本起点，不是最终结论。
5. Haze 是效果系统；Backdrop 是自定义光学实验库；Telegram 是产品工程架构；React 项目是 Web 位移视觉参考。
6. 折射和色差必须独立于基础磨砂。
7. 未经编译、运行、设备测试的代码必须如实标记。
