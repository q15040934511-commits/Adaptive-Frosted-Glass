# Android Compatibility Matrix

[简体中文](COMPATIBILITY_MATRIX.md) | [English](../README.en.md)

## 1. Purpose

兼容性需要区分 API 是否存在、设备是否支持、当前窗口是否满足条件，以及实际视觉输出是否符合预期。单独检查 Build.VERSION 只能回答其中一部分。

## 2. API Capability Matrix

| Platform range | Relevant capability | Project implication |
| --- | --- | --- |
| API 33+ | RuntimeShader / AGSL | 可研究自定义像素处理 |
| API 31–32 | RenderEffect and window blur platform APIs | 可测试 View 内容效果与窗口模糊条件 |
| API 30 and below | 不具备上述 API 路径 | 需要替代方案或静态降级 |

API 存在不代表任意设备、窗口和场景都能使用同一种效果。

## 3. Runtime Capability Checks

- 检查系统版本。
- 检查目标窗口与主题配置。
- 检查背景输入是否可用。
- 在实体设备上验证实际输出。
- 记录系统动画、节能模式和热状态对表现的影响。
- 不支持时明确切换到 fallback，而不是显示空白或错误材质。

## 4. Device Matrix Template

| Device | Android / API | GPU | UI framework | Background source | Renderer | Result |
| --- | --- | --- | --- | --- | --- | --- |
| TBD | TBD | TBD | TBD | TBD | TBD | Not tested |

## 5. Compatibility Scenarios

- Activity 全屏与非全屏；
- Dialog / Popup；
- 横竖屏切换；
- 分屏与窗口尺寸变化；
- 页面滚动；
- 系统字体放大；
- 深色模式；
- 低电量与节能模式；
- 前后台切换；
- 页面销毁和重建。

## 6. Fallback Levels

**Level 0 — Full path:** 背景输入、漫射和表面响应均可用。

**Level 1 — Reduced path:** 使用较低成本的模糊或简化材质。

**Level 2 — Static material:** 使用清晰的半透明表面、轻微阴影和可靠文字对比。

**Level 3 — Plain surface:** 取消玻璃装饰，优先保证内容可读与交互正确。

## 7. Release Gate

发布前必须列出实际测试设备、系统版本、失败设备和降级表现。不能以单台设备通过测试推导全 Android 兼容。
