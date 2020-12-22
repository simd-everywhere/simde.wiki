Here we draft the release notes for the next release.

Note: format is [summary] [commit hash or PR#] [author(s)]

Mostly the first line of the commit line is a good summary, but please think
through each entry and (re)write a summary that helps users quickly determine
if this change would be interesting/useful to them. For example, include the name
of the intrinsic/function in the summary so that users don't have to click through
each commit themselves.

# SIMDe 0.7-rc2

# Summary

Issues found in 0.7-rc-1 via testing on Debian Experimental on the Debian release architectures (amd64, arm64, armel, armhf, i386, mips64el, mipsel, ppc64el, s390x) have been fixed.

Various new and improved implementations for AltiVec, Neon, POWER architectures.

The "new" SSE2 _mm_{load,store}u_si{16,32,64} intrinsics are now implemented along with the SSE _MM_HINT_* defines.

All of the x86 CLMUL intrinsics have been implemented [Wikipedia](https://en.wikipedia.org/wiki/CLMUL_instruction_set) [Intel Intrinsics Guide](https://software.intel.com/sites/landingpage/IntrinsicsGuide/#expand=682,682&othertechs=PCLMULQDQ).

# Details

## Implementation of NEON intrinsics:

neon/cnt: simde_vcntq_s8 & simde_vcntq_u8, add AltiVec implementations 1d56b8c @nemequ
neon/shr_n: simde_vshrq_n_s8, avoid shift-negative-value diagnostics 26aeda4 @rosbif
neon/bic: simde_vbicq_s8 & simde_vbicq_s64, correct PPC implementations 2779ba0 @rosbif
neon/ld3: disable -Wmaybe-uninitialized on GCC < 10 c97093f @nemequ
neon/ld3: load entire vectors sequentially 4097372 @nemequ
neon/bsl, neon/mvn: use ternarylogic on AVX-512VL 1660b73 @nemequ

## SVML

svml: add fallbacks on shorter functions to div/rem/hypot/erfc (#598) 9199002 @himanshi18037

## x86 intrinsics

features: GFNI needs <immintrin.h> 80a2e3d @rosbif

### SSE*

sse: correct POWER versions in _mm_cmpunord_ps, add POWER6 version. 2b851a5 @rosbif
sse: correct PPC P5 to P6 in simde_mm_store_ps f889439 @rosbif
sse: include _MM_HINT_* defines, test for _mm_prefetch 6b2a873 @mr-c @nemequ
sse: added NEON impl for mm_shuffle_ps @masterchef2209 1777224
sse: work around missing vrndiq_f32 on GCC on armv8 with NEON b56248b @nemequ

sse, sse2: use ternarylogic on AVX-512VL for NOT functions 97ac0a5 @nemequ

sse2: fix rounding of simde_mm_cvtps_epi32 on POWER on clang 0e60b5f @nemequ
sse2: implement the new instructions simde_mm_{load,store}u_si{16,32,64} b7f467f @nemequ
sse2: added NEON impl for mm_shuffle_epi32,mm_shuffle{lo,hi}_epi16 8525eba mm_mul_su32 5102af0 mm_cvtsd_f64 6800867 @masterchef2209

sse4.1: regenerate _mm_dp_ps test to avoid rare rounding difference 8358e3c @nemequ

### AVX / AVX2

Normalize SIMDE_NATURAL_VECTOR_SIZE usage 98213b3 @mr-c

### AVX512

avx512/test: implement simde_mm512{,_mask}_test_epi{8,16,32,64}_mask ab6c230 @rosbif
avx512/kshift: implement _kshift[lr]i_mask{8,16,32,64} 6bf0dfd @rosbif
avx512/shuffle: implement _mm512_{,mask_,maskz_}shuffle_[fi]{32x4,64x2} e5352c3 @rosbif
Add defines for AVX512VBMI 11c88e2 @rosbif
avx512/permutexvar: add _mm512_{,mask_,maskz_}permutexvar_epi{8,16} _mm512_{,mask_,mask2_,maskz_}permutex2var_epi{8,16} intrinsics b341db7 35c0e5d @rosbif
avx512/permutexvar: many AVX, SSE, NEON, PPC, and WASM implementations c2aa66b @rosbif
avx512/permutexvar: add 128- and 256-bit intrinsics and translations 7ff4af6 @rosbif

### CLMUL

All CLMUL intrinsics implemented including simde_mm_clmulepi64_si128 7ced766 @nemequ
don't use __builtin_shufflevector on XLC 52848ad @nemequ
remove ' && 0' which I accidentally left in place fedae0b @nemequ
work around mscv warning-turned-error 91fe7f4 @mr-c

## Testing with Docker/Podman & CI

docker: use an argument for selecting the release eaee500 @nemequ
docker: add crypto and CRC to GCC 10 cross file ca05a1f @nemequ
docker: replace clang-8 cross file with one for clang-11 c326808 @nemequ

## Misc

meson: bump version to 0.7.0-rc.1 ed4d5a0 @mr-c
CONTRIBUTING: swith documentation from CMake to Meson. 15f0e24 @nemequ
drone: use Ubuntu instead of Fedora for AArch64 build c5945ca @nemequ
update icc package name for oneapi gold release 820f684 @rscohn2
Document minimum GCC version for -fopenmp-simd 01c7aeb @mr-c
GitHub Actions CI: adjust macOS versions ad6e881 @mr-c

***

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


## Testing with Docker/Podman & CI

## Misc