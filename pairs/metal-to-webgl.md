# CrossTL translation matrix: Metal to WebGL

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature WebGL has too straight to WebGL, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 15 supported, 0 refused, 0 wrong, 3 untested.

## Gaps

<details>
<summary>3 untested: function 3</summary>

- `metal is not installed to check the uniform-shaped metal probe` (3): `dfdx`, `dfdy`, `fwidth`

</details>
