# Architecture-Specific

## Arm:

 * NEON
   * [NEON Intrinsics Reference](https://developer.arm.com/architectures/instruction-sets/simd-isas/neon/intrinsics)
 * MVE/Helium
   * [Helium Intrinsics Reference](https://developer.arm.com/architectures/instruction-sets/simd-isas/helium/helium-intrinsics)
 * SVE
   * [Arm HPC tools for SVE](https://developer.arm.com/tools-and-software/server-and-hpc/compile/arm-instruction-emulator/resources/tutorials/sve) (resources)
   * [SVE Vector Length Agnostic (VLA) programming](https://developer.arm.com/documentation/101726/0210/Coding-for-Scalable-Vector-Extension--SVE-/SVE-Vector-Length-Agnostic--VLA--programming?lang=en) (introductory tutorial)
   * [ARM C Language Extensions for SVE](https://developer.arm.com/documentation/100987/0000) (reference)
   * [SVE Programming Examples](https://developer.arm.com/documentation/dai0548/latest/)

## x86

 * [Intel Intrinsics Guide](https://software.intel.com/en-us/forums/intel-c-compiler)
 * [AMD64 Architecture Programmer’s Manual](https://www.amd.com/system/files/TechDocs/40332.pdf)
 * [New “Bulldozer” and “Piledriver” Instructions](https://developer.amd.com/wordpress/media/2012/10/New-Bulldozer-and-Piledriver-Instructions.pdf)

## POWER

The best documentation I'm aware of right now is the [Power Vector Intrinsic Programming Reference](http://cdn.openpowerfoundation.org/wp-content/uploads/resources/Intrinsics-Reference/content/VIPR.reference.vecfns.html).  It doesn't show when various functions were added; for that information, see [this spreadsheet](https://docs.google.com/spreadsheets/d/1PuQNh3_KlKC41zfBJkjJTZjHBbooZMawFBHP8INeINI/edit).

The [AltiVec Technology Programming Interface Manual](https://www.nxp.com/files-static/32bit/doc/ref_manual/ALTIVECPIM.pdf) describes the original AltiVec (from 20 years ago), so it doesn't have everything, but it's great if you're a visual learner since there are a lot of diagrams.  [IBM's XL C/C++ Compiler Reference](https://www.ibm.com/support/knowledgecenter/SSXVZZ_16.1.1/com.ibm.compilers.linux.doc/compiler.pdf?view=kc), specifically the "Vector built-in functions" section in Chapter 8, can also be useful.

## z/Architecture

The vector extensions for z/Arch are *very* similar to the ones for POWER, but more limited.  The best documentation I've found is [in the z/OS XL C/C++ Programming Guide](https://www.ibm.com/support/knowledgecenter/SSLTBW_2.4.0/com.ibm.zos.v2r4.cbcpx01/vectorbifsum.htm).

## WASM

The most reliable source is probably [llvm's `wasm_simd128.h`](https://github.com/llvm/llvm-project/blob/master/clang/lib/Headers/wasm_simd128.h), but it doesn't really include documentation.  If you want more than a header, the [WebAssembly 128-bit packed SIMD Extension](https://github.com/WebAssembly/simd/blob/master/proposals/simd/SIMD.md) is probably your best bet, but be aware that it doesn't always *quite* correspond to what is in the header, so you'll want to check the header too.

## MIPS

[MIPS SIMD](https://www.mips.com/products/architectures/ase/simd/) has references for the SIMD ISA extensions for both 32 and 64 bit MIPS.  The instruction names correspond closely to the names of the [intrinsics](https://gcc.gnu.org/onlinedocs/gcc/MIPS-SIMD-Architecture-Built-in-Functions.html).

# Partly Portable

## OpenMP SIMD

 * [Explicit Vector Programming with OpenMP 4.0 SIMD Extensions](https://web.archive.org/web/20190819075803/http://www.primeurmagazine.com/repository/PrimeurMagazine-AE-PR-12-14-32.pdf) (tutorial)
 * [OpenMP SIMD Directives](https://www.openmp.org/spec-html/5.0/openmpsu42.html) (reference)

## GCC-Style Vector Extensions

Most popular compilers (including GCC, clang, and ICC) support some version of this, but often only a subset.  There are several `SIMDE_VECTOR_*` macros in `simde/simde-common.h` to help you detect which features are available.

 * [Using Vector Instructions through Built-in Functions](https://gcc.gnu.org/onlinedocs/gcc/Vector-Extensions.html)

## Builtins / Intrinsics

 * `SIMDE_CONVERT_VECTOR_`: [`__builtin_convertvector`](https://clang.llvm.org/docs/LanguageExtensions.html#langext-builtin-convertvector) (clang & GCC 9+)
 * `SIMDE_SHUFFLE_VECTOR_`
   * [`__builtin_shuffle`](https://gcc.gnu.org/onlinedocs/gcc/Vector-Extensions.html) (GCC)
   * [`__builtin_shufflevector`](https://clang.llvm.org/docs/LanguageExtensions.html#langext-builtin-shufflevector) (clang)