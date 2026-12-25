# CrossTL translation matrix: OpenCL C to Rust

Measured on commit [`f27c005`](https://github.com/CrossGL/crosstl/commit/f27c00581a95d2aefcf4b179414b1179211b1895) at 2026-12-24T23:47:06Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 94.5 %: 241 supported, 14 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>14 gaps: 14 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-fixed-sampler-state-unsupported: FixedSamplerStateUnsupportedError: fixed sampler state sampler(...) cannot be expressed for rust: rust has no shader-declared sampler state (target rust) [project.translate.rust-fixed-sampler-state-unsupported]` (8): `sampled-texture`, `shared-sampler`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: <feature>'s location is not in a storage buffer or workgroup memory, so no other invocation shares it (target rust) [project.translate.rust-lowering-unsupported]` (2): `atomic_load`, `atomic_store`
- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.opencl-image-read-unsupported: OpenCLImageReadUnsupportedError: read_imagef on tex: image1d_buffer_t has no CrossGL read (a depth image read returns one float, and a buffer image is not a texture) [project.translate.opencl-image-read-unsupported]`: `texel-buffer`
- `project.translate.opencl-record-semantics-unsupported: OpenCLRecordSemanticError: OpenCL union overlapping storage access from 'f' to 'u' is unsupported for record 'Bits' in object 'b'`: `union`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'distance' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `distance`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: Hypot not supported yet`: `hypot`

</details>
