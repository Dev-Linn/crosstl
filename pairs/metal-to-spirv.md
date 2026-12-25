# CrossTL translation matrix: Metal to SPIR-V

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.7 %: 445 supported, 3 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>6 gaps: 3 refused, 3 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe, the translation binds other resources than the native probe`: `unsized-array-of-textures`
- `the translation calls no NMax and tests no operand for NaN`: `max3`
- `the translation calls no NMin and tests no operand for NaN`: `min3`

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to 'atomicCompareExchangeWeak' to SPIR-V: it is neither a declared function nor a built-in with a SPIR-V lowering` (3): `atomic-compare-exchange`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_weak_explicit`

</details>
