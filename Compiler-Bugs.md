SIMDe has proven to be rather good at [finding compiler bugs](https://github.com/nemequ/simde/issues?q=is%3Aissue+label%3Acompiler-bug+).

It is generally possible for us to work around these issues, usually by using the preprocessor to choose a different code path.  When we find bugs in the current versions of compilers we try to report them so they can be fixed; the GCC and Emscripten developers in particular have been very responsive and helpful.

# Bugs We Can't Work Around

Unfortunately, sometimes working around a bug simply isn't feasible. What follows is a list of bugs we can't currently work around.

## Clang

 * Clang 3.8 hits an internal compiler error when trying to auto-vectorize some functions using AVX-512VL.  This isn't usually a problem outside of our test suite since if AVX-512VL is enabled SIMDe will typically use the AVX-512VL intrinsics instead of auto-vectorizing.  Either upgrade to clang 3.9, don't use `-DSIMDE_NO_NATIVE` (which is really only for testing), or don't auto-vectorize to AVX-512VL (don't use `-mavx512vl` or add `-mno-avx512vl`).

## GCC

 * All GCC 7.x releases hit a floating point exception internal compiler error when compiling many AVX-512 functions if optimization is enabled (`-O1` or higher), debugging is enabled (`-g`), and AVX is not enabled.  For details, see [issue #278](https://github.com/nemequ/simde/issues/278).  This only effects applications which use the SIMDe versions of certain AVX-512 instructions.
 * GCC 4.7 - 5 don't work reliably with AVX-512 support as many functions will generate internal compiler errors.  You can still use there compilers with SIMDe, just don't pass -mavx512f (or otherwise enable it, such as with -march=native on an AVX-512 machine) or pass -mno-avx512f.

## PGI

 * PGI doesn't work in C++ mode.  PGI is tracking the issue internally as TPR #28482.  For details, see [their community forum](https://www.pgroup.com/userforum/viewtopic.php?f=4&t=7634&sid=1b9bc23d0c68981ed7dcdf8722544df2#p27592)

# Bugs Discovered By SIMDe

As mentioned in the introduction, we seem to find a fair number of compiler bugs.  What follows is an incomplete list of some of the issues we've found in compilers which have been fixed, and/or **for which there is a work-around in SIMDe**.

| Compiler | Bug | Present In | Fixed In | Type | Description |
| -------- | --- | ---------- | -------- | ---- | ----------- |
| GCC | [95227](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95227) | |  | Spurious warning | vec_extract doesn't mark input as used in C++ mode |
| GCC | [~95239~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95239) | 10 11 12 | 10.5 12.3 13  | Spurious warning | Unable to ignore -Wattribute-warning in macro |
| GCC | [95421](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95421) | |  | API missing / incorrect | [AArch64] Missing NEON functions documented on ARM's web site |
| GCC | [95471](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95471) | |  | API missing / incorrect | [ARMv8] vrndvq_f32 defined even when not supported by ARMv8 |
| GCC | [~95782~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95782) | | 13 | ICE | [ppc64le] ICE in _cpp_pop_context |
| GCC | [97016](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=97016) | |  | API missing / incorrect | _MM_CMPINT_ENUM type is missing |
| GCC | [~95483~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95483) | | 11 | API missing / incorrect | [i386] Missing SIMD functions. |
| GCC | [95399](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=95399) | |  | API missing / incorrect | [ARM] 32/64-bit vcvtnq_* functions are missing |
| GCC | [~96313~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=96313) | | 8.5 | API missing / incorrect | [AArch64] vqmovun* return types should be unsigned. |
| GCC | [~94482~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=94482) | 8 / 9 | 8.5/9.4/10 | Incorrect optimization | [8/9 Regression] Inserting into vector with optimization enabled on x86 generates incorrect result. |
| GCC | [~93557~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=93557) | | 9.3/10.1 | Spurious warning | __builtin_convertvector doesn't mark input as used. |
| GCC | [~94385~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=94385) |  | 9.4/10.1 | ICE | [10 Regression] Internal compiler error for __builtin_convertvector + statement expr. Latent bug in GCC 9. |
| GCC | [~94488~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=94488) |  | 8.5/9.4/10.1 | ICE | [AArch64] ICE on right shift of V2DImode by DImode shift. |
| GCC | [~96174~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=96174) | | 9.4/10.2 | API missing / incorrect | AVX-512 functions missing when compiled without optimization. |
| GCC | [~98428~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=98428) | 11 | 11.1 | ICE | ICE with omp simd loop + optimization |
| GCC | [~98521~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=98521) | 10.2.1 | 10.3 | API missing / incorrect | [x86] _mm256_cmov_si256 XOP function is missing. |
| GCC | [97248](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=97248) | |  | ICE | [mips] unrecognizable insn when left shifting uint64 vector by scalar with MSA |
| GCC | [~99754~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=99754) | 11 12 | 11.4 12.1 | API missing / incorrect | [sse2] new _mm_loadu_si16 and _mm_loadu_si32 implemented incorrectly | Incorrect implementation |
| GCC | [~100760~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=100760) | 10.2 | 12.1 | ICE | [mips + msa] ICE: maximum number of generated reload insns per insn achieved |
| GCC | [~100761~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=100761) | 10.2 | 12.1 | ICE | [mips+msa] ICE when using __builtin_convertvector to convert from u8x8 to u8x16 |
| GCC | [~100762~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=100762) | 10.2 | 12.1 | ICE | [mips+msa] ICE when comparing 64 bit vectors |
| GCC | [~100927~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=100927) | 10.2 | 15.1 | Incorrect optimization | [sse2] floating point to integer conversion functions incorrect results w/ NaN constants + optimization |
| GCC | [~105339~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=105339) | 9, 10, 11, 12 | 9.5, 10.4, 11.4, 12.1 | API missing / incorrect | [x86] missing AVX-512F scalef functions when optimization is disabled|
| GCC | [~101714~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=101714) | 10.2.1 | 12.1 | Implementation incorrect | [POWER] vec_min / vec_max handles NaN incorrectly when evaluated at compile time |
| GCC | [~101985~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=101985) | 9, 10, 11 | 12.0 | Implementation incorrect | [POWER] vec_cpsgn parameter order was reversed |
| GCC | [~114075~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=114075) | 14.0 | 14.1 | miscompilation | [s390x] Do not emulate vectors containing floats |
| GCC | [113065](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=113065) | 10.2 |  | ICE | [ARM32] shift of 128-bit NEON types |
| GCC | [~118476~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=118476) | 13.1.0, 13.3.0, 14.1.0, 14.2.0, 9.1.0 | 12.5.0, 13.4.0, 14.3.0, 15.0, 8.5.0 | ICE | [i586] invalid 'PHI' argument |
| GCC | [~123584~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=123584) | 15.1.0, 15.2.0, 16.0.0 | 16.1.0 | ICE | [arm64+sve2-sha3] ICE in extract_insn, at recog.cc:2888 (vxarq_u64) |
| GCC | [123759](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=123759) | 14, 15 | | API missing / incorrect | no way to invoke `__lsx_vftintrne_w_s` with "correct" vector types |
| GCC | [~123766~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=123766) | 14, 15 | 14.4, 15.3 | Spurious warning | `__lsx_vst` and `_lasx_xvst` may trigger maybe-uninitialized warning for its second argument |
| GCC | [~126429~](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=126429) | <13.4, 14, 15, 16 | 13.5, 14.4, 15.4. 16.2 | Implementation incorrect | `_mm512_{mask,maskz}_dpbf16_ps` only honor the low 8 bits of the `__mmask16` (`kmovb` instead of `kmovw`) |
| Clang | [~BZ45541~](https://bugs.llvm.org/show_bug.cgi?id=45541) [~GH44886~](https://github.com/llvm/llvm-project/issues/44886) | | 15.0 | Incorrect optimization | [AArch64] Incorrect result for vector conversion with -O2 |
| Clang | [~45931~](https://bugs.llvm.org/show_bug.cgi?id=45931) | | 11 | API missing / incorrect | Many AVX-512 functions take an int instead of unsigned int.|
| Clang | [BZ45959](https://bugs.llvm.org/show_bug.cgi?id=45959) [GH45304](https://github.com/llvm/llvm-project/issues/45304) | |  | Spurious warning | SIMD & reduction on signed types emits sign-conversion diagnostic |
| Clang | [~~BZ46770~~](https://bugs.llvm.org/show_bug.cgi?id=46770) [~~GH46114~~](https://github.com/llvm/llvm-project/issues/46114) | | 12 | API missing / incorrect | [ppc] vec_sel variants missing |
| Clang | [46844](https://bugs.llvm.org/show_bug.cgi?id=46844) [GH46188](https://github.com/llvm/llvm-project/issues/46188) | | 12 (AArch64-only) | Incorrect optimization | [AArch64] incorrect results from vcvt* functions with negative inputs when optimization is enabled. |
| Clang | [~46840~](https://bugs.llvm.org/show_bug.cgi?id=46840) | | 12 | API missing / incorrect | [AArch64] vqmovun* return types should be unsigned. |
| Clang | [~32827~](https://bugs.llvm.org/show_bug.cgi?id=32827) | | [5](https://github.com/llvm/llvm-project/commit/99ed27053d68abf543476feef43abdf72a8d7e7a) | API missing / incorrect | _mm_set_pd1 missing from emmintrin.h |
| Clang | [~44589~](https://bugs.llvm.org/show_bug.cgi?id=44589) | |  | Spurious warning | _mm_extract_pi16 and _mm_insert_pi16 warn with -Wvector-conversion. Fixed in clang 11.0 |
| Clang | [BZ48257](https://bugs.llvm.org/show_bug.cgi?id=48257) [GH47601](https://github.com/llvm/llvm-project/issues/47601) | |  | Spurious warning | vget_lane_p64 triggers -Wvector-conversion diagnostic |
| Clang | [BZ48673](https://bugs.llvm.org/show_bug.cgi?id=48673) [GH48017](https://github.com/llvm/llvm-project/issues/48017) | |  | API missing / incorrect | [x86] _mm_frcz_ss and _mm_frcz_sd should take two parameters |
| Clang | [~48718~](https://bugs.llvm.org/show_bug.cgi?id=48718) | | 12 | API missing / incorrect | NEON scalar comparison functions should return unsigned values |
| Clang | ~[49716](https://bugs.llvm.org/show_bug.cgi?id=49716)~ | 7+ | 13 | ICE | clang segfault at -O2 in C mode |
| Clang | [~BZ50893~](https://bugs.llvm.org/show_bug.cgi?id=50893) [~GH50237~](https://github.com/llvm/llvm-project/issues/50237) | 11.0 | 13.0 | ICE | Compiler error when converting from vector of 2x32 to 2x64-bit int on POWER7 |
| Clang | [~BZ50901~](https://bugs.llvm.org/show_bug.cgi?id=50901) [~GH50245~](https://github.com/llvm/llvm-project/issues/50245) | 11.0 | 13.0 | ICE | [power7] error in backend: Cannot select v16i8 = PPCISD::SCALAR_TO_VECTOR_PERMUTED |
| Clang | [~BZ50905~](https://bugs.llvm.org/show_bug.cgi?id=50905) [~GH50249~](https://github.com/llvm/llvm-project/issues/50249) | 11.0 | 19.1.0 | Perf | slow code for absolute value of int8 x 16 vector on POWER9 at -O3 |
| Clang | [~~BZ50932~~](https://bugs.llvm.org/show_bug.cgi?id=50932) [~~GH50276~~](https://github.com/llvm/llvm-project/issues/50276) |  | 14.0 | API missing / incorrect | [POWER] vec_bperm missing documented signatures |
| Clang | ~[51992](https://bugs.llvm.org/show_bug.cgi?id=51992)~ | 14-dev | [14-dev](https://reviews.llvm.org/rGe2f6290e06be) |  ICE | Regression [VectorCombine] ScalarizationResult destructor assertion due to SafeWithFreeze and scalarizeLoadExtract |
| Clang | [71362](https://github.com/llvm/llvm-project/issues/71362) |  |  | Incorrect Implementation | NEON intrinsic compilation error occurs when using -fno-lax-vector-conversions |
| Clang | [71365](https://github.com/llvm/llvm-project/issues/71365) |  | 22-trunk | Incorrect Implementation | Wrong return type in some ARM NEON intrinsics |
| Clang | [~71751~](https://github.com/llvm/llvm-project/issues/71751) | 15 | 19.1.0 | API missing / incorrect | Wrong return type of NEON intrinsic vqrshrunh_n_s16 in arm_neon.h |
| Clang | [~71763~](https://github.com/llvm/llvm-project/issues/71763) |  | 19.1.0 | Incorrect Implementation | Wrong result of NEON intrinsic vld2q_dup_p16 with -march=armv7-a |
| Clang | [~179057~](https://github.com/llvm/llvm-project/issues/179057) | 21.1.1, 22, 23 | 22.1.0-rc3, 23.1.0 | Incorrect Implementation | FIXUPIMM scalar ops take upper elements from second operand |
| Clang | [221458](https://github.com/llvm/llvm-project/issues/221458) | 23 | 23.1.3 | miscompilation | bf16 used in place of f16 |
| MSVC  | [11148617](https://developercommunity.visualstudio.com/t/MSVC-ARM64-miscompiles-NEON-vadd-and-vad/11148617) | | | miscompilation |  broken NEON vadd and vaddq p8/p16 intrinsics |
| MSVC  | [11148967](https://developercommunity.visualstudio.com/t/Numerical-error-in-ARM-Neon-vqrshrnh_n_/11148967) | | 18.12.0 | miscompilation | Numerical error in ARM Neon `vqrshrnh_n_u16` intrinsic |
| Emscripten | [~10425~](https://github.com/emscripten-core/emscripten/issues/10425) | 1.39.7 | 1.39.11 | ICE | LLVM assertion failure when casting a SIMD type with -O3 |
| Emscripten | [~11315~](https://github.com/emscripten-core/emscripten/issues/11315) | |  | ICE | Crash in WebAssembly Register Stackify with tot |
| Emscripten | [~11176~](https://github.com/emscripten-core/emscripten/issues/11176) | 1.39.16-dev | 1.39.17 | ICE | "Not a vector MVT!" clang error with -s SIMD=1 on tot |
| Emscripten | [~10563~](https://github.com/emscripten-core/emscripten/issues/10563) | | 1.39.17 | ICE | emcc crashes with SIMD without optimization |
| Emscripten | [~10651~](https://github.com/emscripten-core/emscripten/issues/10651) | 1.39.9 | 1.39.10 | API missing / incorrect | emscripten errors in wasm_simd128.h |
| Emscripten | [~14629~](https://github.com/emscripten-core/emscripten/issues/14629) | | 2.0.27 | ICE | UNREACHABLE executed at …/binaryen/src/wasm-interpreter.h:503! |
| Emscripten | [~19179~](https://github.com/emscripten-core/emscripten/issues/19179) | 3.1.34 | 3.1.43  | API incorrect | Compiler advertises `__builtin_roundeven{f,}` but it is not implemented |
| Emscripten | [~26060~](https://github.com/emscripten-core/emscripten/issues/26060) | 4.0.23-asserts | 4.0.24-asserts | ICE | Assertion failure caused by not allowing truncation when folding wasm.dot |
| ICC | [???](https://community.intel.com/t5/Intel-C-Compiler/ICC-generates-incorrect-code/m-p/1200078#M37424) | |  | Incorrect optimization | ICC generates incorrect code for signed absolute difference |
| ICC | [???](https://community.intel.com/t5/Intel-C-Compiler/builtin-expect-with-probability-unsupported-but-has-builtin/td-p/1275982) | | | False advertisement of feature | __builtin_expect_with_probability unsupported but __has_builtin claims otherwise |
| ICC | [???](https://community.intel.com/t5/Intel-C-Compiler/fallthrough-attribute-unsupported-contrary-to-icc-s-claims/td-p/1275977) | | | False advertisement of feature | fallthrough attribute unsupported, contrary to icc's claims |
| ICC | [???](https://community.intel.com/t5/Intel-C-Compiler/Internal-error-04010002-1671/td-p/1278117) | | | ICE | Internal error: 04010002_1671 |
| NVC | [30104](https://forums.developer.nvidia.com/t/ice-from-operator-on-vector-extensions/178421) | 21.3 | | ICE | ICE from % operator on vector extensions |
| NVC | [30107](https://forums.developer.nvidia.com/t/using-mm-cvtpd-epi32-results-in-compiler-error/178428) | 21.3 | | ICE | Using _mm_cvtpd_epi32 results in compiler error |
| NVC | [30106](https://forums.developer.nvidia.com/t/undefined-reference-to-builtin-ia32-palignr256-when-calling-mm256-alignr-epi8/178431) | 21.3 | | API missing/incorrect | Undefined reference to `__builtin_ia32_palignr256’ when calling _mm256_alignr_epi8 |

Note: some of the version number information may be incorrect or missing.  Sorry, it's a recent addition to the table.
