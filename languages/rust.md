<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# Rust

Measured on commit [`6d52275`](https://github.com/CrossGL/crosstl/commit/6d52275b0446b2470b515c1fee7a4250c0eda66a) at 2026-12-25T02:22:59Z (CrossTL 3.9.2) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/rust.rst) describes how CrossTL translates Rust.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 83.8 % | 772 | 43 | 106 | 11 | 671 on vulkan-lavapipe | rust-gpu 0.11.0 (rustc 1.99.0-nightly (d453bdd8f 2026-08-14)) |
| input | 94.5 % | 870 | 42 | 9 | 11 | 684 on vulkan-lavapipe | rust-gpu 0.11.0 (rustc 1.99.0-nightly (d453bdd8f 2026-08-14)) |

## Feature lists

- [rust-gpu 0.11.0 spirv_std::arch](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module atomics](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/atomics.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module barrier](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/barrier.rs), pinned at `62401280ab4b`
- [glam 0.34.1 BVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 BVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 BVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/bool/bvec4.rs), pinned at `f5c5a6b635c5`
- [rust-gpu 0.11.0 spirv_std::ByteAddressableBuffer methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/byte_addressable_buffer.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module demote_to_helper_invocation_ext](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/demote_to_helper_invocation_ext.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module derivative](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/derivative.rs), pinned at `62401280ab4b`
- [glam 0.34.1 DMat2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DMat3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DMat4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dmat4.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DQuat](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dquat.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 DVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f64/dvec4.rs), pinned at `f5c5a6b635c5`
- [num-traits 0.2.19 Float trait](https://github.com/rust-num/num-traits/blob/7ec3d41d39b28190ec1d42db38021107b3951f3a/src/float.rs), pinned at `7ec3d41d39b2`
- [rust-gpu 0.11.0 spirv_std::image Image and SampledImage methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/image.rs), pinned at `62401280ab4b`
- [glam 0.34.1 IVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 IVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 IVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/i32/ivec4.rs), pinned at `f5c5a6b635c5`
- [rust-gpu 0.11.0 spirv_std debug_printf macros](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/macros/src/lib.rs), pinned at `62401280ab4b`
- [glam 0.34.1 Mat2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Mat3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/mat3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Mat3A](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat3a.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Mat4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/mat4.rs), pinned at `f5c5a6b635c5`
- [rust-gpu 0.11.0 spirv_std::arch, module mesh_shading](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/mesh_shading.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::float packing functions](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/float.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module primitive](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/primitive.rs), pinned at `62401280ab4b`
- [glam 0.34.1 Quat](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/quat.rs), pinned at `f5c5a6b635c5`
- [rust-gpu 0.11.0 spirv_std::ray_tracing RayQuery and AccelerationStructure methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/ray_tracing.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module ray_tracing](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/ray_tracing.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::RuntimeArray methods](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/runtime_array.rs), pinned at `62401280ab4b`
- [rust-gpu 0.11.0 spirv_std::arch, module subgroup](https://github.com/Rust-GPU/rust-gpu/blob/62401280ab4b512c734ad1aceee7553385e17418/crates/spirv-std/src/arch/subgroup.rs), pinned at `62401280ab4b`
- [glam 0.34.1 UVec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 UVec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 UVec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/u32/uvec4.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Vec2](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/vec2.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Vec3](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/vec3.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Vec3A](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/vec3a.rs), pinned at `f5c5a6b635c5`
- [glam 0.34.1 Vec4](https://github.com/bitshifter/glam-rs/blob/f5c5a6b635c5be1b7e904808175470ed0f29f4ff/src/f32/scalar/vec4.rs), pinned at `f5c5a6b635c5`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 29/29 | 28/29 |
| control-flow | 54/54 | 54/54 |
| function | 436/584 | 541/584 |
| graphics | 64/64 | 64/64 |
| operator | 47/47 | 47/47 |
| resource | 64/64 | 60/64 |
| stage | 14/14 | 14/14 |
| type | 64/65 | 62/65 |

## Translation pairs

The cells of the translation matrix that translate Rust straight to another language or another language straight to it, measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| Rust | CUDA | [94.4 %](../pairs/rust-to-cuda.md) | 251 | 10 | 5 | 1 | compile-only |
| Rust | GLSL ES | [90.1 %](../pairs/rust-to-gles.md) | 402 | 43 | 1 | 5 | compile-only |
| Rust | GLSL | [84.8 %](../pairs/rust-to-glsl.md) | 420 | 63 | 12 | 0 | yes |
| Rust | HIP | [94.4 %](../pairs/rust-to-hip.md) | 254 | 10 | 5 | 1 | compile-only |
| Rust | HLSL | [78.0 %](../pairs/rust-to-hlsl.md) | 397 | 101 | 11 | 0 | yes |
| Rust | Metal | [89.1 %](../pairs/rust-to-metal.md) | 377 | 33 | 13 | 2 | compile-only |
| Rust | Mojo | [91.3 %](../pairs/rust-to-mojo.md) | 241 | 17 | 6 | 1 | compile-only |
| Rust | Slang | [85.4 %](../pairs/rust-to-slang.md) | 416 | 48 | 23 | 0 | yes |
| Rust | SPIR-V | [84.0 %](../pairs/rust-to-spirv.md) | 411 | 73 | 5 | 0 | yes |
| Rust | WebGL | [92.9 %](../pairs/rust-to-webgl.md) | 13 | 1 | 0 | 4 | compile-only |
| Rust | WGSL | [92.5 %](../pairs/rust-to-wgsl.md) | 357 | 12 | 17 | 1 | yes |
| CUDA | Rust | [96.7 %](../pairs/cuda-to-rust.md) | 264 | 7 | 2 | 2 | yes |
| GLSL ES | Rust | [98.1 %](../pairs/gles-to-rust.md) | 410 | 7 | 1 | 5 | compile-only |
| GLSL | Rust | [93.4 %](../pairs/glsl-to-rust.md) | 438 | 29 | 2 | 0 | yes |
| HIP | Rust | [95.7 %](../pairs/hip-to-rust.md) | 265 | 10 | 2 | 2 | yes |
| HLSL | Rust | [91.1 %](../pairs/hlsl-to-rust.md) | 513 | 44 | 6 | 0 | yes |
| Metal | Rust | [90.0 %](../pairs/metal-to-rust.md) | 370 | 41 | 0 | 2 | yes |
| Mojo | Rust | [79.6 %](../pairs/mojo-to-rust.md) | 195 | 35 | 15 | 1 | yes |
| OpenCL C | Rust | [94.5 %](../pairs/opencl-to-rust.md) | 241 | 14 | 0 | 1 | yes |
| Slang | Rust | [90.9 %](../pairs/slang-to-rust.md) | 427 | 38 | 5 | 0 | yes |
| SPIR-V | Rust | [89.8 %](../pairs/spirv-to-rust.md) | 415 | 43 | 4 | 0 | yes |
| WebGL | Rust | [97.6 %](../pairs/webgl-to-rust.md) | 248 | 5 | 1 | 0 | compile-only |
| WGSL | Rust | [96.9 %](../pairs/wgsl-to-rust.md) | 347 | 6 | 5 | 1 | yes |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:rust%20label:direction:output)):

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (106): `DMat3::as_mat3`, `Float::exp_m1`, `Float::ln_1p`, `IVec3::as_vec3`, `IVec3::as_vec3a`, `IVec3::saturating_div`, `IVec3::wrapping_add`, `IVec3::wrapping_add_unsigned`, `IVec3::wrapping_div`, `IVec3::wrapping_mul`, `IVec3::wrapping_sub`, `IVec3::wrapping_sub_unsigned`, `Mat3::add_mat3`, `Mat3::as_dmat3`, `Mat3::from_angle`, `Mat3::from_mat2`, `Mat3::from_mat4`, `Mat3::from_scale_angle_translation`, `Mat3::mul_mat3`, `Mat3::mul_transpose_vec3`, `Mat3::mul_vec3`, `Mat3::mul_vec3a`, `Mat3::sub_mat3`, `Mat3A::mul_transpose_vec3a`, `Mat4::project_point3`, `Mat4::project_point3a`, `Mat4::transform_point3`, `Mat4::transform_point3a`, `Mat4::transform_vector3`, `Mat4::transform_vector3a`, `Quat::mul_vec3`, `Quat::mul_vec3a`, `Quat::to_scaled_axis`, `Quat::xyz`, `UVec3::saturating_add_signed`, `UVec3::wrapping_add_signed`, `Vec3::abs`, `Vec3::any_orthogonal_vector`, `Vec3::any_orthonormal_vector`, `Vec3::as_dvec3`, `Vec3::as_ivec3`, `Vec3::as_uvec3`, `Vec3::ceil`, `Vec3::clamp`, `Vec3::clamp_length`, `Vec3::clamp_length_max`, `Vec3::clamp_length_min`, `Vec3::copysign`, `Vec3::cos`, `Vec3::cross`, `Vec3::div_euclid`, `Vec3::dot_into_vec`, `Vec3::exp`, `Vec3::exp2`, `Vec3::floor`, `Vec3::fract`, `Vec3::fract_gl`, `Vec3::from_array`, `Vec3::from_homogeneous`, `Vec3::from_slice`, `Vec3::lerp`, `Vec3::lerp_monotonic`, `Vec3::ln`, `Vec3::log2`, `Vec3::max`, `Vec3::midpoint`, `Vec3::min`, `Vec3::move_towards`, `Vec3::mul_add`, `Vec3::new`, `Vec3::normalize`, `Vec3::normalize_or`, `Vec3::normalize_or_zero`, `Vec3::powf`, `Vec3::project_onto`, `Vec3::project_onto_normalized`, `Vec3::recip`, `Vec3::reflect`, `Vec3::refract`, `Vec3::reject_from`, `Vec3::reject_from_normalized`, `Vec3::rem_euclid`, `Vec3::rotate_axis`, `Vec3::rotate_towards`, `Vec3::rotate_x`, `Vec3::rotate_y`, `Vec3::rotate_z`, `Vec3::round`, `Vec3::saturate`, `Vec3::select`, `Vec3::signum`, `Vec3::sin`, `Vec3::slerp`, `Vec3::smoothstep`, `Vec3::splat`, `Vec3::sqrt`, `Vec3::step`, `Vec3::to_vec3a`, `Vec3::trunc`, `Vec3::with_x`, `Vec3::with_y`, `Vec3::with_z`, `Vec3A::from_vec4`, `Vec3A::to_vec3`, `Vec4::project`, `vector_insert_dynamic`

Refused, by diagnostic:

- `CrossGL has no spelling for this operation: no CrossGL built-in computes it` (11): `IVec3::saturating_add_unsigned`, `IVec3::saturating_sub_unsigned`, `Mat2::from_mat3_minor`, `Mat2::from_mat3a_minor`, `Mat3::from_mat4_minor`, `Mat4::from_euler`, `Mat4::to_euler`, `Mat4::to_scale_rotation_translation`, `Quat::from_euler`, `Quat::to_axis_angle`, `Quat::to_euler`
- `CrossGL has no spelling for this operation: no CrossGL function returns an optional value` (8): `IVec3::checked_add`, `IVec3::checked_add_unsigned`, `IVec3::checked_div`, `IVec3::checked_manhattan_distance`, `IVec3::checked_sub`, `IVec3::checked_sub_unsigned`, `UVec3::checked_add_signed`, `Vec3::try_normalize`
- `CrossGL has no spelling for this operation: CrossGL declares a byte-address buffer as a resource, and makes none from a storage buffer or from another` (3): `ByteAddressableBuffer::as_ref`, `ByteAddressableBuffer::from_mut_slice`, `ByteAddressableBuffer::from_slice`
- `CrossGL has no spelling for this operation: no CrossGL function converts a matrix to an array` (3): `Mat4::to_cols_array`, `Mat4::to_cols_array_2d`, `Mat4::to_rows_array`
- `CrossGL has no spelling for this operation: CrossGL declares an acceleration structure as a resource, and makes none from an address` (2): `AccelerationStructure::from_u64`, `AccelerationStructure::from_vec`
- `CrossGL has no spelling for this operation: no CrossGL function converts a vector to an array` (2): `Quat::to_array`, `Vec3::to_array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: '<feature>' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]` (2): `RayQuery::get_candidate_intersection_object_to_world`, `RayQuery::get_committed_intersection_object_to_world`
- `CrossGL has no spelling for this operation: CrossGL has no closures or function values`: `Vec3::map`
- `CrossGL has no spelling for this operation: CrossGL has no references to a matrix's columns`: `Mat4::col_mut`
- `CrossGL has no spelling for this operation: no CrossGL function changes a row of a matrix in place`: `Mat4::set_row`
- `CrossGL has no spelling for this operation: no CrossGL function changes an element of a vector in place`: `BVec3::set`
- `CrossGL has no spelling for this operation: no CrossGL function returns a float's category`: `Float::classify`
- `CrossGL has no spelling for this operation: no CrossGL function returns a float's mantissa, exponent and sign as integers`: `Float::integer_decode`
- `CrossGL has no spelling for this operation: no CrossGL function returns a vector's direction and length together`: `Vec3::normalize_and_length`
- `CrossGL has no spelling for this operation: no CrossGL function returns two vectors orthonormal to a vector`: `Vec3::any_orthonormal_pair`
- `project.translate.rust-refused: RustRefusal: type: glam has no 2x3 matrix of f32 (Mat2x3<f32>); rust-gpu shaders have square f32 and f64 matrices`: `matrix-resize`
- `project.translate.rust-shadow-sample-unsupported: ShadowSampleUnsupportedError: operation 'textureProj' on sampler2DShadow cannot be lowered to a depth comparison: CrossGL has no compare form with a level-of-detail bias for this target (HLSL SampleCmpBias needs Shader Model N.N, WGSL has no biased comparison, and the SPIR-V and Slang emitters do not lower one); sample with text`: `Image::sample_depth_reference_with_project_coordinate_with(bias)`
- `project.translate.rust-shadow-sample-unsupported: ShadowSampleUnsupportedError: operation 'texture' on sampler2DShadow cannot be lowered to a depth comparison: CrossGL has no compare form with a level-of-detail bias for this target (HLSL SampleCmpBias needs Shader Model N.N, WGSL has no biased comparison, and the SPIR-V and Slang emitters do not lower one); sample with textureC`: `Image::sample_depth_reference_with(bias)`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'demote_to_helper_invocation' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `demote_to_helper_invocation`

Untested, by reason:

- `the probe itself is rejected: error: cannot cast between pointer types` (4): `IVec3::chebyshev_distance`, `Mat4::write_cols_to_slice`, `Quat::write_to_slice`, `Vec3::write_to_slice`
- `the probe itself is rejected: error: checked mul is not supported yet` (2): `IVec3::checked_mul`, `IVec3::saturating_mul`
- `the probe itself is rejected: error: Fdim not supported yet`: `Float::abs_sub`
- `the probe itself is rejected: error: Hypot not supported yet`: `Float::hypot`
- `the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`
- `the probe itself is rejected: error: unsupported constant of type 'u128'`: `Mat4::try_inverse`

### Input

Wrong, by cause ([open bug issues](https://github.com/CrossGL/crosstl/issues?q=is:issue%20is:open%20label:coverage%20label:bug%20label:backend:rust%20label:direction:input)):

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (9): `BVec3::set`, `Float::cbrt`, `Float::exp_m1`, `Float::ln_1p`, `Float::powi`, `Mat2::from_mat3_minor`, `Mat2::from_mat3a_minor`, `Mat3::from_mat4_minor`, `Mat4::set_row`

Refused, by diagnostic:

- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: '<feature>' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `Quat::from_affine3`, `Quat::from_affine3a`
- `project.translate.rust-refused: RustRefusal: Unsupported Rust texture member operation <feature>` (2): `Image::fetch_with(lod)`, `Image::sample_depth_reference_with_project_coordinate_with(bias)`
- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]` (2): `demote_to_helper_invocation`, `vector_insert_dynamic`
- `project.translate.crossgl-syntax-error: CrossGLSyntaxError: Unexpected VAR 'var' in a shader declaration`: `reserved-type-name`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printf!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printf!`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printfln!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printfln!`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: workgroup memory '<probe>' passed to 'exchange': CrossGL passes it as an inout copy, which neither sees nor keeps the other invocations' writes (target cgl) [project.translate.rust-import-unsupported]`: `shared-memory-in-helper`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'Vec4::from' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Mat4::to_cols_array_2d`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::from_mut_slice`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::from_slice`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ray_tracing::AccelerationStructure::from_u64' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `AccelerationStructure::from_u64`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'spirv_std::ray_tracing::AccelerationStructure::from_vec' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `AccelerationStructure::from_vec`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.index' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `RuntimeArray::index`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.index_mut' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `RuntimeArray::index_mut`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'u0.read_subpass' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `Image::read_subpass`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: 'CandidateObjectToWorld' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]`: `RayQuery::get_candidate_intersection_object_to_world`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: ray query: 'CommittedObjectToWorld' returns a 4x3 or 3x4 matrix, and glam has no non-square matrix type (target rust) [project.translate.rust-lowering-unsupported]`: `RayQuery::get_committed_intersection_object_to_world`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: resource: uniform 'params': 'Params.b' is at std140 offset N, rust-gpu lays it out at offset N (target rust) [project.translate.rust-lowering-unsupported]`: `uniform-cbuffer-vector`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: texture operation: 'texelFetch' has no spirv-std method for these operands on a Image!(2D, type=f32, sampled) image (target rust) [project.translate.rust-lowering-unsupported]`: `Image::fetch`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_add`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add_signed' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `UVec3::checked_add_signed`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_add_unsigned' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_add_unsigned`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_div' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_div`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_manhattan_distance' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_manhattan_distance`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_sub' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_sub`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'a0.checked_sub_unsigned' has no rust-gpu lowering for these operands; function: '().unwrap_or_default' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `IVec3::checked_sub_unsigned`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().as_ref' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::as_ref`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().store' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::store`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_mut_slice' has no rust-gpu lowering for these operands; function: '().store_unchecked' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::store_unchecked`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands; function: '().load' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::load`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'spirv_std::ByteAddressableBuffer::from_slice' has no rust-gpu lowering for these operands; function: '().load_unchecked' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ByteAddressableBuffer::load_unchecked`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: function: 'tex.index' has no rust-gpu lowering for these operands; function: '().sample_by_lod' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `unsized-array-of-textures`
- `project.translate.rust-refused: RustRefusal: Unsupported Rust texture member operation sample_depth_reference_with`: `Image::sample_depth_reference_with(bias)`
- `project.translate.rust-tuple-field: TupleFieldUnsupportedError: tuple field access '.N' is not supported: no rust lowering exists for tuple values (target rust) [project.translate.rust-tuple-field]`: `Float::integer_decode`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'map' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `Vec3::map`
- `project.translate.undeclared-identifier: UndeclaredIdentifierError: identifier 'output' in function '<probe>' is not declared: it is neither a local, parameter, stage or module variable, constant, constant-buffer member, enumerator, function or generic parameter of the program nor a CrossGL built-in value (target rust) [project.translate.undeclared-identifier]`: `reserved-global-name`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'Bits' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target rust) [project.translate.undeclared-type]`: `union`

Untested, by reason:

- `the probe itself is rejected: error: cannot cast between pointer types` (4): `IVec3::chebyshev_distance`, `Mat4::write_cols_to_slice`, `Quat::write_to_slice`, `Vec3::write_to_slice`
- `the probe itself is rejected: error: checked mul is not supported yet` (2): `IVec3::checked_mul`, `IVec3::saturating_mul`
- `the probe itself is rejected: error: Fdim not supported yet`: `Float::abs_sub`
- `the probe itself is rejected: error: Hypot not supported yet`: `Float::hypot`
- `the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`
- `the probe itself is rejected: error: unsupported constant of type 'u128'`: `Mat4::try_inverse`
