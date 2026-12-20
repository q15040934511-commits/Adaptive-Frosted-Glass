# Rendering Performance Model

[简体中文](PERFORMANCE_MODEL.md) | [English](../README.en.md)

## 1. Purpose

本文件建立性能分析框架。它不提供未经测量的帧率、功耗或内存数字。任何数字必须来自具体设备、构建和测试场景。

## 2. Main Cost Categories

### Pixel Area

处理面积越大，通常需要处理的像素越多。局部玻璃区域与全屏模糊的成本可能差异显著。实验需记录实际处理尺寸，而不是只记录屏幕分辨率。

### Blur Work

模糊可能由多次采样、分离方向处理、降采样或系统合成实现。不同算法的采样成本和质量不同。不能只根据“半径”比较两种实现。

### Texture Bandwidth

背景纹理读取、写入和中间缓冲区会占用内存带宽。多个全尺寸中间纹理可能比一个简单颜色计算更昂贵。

### Synchronization

CPU 与 GPU 的同步、像素回读和纹理上传可能造成流水线停顿。减少同步点通常比微调单条 Shader 指令更重要。

### Allocation and Lifecycle

每帧分配 Bitmap、数组或图形资源可能增加 GC 和资源压力。应尽量复用资源，并在尺寸变化时明确重建时机。

## 3. Optimization Order

1. 限制玻璃区域的处理范围。
2. 先确认是否真的需要每帧更新。
3. 检查是否存在重复捕获或重复模糊。
4. 比较适当降采样后的质量和性能。
5. 减少不必要的纹理读写与格式转换。
6. 管理资源生命周期，避免持续分配。
7. 再评估 Shader 计算细节。

优化顺序应通过 profiler 结果调整，不把经验规则当作普遍定律。

## 4. Measurement Plan

- 使用相同设备和相同构建类型。
- 固定屏幕刷新率和亮度条件，记录无法固定的因素。
- 记录冷启动与稳定运行阶段。
- 记录短时和持续运行结果。
- 分别测量静态背景、滚动背景和动态视频/相机背景。
- 使用系统性能工具记录帧时间和卡顿。
- 记录内存趋势，而不是只看某一瞬间。
- 记录热状态变化。
- 每次测试关联代码 commit。

## 5. Frame-Time Interpretation

平均帧时间可能掩盖偶发卡顿，因此尽可能记录分位数和慢帧分布。将测试时的刷新率、动画负载、背景复杂度和设备温度写清楚。不同刷新率下的帧预算不同，不应直接横向比较未注明条件的数据。

## 6. Memory Checklist

- 是否每帧生成新 Bitmap？
- 是否重复创建 RenderEffect 或 RuntimeShader？
- 中间纹理是否可以复用？
- 尺寸改变时旧资源是否及时释放？
- 页面退出后是否仍保留引用？
- 连续滚动或切换页面时内存是否持续增长？

## 7. Performance Result Table

| Build | Device / API | Scene | Region size | Update mode | P50 | P95 | Jank | Memory delta | Thermal |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | Not measured | Not measured | Not measured | Not measured | Not measured |

## 8. Performance Claims Policy

没有原始测量记录，不得写“60 FPS 稳定”“几乎不耗电”“低端机无压力”或类似结论。应写明“尚未测量”或“仅在某设备某场景观察到”。
