# Android Backdrop Capture Analysis

[简体中文](BACKDROP_CAPTURE.md) | [English](../README.en.md)

## 1. Why Capture Comes First

真正的局部磨砂玻璃需要对玻璃区域后方内容进行采样和漫射。Shader 只能处理它收到的输入，不能凭空读取任意屏幕像素。因此，背景采集是架构问题，不是 Shader 技巧。

## 2. Rendering Layers to Identify

### Ordinary View

普通 View 由 View 系统参与绘制。是否可以通过应用控制的绘制或缓存路径取得背景，取决于视图层级、硬件加速、绘制时机和具体实现。不能假设对根 View 调用一次绘制就覆盖所有独立 Surface。

### SurfaceView

SurfaceView 使用独立 Surface 合成路径。它的内容可能不在普通 View 层级的绘制结果中。任何截图或离屏渲染方案都必须单独验证是否包含该 Surface。

### TextureView

TextureView 将内容以纹理方式参与 View 合成，能力与 SurfaceView 不同，但仍需检查更新频率、变换矩阵和采样时序。

### Camera Preview

相机预览通常由专门预览组件和相机管线提供。不能在未经验证的情况下将其视为普通背景 View。相机实时画面还涉及帧率、旋转、裁剪和隐私边界。

### Video / Web Content

视频播放器、WebView 和自定义渲染视图可能有各自的 Surface 或纹理路径。逐一验证，不以组件名称推断内部实现。

## 3. Capture Questions

- 输入像素来自哪个组件？
- 输入是否包含玻璃区域本身？
- 捕获发生在绘制前还是绘制后？
- 是否存在一帧或多帧延迟？
- 输入尺寸是否远大于玻璃区域？
- 方向、缩放、裁剪和窗口 inset 是否一致？
- 输入色彩空间和 alpha 是否明确？
- 是否需要持续更新？
- 资源由谁创建、持有和释放？
- 页面销毁、旋转和后台切换时如何处理？

## 4. Avoiding Recursive Capture

如果捕获内容已经包含玻璃效果，再把它作为玻璃背景输入，就可能出现递归叠加或视觉反馈。架构应明确区分原始背景层与玻璃合成层，捕获来源不能含有自身最终结果。

## 5. Capture Cost Model

背景采集的成本不止一次 draw call。还可能包括：
- 像素复制；
- GPU/CPU 同步；
- 纹理上传；
- 分辨率缩放；
- 缓存分配；
- 图像格式或色彩空间转换；
- 资源等待和跨线程协调。

应优先减少处理面积、避免不必要的 CPU readback，并尽可能复用资源。具体优化需以真实测量为依据。

## 6. Minimal Feasibility Test

建立独立测试页面，背景分别放置普通 View、SurfaceView、TextureView 和相机预览（若目标应用确实使用）。每种场景用明显不同的色块和运动内容作为标记，检查玻璃输入是否完整、同步且没有自我捕获。

## 7. Exit Criteria

只有当背景输入来源、覆盖范围、更新时序、坐标映射和资源生命周期均有明确记录，才进入高质量模糊与 Shader 优化阶段。
