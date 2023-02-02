Here we draft the release notes for the next release.

Note: format is `[summary] [commit hash or PR#] [author(s)]`

Use the [release notes helper script](https://github.com/simd-everywhere/simde/wiki/release-notes-helper)
to generate the preliminary list. Then group the changes and review the descriptions and look out for `????`

Mostly the first line of the commit line is a good summary, but please think
through each entry and (re)write a summary that helps users quickly determine
if this change would be interesting/useful to them. For example, include the name
of the intrinsic/function in the summary so that users don't have to click through
each commit themselves.

# SIMDe 0.7.4

# Summary
- Minimum meson version is now 0.54
- Initial support for [F16C](https://en.wikipedia.org/wiki/F16C)
- Initial support for the E2K (Elbrus) architecture

# Details

## Implementation of NEON intrinsics:
- neon/ext: add `_mm_alignr_{,e}pi8` implementations 6d28f04 @nemequ
- neon/rhadd: optimizations for `rhaddq_xxx` f730009 @aqrit
- neon: test for MMX/SSE instead of x86 when choosing implementation 0366dab @nemequ
- neon/abs: add SSE2 integer abs implementations 6396dc8 @aqrit
- neon/shr_n: fix variable name in GFNI implementation of vshrq_n_s8 e751352 @nemequ
- neon/sqadd: initial implementation eab9d99 @Glitch18
- neon/cvt: don't use vec_ctsl on POWER 8f9582a @nemequ
- neon/cvt, simd128: fix compiler errors on PPC 965e68e @nemequ
- neon/sqadd: work around bug in older clang < 9 1c0dabf @nemequ
- neon/cvt: add __builtin_convertvector implementations d06ea5b @nemequ
- neon/xar: initial implementation 50cd8af @Glitch18
- neon/bcax: initial implementation 96ce481 @Glitch18
- neon/bcax: Adds WASM and SSE2 implementations 0ed3dea @Glitch18
- neon/cmla, neon/cmla_rot{90,180,270}: check compiler versions e98152f @nemequ
- neon/cmla, neon/cmla_rot{90,180,270}, neon/fma: initial implementation 2aff4f9 @Glitch18
- neon/cmla, neon/cmla_rot{90,180,270}: CMLA requires armv8.3+ 280faae @nemequ
- neon/fma: add more extensive feature checking e541dd1 @nemequ
- neon/rndi, sse2: work around several functions missing in GCC 0b6a9c1 @nemequ
- neon/cnt: add x86 implementations of vcntq_s8 a558d6d @nemequ
- neon/cge: implement remaining functions in CGE family f3ad0d4 @Glitch18
- neon/recpe: add some additional implementations stolen from SSE eb18b7c @nemequ
- neon/recpe: recpe_f32 and recpe_f64, native and portable 629d129 @ngzhian
- neon/vld2_u8: native and portable implementation 85d2ed2 @ngzhian
- neon/recpe: Remove duplicate code and fix copyright year 5a27732 @ngzhian
- neon/recps: recps/recpsq for native and portable e8a8a09 @ngzhian
- neon/rsqrte: vrsqrte_f32 and vrsqrteq_f32 on native and portable 8781eb6 @ngzhian
- neon/{min,max}nm: use simde_math_* prefixed min/max functions c1607d2 @nemequ
- neon/ld{2,3,4}: silence false positive diagnostic on GCC 7 3f737a3 @nemequ
- neon/st2: vst2(q) f32 s8 s16 s32 u8 u16 u32 1e38dcb @ngzhian
- neon/vld2: vld2_{u16,u32} and vld2q_{u8,u16,u32,f32} b43d434 @ngzhian
- neon/fma_n: initial implementation 06d5a62 @nemequ
- neon/rsqrte: use vmls for fallbacks. 990b458 @nemequ
- neon/fma: add a couple x86 and PPC implementations 7a2860b @nemequ
- neon/mls: add _mm_fnmadd_* implementations of vmls*_f* 70e0c20 @nemequ
- neon/rsqrts: vrsqrts_f32 and vrsqrtsq_f32 native and portable de8c592 @ngzhian
- neon: replace some more abs/labs/llabs usage with simde_math_* versions c59853a @nemequ
- neon/cvt: cast result of float/double comparison dc215cd @ngzhian
- neon/shrn_n: s16 s32 s64 u16 u32 u64 portable and native 8810cdd @ngzhian
- neon: port additional code to new style 1c744fd @nemequ
- neon/types: reverse logic for SIMDE_ARM_NEON_FORCE_NATIVE_TYPES 7776a8c @nemequ
- neon/types: use vector extensions for public types when available 790e263 @nemequ
- neon: refactor to use different types on all targets c17957a @nemequ
- neon/{min,max}nm: add some headers for -ffast-math ebe5c7d @nemequ
- neon/vmovq: define vmovq_n as aliases for vdup_n ff7472b @ngzhian
- neon/vdup: vdupq_lane_f32 native and portable e2ae5dc @ngzhian
- neon/ld1_dup: split from ld1, dup_n fallbacks, WASM implementations 4c586e0 @nemequ
- neon/vld1q_dup: native and portable implementations 650d531 @ngzhian
- neon/get_low: use __builtin_shufflevector if available ea3f75e @ngzhian
- neon/get_high: add __builtin_shufflevector optimizations 4003afa @ngzhian
- neon/cgez: complete implementation of CGEZ family 6d86a20 @Glitch18
- neon/abd: Wasm SIMD implementation 220db33 @ngzhian
- neon/ext: add __builtin_shufflevector implementation de8fe89 @ngzhian
- neon/ld1: add Wasm SIMD implementation a79bc15 @ngzhian
- neon/ld2: apply optimizations from previous commit to other extensions 078bb00 @nemequ
- neon/ld2: Wasm optimizations 3b3014f @ngzhian
- neon/mls_n: initial implementation 042c6eb @nemequ
- neon/shrn_n: Wasm SIMD optimizations 40b4549 @ngzhian
- neon/dot_lane: correct implementations of dot_lane functions 4a9ca8a @Glitch18
- neon/st2,st1: use zip + st1 to implement st2 7929406 @ngzhian
- neon/dup_n: replace remaining functions with dup_n implementations 27a13b0 @nemequ
- neon/dup_lane: use dup_n 2b4a009 @ngzhian
- neon/dup_lane: add shuffle-based implementations 014ee00 @nemequ
- neon/cvt: add out-of-range and NaN tests 7d0e2ac @nemequ
- neon/dot_lane: add remaining implementation 3f1c1fa @Glitch18
- neon/recps: Use vector ops instead of relying on autovec 7e420a1 @ngzhian
- neon/qrshrun_n: native and portable implementations d5e805b @ngzhian
- neon/rshrn_n: native and portable implementations a703711 @ngzhian
- neon/cle: Add implementations for remaining functions 7894c7d @Glitch18
- neon/fma_n: the 32-bit functions are missing on GCC on arm dab4342 @nemequ
- neon/ld4: work around spurious warning on clang < 10 64e9db0 @nemequ
- neon/qdmulh: add shuffle-based implementations 8cf3afc @nemequ
- neon/qdmulh_n: native and portable implementations 55a9c07 @ngzhian
- neon/qrshrn_n: native and portable implementations 2595b3e @ngzhian
- neon/ld1_lane: portable and native implementations 9051a51 @ngzhian
- neon/cgtz: Add implementations of remaining functions 4d749b5 @Glitch18
- neon/cgt: Add implementation of remaining functions 9930c43 @Glitch18
- neon/ld4_lane: move private type usage to inside loop 0d1ab79 @nemequ
- neon/ld4_lane: native and portable implementations a973cab @ngzhian
- neon/ld1_dup: native and portable (64-bit vectors) debb3c8 @ngzhian
- neon/dup_lane: implement vdupq_lane_f64 df320d1 @Glitch18
- neon/shll_n: native and portable implementations 98ac861 @ngzhian
- neon/dupq_lane: native and portable 893db57 @ngzhian
- neon/st4_lane: portable and native *_{s,u}{8,16,32} b231820 @ngzhian
- neon/st3_lane: portable and native *_{s,u}{8,16,32} ae308b2 @ngzhian
- neon/st2_lane: portable and native for _{u,s}{8,16,32} 8ee1eb4 @ngzhian
- neon/cltz: Add scalar functions and natural vector fallbacks 2960ef0 @Glitch18
- neon/clt: Add implementations of scalar functions bc636e1 @Glitch18
- neon/clez: Add implementaions of scalar functions bc72880 @Glitch18
- neon/addhn: initial implementation e9ee066 @nemequ
- neon/qshrn_n: initial implementation d9260dc @nemequ
- neon/qrdmulh: native aliases for scalar functions should be A64 f7820fc @nemequ
- neon/qrdmulh_lane: initial implementation dc2ea75 @nemequ
- neon/subhn: initial implementation ca62754 @nemequ
- neon/sri_n: add 128-bit implementations aa832e1 @nemequ
- neon/mull_lane: initial implementation 4dd488d @nemequ
- neon/mlsl_lane: initial implementation de78ae9 @nemequ
- neon/mlal_lane: initial implementation 82e36ed @nemequ
- neon/dup_lane: fix macro for simde_vdup_laneq_u16 9461557 @nemequ
- neon/{add,sub}w_high: use vmovl_high instead of vmovl + get_high b897331 @nemequ
- neon/sri_n: native and portable f6cf839 @ngzhian
- neon/qshrun_n: native and portable implementations c29f9fb @ngzhian
- neon/qdmulh_lane: native and portable 79dc1ee @ngzhian
- neon/qrdmulh_lane: fix typo in undefs 3794620 @ngzhian
- neon/ld{2,3,4}: disable -Wmaybe-uninitialized on all recent GCC e142a59 @nemequ
- neon/fma_lane: portable and native implementations 555ef3e @Glitch18
- neon/mul_lane: finish implementation of function family 5d2e4bc @Glitch18
- neon/;shlu_n: faster WASM implementations 5576d8a @nemequ
- neon/qshlu_n: initial implementation 77af9f1 @Glitch18
- neon/ld4: use conformant array parameters 723a8a8 @nemequ
- neon/vld4: Wasm optimization of vld4q_u8 07387bf @ngzhian
- neon/st3q_u8: Wasm optimization 687460c @ngzhian
- neon/qdmull: add WASM implementations 7d7a43b @nemequ
- neon/movl: improve WASM implementation ccffc23 @nemequ
- neon/tbl: add WASM implementation of vtbl1_u8 d05fa59 @nemequ
- neon/tst: implement scalar functions 41c2f8a @Glitch18
- neon/hadd,hsub: optimization for Wasm ebe09d8 @ngzhian
- neon/st3: Add shuffle vector implementations 52da8d4 @Glitch18
- neon/ext: clean up shuffle-based implementation f1de709 @nemequ
- neon/qrshrun_n: Add scalar function implementations 49300fa @Glitch18
- neon/rshr_n: Add scalar function implementations 465c1ec @Glitch18
- neon/rndn: Add macro corrections d01618a @Glitch18
- neon/qshrun_n: Add scalar function implementations eeaad75 @Glitch18
- neon/rshl: Add scalar function implementations c641cbd @Glitch18
- neon/rndn: Add scalar function implementation d5d6509 @Glitch18
- neon/qdmulh: Add scalar function implementations 68e7a0e @Glitch18
- neon/pmin: Add scalar function implementations 38f7499 @Glitch18
- neon/pmax: Add scalar function implementations a287eaa @Glitch18
- neon/padd: Add scalar function implementations fe21dc1 @Glitch18
- neon/neg: Complete implementation of function family 6423a26 @Glitch18
- neon/dup_lane: Complete implementation of function family 12fb731 @Glitch18
- neon/fma_lane: Implement fmaq_lane functions a77e6ad @Glitch18
- neon/sra_n: Add scalar function implementations 272c2cf @Glitch18
- neon/shr_n: Add scalar function implementations e3e4b8e @Glitch18
- neon/sub: Implements the two remaining scalar functions 74e5b82 @Glitch18
- neon/zip1: add armv7 implementations d4ded0a @nemequ
- neon/cvt: fix a couple of s390x implementations' NaN handling a8bd33d @nemequ
- neon/mul_lane: Add mul_laneq functions 86b039c @Glitch18
- neon/sri_n: Add scalar function implementations dcbcab5 @Glitch18
- neon/shl_n: Add scalar function implementations 267ab66 @Glitch18
- neon/shl: Add scalar implementations 89fdad8 @Glitch18
- neon/rsra_n: Add scalar function implementations 4944075 @Glitch18
- neon/qshrn_n: Add scalar function implementations b4eed3e @Glitch18
- neon/qrshrn_n: Add scalar function implementations ffa09ca @Glitch18
- neon/rshr_n: Add custom scalar function for utility 3a0ef81 @Glitch18
- neon/ld2: Implement remaining functions e68f728 @Glitch18
- neon/ld1_lane: Implement remaining functions de2de8d @Glitch18
- neon/rsqrte: Implement remaining functions 75c1495 @Glitch18
- neon/rsqrts: Add remaining function implementations ed5e971 @Glitch18
- neon/qdmulh_lane: Add remaining function implementations 1c64794 @Glitch18
- neon/recpe: Add remaining function implementations 9d8e77f @Glitch18
- neon/recps: Add scalar function implementations 9c67d34 @Glitch18
- neon/qrdmulh_lane: Add scalar function implementations 9ab1446 @Glitch18
- neon/cle: add some x86 implementations 5906cc9 @nemequ
- neon/cle: improve formatting of some x86 implementations d81c7e7 @nemequ
- neon/st4_lane: Implement remaining functions 5be1b07 @Glitch18
- neon/st3_lane: Implement remaining functions 982d2a9 @Glitch18
- neon/st2_lane: Implement remaining functions 4cbed4a @Glitch18
- neon/ld1_dup: Add f64 function implementations 6c71aac @Glitch18
- neon/cvt: add some faster x86 float->int/uint conversions ceaaf13 @nemequ
- neon/cvt: Add vcvt_f32_f64 and vcvt_f64_f32 implementations 8398f73 @Glitch18
- neon/st2: Implement remaining functions 43c4b52 @Glitch18
- neon/ld4_lane: Implement remaining functions 179fb79 @Glitch18
- neon/qshlu_n: Add scalar function implementations f7b59a5 @Glitch18
- neon/qadd: add several improved x86 and vector extension versions 4e48e5c @nemequ
- neon/qadd: improve SSE implementation 8fbe7cd @nemequ
- neon/qsub: add some SSE and vector extension implementations 1cb520a @nemequ
- neon/min: add SSE2 vminq_u32 implementation 2cf165e @nemequ
- neon/min: add SSE2 vqsubq_u32 implementation 117de35 @nemequ
- neon/qrdmulh: steal WASM q15mulr_sat implementation for qrdmulhq_s16 ccacf94 @nemequ
- neon/cgt, simd128: improve some unsigned comparisons on x86 ae6702a @nemequ
- neon/abd: add much better implementations c3ddbbe @nemequ
- neon/cvt, relaxed-simd: add work-around for GCC bug #101614 11aa006 @nemequ
- neon/cvt: disable some code on 32-bit x86 which uses _mm_cvttsd_si64 48edfa9 @nemequ
- neon/mlal_lane: remove stray include 2168ca0 @nemequ
- neon/rndn: work around some missing functions in GCC on armv8 050f935 @nemequ
- neon/mul: implement unsigned multiplication using signed functions 979552a @nemequ
- neon/qadd: fix warning in ternarylogic call in vaddq_u32 fad2470 @nemequ
- neon/qabs: add some faster implementations 6cd925e @nemequ
- neon/ld1q: u8_x2, u8_x3, u8_x4 341006c @ngzhian
- neon/mul: add improved SSE2 vmulq_s8 implementation c6c6361 @nemequ
- neon/rndn: Fix macros to workaround bugs 90c910b @Glitch18
- neon/ld1: Fix macros in order to workaround bugs f26f775 @Glitch18
- neon/cge: Implement f16 functions a512986 @Glitch18
- neon/cagt: Implement f16 functions 452a6d3 @Glitch18
- neon/bsl: Implement f16 functions edb75b5 @Glitch18
- neon/reinterpret: f16_u16 and u16_f16 implementations 9aedd5d @Glitch18
- neon/add: Implement f16 functions e69239c @Glitch18
- neon/ceqz: Implement f16 functions dd2ebf2 @Glitch18
- neon/dup_n: Implement f16 functions 14fdf88 @Glitch18
- neon/ceq: Implement f16 functions f24ab3d @Glitch18
- neon/st1: Add f16 functions f58bd3c @Glitch18
- neon/cvt: Implement f16 functions b6a9882 @Glitch18
- neon/ld1: Implement f16 functions 6e89a9c @Glitch18
- neon/cage: Initial f16 implementations 20df81d @Glitch18
- neon: Implement f16 types 21496f6 @Glitch18
- neon/reinterpret: change defines to work with templated callers 7f9794a @ngzhian
- neon/cge: Improve some of the SSE2 fallbacks 647dc12 @Glitch18
- neon/clt: Add SSE/AVX512 fallbacks 6a19637 @Glitch18
- neon/mlsl_high_n: initial implementation ca1a4c3 @dgazzoni
- neon/mlal_high_n: initial implementation d6f75fa @dgazzoni
- neon/subl_high: initial implementation 36d6d11 @dgazzoni
- neon/types: remove duplicate NEON float16_t definitions 7f40f35 @dgazzoni
- neon ld2: gcc-12 fixes 041b1bd @mr-c
- neon/ld1[q]_*_x2: initial implementation cd14634 @dgazzoni

## WASM intrinsics
- Add WebAssembly SIMD128 implementation. db758eb @nemequ
- README: include WASM SIMD128 in list of completed extensions 20664a6 @nemequ
- features: don't define __wasm_unimplemented_simd128__ 57efb02 @nemequ
- Update WASM SIMD intrinsics to match new names. 20682c1 @nemequ
- simd128: add clang implementation of wasm_f64x2_promote_low_f32x4 804b833 @nemequ
- simd128: cast to int ptrs instead of void* in wasm_v128_load*_lane 65db4cf @nemequ
- simd128: add some implementations of convert functions bdc8698 @nemequ
- simd128: implement remaining functions 271d1e4 @nemequ
- simd128: don't call 64-bit only functions on 32-bit targets 631cf53 @nemequ
- simd128: fix native aliases 7078ab4 @nemequ
- simd128: clean up some -Wvector-conversion warnings 5c8d7b3 @nemequ
- simd128: lots of NEON implementations 0e43903 @nemequ
- simd128: add more implementations of splat and bitselect functions c734535 @nemequ
- simd128: add additional cast in wasm_i32x4_abs 34b775d @nemequ
- simd128: add movemask-based implementations of any/all_true functions 22609d4 @nemequ
- simd128: add missing WASM SIMD128 functions f4ee32a @nemequ

## x86 intrinsics
- Fix native aliases for amd64-only functions f0e9755 @nemequ

### MMX

### SSE*
- sse2: workaround missing `vcvtnq_s32_f32` on GCC e11258e @jpcima
- sse2: fix incompatible argument in A32 impl. of `_mm_cvtps_epi32` b5fbe39 @jpcima
- ssse3: Add SSE2 integer abs implementation 2de8624 @aqrit
- sse4.2: re-enable native `_mm_cmpgt_epi64` 7117c48 @aqrit
- sse2: remove AArch64 implementation of _mm_movemask_epi8 c595f6b @nemequ

### AVX
- avx: work around missing `_mm256_{load,store}u_m128{,i,d}` on LCC a3a39e2 @nemequ

### AVX2

### AVX512
- avx512/abs: add SSE2 implementation of `_mm_abs_epi64` 5c2f423 @aqrit
- avx512/madd: fix arguments for native aliases ae545ce @nemequ
- avx512/madd: explicitly promote 16-bit elements to 32-bit e5dd146 @nemequ
- avx512: work around several bugs in older versions of clang e64231e @nemequ

### GFNI 
- gfni: improve ARM NEON implementation a99a3ec @rosbif
- gfni: add ARM, PPC and WASM implementations of *gf2p8mul* intrinsics 61126b3 @rosbif
- gfni: add cast to work around -Wimplicit-int-conversion warning d066a1c @nemequ
- gfni: remove unintentional dependency on vector extensions bdfa828 @nemequ
- gfni: work around clang bug #50932 7d4beba @nemequ
- gfni: work around error with vec_bperm on clang-10 on POWER 8620bd0 @nemequ
- gfni: replace vec_and and vec_xor with & and ^ on z/arch f5577dc @nemequ
- gfni: add many x86, ARM, z/Arch, PPC and WASM implementations 97eb961 @rosbif

### XOP

### F16C
- f16c: initial implementation 62c1087 @nemequ

### SVML
- svml: trivial indentation fix 2176652 @nemequ

## Arch support
- various: correct PPC and z/Arch versions plus typo ac8d722 @rosbif

### z/Arch
- Correctly detect and handle z/Arch and its vector extensions 4a3f466 @nemequ
- Fix z/Arch without zvector. b8af226 @nemequ
- sse, sse2: add several z/Arch implementations 4f628ac @nemequ
- sse2, sse4.1: additional z/Arch implementations for ksw2 ee24439 @milot-mirdita
- Many additional z/Architecture implementations of x86 functions 5a2b035 @nemequ
- se2, sse4.1: additional z/Arch implementations for ksw2 ee24439 @milot-mirdita
- sse4.1, neon/bsl: v/Arch implementations of blendv/bsl functions 80a8484 @nemequ
- z/Architecture implementations for remaining min/max functions 694d547 @nemequ
- neon/cvt: z/Arch implementations 107fab8 @nemequ
- sse, sse4.1: z/Arch implementations of some rounding functions 9fb1509 @nemequ
- sse, sse2, neon/dup_n: lots of z/Arch splat-based implementations 874d51f @nemequ
- gfni: add z/Arch version c12f111 @rosbif
- x86,arm/neon: Correct z/Arch versions 50fba9b @rosbif
- features: add z/arch to SIMDE_NATURAL_VECTOR_SIZE d41999b @nemequ

### Altivec
- sse, sse2: generate to/from altivec functions for SSE/SSE2 types. dd3ff53 @nemequ
- docker: power9-clang ignore deprecated-altivec-src-compat warnings b70f1a2 @mr-c
- sse4.1: PPC AltiVec has no vec_splat_s64 debbf73 @rosbif
- arch: fix SIMDE_ARCH_POWER_ALTIVEC_CHECK to include AltiVec check 8534e64 @nemequ
- simd128: add AltiVec implementations of any/all_true a3b2630 @nemequ

### e2k (Elbrus
- e2k: Introduce E2K (Elbrus) architecture 093b2c5 @makise-homura
- e2k, ppc: Make shifts unsigned 24ddeba @makise-homura

## Testing with Docker/Podman & CI
- gh-actions: add some bionic-era GCC builds ccdd24b @nemequ
- gh-actions: add several clang builds e4b4646 @nemequ
- drone: read testlog.txt if tests fail eb71d89 @nemequ
- docker: add -march=z14 -mzvector to s390x-gcc-10 build. 8f60406 @nemeq
- docker: use z13 instead of z14 for s390x architecture a524be2 @nemequ
- docker: install meson from pip df63f88 @nemequ
- docker: use meson 0.55.0 instead of 0.54.0. 5112bf2 @nemequ
- docker: add platform dependent fixes for docker 3dd58b9 @Glitch18
- docker: fix script exiting bug 6770ec0 @Glitch18
- gh-actions: add some bionic-era GCC builds. ccdd24b @nemequ
- Remove Travis CI. 17a27e7 @nemequ
- gh-actions: temporarily disable emscripten build 71ea291 @nemequ
- codeql: analyze the merge commit d3a40e1 @mr-c
- gh-actions: automatically detect whether to use SDE bb69b54 @nemequ
- download-sde: be more tolerant of changes on Intel's web site 87bb927 @nemequ
- meson: require meson version 0.54 349da2b @makise-homura
- testing: Require exact matches for abs functions 9085d94 @jpcima
- test: replace 1e-##precision with to_slop functions 9adcc21 @nemequ
- test: allow passing INT_MAX for precision for exact comparisons e903b7f @nemequ
- docker: only rebuild image if older than a week d9b1322 @nemequ
- docker: fix build when the image doesn't exist yet ab3b509 @nemequ
- drone: configure apt to retry failed downloads 1c442b4 @nemequ
- gh-actions: disable clang-3.9 build 7fcb64d @nemequ
- docker: skip date check when building image for the first time a1c4728 @Glitch18
- docker: allow overriding the BUILD_IMAGE setting ca6f690 @nemequ
- gh-actions: use ctest to run CMake tests so we can output on failure 03f6ebe @nemequ
- cirrus: add -Db_lundef=false to sanitizer buld 5a0fc02 @nemequ
- gh-actions: try commit message witohut quotes on implementation-status 3f81cac @nemequ
- gh-actions: add action to update the implementation-status repo 333f077 @nemequ
- codecov: ignore test/ directory 65e7903 @nemequ
- docker: Add a prompt before rebuilding image c2cff9f @Glitch18
- docker: Fix BUILD_IMAGE always being set to 'y' 368a777 @Glitch18
- travis:  use -march=native and GCC on s390x 5b9b2af @nemequ
- gh-actions: use -O2 instead of -O3 on emscripten 636f145 @nemequ
- cmake: generate most declare-suites.h files 5d62f0d @nemequ
- Add Windows ARM64 CI f12fd00 @tommyvct
- gh-actions: only run mSVC Arm checks on msvc-arm branch 3d8a516 @nemequ
- docker: use -O2 instead of -O3 on emscripten 3173499 @nemequ
- gh-actions: switch emscripten build to Meson bde2cb1 @nemequ
- ga: ubuntu-16.04 has been retired, migrate to ubuntu-18.04 6d0c65c @mr-c
- ga: pin to macos-10.15 instead of -latest d64de8c @mr-c
- docker: fix quoting error 830981b @mr-c
- Azure: publish test results 51c24d8 @mr-c
- tests: update download-iig.sh to account for Intel changes 2fdc9a5 @nemequ
- test: fix download script for SDE b3b4975 @nemequ
- Travis CI power9: try using all the cores to speed up b91516f @mr-c
- CI: trim flags for icx/icpc 201dcdb @mr-c
- CI: debian testing gcc: -Wno-error=stringop-overread af24d0c @mr-c
- emscripten: turn off clang's -Wunsafe-buffer-usage for the tests 3caf71d @mr-c
- update SDE download link 24338a2 @mr-c
- CI: test using Intel® oneAPI DPC++/C++ Compiler instead of ICC df144ff @mr-c
- update deps/images for CI 1cf39df @mr-c
- GitHub Actions: Ubuntu 22.04 + system meson dd0b662 @mr-c
- docker: aarch64-clang ; match drone.io flags bbe4416 @mr-c
- docker: skip mips64el from cross-building d3f5fae @mr-c
- Docker: tighten libstdc++NN-dev package selection c44539c @mr-c
- docker: pass -future flag to sde for i686-all-gcc-9 d8658ea @mr-c
- docker: icc, disable depracation notice 505f24a @mr-c
- docker: add Intel ICX testing 4a4eeb6 @mr-c
- docker: add more cross building profiles for modern compilers 89e2c5b @mr-c
- docker: qemu package doesn't exist & is unneeded 9ec8375 @mr-c
- CI: fix longsoon build on CircleCI 3db6d7a @mr-c
- meson docs: don't use deprecated syntax 1a1a6eb @mr-c
- CI: Update codecov to v3 for Node 16 support bd7f8df @wrv
- CI: Update macos build to 11 c30a29b @wrv
- CI: Comment out Ubuntu 18.04 build as will be unsupported in April 2023 6cefe47 @wrv
- CI: Update to actions/checkout@v3 to avoid Node 12 warning 511b5b7 @wrv
- SDE: add -future flag to support all x86 features caa3c6d @wrv
- CI: add -fp-model precise for icx/icpx 7ec32ff @wrv
- CI: update OSSAR action versions a1a63ac @wrv
- CI: cancel GitHub Actions if there is a newer commit 8c56459 @mr-c
- CI: GitHub Actions: test with gcc-12 f6db95d @mr-c
- docker: enable use of ccache 4d42b90 @mr-c
- docker: icx ignore no-tautological-constant-compare warning 97315b8 @mr-c
- docker: add test with Debian default flags, also for armel 0a44b50 @mr-c
- docker:sde tigerlake allows for advanced AVX512 testing 54b5d4e @mr-c

## Misc
- Improve abs function performance on SSE/SSE2 093f6ee @jpcima
- Upgrade Hedley to v15 0d070e1 @nemequ
- detect-clang: fix version numbers for clang < 4.0 8a2c645 @nemequ
- align: add MCST LCC to compilers known to support `__alignof__` 38e3840 @nemequ
- common: add an MCST LCC check for vector features. e38fe50 @nemequ
- complex: fix checks for GCC C complex math support ad8c7e0 @nemequ
- Fix SIMDe link in no-tests README 21f7a2a @maxbachmann
- common: enable OpenMP by default on LCC ff34d1b @nemequ
- README: more thoroughly document OpenMP support 46c65e1 @nemequ
- Add some files to .gitignore 8381a57 @nemequ
- check-flags.sh: move download location from ~ to /opt/intel a361527 @nemequ
- netlify: build amalgamated SVE header 41898ab @nemequ
- travis: bring back some Travis builds 0ec9926 @nemequ
- gh-actions: remove GCC 4.7 build 3997b8f @nemequ
- docker: apt-get update before each other apt command 5560ca0 @nemequ
- github-actions: add action to push to the simde-no-tests repository 1b4647f @milot-mirdita
- gh-actions: move push-to-no-tests.yml into the right directory. 7fbb9c9 @nemequ

Template for next time

# Summary

# Details

## Implementation of NEON intrinsics:

## SVML

## x86 intrinsics

### MMX

### SSE*

### AVX

### AVX2

### AVX512

### GFNI 

### XOP

### F16C

## Testing with Docker/Podman & CI

## Misc