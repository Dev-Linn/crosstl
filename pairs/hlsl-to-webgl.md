# CrossTL translation matrix: HLSL to WebGL

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature WebGL has too straight to WebGL, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 93.3 %: 14 supported, 1 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.relative-vertex-id-unsupported: RelativeVertexIdUnsupportedError: gl_RelativeVertexID (Direct3D SV_VertexID): vertex entry point '<probe>' reads it, which excludes the draw's base vertex while the target's vertex index includes it, and GLSL ES N.N has no base vertex to subtract; declare source_options={'zero_base_vertex': True} if every draw has a zero base vertex (`: `vertex-index`

</details>
