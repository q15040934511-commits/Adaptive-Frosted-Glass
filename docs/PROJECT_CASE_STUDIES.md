# Project Case Studies

[简体中文](PROJECT_CASE_STUDIES.md) | [English](../README.en.md)

> **源码级案例研究。** 本文把背景采集、漫射、染色、渐进模糊、颗粒、折射、边缘光和 GPU 管线分开研究。每个案例都说明输入、处理、输出、代码、适用场景、限制，以及对本项目的借鉴结论。

## 0. 先区分六种不同的东西

| 类型 | 核心机制 | 视觉结果 | 主要用途 |
|---|---|---|---|
| 真实背景磨砂 | 采集后方内容，再做模糊 | 背景仍可辨认，细节柔化 | 毛玻璃基础 |
| 染色磨砂 | 背景模糊 + 半透明色层 | 颜色统一、背景不抢眼 | 提升层次与可读性 |
| 渐进模糊 | 模糊强度随位置变化 | 一端清晰、一端朦胧 | 滚动边缘和过渡 |
| 颗粒磨砂 | 叠加稳定微噪声 | 表面更细腻，减少数字感 | 大面积渐变和纯色 |
| 光学/液态玻璃 | 折射、色散、边缘光 | 边缘弯曲，像透镜 | 高级视觉和交互 |
| 自建 GPU 管线 | 共享背景纹理 + 多个处理阶段 | 多种效果可组合 | 多玻璃层和精细控制 |

B、C、D 通常是在真实背景采样和漫射基础上增加表面特征；E 是不同的光学表现；F 是渲染架构，不是单独一种材质。

## 1. Haze — Compose 背景采集与材质化效果

- 项目：[chrisbanes/haze](https://github.com/chrisbanes/haze)
- 重点源码：[README](https://github.com/chrisbanes/haze/blob/main/README.md)、[haze-blur](https://github.com/chrisbanes/haze/tree/main/haze-blur)、[haze-glass](https://github.com/chrisbanes/haze/tree/main/haze-glass)
- 定位：Compose Multiplatform 视觉效果库。Haze 2 将背景采集、Blur、Glass、自定义效果拆成模块。

### 它能提供什么帮助

Haze 最值得研究的是把“背景来源”和“显示模糊的玻璃层”分开：

1. hazeSource(state) 标记可采集的背景。
2. rememberHazeState() 在来源与效果层之间共享状态。
3. hazeBlur(input = HazeInput.Sources(...)) 显示指定来源的模糊结果。
4. HazeBlurStyle 集中管理模糊半径等样式。
5. hazeGlass 是另一条光学材质路线，包含折射、深度模糊、染色、光照和高光，不能与普通 Blur 混为一谈。

### 最小使用代码

~~~kotlin
val hazeState = rememberHazeState()
val style = remember {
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
            style = style
        )
    )
}
~~~

**代码效果：**图片被登记为背景来源；覆盖层从这个来源读取画面并显示模糊结果。它不是把覆盖层自己的文字模糊掉。

### 值得借鉴的设计

- 来源与显示层分离，避免玻璃错误地采样自身。
- 一个来源可以服务多个效果层；但玻璃区域越多，渲染成本越需要测量。
- 样式对象可复用，让顶部栏、卡片、底栏共享一套参数。
- Haze 区分 HazeInput.Sources（已登记背景）与 HazeInput.Content（modifier 自己的内容），这能避免“自模糊”和“背景模糊”概念混乱。
- 官方文档指出 Android CameraX 需要 PreviewView.ImplementationMode.COMPATIBLE；SurfaceView 不能按普通 Compose 图层方式捕获。

### 限制与本项目结论

Haze 不是零成本，也不能保证采集所有独立 Surface。集成前要锁定版本并检查 Compose、Kotlin、SDK 兼容性。

<badge color="success">优先借鉴</badge> **先学习它的背景来源管理、采样层级和样式复用。** 对我们的工作台，黑/白/照片背景都应是独立 source，玻璃预览是 overlay。暂不建议未经验证就引入整套依赖。

---

## 2. Cloudy — 自模糊、背景模糊、渐进模糊

- 项目：[skydoves/Cloudy](https://github.com/skydoves/Cloudy)
- 重点源码：[README](https://github.com/skydoves/Cloudy/blob/main/README.md)、[项目源码](https://github.com/skydoves/Cloudy/tree/main)
- 定位：Compose 跨平台表面效果库，包含 Self blur、Backdrop blur、Liquid Glass 和 Mirage shader。

### 它能提供什么帮助

| 功能 | 处理对象 | 结果 | 研究价值 |
|---|---|---|---|
| Modifier.cloudy(radius) | 当前 Composable 自己 | 自身变模糊 | 学习自模糊，不能冒充背景磨砂 |
| Modifier.sky(sky) + cloudy(sky=...) | 指定背景来源 | 玻璃区域显示背后内容模糊 | 真正 backdrop blur |
| CloudyProgressive | 模糊强度的空间分布 | 从清晰渐变到模糊 | 滚动边缘和渐隐玻璃 |
| liquidGlass | 背景光学表现 | 折射与色散 | 透镜式玻璃 |
| mirage | 自定义 shader | 可编排特殊光学效果 | 扩展研究 |

### 背景模糊代码

~~~kotlin
val sky = rememberSky()

Box(Modifier.fillMaxSize()) {
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        modifier = Modifier.sky(sky)
    ) {
        items(posters) { poster -> GridPosterItem(poster) }
    }

    Box(
        Modifier.fillMaxWidth().height(56.dp).cloudy(
            sky = sky,
            radius = 20,
            tint = Color.White.copy(alpha = 0.3f)
        )
    ) {
        Text("Frosted Glass App Bar")
    }
}
~~~

**效果解释：**网格成为背景来源；上方栏读取这份背景快照，模糊后裁切到自身区域，并叠加 30% 白色染色。radius 改变背景细节柔化程度；tint alpha 改变表面颜色覆盖强度。两者必须分开实验。

### 渐进模糊代码

~~~kotlin
Modifier.cloudy(
    sky = sky,
    radius = 25,
    progressive = CloudyProgressive.TopToBottom()
)
~~~

**效果解释：**模糊从上向下渐弱，不再是整块区域强度一致。适合让顶部导航与页面自然融合。

### 值得借鉴的设计

- 三段式背景结构：rememberSky、Modifier.sky、Modifier.cloudy。
- 渐进遮罩：同样最大半径，空间遮罩不同，视觉结果也会明显不同。
- CloudyState 区分 GPU 已应用、CPU 已捕获、仅显示遮罩、加载和错误，适合做诊断信息。
- 圆角裁切必须和模糊区域同步，否则可能出现矩形模糊溢出。
- 官方文档区分 Android 31+ GPU RenderEffect 与旧版本 CPU 路线；Self blur 的支持情况不能拿来推断 Backdrop blur。

### 限制与本项目结论

Cloudy 的 Self blur 与 Backdrop blur 是不同 API；CPU fallback 有位图捕获成本，GPU 路径也不是免费。

<badge color="success">优先借鉴</badge> **重点借鉴渐进模糊、形状裁切和状态反馈。** 折射/色散应放入高级实验页，默认关闭。

---

## 3. BlurView — Android View 层级的背景采集

- 项目：[Dimezis/BlurView](https://github.com/Dimezis/BlurView)
- 重点源码：[README](https://github.com/Dimezis/BlurView/blob/master/README.md)、[PreDrawBlurController.java](https://github.com/Dimezis/BlurView/blob/master/library/src/main/java/eightbitlab/com/blurview/PreDrawBlurController.java)、[BlurView.java](https://github.com/Dimezis/BlurView/blob/master/library/src/main/java/eightbitlab/com/blurview/BlurView.java)
- 定位：Android View 系统中的动态背景模糊组件。

### 它能提供什么帮助

BlurView 指定 BlurTarget 作为背景来源，在合适的绘制时机取得目标 View 层级画面，再把模糊结果画在自身背景区域；BlurView 的子内容不会一起被模糊。

### 最小使用代码

~~~kotlin
val blurView = findViewById<BlurView>(R.id.blurView)
val target = findViewById<BlurTarget>(R.id.blurTarget)

blurView.setupWith(target)
    .setBlurRadius(18f)
~~~

**效果解释：**BlurView 以 target 为采集目标，按半径显示模糊背景。View 层级必须避免 target 包含正在采样它的同一个 BlurView，否则会形成循环采集。

### 源码值得研究的地方

- PreDrawBlurController 的核心思路是在绘制前把 root View 层级绘制到可复用内部画布/Bitmap，再执行模糊并显示。
- 复用内部缓冲区比每帧新建 Bitmap 更合理，可减少分配和 GC 压力。
- 项目区分 API 31+ RenderEffect、API 29–30 OpenGL、较旧系统的旧路径；不同算法的大半径结果不保证完全一致。
- README 专门讨论 SurfaceView、TextureView、VideoView、MapFragment、GLSurfaceView 等特殊内容，说明普通 View 截图不是万能输入。

### 限制与本项目结论

它主要面向 Android View 层级，不是 Compose 项目的天然首选。独立 Surface、视频和地图内容要单独验证。

<badge color="success">架构参考</badge> **重点学习采集生命周期、缓冲区复用和特殊 Surface 限制。** 若工作台核心采用 Compose，不应仅因 BlurView 知名就强行引入。

---

## 4. compose-glass — 边缘折射、灯光与交互式光学玻璃

- 项目：[angelomarzocchi/compose-glass](https://github.com/angelomarzocchi/compose-glass)
- 重点源码：[Glass.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/Glass.kt)、[GlassShaders.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/GlassShaders.kt)、[PlainGlass.kt](https://github.com/angelomarzocchi/compose-glass/blob/main/glass/src/main/kotlin/io/github/angelomarzocchi/glass/PlainGlass.kt)
- 定位：Jetpack Compose 的 AGSL 光学玻璃实现，从清透到磨砂提供边缘折射、色散、边缘光、阴影和交互光照。

### 它能提供什么帮助

| 机制 | 视觉效果 | 研究价值 |
|---|---|---|
| Rim refraction | 边缘附近背景弯曲、放大 | 模拟玻璃厚度 |
| Chromatic dispersion | 边缘轻微色彩分离 | 研究克制的色散 |
| Hairline / rim light | 边缘细窄高光 | 让轮廓从背景中分离 |
| Soft shadow | 玻璃下方柔和投影 | 建立悬浮层级 |
| Engraved content | 图标文字像嵌在玻璃内部 | 内容与材质融合 |
| Lamp / selection light | 手指或选中项在玻璃内部发光 | 交互反馈 |
| Stretch | 玻璃随触摸拉伸再弹回 | 弹性动画 |

### 最小使用代码

~~~kotlin
val backdrop = rememberGlassBackdrop()

Box {
    PageContent(
        Modifier.glassBackdrop(backdrop)
    )

    GlassSurface(
        backdrop = backdrop,
        material = GlassMaterial.matte(dark = false),
        modifier = Modifier.align(Alignment.BottomCenter)
    ) {
        Text("Glass surface")
    }
}
~~~

**效果解释：**页面内容被记录到 backdrop；玻璃作为同一父容器中的兄弟层显示在页面上方。GlassMaterial.matte 选择偏磨砂的材质预设。玻璃不能放进它自己正在采集的页面层里。

### Shader 参数分别改变什么

- frost：对玻璃后方页面预模糊；提高后背景细节更柔。
- tint / tintAmount：玻璃本体颜色和染色强度。
- refraction / bevel / falloff：边缘弯曲幅度、宽度和衰减。
- dispersion：边缘色散强度。
- hairline / farHairline / rimGlow：边缘细线与内侧光。
- shadow：玻璃下方阴影。
- saturation：透过玻璃看到的背景颜色饱和度。
- inkDepth / inkReflection：玻璃内部文字和图标的嵌入、反射表现。

GlassShaders.kt 使用 uniform shader content 接收已提供的内容纹理，再通过 uniform 控制形状、边缘、色调、光照和选择状态。**Shader 处理的是传入的纹理，不会凭空读取整个 Android 窗口。**

### 降级方式值得研究

项目把完整 AGSL 效果与 PlainGlass 分开：API 33+ 使用完整 Shader；较低版本使用简化的 Frosted/Tinted 表面。这不是完整折射效果的等价替代。

### 限制与本项目结论

它偏向液态/光学玻璃，不是中性柔和磨砂的直接答案；AGSL 完整效果要求 Android 13 / API 33+；参数过多也会增加调试难度。

<badge color="success">高级效果参考</badge> **借鉴材质参数拆分、边缘光、阴影、触摸光照和优雅降级。** 折射/色散放进高级实验页，默认关闭。

---

## 5. Imla — 自建 GPU 背景管线与多层效果组合

- 项目：[desugar-64/imla](https://github.com/desugar-64/imla)
- 重点源码：[README](https://github.com/desugar-64/imla/blob/main/README.md)、[BlurMatrixBenchmark.kt](https://github.com/desugar-64/imla/blob/main/benchmark/src/main/java/dev/serhiiyaremych/benchmark/BlurMatrixBenchmark.kt)、[BlurredBottomNav.kt](https://github.com/desugar-64/imla/blob/main/app/src/main/java/dev/serhiiyaremych/imla/ui/components/BlurredBottomNav.kt)
- 定位：实验性 Compose/OpenGL 渲染器，将 Compose 内容捕获为共享 HardwareBuffer，再由 OpenGL 处理多个效果区域。

### 它能提供什么帮助

Imla 展示完整的渲染管线：页面捕获为共享背景输入，交给渲染线程；各效果区域从同一份背景采样；按区域执行裁切、模糊和合成；最后输出到 Surface。

### 最小使用代码

~~~kotlin
ImlaHost {
    Box(
        Modifier.fillMaxSize().effectGroup()
    ) {
        FeedContent()

        TopBar(
            Modifier.effectLayer {
                backdropBlur(radius = 12.dp)
                tint(Color.White.copy(alpha = 0.1f))
                noise(alpha = 0.15f)
                clip(RoundedCornerShape(16.dp))
            }
        )
    }
}
~~~

**效果解释：**ImlaHost 统一管理页面；effectGroup 声明可供效果层采样的背景；TopBar 的 effectLayer 组合背景模糊、白色染色、颗粒和圆角裁切。四种操作可独立增删，便于对照实验。

### 最值得研究的技术细节

- **共享背景输入**：避免每个玻璃层都各自重新捕获整屏。
- **HardwareBuffer**：README 描述 API 29+ 通过 SurfaceControl 提交的路径；较旧 API 使用 Surface blit。这属于实验实现，不代表所有设备通用。
- **GPU 合成**：背景绘制、裁切、分离式模糊和合成组合成渲染流程。
- **多层成本测试**：BlurMatrixBenchmark.kt 测试不同模糊强度、区域大小和同时存在的玻璃层数量。
- **性能归因**：项目区分帧时间与 GL 线程 trace；CPU trace 不是单个 GPU pass 的真实 GPU 时间。

### 为什么重要

漂亮的单块玻璃不代表页面上有四块、六块、八块玻璃时仍然流畅。Imla 的 benchmark 让我们能测量模糊半径、区域面积、层数、Tint、Noise、Clip 对帧时间的影响。

### 限制与本项目结论

Imla 是实验性 GPU 管线，需处理 Surface 生命周期、HardwareBuffer 所有权、线程同步、旋转和设备差异；README 也说明渲染器仍在调优。

<badge color="success">性能与架构重点</badge> **借鉴共享背景、分层合成和 benchmark 方法，不建议第一阶段照搬整套 OpenGL 渲染器。**

---

## 6. 把案例转化为我们的研究计划

| 目标 | 首选案例 | 应借鉴的能力 | 暂不照搬 |
|---|---|---|---|
| 真实背景采样 | Haze / Cloudy | source 与 overlay 分离 | 全部模块 |
| Compose 背景模糊 | Haze / Cloudy | 背景模糊、圆角裁切、样式复用 | 把自模糊当背景模糊 |
| View 层级兼容 | BlurView | PreDraw 采集、缓冲复用、Surface 边界 | 强行套到 Compose |
| 光学边缘 | compose-glass | hairline、rim light、soft shadow | 默认强折射/色散 |
| 渐进模糊 | Cloudy / Imla | 位置遮罩、渐变强度 | 复杂多 pass |
| 颗粒与复合效果 | Imla | 稳定噪声、Tint/Noise/Clip 对照 | 整套 GPU 管线 |
| 性能测试 | Imla / Haze | 区域大小、模糊强度、玻璃层数矩阵 | 虚构性能数据 |

## 7. 面向 Android 工作台的待实现材质预设

以下是我们自己的实验预设，不是上游项目原有的同名产品：

| 预设 | 组成 | 视觉目标 | 推荐测试背景 |
|---|---|---|---|
| Neutral Frost | 漫射 + 极轻中性色调 | 干净、自然、不发白 | 黑、白、彩色照片 |
| Soft White Glass | 中等漫射 + 柔和白色染色 | 明亮、轻盈 | 暗色和复杂照片 |
| Deep Frost | 较强漫射 + 受控暗色染色 | 深色环境仍有层次 | 黑色、夜景 |
| Progressive Frost | 位置渐变的漫射 | 边缘自然过渡 | 长页面、照片 |
| Fine Grain Frost | 漫射 + 稳定低强度颗粒 | 减少数字平滑感 | 渐变、纯色 |
| Edge-lit Glass | 漫射 + 细边缘光 + 柔和阴影 | 轻微厚度和悬浮感 | 黑白与高反差照片 |
| Optical Lens | 折射 + 轻微色散 + 边缘光 | 透镜式光学效果 | 网格、文字、彩色边缘图 |

每种预设必须提供独立开关：模糊半径、采样质量、色调颜色、透明度、颗粒强度/尺度、渐变方向、圆角、边缘光、阴影、折射、色散。禁止把所有效果绑成一个“玻璃强度”滑块。

## 8. 同一背景下的单变量 HTML/CSS 实验

下面是本仓库独立编写的浏览器实验片段，用于快速理解 CSS backdrop-filter。它不是 Android 原生实现，也不能代替 Compose/AGSL 实测。

~~~html
<div class="scene">
  <div class="glass">
    <h2>Adaptive Frosted Glass</h2>
    <p>Background remains visible through diffusion.</p>
  </div>
</div>
~~~

~~~css
.scene {
  min-height: 320px;
  display: grid;
  place-items: center;
  background:
    radial-gradient(circle at 20% 25%, #e7c6a5, transparent 35%),
    radial-gradient(circle at 80% 70%, #7596a8, transparent 40%),
    linear-gradient(135deg, #202b35, #e7e3dc);
}

.glass {
  width: min(82%, 420px);
  padding: 28px;
  border: 1px solid rgb(255 255 255 / 28%);
  border-radius: 24px;
  background: rgb(255 255 255 / 14%);
  -webkit-backdrop-filter: blur(18px) saturate(115%);
  backdrop-filter: blur(18px) saturate(115%);
  box-shadow: 0 12px 36px rgb(0 0 0 / 12%);
}
~~~

### 逐项解释

- scene 的多层 background：构造大色块、明暗变化和渐变，方便观察背景漫射。
- glass 的半透明 background：表面染色，不负责模糊。
- backdrop-filter: blur(18px)：对玻璃后方可见内容模糊，是核心漫射操作。
- saturate(115%)：提高透过玻璃看到的背景饱和度；过艳时应降低或关闭。
- border：轻微边缘线，帮助界定轮廓。
- box-shadow：建立悬浮层次，不是模糊本身。

**实验顺序：**固定背景和尺寸，先比较无模糊、8px、18px、30px；再固定模糊，比较 0%、8%、14%、22% 染色；最后单独加边缘线、阴影和颗粒。每次只改变一个变量。

## 9. 每个案例都必须回答的研究问题

1. 源码定位：准确仓库、文件路径、关键类/函数和版本或 commit。
2. 输入是什么：采集 View、Compose layer、纹理还是窗口内容？
3. 处理是什么：模糊、色调、颗粒、折射、遮罩、边缘光在哪个阶段完成？
4. 输出是什么：最终视觉变化是什么？
5. 代码解释：参数改变后会发生什么？
6. 优缺点：适合和不适合什么场景？
7. 集成成本：UI 框架、API、依赖、设备、性能和维护成本。
8. 本项目决策：采用、改造、仅参考或暂不采用，说明理由。
9. 证据等级：源码已读、文档已读、样例已构建、目标设备已测试分别标注。
10. 许可证：是代码使用条件之一，不能代替技术研究。

## 10. 证据边界

- 上游 README 与列出的源码路径已用于确认项目定位和公开 API。
- Kotlin 示例是依据公开 API 编写的最小使用示例，不是上游完整源文件的复制。
- HTML/CSS 示例由本仓库独立编写。
- 本文不声称这些项目已集成进 Nova Studio，也不声称已在 iQOO 或其他实体设备完成性能测试。
- 上游项目会更新；正式集成前必须锁定版本/commit，重新核对 API、许可证、兼容性和构建结果。

## 11. 上游入口

- [Haze](https://github.com/chrisbanes/haze)
- [Cloudy](https://github.com/skydoves/Cloudy)
- [BlurView](https://github.com/Dimezis/BlurView)
- [compose-glass](https://github.com/angelomarzocchi/compose-glass)
- [Imla](https://github.com/desugar-64/imla)
- [Android RenderEffect](https://developer.android.com/reference/android/graphics/RenderEffect)
- [Android RuntimeShader](https://developer.android.com/reference/android/graphics/RuntimeShader)
- [AGSL guide](https://developer.android.com/develop/ui/views/graphics/agsl)
