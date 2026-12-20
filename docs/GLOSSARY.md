# Rendering Glossary

[简体中文](GLOSSARY.md) | [English](../README.en.md)

| Term | 中文解释 | Project-specific note |
| --- | --- | --- |
| Backdrop | 玻璃后方的背景画面 | 必须明确输入来源 |
| Backdrop blur | 对后方背景进行模糊 | 不等于模糊当前 View 自身 |
| Diffusion | 漫射、柔化 | 需要保留空间层次 |
| Tint | 表面染色 | 透明度和颜色共同决定效果 |
| Alpha | 透明度通道 | 需明确预乘 alpha 约定 |
| RenderEffect | Android 图形效果 API | 处理对象取决于设置位置 |
| RuntimeShader | Android 运行时 Shader API | API 33+ |
| AGSL | Android Graphics Shading Language | 需要有效输入纹理 |
| SurfaceView | 使用独立 Surface 的视图 | 普通 View 绘制采集可能不包含它 |
| TextureView | 以纹理方式参与 View 合成的视图 | 仍需验证时序和变换 |
| Downsampling | 降采样 | 降低像素量但损失细节 |
| Upsampling | 升采样 | 可能引入软化或块状感 |
| Separable blur | 可分离模糊 | 以多个一维 pass 近似二维卷积 |
| Kernel | 卷积核 | 决定采样权重分布 |
| Sigma | 高斯标准差参数 | 不同 API 的 radius 定义需区分 |
| Texture bandwidth | 纹理带宽 | 影响 GPU 读写成本 |
| Frame time | 单帧耗时 | 应结合刷新率和分位数分析 |
| Jank | 卡顿 | 不能只看平均帧时间 |
| Grain | 细颗粒纹理 | 本项目倾向低强度、空间稳定 |
| Crawling noise | 逐帧变化的噪声闪动 | 需要避免 |
| Fallback | 降级路径 | 不支持高级效果时保持可读 |
| Color space | 色彩空间 | 影响模糊和颜色混合结果 |
| Premultiplied alpha | 预乘透明度 | 影响半透明边缘合成 |
| Frame synchronization | 帧同步 | 背景与前景需要时间一致 |
