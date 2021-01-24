Here we draft the release notes for the next release.

Note: format is [summary] [commit hash or PR#] [author(s)]

Mostly the first line of the commit line is a good summary, but please think
through each entry and (re)write a summary that helps users quickly determine
if this change would be interesting/useful to them. For example, include the name
of the intrinsic/function in the summary so that users don't have to click through
each commit themselves.


Commits on Dec 28, 2020
@nemequ
sse4.2, neon/c{ge,gt,le,lt}: some improved 64-bit comparisons
97f4dfb
@nemequ
docker: add gdb and valgrind to installed packages
4500040
@nemequ
sse2: update test for simde_mm_set1_epi32
8854ede
@nemequ
sse2: fix armv7 NEON implementation for simde_mm_shufflehi_epi16
338dac0
@nemequ
permutex2var: fix some signed/unsigned mismatch warnings
951caa1
@nemequ
ci: move icc build from Travis to GitHub Actions
712f01a 


Commits on Dec 28, 2020
@nemequ
sse4.2, neon/c{ge,gt,le,lt}: some improved 64-bit comparisons
97f4dfb
@nemequ
docker: add gdb and valgrind to installed packages
4500040
@nemequ
sse2: update test for simde_mm_set1_epi32
8854ede
@nemequ
sse2: fix armv7 NEON implementation for simde_mm_shufflehi_epi16
338dac0
@nemequ
permutex2var: fix some signed/unsigned mismatch warnings
951caa1
@nemequ
ci: move icc build from Travis to GitHub Actions
712f01a 

@nemequ
sse, sse2: add range checks to several conversion functions
c3d7abf
@nemequ
diagnostic: silence a few -Weverything diagnostics on clang < 5
6f8d285
@nemequ
gh-actions, semaphore: move GCC and clang builds to Semaphore
49d0d82 

@nemequ
travis: disable all builds
687851b
@nemequ
ci: disable ci/* builds for various providers
28f8775
@nemequ
avx512/s{r,l}li: the imm8 paramters should be unsigned
ecc388d
@nemequ
circleci: add Circle CI
5d5350c
@nemequ
cirrus: add Cirrus CI support
0212a07 

@mr-c
@nemequ
sse: fix overflow handling for simde_mm_cvt_ss2si
a4658d8 

@nemequ
complex: split complex math out into separate header
0678336
@nemequ
sse4.1: check for SHUFFLE_VECTOR before using it in _mm_cvtepu32_epi64
cb73aec 

@nemequ
cmake: don't explicitly list source files in the x86 directory
88c6f7e


@nemequ
sse2, avx: use void* for destinations of loadu functions
98c63ae
@nemequ
xop: initial implementation
6cc0cef
@nemequ
xop: add a bunch of NEON implementations
b602fbc
@nemequ
circleci: actually build in 32-bit mode
4267926
@nemequ
cirrus: run asan/ubsan instead of just another GCC build
a1c9f1d
@nemequ
docker: allow for an optional persistent build directory
610fa3d 

@nemequ
neon/rnd: add NaN and ties to test suite
fa950a2
@nemequ
neon/rndp: initial implementation
7f1f499
@nemequ
neon/rndn: initial implementation
2c624b5
@nemequ
neon/rndm: initial implementation
5bf93ad
@nemequ
README: update CI information
ca440ae 


@nemequ
neon/abd: add missing scalar functions
517a613
@nemequ
neon/abs: add vabsd_s64
4091e3e
@nemequ
neon/add: implement vaddd_s64 and vaddd_u64
03d4d1b
@nemequ
neon/cagt: implement vcagt{s_f32,d_f64}
731cf71
@nemequ
sse2: fix potentially unused variable in loadu functions
f43bfed
@nemequ
xop: fix NEON implementation of simde_mm_maccsd_epi16
8d499b5
@nemequ
sse: add SIMDE_MM_{GET,SET}_FLUSH_ZERO_MODE
340bf13 

# SIMDe 0.7.1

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

---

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