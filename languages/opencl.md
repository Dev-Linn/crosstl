<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# OpenCL C

Measured on commit [`6d52275`](https://github.com/CrossGL/crosstl/commit/6d52275b0446b2470b515c1fee7a4250c0eda66a) at 2026-12-25T02:22:59Z (CrossTL 3.9.2) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | not measured | | | | | | |
| input | 88.2 % | 663 | 89 | 0 | 0 | compile-only | clang (Ubuntu clang version 18.1.3 (1ubuntu1)) |

OpenCL C output is not measured: the OpenCL C generator has no output probes yet.

## Feature lists

- [LLVM 18.1.3 OpenCL C built-in function declarations](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/lib/Headers/opencl-c.h), pinned at `c13b7485b879`
- [LLVM 18.1.3 OpenCL C as_type operators and printf](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/lib/Headers/opencl-c-base.h), pinned at `c13b7485b879`
- [LLVM 18.1.3 OpenCL C pipe, enqueue and address-space built-ins](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/include/clang/Basic/Builtins.def), pinned at `c13b7485b879`
- [LLVM 18.1.3 OpenCL C keyword operators](https://github.com/llvm/llvm-project/blob/c13b7485b87909fcf739f62cfa382b55407433c0/clang/include/clang/Basic/TokenKinds.def), pinned at `c13b7485b879`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | input |
|---|---:|
| compute | 27/31 |
| control-flow | 57/57 |
| function | 432/515 |
| operator | 44/44 |
| resource | 47/47 |
| stage | 1/1 |
| type | 55/57 |

## Translation pairs

The cells of the translation matrix that translate OpenCL C straight to another language or another language straight to it, measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| OpenCL C | CUDA | [95.7 %](../pairs/opencl-to-cuda.md) | 245 | 9 | 2 | 0 | compile-only |
| OpenCL C | GLSL ES | [99.2 %](../pairs/opencl-to-gles.md) | 249 | 2 | 0 | 2 | compile-only |
| OpenCL C | GLSL | [99.2 %](../pairs/opencl-to-glsl.md) | 255 | 2 | 0 | 0 | yes |
| OpenCL C | HIP | [95.7 %](../pairs/opencl-to-hip.md) | 247 | 9 | 2 | 0 | compile-only |
| OpenCL C | Metal | [98.6 %](../pairs/opencl-to-metal.md) | 279 | 2 | 2 | 0 | compile-only |
| OpenCL C | Mojo | [98.7 %](../pairs/opencl-to-mojo.md) | 228 | 3 | 0 | 0 | compile-only |
| OpenCL C | Rust | [94.5 %](../pairs/opencl-to-rust.md) | 241 | 14 | 0 | 1 | yes |
| OpenCL C | Slang | [96.3 %](../pairs/opencl-to-slang.md) | 258 | 10 | 0 | 0 | yes |
| OpenCL C | SPIR-V | [98.9 %](../pairs/opencl-to-spirv.md) | 260 | 3 | 0 | 0 | yes |
| OpenCL C | WGSL | [96.3 %](../pairs/opencl-to-wgsl.md) | 232 | 9 | 0 | 0 | yes |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Input

Refused, by diagnostic:

- `project.translate.undeclared-function: UndeclaredFunctionError: function '<feature>' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target directx) [project.translate.undeclared-function]` (36): `as_size_t`, `async_work_group_strided_copy`, `atomic_init`, `dot_4x8packed_ss_int`, `dot_4x8packed_su_int`, `dot_4x8packed_us_int`, `dot_4x8packed_uu_uint`, `dot_acc_sat`, `dot_acc_sat_4x8packed_ss_int`, `dot_acc_sat_4x8packed_su_int`, `dot_acc_sat_4x8packed_us_int`, `dot_acc_sat_4x8packed_uu_uint`, `get_fence`, `get_image_array_size`, `get_image_channel_data_type`, `get_image_channel_order`, `get_image_depth`, `get_image_dim`, `get_image_height`, `get_image_num_mip_levels`, `get_image_width`, `lgamma_r`, `read_imageh`, `read_imagei`, `read_imageui`, `shuffle`, `shuffle2`, `sub_group_non_uniform_reduce_and`, `sub_group_non_uniform_reduce_or`, `sub_group_non_uniform_reduce_xor`, `to_global`, `to_local`, `to_private`, `upsample`, `vec_step`, `write_imageh`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'reserve_id_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (13): `commit_read_pipe`, `commit_write_pipe`, `is_valid_reserve_id`, `reserve_read_pipe`, `reserve_write_pipe`, `sub_group_commit_read_pipe`, `sub_group_commit_write_pipe`, `sub_group_reserve_read_pipe`, `sub_group_reserve_write_pipe`, `work_group_commit_read_pipe`, `work_group_commit_write_pipe`, `work_group_reserve_read_pipe`, `work_group_reserve_write_pipe`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: function: call to '<feature>', a built-in function of another shading language that DirectX does not define and the program does not declare (target directx) [project.translate.directx-lowering-unsupported]` (5): `atomic_load`, `atomic_load_explicit`, `atomic_store`, `atomic_store_explicit`, `remquo`
- `project.translate.opencl-block-unsupported: OpenCLBlockUnsupportedError: OpenCL block literals have no CrossGL equivalent: CrossGL has no closures or function values [project.translate.opencl-block-unsupported]` (5): `enqueue_kernel`, `get_kernel_max_sub_group_size_for_ndrange`, `get_kernel_preferred_work_group_size_multiple`, `get_kernel_sub_group_count_for_ndrange`, `get_kernel_work_group_size`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event, <feature>` (4): `is_valid_event`, `release_event`, `retain_event`, `set_user_event_status`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'atomic_flag' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (4): `atomic_flag_clear`, `atomic_flag_clear_explicit`, `atomic_flag_test_and_set`, `atomic_flag_test_and_set_explicit`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'pipe_i32' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (4): `get_pipe_max_packets`, `get_pipe_num_packets`, `read_pipe`, `write_pipe`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: <feature>: HLSL output has no value for it in this function; its name would be an undeclared HLSL identifier (target directx) [project.translate.directx-lowering-unsupported]` (3): `num-subgroups-in-helper`, `subgroup-id-in-helper`, `subgroup-size-in-helper`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'ndrange_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]` (3): `ndrange_1D`, `ndrange_2D`, `ndrange_3D`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event`: `create_user_event`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: capture_event_profiling_info, create_user_event`: `capture_event_profiling_info`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL device-side enqueue event builtins have no target equivalent: create_user_event`: `enqueue_marker`
- `opencl.target.unsupported: OpenCLTargetUnsupportedError: opencl.target.unsupported: cannot lower OpenCL source to directx because target lowering would produce invalid artifacts: OpenCL event/local-memory builtins require semantics not preserved by target lowering: async_work_group_copy`: `async_work_group_copy`
- `project.translate.directx-device-variable-unsupported: DeviceVariableUnsupportedError: device variable 'acc' is one object shared by every invocation, and directx output has no program-scope device memory to hold it; bind it as a buffer instead (target directx) [project.translate.directx-device-variable-unsupported]`: `device-global`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: resource '<probe>' is volatile: HLSL has no volatile resource qualifier (DXC rejects 'volatile' on a global), and globallycoherent does not keep the compiler from merging or removing repeated accesses (target directx) [project.translate.directx-lowering-unsupported]`: `volatile-buffer`
- `project.translate.directx-unnormalized-sampler-coordinates-unsupported: FixedSamplerCoordinatesUnsupportedError: fixed sampler 'u1' uses pixel coordinates (coord::pixel), which directx cannot bind: Direct3D samplers have no unnormalized coordinates, and Vulkan allows them only for single-level images sampled without LOD, offsets or comparison (target directx) [project.translate.directx-unnormaliz…`: `read_imagef`
- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`
- `project.translate.opencl-work-item-unsupported: OpenCLWorkItemUnsupportedError: OpenCL C get_work_dim() returns the number of dimensions the host passes to clEnqueueNDRangeKernel, which no CrossGL target exposes to a kernel [project.translate.opencl-work-item-unsupported]`: `get_work_dim`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'image2d_msaa_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]`: `get_image_num_samples`
- `project.translate.undeclared-type: UndeclaredTypeError: type 'queue_t' is not declared: it is neither a CrossGL built-in type nor a structure, enumeration, type alias or generic parameter of the program (target directx) [project.translate.undeclared-type]`: `get_default_queue`
