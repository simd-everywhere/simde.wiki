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

Complete set of implementations for all NEON intrinsics!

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
 SIMDe currently implements 6670 out of 6670 (100.00%) NEON functions; up from 56.46% in the previous release!
### Newly added families
* abal
* abal_high
* abd
* abdh
* abdl_high
* addhn_high
* aes
* bfdot
* bfdot_lane
* cadd_rot
* cale
* calt
* cmla_lane
* cmla_rot_lane
* copy_lane
* cvt_high
* cvt_n
* cvta
* cvtn
* cvtp
* cvtx
* cvtx_high
* div
* dupb_lane
* duph_lane
* eor3
* fmlal
* fms
* fms_lane
* fms_n
* ld2_dup
* ld2_lane
* ld3_dup
* ld3_lane
* ld4_dup
* maxnmv
* minnmv
* mla_lane
* mla_high_lane
* mls_lane
* mlsl_high_lane
* mmla
* mull_high_lane
* mull_high_n
* mulx
* mulx_lane
* pmaxnm
* pminnm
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
* qdmlslh
* qdmlslh_lane
* qdmulhh
* qdmulhh_lane
* qdmull_high
* qdmull_high_lane
* qdmull_high_n
* qdmull_lane
* qdmull_n
* qdmullh_lane
* qmovun_high
* qrdmlah
* qrdmlah_lane
* qrdmlahh
* qrdmlahh_lane
* qrdmlsh
* qrdmlsh_lane
* qrdmlshh
* qrdmlshh_lane
* qrdmulhh_lane
* qrshl
* qrshlh
* qrshrn_high_n
* qrshrnh_n
* qrshrun_high_n
* qrshrunh_n
* qshl_n
* qshlh_n
* qshluh_n
* qshrn_high_n
* qshrnh_n
* qshrun_high_n
* qshrunh_n
* raddhn
* raddhn_high
* rax
* recp
* rnd32x
* rnd32x
* rnd32x
* rnd64z
* rnda
* rndx
* rshrn_high_n
* rsubhn
* rsubhn
* set_lane
* sha1
* sha1h
* sha256
* sha512
* shll_high_n
* shrn_high_n
* sli_n
* sm3
* sm4
* sqrt
* st1_x2
* st1_x3
* st1_x4
* st1q_x2
* st1q_x3
* st1q_x4
* subhn_high
* sudot_lane
* usdot
* usdot_lane

Finally complete families
* cvtn
* mla_lane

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
