# CrossTL translation matrix: Metal to Mojo

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 88.9 %: 240 supported, 26 refused, 4 wrong, 0 untested.

## Gaps

<details>
<summary>30 gaps: 26 refused, 4 wrong</summary>

Wrong, by cause:

- `'UInt32' does not implement the '__call__' method`: `pow`
- `invalid call to '_crossgl_vec3_splat_i32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'Int32'`: `clz`
- `invalid call to '_crossgl_vec3_splat_u32': value passed to 's' cannot be converted from 'SIMD[.int32, N]' to 'UInt32'`: `ctz`
- `use of unknown declaration 'float16'; did you mean 'Float16'?`: `half`

Refused, by diagnostic:

- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicThreadFence', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]` (5): `atomic_fetch_add`, `atomic_fetch_max`, `atomic_fetch_min`, `atomic_load`, `atomic_store`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter groups has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (4): `num-subgroups`, `num-subgroups-in-helper`, `num-workgroups`, `num-workgroups-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter group has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-id`, `subgroup-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter lane has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-invocation-id`, `subgroup-invocation-id-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter lidx has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter size has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `workgroup-size`, `workgroup-size-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Mojo compute entry parameter width has no GPU index source for semantic <feature>; a Mojo kernel's arguments are the buffers and uniform values the host passes` (2): `subgroup-size`, `subgroup-size-in-helper`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMax for Mojo codegen; scalar integer target required: uint64` (2): `atomic_max`, `atomic_max_explicit`
- `project.translate.mojo-refused: MojoRefusal: Unsupported atomicMin for Mojo codegen; scalar integer target required: uint64` (2): `atomic_min`, `atomic_min_explicit`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'fabs', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `fabs`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'atomicCompareExchangeWeak', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `atomic-compare-exchange`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'workgroupExecutionBarrier', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `threadgroup_barrier`

</details>
