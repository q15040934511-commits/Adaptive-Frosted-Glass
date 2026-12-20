# Adaptive Frosted Glass

[简体中文](README.md) | **English**

An Android research project for adaptive frosted-glass materials: backdrop diffusion, environment-aware surface response, stable microtexture, rendering architecture, compatibility, and measurable performance.

> **Status: research and prototyping.** This repository does not yet contain a production-ready renderer. Code examples are proposals until compiled and tested in a recorded Android environment.

## Research Goals

- Create convincing diffusion without producing an opaque colored panel.
- Preserve background depth while protecting foreground readability.
- Adapt tint, contrast, and edge response to changing backgrounds.
- Keep grain subtle and spatially stable.
- Separate platform capabilities from custom rendering.
- Measure frame time, memory, thermal behavior, and accessibility.

## Research Map

| Directory | Scope |
| --- | --- |
| docs/ | Research questions, decisions, evidence, and analysis |
| materials/ | Material model and visual criteria |
| android/ | Android APIs, constraints, and implementation plans |
| shaders/ | AGSL experiments and GPU-side calculations |
| experiments/ | Reproducible test protocols and result records |
| references/ | External projects, official documentation, licenses |

## Reading Order

1. [Research Report](docs/RESEARCH_REPORT.md)
2. [Implementation Blueprint](android/IMPLEMENTATION_BLUEPRINT.md)
3. [AGSL Experiments](shaders/AGSL_EXPERIMENTS.md)
4. [Test Protocol](experiments/TEST_PROTOCOL.md)
5. [Material Principles](materials/MATERIAL_PRINCIPLES.md)
6. [Android Rendering Notes](android/ANDROID_RENDERING.md)
7. [Sources](references/SOURCES.md)

## Important Technical Distinction

A blur effect applied to a View's own rendered content is not automatically a backdrop blur of the content behind that View. Window-level blur, View content blur, and a custom backdrop capture pipeline are different mechanisms.

## Evidence Labels

- **Verified:** compiled or executed in a recorded environment with reproducible evidence.
- **Source-reviewed:** checked against documentation or source code, but not executed here.
- **Proposed:** a design or code sketch awaiting implementation.
- **Unverified:** behavior or performance has not been confirmed.

No performance or compatibility claim should be called verified without a recorded test.

## License

No project-level open-source license has been selected. Third-party projects remain governed by their own licenses.
