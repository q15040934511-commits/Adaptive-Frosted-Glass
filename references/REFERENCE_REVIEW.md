# Third-Party Reference Review

[简体中文](REFERENCE_REVIEW.md) | [English](../README.en.md)

## 1. Purpose

本项目会参考 Android 官方 API、开源渲染库和研究型项目，但参考不等于复制，也不代表对上游代码质量或许可证作出背书。

## 2. Review Procedure

每个参考项目至少记录：

- 仓库 URL 与具体 commit/tag；
- License 文件及适用范围；
- 维护状态、最近发布和已知限制；
- 最低 API、Kotlin、Compose、AGP 和 Gradle 要求；
- 背景输入来源和合成路径；
- 是否处理 View 自身内容或真正 backdrop；
- SurfaceView / TextureView 限制；
- 性能数据是否可复现；
- 本项目借鉴的概念；
- 不采用的代码或设计；
- 是否需要许可证兼容性审查。

## 3. Reference Categories

### Official Platform Documentation

优先用于确认 API 可用版本、参数语义、限制和生命周期。官方文档是 API 行为的首要依据。

### Production Libraries

重点检查真实使用场景、维护状态、兼容范围和资源管理方式。示例效果不能替代代码审查。

### Experimental Repositories

可用于理解新思路或算法，但必须检查实验状态、测试覆盖、性能证据和许可证。实验项目不应直接成为生产依赖。

## 4. License Handling

- 不复制未确认许可证的代码。
- 保留上游版权声明和许可证文本（若许可证要求）。
- 对修改过的第三方代码记录来源和改动。
- 评估许可证与本项目未来分发方式是否兼容。
- 当前项目尚未选择自己的项目级开源许可证。

## 5. Source Review Log

| Source | Version / Commit | License | Reviewed scope | Findings | Adoption |
| --- | --- | --- | --- | --- | --- |
| Android developer docs | TBD | 官方文档条款 | API 行为 | 待逐项记录 | Reference |
| compose-glass | TBD | Apache-2.0（需核验具体版本） | Compose 材质思路 | 待逐项复核 | No direct copy |
| imla | TBD | MIT（需核验具体版本） | GPU / blur 实验 | 实验性项目，需验证 | Research only |
| BlurView | TBD | Apache-2.0（需核验具体版本） | View blur 路线 | 与 backdrop 输入语义需区分 | Reference |

## 6. Citation and Change Control

每项重要技术结论应链接官方文档或上游源码具体位置。引用页面更新后重新核验。不要把 README 中的营销性描述当作实现证据。
