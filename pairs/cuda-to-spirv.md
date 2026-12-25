# CrossTL translation matrix: CUDA to SPIR-V

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.0 %: 297 supported, 6 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>6 gaps: 6 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to '<feature>' to SPIR-V: <feature> requires N-bit floating-point scalar or vector operand` (6): `ceil`, `floor`, `rint`, `rsqrt`, `sqrt`, `trunc`

</details>
