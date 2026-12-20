# Reproducible Test Protocol

[简体中文](TEST_PROTOCOL.md) | [English](../README.en.md)

## 1. Purpose

本文件规定如何判断磨砂玻璃原型是否改善视觉质量，以及是否带来可接受的性能成本。没有实际记录的数据不得填写为测试结果。

## 2. Test Environment Record

| Field | Value |
| --- | --- |
| Test ID | 唯一编号 |
| Git commit | 被测代码提交 |
| Device | 完整设备型号 |
| Android version / API | 实际系统版本 |
| Display refresh rate | 测试刷新率 |
| Build type | Debug / Release |
| UI framework | XML / Compose / Hybrid |
| Renderer | Window blur / RenderEffect / AGSL / other |
| Background source | 实际输入来源 |
| Screen brightness | 测试亮度或自动亮度状态 |
| Thermal state | 测试开始与结束状态 |

## 3. Visual Test Scenes

至少准备以下背景：

1. **Flat light**：浅色纯色背景，检查表面是否变成不自然白块。
2. **Flat dark**：深色纯色背景，检查边缘和色调。
3. **High detail**：文字、细线和密集图案，检查漫射强度。
4. **High saturation**：高饱和颜色，检查颜色污染。
5. **Gradient**：平滑渐变，检查条带和色阶。
6. **Motion**：缓慢移动内容，检查更新延迟和拖影。
7. **Mixed contrast**：明暗区域同时存在，检查自适应稳定性。

同一场景必须在相同尺寸、亮度和截图条件下比较。

## 4. Visual Variants

每个场景至少记录：

- V0：无玻璃效果的原始背景；
- V1：静态半透明表面；
- V2：系统或自定义漫射；
- V3：漫射加表面色调；
- V4：漫射、色调与低强度稳定颗粒；
- V5：完整边缘处理。

每次只增加一个主要变量，避免无法判断改善来自哪里。

## 5. Performance Metrics

记录而不是猜测：

- 平均帧时间；
- P50、P90、P95、P99 帧时间（若测量工具可提供）；
- 掉帧或卡顿次数；
- CPU 与 GPU 使用情况（工具可用时）；
- Java/Kotlin heap 与图形内存变化；
- 连续运行期间内存是否持续增长；
- 测试前后的热状态；
- 不同玻璃区域尺寸下的变化。

性能比较必须在相同设备、场景、刷新率和构建类型下进行。

## 6. Accessibility and Readability

检查正文和小字号在浅色、深色背景上是否可读；图标边缘是否被背景干扰；焦点、按下、禁用状态是否清晰；玻璃层是否遮挡触控区域；系统字体放大后布局是否正常；高对比度或减少动态效果设置下是否有合理表现。

## 7. Result Template

| Test ID | Device / API | Variant | Scene | Frame metrics | Memory | Visual result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | Not measured | Not measured | Not evaluated | Not run |

## 8. Pass / Fail Rules

测试开始前先定义目标设备和可接受预算。不要在看到结果后再调整标准以迁就某个方案。

失败条件示例：背景输入不完整或不同步；动态场景明显闪烁或拖影；文字可读性下降；连续运行出现持续内存增长；性能成本超过预先设定预算；低版本降级后层级混乱或内容不可读。

## 9. Reproducibility Package

每个完成的实验至少保存原型源码与 commit、构建环境、测试设备和系统版本、原始背景素材、对照截图或录屏、原始性能记录、测试步骤、结论和未解决问题。

## 10. Current Test Status

当前没有本仓库原型的实体设备测试数据。因此所有测试表格保持 TBD / Not measured，不得填写推测的帧率、耗电量或温度数据。
