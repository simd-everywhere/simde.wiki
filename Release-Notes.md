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

## SVML

## x86 intrinsics
- Fix native aliases for amd64-only functions f0e9755 @nemequ

### MMX

### SSE*
- sse2: workaround missing `vcvtnq_s32_f32` on GCC e11258e @jpcima
- sse2: fix incompatible argument in A32 impl. of `_mm_cvtps_epi32` b5fbe39 @jpcima
- ssse3: Add SSE2 integer abs implementation 2de8624 @aqrit
- sse4.2: re-enable native `_mm_cmpgt_epi64` 7117c48 @aqrit

### AVX
- avx: work around missing `_mm256_{load,store}u_m128{,i,d}` on LCC a3a39e2 @nemequ

### AVX2

### AVX512
- avx512/abs: add SSE2 implementation of `_mm_abs_epi64` 5c2f423 @aqrit
- avx512/madd: fix arguments for native aliases ae545ce @nemequ
- avx512: work around several bugs in older versions of clang e64231e @nemequ

### GFNI 

### XOP

### F16C
- f16c: initial implementation 62c1087 @nemequ

## Testing with Docker/Podman & CI
- gh-actions: add some bionic-era GCC builds ccdd24b @nemequ
- gh-actions: add several clang builds e4b4646 @nemequ
- drone: read testlog.txt if tests fail eb71d89 @nemequ

## Misc
- Improve abs function performance on SSE/SSE2 093f6ee @jpcima
- Upgrade Hedley to v15 0d070e1 @nemequ
- detect-clang: fix version numbers for clang < 4.0 8a2c645 @nemequ
- e2k: Introduce E2K (Elbrus) architecture 093b2c5 @makise-homura
- e2k, ppc: Make shifts unsigned 24ddeba @makise-homura
- align: add MCST LCC to compilers known to support `__alignof__` 38e3840 @nemequ
- common: add an MCST LCC check for vector features. e38fe50 @nemequ
- complex: fix checks for GCC C complex math support ad8c7e0 @nemequ
- Fix SIMDe link in no-tests README 21f7a2a @maxbachmann
### Testing
- download-sde: be more tolerant of changes on Intel's web site 87bb927 @nemequ
- meson: require meson version 0.54 349da2b @makise-homura
- testing: Require exact matches for abs functions 9085d94 @jpcima
- test: replace 1e-##precision with to_slop functions 9adcc21 @nemequ
- test: allow passing INT_MAX for precision for exact comparisons e903b7f @nemequ
### CI
- gh-actions: add some bionic-era GCC builds. ccdd24b @nemequ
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

### XOP

### F16C

## Testing with Docker/Podman & CI

## Misc