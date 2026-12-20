# Failure Mode and Risk Analysis

[简体中文](FAILURE_ANALYSIS.md) | [English](../README.en.md)

## 1. Purpose

研究项目不仅记录成功路径，也必须预先列出可能失败的环节，避免将问题全部归咎于模糊算法。

## 2. Failure Mode Register

| ID | Failure | Likely cause | Detection | Mitigation |
| --- | --- | --- | --- | --- |
| F-01 | 背景内容缺失 | 独立 Surface 未进入采集结果 | 对照标记场景 | 更换输入路线或使用系统合成能力 |
| F-02 | 画面延迟 | 采集和显示不同步 | 时间戳与运动测试 | 调整更新时序 |
| F-03 | 递归模糊 | 捕获内容包含玻璃自身 | 开关玻璃观察反馈 | 分离原始背景与合成层 |
| F-04 | 颗粒闪烁 | 每帧随机噪声 | 静态背景录屏逐帧检查 | 固定空间噪声 |
| F-05 | 边缘污染 | 采样边界不足 | 圆角和高对比背景 | 扩展采样区域并正确裁剪 |
| F-06 | 文字难读 | 表面色调过强或对比不足 | 小字号测试 | 对比度保护或内容底色 |
| F-07 | GPU 卡顿 | 全屏处理或过多 pass | 帧时间分析 | 限制区域和中间纹理 |
| F-08 | 内存持续增长 | 纹理/Bitmap 生命周期错误 | 长时间运行 | 资源复用与释放 |
| F-09 | 设备差异 | API、GPU、窗口条件不同 | 多设备矩阵 | 能力检测和 fallback |
| F-10 | 色彩异常 | 色彩空间处理不一致 | 渐变与高饱和素材 | 明确输入输出色彩空间 |

## 3. Risk Severity

每项风险应记录发生概率、影响程度、发现难度和缓解成本。风险分数只能用于排优先级，不能替代真实故障记录。

## 4. Debugging Order

1. 检查背景输入是否正确；
2. 检查坐标和尺寸映射；
3. 检查纹理格式、alpha 和色彩空间；
4. 检查模糊边界；
5. 检查表面参数；
6. 检查帧同步；
7. 检查资源生命周期；
8. 最后再做 Shader 微优化。

## 5. Regression Checklist

每次改动后复查浅色、深色、高饱和、细线、渐变和动态背景；页面滚动、旋转、前后台切换；文字放大；低 API fallback；连续运行内存趋势。

## 6. Incident Record

~~~text
Incident ID:
Build commit:
Device / API:
Reproduction steps:
Expected:
Actual:
Logs:
Screenshot / recording:
Root cause:
Fix:
Regression tests:
Status:
~~~

## 7. Research Rule

无法复现的问题要标记为 intermittent / unresolved，不能直接删除记录。修复问题后应保留原始失败条件和回归测试。
