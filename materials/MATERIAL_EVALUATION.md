# Material Evaluation Framework

[简体中文](MATERIAL_EVALUATION.md) | [English](../README.en.md)

## 1. Visual Target

本项目追求清透、柔和、真实的磨砂玻璃。评价重点是背景漫射和表面层次是否自然，不以高亮、彩虹折射或夸张动态作为主要质量指标。

## 2. Diffusion Quality

观察三个层次：
- 高频细节是否被适度柔化；
- 中尺度形状是否仍能辨认；
- 大尺度明暗关系是否保留。

若所有层次都被抹平，表面容易像一块不透明乳白板。若细节几乎没有变化，则更像普通透明覆盖层。

测试时不要只看一张静态图。移动背景、滚动列表和高对比细线可以暴露拖影、采样不足和模糊边界问题。

## 3. Surface Tint

中性白、暖白和冷白应分别测试。颜色过强会改变背景整体色相，令玻璃显得像有色塑料。

建议将表面色调作为单独变量。不要同时调整 blur radius、alpha、grain 和 edge highlight，否则无法判断哪项改变产生影响。

## 4. Transparency and Contrast

透明度需要同时满足材质观感与前景可读性。不能只为了“更透明”而让小字号失去对比。

对每个背景场景，记录正文、次要文字、图标和焦点状态。高亮背景与深色背景应分别检查。

## 5. Microtexture

理想颗粒应当：
- 强度低；
- 空间分布稳定；
- 不形成明显格子或条带；
- 不随帧随机闪动；
- 不显著污染白色表面；
- 在正常观看距离不抢夺内容注意力。

颗粒并非必须组件。如果无颗粒效果更干净，就应保留关闭状态。

## 6. Edge Response

边缘可以通过微弱高光、内侧暗部或外部阴影建立层次。边缘效果应随背景明暗保持克制，不能形成一圈明显白线。

评价方式：浅背景、深背景、渐变背景分别观察；将边缘效果关闭作为对照；检查圆角处是否有锯齿、亮边断裂或模糊溢出。

## 7. Motion Stability

动态背景的材质变化应连续，不应因亮度采样抖动而忽明忽暗。自适应参数需要平滑与限制，避免对每一帧的小变化作剧烈反应。

需要记录：
- 背景变化到材质响应的延迟；
- 表面亮度变化幅度；
- 运动边缘是否拖影；
- 颗粒是否固定；
- 滚动停止后是否恢复稳定。

## 8. Scoring Rubric

每项以 1–5 分记录，并附截图和解释。分数不能替代原始观察。

| Dimension | 1 | 3 | 5 |
| --- | --- | --- | --- |
| Diffusion | 几乎无漫射或过度糊化 | 基本自然 | 层次保留且柔化恰当 |
| Tint | 明显色块 | 大体协调 | 轻盈且不污染背景 |
| Readability | 内容难辨 | 大部分可读 | 各层级清晰 |
| Grain | 噪点突出 | 可察觉但可接受 | 细腻稳定或合理关闭 |
| Edge | 塑料描边 | 有一定层次 | 克制、连续、自然 |
| Motion | 闪动或拖影明显 | 偶有瑕疵 | 稳定跟随背景 |

## 9. Evaluation Record

~~~text
Material ID:
Build commit:
Device / API:
Background scene:
Blur route:
Tint parameters:
Grain parameters:
Edge parameters:
Readability notes:
Motion notes:
Performance reference:
Score by dimension:
Reviewer:
Conclusion:
Open questions:
~~~

## 10. Anti-Patterns

- 单纯增加模糊半径来追求高级感。
- 用高不透明白色遮罩假装磨砂。
- 使用强颗粒掩盖模糊质量不足。
- 用粗白边模拟玻璃厚度。
- 只在暗背景上调参。
- 忽略小字号和系统字体放大。
- 将静态截图表现等同于动态交互质量。
