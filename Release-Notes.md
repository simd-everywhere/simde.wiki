Here we draft the release notes for the next release.

Note: format is `[summary] [commit hash or PR#] [author(s)]`

Use the [release notes helper script](https://github.com/simd-everywhere/simde/wiki/release-notes-helper)
to generate the preliminary list. Then group the changes and review the descriptions and look out for `????`

Mostly the first line of the commit line is a good summary, but please think
through each entry and (re)write a summary that helps users quickly determine
if this change would be interesting/useful to them. For example, include the name
of the intrinsic/function in the summary so that users don't have to click through
each commit themselves.

# SIMDe 0.8.4

# Summary

FIXME: TBC

* prefer NATIVE implementations over SIMDE_VECTOR_SUBSCRIPT_OPS by @mr-c in https://github.com/simd-everywhere/simde/commit/4f11a25dd68117b0947c52c5e87b20fa50567acc
* Fix the portable memory functions and test them in CI by @mr-c in https://github.com/simd-everywhere/simde/pull/1311
* psabi warnings: always silence by @mr-c in https://github.com/simd-everywhere/simde/pull/1332

# Details
* legally we cannot accept the output of LLMs 842f544 @mr-c
* add/normalize missing copyrights & license statements 206506d @mr-c

## NEON intrinsics
* avoid warnings when "__ARM_NEON_FP" is not defined. f046ab7 @clopez
* abs: vabs_f32, vabs_f64 and vabsh_f16 clear the sign bit, as FPAbs does bdd5a54 @stellar-aria
* Rename ARM ROL/ROR functions with a SIMDE prefix. cb846d9 @Syonyk
* define native alias only under the inverse of the conditions of a pass-through 2b450c0 @mr-c
* cmla{_rot{90,180,270},}_lane: fix implementations with correct tests (confirmed on an ARMv8.3 system) 00ea77e @wewe5215
- crc32: define `SIMDE_ARCH_ARM_CRC32` and consistently use it 01470d2 @mr-c
- qdmlal: fix saturation (#1194) cf1db25 @Ryo-not-rio
- qdmlsl: fix instructions to use saturation correctly 44a748a @Ryo-not-rio
- qdmulh: Fix vqdmulhs_s32 native alias. 403e942 @Syonyk
* qdmulh: cover the vqdmulh saturation edge in tests 0aeacb6 @jinboson
- qdmull: Fix SQDMULL implementation for 32-bit inputs. (#1255) 948b236 @Syonyk
- qrdmulh: Remove incorrect SSE code. 8e27139 @Syonyk
- qrshl: Fix incorrect UQRSHL implementation. 2c6adb6 @Syonyk 
- qshl: Fix UQSHL to match hardware.  Add extensive test vectors. (#1256) e5d5064 @Syonyk
- qshlu: Fix vqshlud_n_s64 implementation to be 64-bit. 3527e86 @Syonyk
- sli_n: Fix invalid shifts (#1253) 8067442 @Syonyk 
- vminnmv_f16: remove duplicate statement (#1208) d1d9f82 @mr-c
* `ld1{,q_x[234]}`: speedups on SSE[32] & WASM by @mr-c in https://github.com/simd-everywhere/simde/pull/1329
* Avoid undefined behaviour with signed integer multiplication by @rathann in https://github.com/simd-everywhere/simde/pull/1296
* Add NEON float16 multi-vectors to native aliases by @stellar-aria in https://github.com/simd-everywhere/simde/commit/bb7c56f062879911987eda48e43d6ac64e1526cd
* cvt: Check for boundary conditions in saturation for `simde_vcvts_u32_f32` dc4c35b @nileshpatra
* cmla_{,rot{90,180,270}_}lane.h: unshadow the optimized implementations cc7d5c6 @mr-c
* cvt: vcvtq_u32_f32 and vcvtq_u64_f64 convert lanes at or above 2^31 / 2^63 on SSE2 (#1478) 5cc5708 @stellar-aria
* cvt: fix more saturated conversions (#1486) 938298a @cwiede

## WASM intrinsics
* Use vqtbl1q_s8 for swizzle on A64V8 for SIMD and relaxed SIMD cc45f1d @jawj
* fix SSE2 u32x4_trunc_sat_f32x4 conversion 8afeac1 @JairusSWF
* wasm: fix scalar fallback build warnings 65c15e6 @turbolent                     
* wasm: fix scalar SIMD fallbacks 84dc881 @JairusSW
* add i16x8_relaxed_q15mulr, i16x8_relaxed_dot_i8x16_i7x16 and i32x4_relaxed_dot_i8x16_i7x16_add 6d38a12 @matthargett

## x86 intrinsics
* fma: Use 128 bit fnmadd_pd to do 256 bit fnmadd_pd (#1197) bd05320 @AlexK-BD
* some better implementations for MSVC and others without `SIMDE_STATEMENT_EXPR_` 1691ae0 @mr-c
* Added some bmi1 and bmi2 intrinsics 1532653 @ethomag
* fma: improve fallback for simde_mm256_fmadd_pd 31c77a1 @mr-c
* f16: implement rounding support 05dbd17 @TheNumbat
* tidy includes 54bb640 @mr-c
* clmul: allow VEX-encoded _mm256_clmulepi64_epi128 without AVX512VL b480d43 @fo40225
* gfni: performance improvements f24a64e @fo40225
* bmi: enable the 64-bit native intrinsics only for 64-bit systems. e3f6c25 @mr-c
* aes native aliases: add missing #undefs 90e28e2 @mr-c
* x86: fix simde_mm_blend_epi32 and simde_x_mm_negate_pd c0be26b 1a82fe2 @jinboson

### SSE* intrinsics
- sse4.2: Apply half tabular method in `_mm_crc32` family for the best trade-off between performance and lookup table size 0f68b62 @Cuda-Chen
- sse2: move definition of 'value' to correct branch in `simde_mm_loadl_epi64` b8e468a @K-os
- sse2: fix overflow error detected by clang scan-build in simde_mm_srl_epi{16,32,64} when count is too high 
* {sll,srl,sra}: clamp and test out-of-range variable shift amounts by @aqrit in https://github.com/simd-everywhere/simde/commit/cf4ec2d5cc4340efd6e20801d58ef537ef670478 https://github.com/simd-everywhere/simde/commit/11ac5d8980ac9e9e61026e2bf14ab2cb8c61379b1a9d47f @mr-c
* sse{,2,4.1}: fix a few rounding and NaN issues  (#1360) ac0ce43 @TheNumbat

### AVX*
* avx: `_mm256_storeu_pd` and `_mm256_loadu_pd` using 128 bit lanes 96054b8 @AlexK-BD
* avx: use INT64_C when the destination is i64 (#1238) 60a3a24 @jinboson
* avx: use memcpy instead of HEDLEY_REINTERPRET_CAST by @mr-c in https://github.com/simd-everywhere/simde/commit/40f8f99dfff0a66e4ad1f4738e8f11d0c09ac457
* avx: fix native implementation of `simde_mm256_permute2f128_si256` by @ethomag in https://github.com/simd-everywhere/simde/pull/1338
* avx: adjust rounding modes & other LSX fixes (#1379) 51d5f4c @TheNumbat
* avx: fix cvtt bounds d542caa @TheNumbat
* avx: `_mm256_castps128_ps256` maybe uninitialized (#1344) dd8be31 @ethomag
* avx2: make simde_mm256_blend_epi16(a, b, imm8) map to native intrinsic by @ethomag in https://github.com/simd-everywhere/simde/pull/1342
* avx2: `_mm256_permute4x64_epi64`: Avoid "may be used uninitialized" warning by @ethomag in https://github.com/simd-everywhere/simde/commit/9898205de0e81c23b0c409edb704bd88675c24a4
* avx2: {sll,srl,sra}: clamp and test out-of-range variable shift amounts by @aqrit in https://github.com/simd-everywhere/simde/commit/7bf15892d2190113b1d2dba4e2d59d731e6fc6ba https://github.com/simd-everywhere/simde/commit/edb6dfd8aabec9c360522718b1c38a1c48c37ea1
* avx2: to use SIMDE_X86_AVX2_NATIVE guard b5343dc to use direct access f0508fb @woobble

### AVX512
* avx512f: new intrinsics family: fmaddsub (#1246) 6daf535 @robinchrist
* misc fixes for `AVX512{F,VL}_NATIVE` by @mr-c in https://github.com/simd-everywhere/simde/pull/1279
* add: implemented `_mm{,256}_mask{,z}_add_{epi8,ps,pd,sd}` (#1364) ef702b0 @ajraymon
* adds/and: many new functions 9e7d32c @ajraymond
* abs: `_mm256_{mask_abs_epi8,insertf{64x2,32x4}}` (#1359) 7f2dbef @ajraymond
* abs: `_mm256_mask{,z}_abs_epi{8,16,32}` e744c72 @ajraymond
* compress: add maskz_compress_epi8 and mask_compressstoreu_epi8 3191483 @fo40225
* cmpgt: add implementations and tests for simde_mm_cmpgt_epi8_mask, simde_mm256_cmpgt_epi8_mask 3aeb552 @woobble
* cmpneq: finish the implementations; synch with cmpeq by @mr-c in https://github.com/simd-everywhere/simde/commit/83141fd6b78ef7181c33858d1ef9a774cb5033fd
* cmpeq: finish the rest of the intrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1314
* cvt: `_mm512_cvt{epi16_epi{8,64},epi8_epi{32,64}}`, `_mm{,256,512}_cvtepi32_epi{8,16,64}}`, `_mm512_cvtepi64_{epi{8,16},pd}`, `_mm512_cvtpd_epi{32,64}` 985ab71 `_mm_cvtepi16_epi9` 8dc41ed use HEDLEY_REINTERPRET_CAST and HEDLEY_STATIC_CAST for type conversions 3a897df `_mm512_cvtepi8_epi32` use direct access f0508fb update conversion test values to use INT32_MIN for edge cases 1747b24 @woobble
* cvt: add simde_mm512_cvtepu8_epi32 c7e9883 @fo40225
* dpbf16: avoid GCC's broken 512-bit masked intrinsics 86a764e @fo40225
* expand{,loadu}: implement more intrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1312
* extract: add implementations and tests for simde_mm512_extracti64x2_epi64, simde_mm512_mask_extracti64x2_epi64, and simde_mm512_maskz_extracti64x2_epi64 0b134b8 fix simde_mm512_mask_extracti64x2_epi64 and simde_mm512_maskz_extracti64x2_epi64 to use simde_mm_mask_mov_epi64 and simde_mm_maskz_mov_epi64 bfb9b0d add implementations and tests for simde_mm256_extracti64x2_epi64, simde_mm256_mask_extracti64x2_epi64, and simde_mm256_maskz_extracti64x2_epi64 f5c6860 fix macro definition for simde_mm512_mask_extracti32x8_epi32 to use correct feature guard de4257b @woobbl
* insert: `_mm256_insert{f32x4,i64x2}` 1595a38 @ajraymond
* slli & srli: add missing intrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1317
* sllv: new 14ff34b @woobble
* loadu: almost all of the remaining intrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1320
* loadu: add implementation and test for simde_mm256_maskz_loadu_epi8 6dd71de @woobble
* `__mmask8` native by @mr-c in https://github.com/simd-everywhere/simde/pull/1323
* permutexvar: implement mm256_permutexvar_pd directly, without casting d972391 @mr-c
* srli: add mask{,z} varients by @mr-c in https://github.com/simd-everywhere/simde/pull/1310
* storeu: add `_mm256_mask_storeu_epi{8,32,64}` by @michael-chuh in https://github.com/simd-everywhere/simde/pull/1328
* storeu: fix mask storeu zeroing out original memory by @michael-chuh in https://github.com/simd-everywhere/simde/pull/1331
* storeu: implement remaining instrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1334
* stream: Add the AVX-512F non-temporal store/load intrinsics c572063 @herr-thomas-magnusson
* sub: add mask{,z} varients by @michael-chuh in https://github.com/simd-everywhere/simde/pull/1327
* AVX512CD: implement remaining instrinsics by @mr-c in https://github.com/simd-everywhere/simde/pull/1336
* add more reduction functions for 32-bit and 64-bit integers, floating-point, and bitwise operations (#1395) c3e0eb1 @AdrianRiedl
* avx10: turn on most SIMDE_ARCH_X86_AVX512* flags when AVX10.x is enabled fdc4d5f @mr-c

### SVML
### XOP
## Arch support
### Altivec implementations
- wasm: add u16x8 and u8x16 avgr AltiVec optimized implementations f9bf637 @wrv
### arm / arm64
- wasm: add u16x8 and u8x16 avgr NEON optimized implementations 7e65734 @wrv
- wasm simd128: fix a FAST_NANS error on arm64 a9ebb8a @mr-c
- arm neon native: FCMLA with 16-bit floats, requires the FP16 feature 4936149 @mr-c
- arm neon native: replace use of `SIMDE_ARCH_ARM_CHECK(8+)` with feature checks. afd77a9 @mr-c
* enable poly128_t more widely 1740b8a @mr-c
### LongAarch implementations
- float16: use a portable version to avoid compilation errors 600050d @XiWeiGu
- x86/sse2: add lsx support b331ea2 @HecaiYuan
- x86/sse2: small fixes for loongarch d344e3c @jinboson
- x86/sse4.2: add loongarch lsx optimized implementations fa6a869 @HecaiYuan      
- x86/sse4.1: add loongarch lsx optimized implementations f85ad3b @HecaiYuan      
- x86/ssse3: add loongarch lsx optimized implementations 879be03 @HecaiYuan       
- x86/sse3: add loongarch lsx optimized implementations 8fdc0e8 @HecaiYuan        
- x86/sse: Fix type convert error for LSX. a6d4207 @yinshiyou
- x86/sse: add loongarch lsx optimized implementations 49f73d9 @HecaiYuan         
- x86/avx2: add loongarch lasx optimized implementations (#1241) d62ab5a @jinboson
- x86/avx2: small fixes for loongarch 1bbb5af @jinboson                           
- x86/avx: add loongarch lasx optimized implementations (#1239) 5e406dc @jinboson
- x86/avx: reoptimized `simde_mm256_addsub_ps/d` with lasx 4242de3 @jinboson        
- x86/clmul: `_x_bitreverse_u64`: add loongarch implementation (#1249) 866cc57 @jinboson
- x86/fma: add loongarch lasx optimized implementations d2cd71b @jinboson         
- x86/f16c: add loongarch lasx optimized implementations a70fca2 @jinboso
* x86 sse2: fix GCC build failure by @jinboson in https://github.com/simd-everywhere/simde/pull/1287
* x86 sse2: `_mm_div_pd` remove broken LSX implementation by @mr-c in https://github.com/simd-everywhere/simde/commit/239188b9bde2cce47d6e3b9cb9bda9ac2340c4bd
* x86 sse2: LSX fix for simde_x_mm_select_pd by @mr-c in https://github.com/simd-everywhere/simde/commit/c05bb8148fb1d27f3dc5c9b881e42ca620098327
* README: Add LoongArch64 for Hardware support (#1382) 67f02ba @jinboson
* x86/sse2: Fix typo in LSX implementation for simde_mm_cvttpd_epi32 dd260c5 @iv-m 
* x86/sse2 mm_cvttps_epi32 : Fix fast math LSX codepath 3427dcd @iv-m
* x86/sse2 loong64: Fix fast math codepath for simde_mm_cvtps_epi32 cea68d9 @iv-m
* x86/sse: Fix fast math LSX codepath for simde_mm_cmpunord_ps 3f5efb7 @iv-m
* x86/sse2: Fix typo about SIMDE_LOONGARCH_LSX_NATIVE cdcfd24 @HecaiYuan 
* x86/avx512/fixupimm: work around GCC LoongArch bug 121064 56f6d6b @HecaiYuan
* x86/sse: fix conditional compilation for Loongarch LSX 56dfa71 @elysia-best
* x86/avx, avx2: use SIMDE_LOONGARCH_LSX_NATIVE guard for Loongarch LSX intrinsics dac7320 @elysia-best
* x86/avx: Fix LSX implementation issues in comparison and load functions 63cda41 @elysia-best
* arm/neon: add LSX implementations 72abe1e @jinboson
* arm/neon: add LSX implementation for vqdmulhq_s16 183bb2a @jinboson
* arm/neon: add LSX implementations for vpaddlq_{s8,s16,u8,u16} c6bc9b8 @jinboson
* loongarch: report the natural vector size correctly for LSX and LASX b6b7850 @jinboson
* x86: fix the simde_mm_shuffle_pd immediate dispatch on LSX 69d25e9 @jinboson
* x86: fix the NLT, NLE and GE predicates in simde_mm256_cmp_pd on LASX c0fac16 @jinboson
* x86: fix the sign of zero in simde_x_mm_negate_ps on LSX 6ed9312 @jinboson
* x86: fix the NLT, NLE and GE predicates in simde_mm_cmp_sd and simde_mm_cmp_ss 2e52249 @jinboson
### Sparc implementations:
* float16: use a portable version to avoid compilation errors 0ff5341 @brad0
### RISCV64 implementations
- arm: improve performance in vqadd and vmvn in risc-v 17416b1 @zengdage
- arm/neon: additional RVV implementations (43 instructions) - part 1 (#1188) 6346405 @Ruhung
- arm/neon: additional RVV implementations (34 instructions) - part 2. (#1189) c903416 @wewe5215
- x86 sse2: fix `_mm_pause` for RISCV systems ed042d5 @mr-c
* arm neon cge: riscv64 remove broken vcge_s32 impl by @mr-c in https://github.com/simd-everywhere/simde/commit/942df2bf5176ff4841d9567f6b9184084f209057
* [Neon][RVV] Enable RVV when there are zve64d and zvl128b flags. by @Ruhung in https://github.com/simd-everywhere/simde/pull/1284
* [Neon][RVV] Enable RVV segment load/store only when we have __riscv_zvlsseg flag. by @Ruhung in https://github.com/simd-everywhere/simde/pull/1285
* [Neon][RVV] add min.h and max.h RVV implementations. by @Ruhung in https://github.com/simd-everywhere/simde/pull/1283
* [Neon][RVV] Fallback to autovec without mrvv-vector-bits flag. by @Ruhung in https://github.com/simd-everywhere/simde/pull/1282
* [NEON] Fix mvn.h to correctly handle RVV instructions. by @Ruhung in https://github.com/simd-everywhere/simde/commit/1d74b5b536c8881ada5474f15490115e22341e84
* Revert "neon riscv64: Enable RVV segment load/store only when we have `__riscv_zvlsseg` flag. (#1285)" 99fef32 @Ruhung

### WASM
- arm neon st2: add vst2_u8 WASM optimized implementation 9aeb89e @wrv                     
- arm neon shll_n: add vshll WASM optimized implementations 1fdca85 @wrv                      
- arm neon st4: add vst4_u8 WASM optimized implementation 7f47244 @wrv
- sse2: remove redundant `mm_add_pd` optimized implementation for WASM (#1190) 8ee42f6 @wrv
- sse2: Wasm SIMD version of `_mm_sad_epu8` bc37d4b @wrv
* remove use of non-standard `_div` instructions by @mr-c in https://github.com/simd-everywhere/simde/commit/36e30c5ead9c34725d72beef1b3259d7137ac72a
* `__wasm_fp16__` is required for Float16 with emscripten or wasi by @mr-c in https://github.com/simd-everywhere/simde/pull/1333
### PowerPC implementations
* x86 sse2: add powerpc*-darwin support for `simde_mm_pause` by @barracuda156 in https://github.com/simd-everywhere/simde/pull/1319
* math: use fpclassify for isinf on PowerPC to avoid QEMU xststdcsp bug 367716f @fo40225
* x86: fix AltiVec version guards for POWER8-only intrinsics (sse2, sse4.1) be8d455 @fo40225
* arm: fix AltiVec version guards for POWER8-only intrinsics (neon/paddl) 6ca8622 @fo40225
* simd128: fix AltiVec version guards for POWER8-only intrinsics 5c7f634 @fo40225
* arm neon st4: simde_vst4_s16 for wasm a129c19 @0xbe7a
* arm neon qrdmulh: simde_vqrdmulhq_s16 for wasm bf2fb00 @0xbe7
### z/Arch
- neon/cvz: stop using deprecated functions. 776d0b6 @mr-c
## Compiler Specific
### Clang
- Don't use `_Float16` on s390x a1ce45c @mcatanzaro
- Don't use `_Float16` on non-SSE2 x86 40f4d28 @mcatanzaro
- x86 avx512: fix clang type redef error f4daa86 @bd-jahn
* detect-clang: detect version 20 by @mr-c  in https://github.com/simd-everywhere/simde/pull/1303/commits/7c7031e7f0ee9bd5343c4c7bbe2478ad7a4677b6
* clang: mark two bugs as being fixed in Clang 19 by @mr-c in https://github.com/simd-everywhere/simde/commit/d6b282d94278121f6304bc8344eeb8dc68c5e77a
* x86 clmul `_mm_clmulepi64_si12`: add upper-bounds on the clang-check 4c25d8a @mr-c
* make number conversions explicit to avoid warning in clang 21+ 7a66667 @mr-c
* clang 21+ s390x needs '--rtlib=compiler-rt' f286e05 @mr-c
* x86 sse3 simde_mm_loaddup_pd: silence clang 21+ warning cf5f393 @mr-c
* detect-clang: add 21, 22, and 23 6be3225 @mr-c
* clang 21.1.1+: workaround regression in the `_mm_mask{,z}_fixupimm{,_round}_{ss,sd}` intrinsics b928608 @mr-c
* clang-detect: fix version 21 detection in C 3cad6d6 @mr-c
* fix for 179057 has been distributed 161080b @mr-c
* arm neon: additional SIMDE_BUG_CLANG_BROKEN_BF16_FOR_FP16 fixes 3551b69 @mr-c
### GCC
* Use `_Float16` in C++ on aarch64 with GCC 13+ e30e6ec @mcatanzaro
* arm neon: fix arm64 gcc11 build excess elements in vector failure d370f28 @Qingwu-Li
* arm neon: avoid vst1_*_x4 built-in functions in GCC 11 and before 557fd6d @Qingwu-Li
* arm neon sm3: gcc-14 -O3 complained about some possible uninitialized values 99ac62b @mr-c
* arm neon `_vext_p6`: reverse logic to avoid GCC14 i586 bug (#1251) e958b0a @mr-c
* risc64 gcc-14: Disable uninitialized variable warnings for some ARM neon SM3 functions b2ad094 @Syonyk
* simde-aes: gcc 13.2+ ignore unused variable warnings f4f5904 @mr-c
* arm neon gcc-12 FRINT workaround e5605e9 @mr-c
* arm64 gcc FRINT: skip native call on GCC by @mr-c in https://github.com/simd-everywhere/simde/pull/1299
* gcc 13 + 15: two bugs fixed, skip their workarounds if possible by @mr-c in https://github.com/simd-everywhere/simde/pull/1300
* silence some warnings when in `-pedantic` mode by @mr-c in https://github.com/simd-everywhere/simde/pull/1302
* x86 avx g++: silence two more false positive warnings about 'maybe uninitialized' (#1345) 0b7e610 @ethomag
* gcc 15+ arm64+sha3: work around broken vxarq_u64 4cb49ac @mr-c
* gcc 15.2 riscv -O3 arm ext: silence spurious warning 730dd71 @mr-c
* gcc 16.0 riscv -O3 arm ld2: silence spurious warning 9cfa657 @mr-c
* gcc-16 loong64: work around for https://gcc.gnu.org/bugzilla/show_bug.cgi?id=123807 8a57b63 @mr-c
* x86 avx512 s[lr]li loong64: actually use SIMDE_BUG_GCC_123807 to avoid bug 9b78259 @mr-c
* bug 123584 has been fixed in the GCC 16 development branch 58160b2 @mr-c
* Fixes incorrect results with `-O2 -fstack-protector-strong` for x86 avx512 permutexvar by implementing `_mm256_permutexvar_pd` directly, without casting.  d972391 @mr-c
* x86/avx: Workaround for GCC ICE on loongarch64 3a843b8 @iv-m
* x86/avx, x86/sse: workaround for -Werror=maybe-uninitialized on loongarch64 6aaec54 @iv-m
* arm neon ext: small adjustment to reduce risk of -Werror=maybe-uninitialized 7674cf9 @mr-c   
* arm/neon: Disable (maybe) uninitialized variable warnings on loongarch64 a9e2d63 @iv-m
* loong64: work around the vec_perm_const bug in the LoongArch backend 7fbab14 @HecaiYuan  
* math: restrict __builtin_roundeven to glibc >= 2.25 on GCC 10+ 6b772fe @jkkim0724
* x86 avx512 dpbf16: bug submitted and fixed upstream. c1f620b @mr-c
* gcc-16 -O3 silence uninitialized warning 0e4446a @mr-c
* arm neon ld2 gcc: expand use of SIMDE_DIAGNOSTIC_DISABLE_UNINITIALIZED_ c91604e @mr-c
* arm neon bug fixed in gcc-17 bc9ae8f @mr-c
* x86 avx512 and: skip some AVX512VL native intrinsics on GCC prior to 10.x. 44f2762 @mr-c
* arm neon: skip bf16 native intrinsics on before version 13 94e7012 @mr-c
* i386/s390x: scalar vector binary operation bug appears to be fixed in recent versions. 2b111ee @mr-c
* arm: audit of bug 95399; some intrinsics already fixed 626c590 @mr-c
### Emscripten
* cope with deprecation of `__EMSCRIPTEN_major__` 2792ffb @mr-c
### MSVC
* add `simde_MemoryBarrier` to avoid including `<windows.h>` f47e3c5 @Epixu
* x86 avx: fix test for MSVC where CONSTIFY doesn't work by @mr-c in https://github.com/simd-everywhere/simde/pull/1338/commits/a5f746b9a9cb4d4727fdea76ff3033548dff47c6
* fix for including math.h, but not cmath, and then trying to use SIMDe. (#1363) 5926ee9 @mr-c
* still no AVX512FP16, even with /arch:AVX10.1 or .2 7834df7 @mr-c
* x86 avx512: fix for MSVC /arch:AVX10.x for BF16 b15daa0 @mr-c
* no support for 128-bit types 21a649a @mr
* arm64 neon: work around 2 miscompilation bugs 2d1aabc @mr-c 
* arm neon qrshrn_n: mark msvc bug as fixed in Microsoft Visual Studio 18.12.0. dd33c3e @mr-c


## Testing with Docker/Podman & CI
- meson: 0.55.1 is needed for Python 3.12+ 030c07c @mr-c
- x86/avx: Adding several overflow tests for various avx functions e8c881d @qvd808
- arm neon qdmlsl: unroll SIMDE_CONSTIFY for testing macro implemented functions 858b005 @mr-c
- native-aliases test: allow running on macos 6b6e4ef @mr-c
- arm neon abd & cvt tests: add missing import ab5c3e5 @mr-c
- Add tests for vqdmulhs_s32. f56ef45 @Syonyk
- x86 sse2: skip two extreme test cases for `mm_cvtps_epi32` if `SIMDE_FAST_ROUND_TIES` is active. 0e6756b @mr-c
* emscripten64 testing: the "--experimental-wasm-memory64" flag is no longer needed by @mr-c in https://github.com/simd-everywhere/simde/pull/1280
* arm neon: extend native alias testing to the vector types by @mr-c in https://github.com/simd-everywhere/simde/commit/53f8c0853a7231dbf5d1efb0f0eba3529850e996
* test.h: define `__STDC_FORMAT_MACROS` if not defined by @barracuda156 in https://github.com/simd-everywhere/simde/pull/1318
* x86 avx512: skip testing NANs with fpclass if -ffast-math or equivalent by @mr-c in https://github.com/simd-everywhere/simde/commit/0efee69e5c16185cad512aefe503b812167e15fe
* skip NANs for relaxed-simd (#1354) e9cc73d @mr-c
* Fix compilation error for test project (#1357) 83fdacb @ajraymond
* correct name for mm_clmulepi64_si128 test ea09c97 @mr-c
* cmake: remove old deprecated cmake files c6ddddc @ahoarau
* cmake: add cmake support for the interface library 4230ab6 c2b0e2b @ahoarau
* tests: upgrade to meson 1.3.2 52bd659 @mr-c
* x86 sse4.2: mm_cmp[ei]str[acimosz] add tests from sse2neon d41d5d8 @mr-c
* tests: include SIMDe from the system path 1c4f45e @mr-c
* tests: various include cleanups 9684ce4 @mr-c
* x86 avx512 roundscale{,_round}: skip infinity under SIMDE_FAST_MATH 37951ea @HecaiYuan 
* add bfloat support; fix buffer overflow error 302fc49 @mr-c
* CI: drop testing on ubuntu 22.04 4e210bc @mr-c
* test: Avoid -ffinite-math-only on floating point comparisons d325182 @iv-m
* SDE flag checks, implement workaround for pclmul, sse3, and -march=x86-64 880ed81 @mr-c
### [Appveyor](https://ci.appveyor.com/project/nemequ/simde/history)
* stop testing with MSVC 2022 until they fix their regressions b6ea9ba @mr-c
* Revert "appveyor: stop testing with MSVC 2022 until they fix their regressions" 8a02896 @mr-c
* msvc 2026, build for AVX10.[12] 83ea355 @mr-c
* Dockerfile: include the clang linkers 334e6ef @mr-c
### [Azure](https://dev.azure.com/simd-everywhere/SIMDe/_build?definitionId=3)
* disable clang scan-build, it is non-functional e6ad098 @mr-c
* ignore branches targeting other CI systems 89d7bb8 @mr-c
* revert ubuntu-26.04 upgrade 476b595 @mr-c
### [Circle CI](https://app.circleci.com/pipelines/github/simd-everywhere/simde)
- switch container for gcc11 i686 -O2 test 56b7c7a @mr-c
- run on the primary development branch to prime the cache f0de562 @mr-c
- always save ccache cache 02cc09b 6eabe36 @mr-c                                
- add linux arm64 native aliases testing b036110 @mr-c
* use ccache consistently ab758b5 @mr-c
* drop loongson test, already covered better in gh-actions by @mr-c in https://github.com/simd-everywhere/simde/commit/1dd80a3c29c5b0d5c89458c148de43cfc562d73d
* new syntax, add retries for flaky arm64 Ubuntu mirror 1fd4065 @mr-c 
### [Cirrus CI](https://cirrus-ci.com/github/simd-everywhere/simde)
* add Alpine (musl + GCC + SIMDE_NO_NATIVE) df69d38 @jkkim0724
* testing no longer supports clang-17 20d8907 @ajraymond
* migrate Cirrus CI to CircleCI 6202162 @mr-c
### [GitHub Actions](https://github.com/simd-everywhere/simde/actions)
- GitHub has retired the macos-11 runners, add some more -13 (x86-64) and -14 (arm64) testing 32c959c @mr-c
- ensure that gcov is present when needed 6f52a1d @mr-c
- upgrade to Ubuntu 24.04 LTS; upgrade/add GCC 13 / clang 18 d67c190 @mr-c
- test loongson + lsx with gcc14 from Ubuntu Oracular 59bf8de @mr-c
- add CI testing for gcc 11 aarch64/arm64 4b96738 @mr-c
- upgrade gcc-qemu to gcc-14 561556c @mr-c
- test aarch64 without extra features 6686232 @mr-c
- add loongarch64 clang-18 test ac3870b @mr-c
- clean up install list 9cbeced @mr-c
- pin emsdk to earlier version until https://github.com/llvm/llvm-project/issues/117200 is fixed and released 3257054 @mr-c
- upgrade Ubuntu Mantic to Ubuntu Noble (24.04) e1bc420 @mr-c
- macos: xcode 14.3.1 is no longer available, switch to macos-15 to test xcode 16.0 7035777 @mr-c
- msvc-arm64: turn off due to compiler issue 6802efa @mr-c
- macos 12: deprecated, going offline on 2024-12-03 2bb7f48 @mr-c
- update CI test for loongarch 0cf3528 @jinboson
- Add some native Linux arm64 clang builds 2f0c939 @mr-c
- aarch64 qemu testing: increase arm levels and features targeted. 067ab5d @mr-c
- Add more native Linux arm64 builds 693337a @mr-c
- more ccache 17b2cbf @mr-c 
* build(deps): bump hendrikmuhs/ccache-action from 1.2.16 to 1.2.17 by @dependabot[bot] in https://github.com/simd-everywhere/simde/pull/1278
* test on clang 19 & 20 by @mr-c in https://github.com/simd-everywhere/simde/pull/1303
* build(deps): bump actions/checkout from 4 to 5 by @dependabot[bot] in https://github.com/simd-everywhere/simde/pull/1305
* build(deps): bump actions/setup-python from 5 to 6 by @dependabot[bot] in https://github.com/simd-everywhere/simde/pull/1316
* build(deps): bump actions/setup-dotnet from 4 to 5 by @dependabot[bot] in https://github.com/simd-everywhere/simde/pull/1315
* x86 upgrade to GCC-14 by @mr-c in https://github.com/simd-everywhere/simde/
* run actionlint automatically by @mr-c in https://github.com/simd-everywhere/simde/commit/7da3fb1d7f9ad859290f7141403036c3c90bf668
* make actionlint/shellcheck clean by @mr-c in https://github.com/simd-everywhere/simde/commit/0f2aecfa4a0e595dcb4bcb050759472e78b52d9d
* simplify gcc loongarch64 testing by @mr-c in https://github.com/simd-everywhere/simde/commit/c9ee1e6598a3a9cd5c31eeab21a33394906c4bde
* macos 16, undef _LIBCPP_ENABLE_ASSERTIONS by @mr-c in https://github.com/simd-everywhere/simde/commit/51743e7920b6e867678cb50e9c62effe28f70b33commit/1995014c5990566f41cf78daa2f281b20898a6d6
* build(deps): bump ad-m/github-push-action from 0.8.0 to 1.0.0 by @dependabot[bot] in https://github.com/simd-everywhere/simde/pull/1325
* ccache upgrade by @mr-c in https://github.com/simd-everywhere/simde/pull/1324
* emscripten: silence several warnings by @mr-c in https://github.com/simd-everywhere/simde/commit/47513c1868833f524740db01928bf4bdb3fd504c
* Revert "gh-actions: pin emsdk to earlier version until https://github.com/llvm/llvm-project/issues/117200 is fixed and released" by @mr-c in https://github.com/simd-everywhere/simde/commit/ced7f1e73bbd53497b9ac9d274f2cf21cce0cee2
* build(deps): bump github/codeql-action from 3 to 4 (#1346) 9130a9f @dependabot[bot]
* remove macos-13 target, as this OS is no longer supported d0e7053 @ajraymond
* build(deps): bump actions/checkout from 5 to 6 (#1355) c9f4e02 @dependabot[bot]
* qemu aarch64: also test sve2-bitperm 721c1d1 @mr-c
* emscripten: switch off of TOT temporarily 5b7267a @ajraymond
* gcc-qemu, upgrade to GCC 15.2 when possible afd07f5 @mr-c           
* macos: add xcode 26.x & macos-26 a55e26a @mr-c                       
* pr-cleanup: strip newlines 20cc128 @mr-c                             
* delete caches when a PR is closed 4500802 @mr-c                     
* speed up setup of native-aliases 827bb1e @mr-c
* removed duplicated ninja-build refs 7484175 @mr-c                   
* codeql, no need to build 35469dc @mr-c                              
* no apt update needed with add-apt-repository 286c7a7 @mr-c          
* CI: normalize ccache usage ba82ef6 @mr-c                             
* use single-cpu runner, when possible 4f774a5 @mr-c                  
* upgrade to gcc 15 widely, stop cache eviction by age 613c365 @mr-c
* test using gcc-16 snapshot b94a62b @mr-c
* test with clang 21 & 22 f682b27 @mr-c                               
* gcc-16, fix selection of APT repos 2ba9637 @mr-c
* add cmake packaging ci d17d615 @ahoarau
* gcc-16: enable running on other forks 2da1f56 @mr-c
* gcc-16: enable extra apt arguments, like --snapshot 8c3a012 @mr-c
* retire 8 qemu arm jobs in favor of compiling on real arm systems. 63304be @mr-c
* clang test -21 while we wait for the -22 packages to return 8647a1a @mr-c
* gcc-16: fix typo 3d5f513 @mr-c 
* gcc-qemu: only add extra repository for gcc-15 on Ubuntu 24.04 4a662e6 @mr-c
* gcc-16: armel seems to be no longer available c86a433 @mr-c 
* build(deps): bump EndBug/add-and-commit from 9 to 10 (#1397) 856df51 @dependabot[bot]
* build(deps): bump ad-m/github-push-action from 1.0.0 to 1.1.0 2214c66 @dependabot[bot]
* tighten github actions with zizmor f3e8262 @mr-c
* gh-actions: move formatting check to stand-alone file for local usage bd08cf4 @mr-c
* deploy, adjust permissions e41da33 @mr-c                            
* build(deps): bump ad-m/github-push-action from 1.1.0 to 1.3.0 aa4554c @dependabot[bot]
* add GCC 14 power7 cross job to gcc-qemu matrix de2e296 @fo40225
* build(deps): bump EndBug/add-and-commit from 10.0.0 to 11.0.0 1cbf0cd @dependabot[bot]
* build(deps): bump actions/setup-python from 6.2.0 to 7.0.0 9d2cda6 @dependabot[bot]
* build(deps): bump actions/checkout from 6.0.2 to 7.0.1 7f97a53 @dependabot[bot] 
* build(deps): bump zizmorcore/zizmor-action from 0.6.1 to 0.6.2 7915a5f @dependabot[bot]
* drop codeql, no longer free of charge 6be46b9 @mr-c                 
* zizmor fixes a9592b9 @mr-c                                          
* build(deps): bump actions/setup-dotnet from 5.2.0 to 6.0.0 47c376c @dependabot[bot]
* build(deps): bump hendrikmuhs/ccache-action from 1.2.20 to 1.2.23 262424b @dependabot[bot]
* clang-21 x64 without march=native 2a62bf7 @mr-c                      
* macos 26.{4.1,5} with clang-21 5eef610 @mr-c                        
* x86 sapphire rapids, include bf16 feature. 107554e @mr-c            
* build(deps): bump zizmorcore/zizmor-action from 0.5.3 to 0.6.1 6168b1c @dependabot[bot]
* gcc-16: fix install c285589 @mr-c                                    
* upgrade actions/checkout 428a29e @mr-c
* build(deps): bump EndBug/add-and-commit from 11.0.0 to 11.1.1 (#1435) 8634653 @dependabot[bot]
* build(deps): bump github/codeql-action/upload-sarif (#1436) 009e833 @dependabot[bot]
* Delete .github/workflows/ossar-analysis.yml b49b253 @mr-c                       
* new PPA for ccache 9d72b63 @mr-c                                    
* safer ccache cache key construction 9fc66e0 @mr-c
* add cross-compilation  for Loongarch64 GCC 14 with only LSX enabled 3e31591 @elysia-best
* test loongarch64 with -Ofast 3c2f1dc @mr-c
* gcc-16: ubuntu 26.04 with newer qemu (10.2.1+) 2401198 @mr-c         
* actionlint: upgrade to recognize ubuntu-26.04 ffa1db4 @mr-c          
* upgrade qemu for loong64 ad34446 @mr-c                              
* clang-qemu: test versions 21 & 22 for loong64 with -ffast-math 2b72429 @mr-c
* run cache cleanup on faster ubuntu-slim c65678d @mr-c
* clang-qemu & macos: upgrade and test newer 59b52d0 @mr-c             
* macos 14* is deprecated. 8a6d3b4 @mr-c                               
* test clang 23 1886453 @mr-c                                         
* PR cache cleanup: tweak to enable correct secrets from forks 9e9f8eb @mr-c
* pr-cleanup needs a full runner for permissions reasons 022be3c @mr-c
* test clang 22 13d55b3 @mr-c                                         
* revert ubuntu upgrades that failed af5c791 @mr-c                                
* switch to arm64 based qemu builds 3379188 @mr-c                     
* clang-qemu s390x fix 8ae99b7 @mr-c                                   
* drop clang-19 on Intel due flakiness from https://github.com/actions/runner-images/issues/14296 c3be40e @mr-c
* simplify how the correct libstdc++-*-dev-*-cross packages are selected 029ccc8 @mr-c
* upgrade to Ubuntu 26.04 where possible 41c390c @mr-c
* add native arm64 msvc 41e12a3 @mr-c
* build(deps): bump hendrikmuhs/ccache-action from 1.2.23 to 1.2.24 9bd8e07 @dependabot[bot]
* build(deps): bump zizmorcore/zizmor-action from 0.6.2 to 0.6.3 2b2a2b8 @dependabot[bot]
* gh-actions: enable native riscv64 on Ubuntu 24.04 building & testing 9fe3882 @mr-c
* gh-actions ci: drop clang-18 on Intel due flakiness from https://github.com/actions/runner-images/issues/14296 835f6db @mr-c
* build(deps): bump kjanat/actionlint from 1.16.1 to 1.17.0 a54d8e2 @dependabot[bot]
* build(deps): bump zizmorcore/zizmor-action from 0.6.3 to 0.6.4 d4d85e3 @dependabot[bot]
* build(deps): bump kjanat/actionlint from 1.14.0 to 1.16.1 a43a12a @dependabot[bot]
* build(deps): bump zizmorcore/zizmor-action from 0.6.4 to 0.7.1 b71b211 @dependabot[bot]
* build(deps): bump actions/setup-python from 7.0.0 to 7.1.0 5318286 @dependabot[bot]
* build(deps): bump zizmorcore/zizmor-action from 0.7.1 to 0.8.0 5e61443 @dependabot[bot]
* Ubuntu 26.04 is missing the cross-compilation packages for armhf 7fef3bd @mr-c
* fix typo ab2cf40 @mr-c                                               
* gcc-16: also drop native arm 32-bit, revert back to qemu bebc1b9 @mr-c
* replace native armhf compilation & execution with qemu f436e12 @mr-c
* upgrade to ccache v1.2.28 that uses tar instead of unzip on MS Windows 6828e72 @mr-c
* msvc-arm64: install unzip as it was dropped from the image 761ea13 @mr-c
* drop gcc 12 + aarch64, it is too old to properly detect newer CPUs ed1a18b @mr-c
* macos ccache: skip brew, forceably install a binary release. a4c71b1 @mr-c
### [Packit CI](https://dashboard.packit.dev/projects/github.com/simd-everywhere/simde)
* Add i686 and clang packit config by @rathann in https://github.com/simd-everywhere/simde/pull/1297
* stop testing i686 16c3665 @mr-c
* Revert "packit: exclude non "-O2" builds" 95f2d5a @mr-c
* ignore branches specific to other CI providers 8a4e3a3 @mr-c
* actionlint: better way to ignore our custom runner 80d5ed6 09b8944 @mr-c
* build(deps): bump zizmorcore/zizmor-action from 0.8.1 to 0.9.2 a31a0ba @dependabot[bot]
* gh-actions: upgrade empscripten64 compiler arguments to non-deprecated versions. 5044ebc @mr-c
* build(deps): bump hendrikmuhs/ccache-action from 1.2.25 to 1.2.26 ee230ed @dependabot[bot]
* build(deps): bump hendrikmuhs/ccache-action from 1.2.24 to 1.2.25 fdf9843 @dependabot[bot]
* build(deps): bump kjanat/actionlint from 1.17.0 to 1.17.1 588ba0e @dependabot[bot]
* build(deps): bump zizmorcore/zizmor-action from 0.8.0 to 0.8.1 24fa542 @dependabot[bot]
### [Semaphore CI](https://nemequ.semaphoreci.com/projects/simde)
* removed, they no longer support Ubuntu 20.04 f898f73 @mr-c
## Misc
* pow: consistently use simde_math_pow 8f727c0 @mr-c
* math: typo fix, check `SIMDE_MATH_NANF` instead of the old-style `SIMDE_NANF` 40567df @mr-c
* math: Whoops, missing comma 73e43dd @Dave-Lowndes
* remove extraneous semicolons from many macro-defined functions 01f7a4f @mr-c
* diagnostics: fix typo ae47c8d @mr-c 
* various fixes inspired by gcc -fanalyzer 2a0486c @mr-c
* math: extend non-glibc guard to Clang and add exp10 guard cb5b957 @kjg0724
* check for SIMDE_SHUFFLE_VECTOR_ when using it 7cb1c7b @mr-c
* Mark the CMake package version file as architecture independent 71814ef @shiptux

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
### AltiVec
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
### [Netlify](https://app.netlify.com/sites/simde/)
### [Packit CI](https://dashboard.packit.dev/projects/github.com/simd-everywhere/simde)
### [Semaphore CI](https://nemequ.semaphoreci.com/projects/simde)
### [Travis](https://app.travis-ci.com/github/simd-everywhere/simde)
## Misc
