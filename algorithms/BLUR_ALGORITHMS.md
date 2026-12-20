# Blur Algorithm Research

[简体中文](BLUR_ALGORITHMS.md) | [English](../README.en.md)

## 1. Problem Definition

模糊的目标是控制背景细节的空间扩散，而不是单纯追求最大半径。不同算法在质量、采样次数、边缘行为和性能方面有不同取舍。本文建立候选算法研究框架，具体实现与性能结论仍需实验。

## 2. Box Blur

Box blur 在局部邻域内进行均值计算。概念简单，适合解释局部平均，但单次大窗口直接采样可能成本较高，也可能产生不够自然的视觉结果。

研究问题：
- 水平与垂直分离处理是否能降低采样成本？
- 多次小半径处理与一次大半径处理的视觉差异？
- 边界处如何处理缺失采样？
- 降采样后再模糊是否引入明显块状感？

## 3. Gaussian Blur

Gaussian blur 根据距离对采样加权，中心像素权重较高，距离越远权重通常越低。它常用于柔和的漫射效果，但核大小、sigma、采样策略和执行分辨率会影响成本。

研究变量：
- sigma 与核范围；
- separable implementation；
- downsample / upsample；
- 采样纹理过滤；
- 边界模式；
- 颜色空间中的计算方式。

不能只比较名义半径。不同实现的 radius 与 sigma 定义可能不同。

## 4. Separable Blur

二维高斯核在适用条件下可分解为水平与垂直两次一维处理。这样可以减少直接二维卷积的采样工作，但需要中间结果或额外 pass。

需测量：
- 两次 pass 的开销；
- 中间纹理读写；
- 目标区域裁剪；
- 纹理格式；
- 与单 pass 近似方案的画质差异。

## 5. Downsample / Upsample

先降低背景分辨率再模糊，可能降低像素处理量。代价是细节损失、边缘软化和小区域采样误差。

对照组：
- 原分辨率处理；
- 1/2 尺寸；
- 1/4 尺寸；
- 其他按目标区域计算的尺寸。

这些比例仅为实验档位，不是推荐默认值。应在高频纹理、细线和动态背景上检查。

## 6. Edge Handling

常见边界模式包括 clamp、repeat 和 mirror 等。对于圆角玻璃，模糊采样区域需要比最终可见区域留出足够边界，否则可能出现透明边缘、颜色拉伸或背景漏出。

记录：
- 采样区域扩展范围；
- 最终 mask；
- 圆角裁剪顺序；
- 边缘像素 alpha；
- 背景颜色外溢情况。

## 7. Color-Space Considerations

模糊涉及颜色平均。若直接在非线性编码空间处理，可能产生与线性光计算不同的结果。必须明确输入纹理的色彩空间和目标合成空间，并用渐变、白黑边界和高饱和场景对比。

## 8. Algorithm Comparison Template

| Variant | Kernel | Resolution | Passes | Quality | GPU time | Memory | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| B-00 | None | Full | 0 | Baseline | Not measured | Not measured | Reference |
| B-01 | Box | Full | TBD | Not evaluated | Not measured | Not measured | Candidate |
| B-02 | Gaussian | Full | TBD | Not evaluated | Not measured | Not measured | Candidate |
| B-03 | Separable Gaussian | Full | 2+ | Not evaluated | Not measured | Not measured | Candidate |
| B-04 | Gaussian | Downsampled | TBD | Not evaluated | Not measured | Not measured | Candidate |

## 9. Decision Rule

选择视觉效果满足目标、性能预算可接受、边缘稳定且实现复杂度可维护的方案。没有真实测试前不宣布某种算法在 Android 上必然最快。
