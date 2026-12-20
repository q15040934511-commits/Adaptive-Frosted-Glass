# Research Roadmap

[简体中文](ROADMAP.md) | [English](README.en.md)

## Phase 1 — Repository and Requirements

- [x] Establish research repository structure.
- [x] Define adaptive frosted-glass visual goals.
- [x] Document initial Android API boundaries.
- [ ] Confirm target application UI architecture.
- [ ] Confirm exact target device and API.
- [ ] Record minimum and target SDK.

## Phase 2 — Backdrop Feasibility

- [ ] Build a plain Android test screen.
- [ ] Test ordinary View background access.
- [ ] Test SurfaceView behavior if used by the target app.
- [ ] Test TextureView behavior if used.
- [ ] Test camera/video preview behavior if relevant.
- [ ] Document capture completeness and latency.
- [ ] Choose a candidate backdrop route.

## Phase 3 — Material Baseline

- [ ] Create a static translucent surface.
- [ ] Add controlled corner clipping.
- [ ] Add content readability tests.
- [ ] Capture reference screenshots.
- [ ] Establish a no-blur baseline.

## Phase 4 — Diffusion Research

- [ ] Compare system window blur.
- [ ] Compare View content RenderEffect where applicable.
- [ ] Prototype an app-owned backdrop pipeline if justified.
- [ ] Compare blur algorithms and downsampling.
- [ ] Record visual and performance results.

## Phase 5 — Adaptive Response

- [ ] Define background sampling region.
- [ ] Compare average and percentile luminance.
- [ ] Define stable parameter mapping.
- [ ] Test temporal smoothing.
- [ ] Test foreground readability.
- [ ] Document failure cases.

## Phase 6 — Surface Refinement

- [ ] Compare no grain vs stable grain.
- [ ] Compare edge highlight and shadow.
- [ ] Test gradients and high-saturation backgrounds.
- [ ] Check motion stability.
- [ ] Remove effects that do not provide measurable value.

## Phase 7 — Compatibility and Performance

- [ ] Implement API capability checks.
- [ ] Implement fallback levels.
- [ ] Measure frame-time distribution.
- [ ] Measure memory trends.
- [ ] Test sustained operation and thermal state.
- [ ] Test multiple device/API combinations.

## Phase 8 — Release Quality

- [ ] Add reproducible build instructions.
- [ ] Include source references and license review.
- [ ] Publish sample app source.
- [ ] Attach actual screenshots and recordings.
- [ ] Publish raw measurements and limitations.
- [ ] Select and add a project license only after an explicit decision.

## Current Status

文档研究框架已建立；Android Demo、真实背景采集验证、实体设备性能测量尚未完成。Roadmap 中未勾选事项不得视为已实现。
