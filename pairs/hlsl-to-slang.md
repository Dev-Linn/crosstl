# CrossTL translation matrix: HLSL to Slang

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.3 %: 522 supported, 9 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>9 gaps: 9 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicAdd takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-add`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicCompareExchange takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang groupshared atomic: atomicExchange takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-exchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang structured buffer: atomicExchange requires scalar int or uint RWStructuredBuffer element (target slang) [project.translate.slang-lowering-unsupported]`: `InterlockedExchange`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: Slang wave intrinsic: WaveActiveAllEqual returns bool but target expects bool2 (target slang) [project.translate.slang-lowering-unsupported]`: `WaveActiveAllEqual`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: call to interpolateAtOffset: interpolateAtOffset is a built-in function of another language, and Slang declares no function of that name (target slang) [project.translate.slang-lowering-unsupported]`: `EvaluateAttributeSnapped`
- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N constructs: Slang groupshared atomic: atomicMax takes a target and N value(s), not N; Slang groupshared atomic: atomicMin takes a target and N value(s), not N (target slang) [project.translate.slang-lowering-unsupported]`: `atomic-min-max`
- `project.translate.slang-refused: SlangRefusal: Slang geometry stage must declare at most one stream output parameter`: `geometry-streams`
- `project.translate.slang-texture-residency-unsupported: TextureResidencyUnsupportedError: texture operation 'textureResident' reports tile residency, which slang cannot carry here: the slang emitter has no lowering for texture residency feedback (target slang) [project.translate.slang-texture-residency-unsupported]`: `CheckAccessFullyMapped`

</details>
