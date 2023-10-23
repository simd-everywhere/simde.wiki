Here we draft the release notes for the next release.

Note: format is `[summary] [commit hash or PR#] [author(s)]`

Use the [release notes helper script](https://github.com/simd-everywhere/simde/wiki/release-notes-helper)
to generate the preliminary list. Then group the changes and review the descriptions and look out for `????`

Mostly the first line of the commit line is a good summary, but please think
through each entry and (re)write a summary that helps users quickly determine
if this change would be interesting/useful to them. For example, include the name
of the intrinsic/function in the summary so that users don't have to click through
each commit themselves.

# SIMDe 0.8

# Summary
## [X86](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md)
There are a total of 6876 SIMD functions on x86, 2937 (42.71%) of which have been implemented in SIMDe so far. Specifically for AVX-512, of the 5270 functions currently in AVX-512, SIMDe implements 1516 (28.77%).
### Newly added function families
* [AES](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md#aes): 5 of 6 (83.33%)
### Newly AVX512 added function families
* [cvtus_storeu](https://github.com/simd-everywhere/implementation-status/blob/main/avx512.md#cvtus_storeu): 1 of 18 (5.56%) implemented.
* [fpclass](https://github.com/simd-everywhere/implementation-status/blob/main/avx512.md#fpclass): 3 of 24 (12.50%) implemented.
* [i32gather](https://github.com/simd-everywhere/implementation-status/blob/main/avx512.md#i32gather): 1 of 8 (12.50%) implemented.
* [i64gather](https://github.com/simd-everywhere/implementation-status/blob/main/avx512.md#i64gather): 8 of 8 :100:
kand
permutex
rcp
reduce
### Additions to existing families
* [AVX512BW](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md#avx512bw): 6 additional, 337 total of 790 (42.66%)
* [AVX512DQ](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md#avx512dq): 5 additional, 112 total of 376 (29.79%)
* [AVX512F](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md#avx512f): 48 additional, 1087 total of 2824 (38.49%)
* [AVX512_FP16](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md#avx512_fp16): 15 additional, 17 total of 1105 (1.54%)
## [Neon](https://github.com/simd-everywhere/implementation-status/blob/main/neon.md)
SIMDe currently implements 4664 out of 6670 (69.93%) NEON functions.  If you don't count poly types, it's 4664 / 5692 (81.94%).
### Newly added families
* abal
* abal_high
* cadd_rot270
* cadd_rot90
* cale
* calt
* cmla_lane
* cmla_rot180_lane
* cmla_rot270_lane
* cmla_rot90_lane
* cvt_n
* div
* fms
* fms_lane
* fms_n
* ld2_dup
* ld2_lane
* ld3_dup
* ld3_lane
* ld4_dup
* mla_high_lane
* mls_lane
* mlsl_high_lane
* qdmlal
* qdmlal_high
* qdmlal_high_lane
* qdmlal_high_n
* qdmlal_lane
* qdmlal_n
* qdmlsl
* qdmlsl_high
* qdmlsl_high_lane
* qdmlsl_high_n
* qdmlsl_lane
* qdmlsl_n
* qdmull_high
* qdmull_high_lane
* qdmull_high_n
* qdmull_lane
* qdmull_n
* sqrt
* st1_x2
* st1_x3
* st1_x4
* st1q_x2
* st1q_x3
* st1q_x4

Finally complete families
* cadd_rot
* cmla_rot_lane
* cvtn
* ld4_dup
* mla_lane
* mlal_high_lane
* qdmlalh
* qdmlalh_lane
* qdmullh_lane
* qrshrnh_n
* qrshrunh_n
## [MSA](https://github.com/simd-everywhere/implementation-status/blob/main/msa.md)
# Details
## Implementation of Arm intrinsics
### NEON
### SVE Intrinsics
## WASM intrinsics
## x86 intrinsics
### SSE*
### AVX
### AVX2
### AVX512
### GFNI 
### XOP
### F16C
### FMA
### SVML
## MIPS MSA intrinics
## Arch support
### arm64
### z/Arch
### Altivec
### e2k (Elbrus)
### Power
## Testing with Docker/Podman & CI
### [Appveyor](https://ci.appveyor.com/project/nemequ/simde/history)
### [Azure](https://dev.azure.com/simd-everywhere/SIMDe/_build?definitionId=3)
### [Circle CI](https://app.circleci.com/pipelines/github/simd-everywhere/simde)
### [Cirrus CI](https://cirrus-ci.com/github/simd-everywhere/simde)
### [Local testing with Docker/Podman](https://github.com/simd-everywhere/simde/tree/master/docker#readme)
### [Drone.io](https://cloud.drone.io/simd-everywhere/simde)
### [GitHub Actions](https://github.com/simd-everywhere/simde/actions)
### Travis
### [Netlify](https://app.netlify.com/sites/simde/)
### [Semaphore CI](https://nemequ.semaphoreci.com/projects/simde)
## Misc



~~~
Template for next time

# Summary
## [X86](https://github.com/simd-everywhere/implementation-status/blob/main/x86.md)
### Newly added function families
### Additions to existing families
## [Neon](https://github.com/simd-everywhere/implementation-status/blob/main/neon.md)
## [MSA](https://github.com/simd-everywhere/implementation-status/blob/main/msa.md)
# Details
## Implementation of Arm intrinsics
### NEON
### SVE Intrinsics
## WASM intrinsics
## x86 intrinsics
### SSE*
### AVX
### AVX2
### AVX512
### GFNI 
### XOP
### F16C
### FMA
### SVML
## MIPS MSA intrinics
## Arch support
### arm64
### z/Arch
### Altivec
### e2k (Elbrus)
### Power
## Testing with Docker/Podman & CI
### [Appveyor](https://ci.appveyor.com/project/nemequ/simde/history)
### [Azure](https://dev.azure.com/simd-everywhere/SIMDe/_build?definitionId=3)
### [Circle CI](https://app.circleci.com/pipelines/github/simd-everywhere/simde)
### [Cirrus CI](https://cirrus-ci.com/github/simd-everywhere/simde)
### [Local testing with Docker/Podman](https://github.com/simd-everywhere/simde/tree/master/docker#readme)
### [Drone.io](https://cloud.drone.io/simd-everywhere/simde)
### [GitHub Actions](https://github.com/simd-everywhere/simde/actions)
### Travis
### [Netlify](https://app.netlify.com/sites/simde/)
### [Semaphore CI](https://nemequ.semaphoreci.com/projects/simde)
## Misc
