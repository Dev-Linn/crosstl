# CrossTL translation matrix: HLSL to SPIR-V

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.9 %: 457 supported, 3 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>5 gaps: 3 refused, 2 wrong</summary>

Wrong, by cause:

- `the translation calls no NMax and tests no operand for NaN`: `max`
- `the translation calls no NMin and tests no operand for NaN`: `min`

Refused, by diagnostic:

- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: atomicCompSwap currently supports only int or uint buffer members (target vulkan) [project.translate.vulkan-lowering-unsupported]` (2): `InterlockedCompareExchangeFloatBitwise`, `InterlockedCompareStoreFloatBitwise`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: atomicExchange currently supports only int or uint buffer members (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `InterlockedExchange`

</details>
