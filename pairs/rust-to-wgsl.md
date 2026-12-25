# CrossTL translation matrix: Rust to WGSL

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 92.5 %: 357 supported, 12 refused, 17 wrong, 1 untested.

## Gaps

<details>
<summary>29 gaps: 12 refused, 17 wrong</summary>

Wrong, by cause:

- `expected ';', found ":"` (12): `f16_to_f32`, `f16x2_to_vec2`, `f32_to_f16`, `u16x2_to_vec2_snorm`, `u16x2_to_vec2_unorm`, `u8x4_to_vec4_snorm`, `u8x4_to_vec4_unorm`, `vec2_to_f16x2`, `vec2_to_u16x2_snorm`, `vec2_to_u16x2_unorm`, `vec4_to_u8x4_snorm`, `vec4_to_u8x4_unorm`
- `expected ';', found "("` (3): `Float::cbrt`, `Image::fetch_with(lod)`, `Image::sample_depth_reference_with(bias)`
- `on vulkan-lavapipe as SPIR-V from rust-gpu and naga, the translation computes different results from the native probe`: `uniform-cbuffer-vector`
- `the translation loses Decoration.Invariant`: `invariant-position`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target cannot infer a concrete type for local variable b declared as void` (2): `unsigned-negation`, `unsigned-wraparound`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL texture function textureCompareGrad yet` (2): `Image::sample_depth_reference_by_gradient`, `Image::sample_depth_reference_with(grad)`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires textureCompareLod() explicit sampler operand to be a comparison_sampler` (2): `Image::sample_depth_reference_by_lod`, `Image::sample_depth_reference_with(lod)`
- `project.translate.crossgl-syntax-error: CrossGLSyntaxError: Unexpected VAR 'var' in a shader declaration`: `reserved-type-name`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: workgroup memory '<probe>' passed to 'exchange': CrossGL passes it as an inout copy, which neither sees nor keeps the other invocations' writes (target cgl) [project.translate.rust-import-unsupported]`: `shared-memory-in-helper`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'output' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target wgsl) [project.translate.undeclared-identifier]`: `reserved-global-name`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target cannot infer a concrete type for local variable arr declared as void`: `expression-swizzle`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target requires textureCompare() explicit sampler operand to be a comparison_sampler`: `Image::sample_depth_reference`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target supports texelFetch() calls with exactly N arguments; got N for texelFetch`: `Image::fetch`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroup_elect`

</details>
