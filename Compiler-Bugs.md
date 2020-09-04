SIMDe has proven to be rather good at [finding compiler bugs](https://github.com/nemequ/simde/issues?q=is%3Aissue+label%3Acompiler-bug+).

It is generally possible for us to work around these issues, usually by using the preprocessor to choose a different code path.  When we find bugs in the current versions of compilers we try to report them so they can be fixed; the GCC and Emscripten developers in particular have been very responsive and helpful.

Unfortunately, sometimes working around a bug simply isn't feasible. What follows is a list of bugs we can't currently work around.

## Clang

 * Clang 3.8 hits an internal compiler error when trying to auto-vectorize some functions using AVX-512VL.  This isn't usually a problem outside of our test suite since if AVX-512VL is enabled SIMDe will typically use the AVX-512VL intrinsics instead of auto-vectorizing.  Either upgrade to clang 3.9, don't use `-DSIMDE_NO_NATIVE` (which is really only for testing), or don't auto-vectorize to AVX-512VL (don't use `-mavx512vl` or add `-mno-avx512vl`).

## GCC

 * All GCC 7.x releases hit a floating point exception internal compiler error when compiling many AVX-512 functions if optimization is enabled (`-O1` or higher), debugging is enabled (`-g`), and AVX is not enabled.  For details, see [issue #278](https://github.com/nemequ/simde/issues/278).  This only effects applications which use the SIMDe versions of certain AVX-512 instructions.
 * GCC 4.7 - 5 don't work reliably with AVX-512 support as many functions will generate internal compiler errors.  You can still use there compilers with SIMDe, just don't pass -mavx512f (or otherwise enable it, such as with -march=native on an AVX-512 machine) or pass -mno-avx512f.

## PGI

 * PGI doesn't work in C++ mode.  PGI is tracking the issue internally as TPR #28482.  For details, see [their community forum](https://www.pgroup.com/userforum/viewtopic.php?f=4&t=7634&sid=1b9bc23d0c68981ed7dcdf8722544df2#p27592)