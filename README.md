# GCC 5.5.0 for Tru64 UNIX V5.1B / DEC Alpha EV56 and EV67

Native GCC 5.5.0 C/C++ toolchains for Tru64 UNIX V5.1B on DEC Alpha. Two CPU-configured builds are documented: EV67, built and tested on the ES40 emulator, and EV56, built on ES40 and tested on a physical AlphaServer 600 (EV56). Both reached a successful Stage 2/3 bootstrap comparison. The builds have distinct release archives and validation scopes.

## Verified build environments

| Item | EV67 build | EV56 build |
| --- | --- | --- |
| OS | Tru64 UNIX V5.1B | Tru64 UNIX V5.1B |
| Architecture | DEC Alpha | DEC Alpha |
| GCC target | `alphaev68-dec-osf5.1b` | `alphaev68-dec-osf5.1b` |
| CPU configuration | `--with-cpu=ev67` | `--with-cpu=ev56` |
| GCC version | 5.5.0 | 5.5.0 |
| Languages | C, C++ | C, C++ |
| Bootstrap compiler | GCC 4.9.4 | GCC 5.5.0 EV67 build |
| Build machine | ES40 emulator | ES40 emulator |
| Runtime test machine | ES40 emulator | Physical AlphaServer 600 / EV56 |
| Assembler | `/usr/bin/as` | `/usr/bin/as` |
| Linker | `/usr/ccs/bin/ld` | `/usr/ccs/bin/ld` |
| Thread model | POSIX | POSIX |
| Build dependencies | GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1 | GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1 |

The target triplet contains `alphaev68` in both builds; the explicit `--with-cpu` argument distinguishes their default CPU configurations.

## Build configuration

### EV67

```sh
../gcc-5.5.0/configure \
  --prefix=/usr/local/gcc550 \
  --enable-languages=c,c++ \
  --disable-nls --disable-libssp \
  --without-gnu-ld --with-ld=/usr/ccs/bin/ld \
  --without-gnu-as --with-as=/usr/bin/as \
  --with-cpu=ev67 \
  --with-gmp=/usr/local/gmp630 \
  --with-mpfr=/usr/local/mpfr422 \
  --with-mpc=/usr/local/mpc141
```

### EV56

The EV56 build used GCC 5.5.0 EV67 as the initial compiler, with `CC` and `CXX` explicitly set during configuration.

```sh
export CC=/usr/local/gcc550/bin/gcc
export CXX=/usr/local/gcc550/bin/g++
export CC_FOR_BUILD=/usr/local/gcc550/bin/gcc
export CXX_FOR_BUILD=/usr/local/gcc550/bin/g++

../gcc-5.5.0/configure \
  --prefix=/usr/local/gcc550-ev56 \
  --enable-languages=c,c++ \
  --disable-nls --disable-libssp \
  --without-gnu-ld --with-ld=/usr/ccs/bin/ld \
  --without-gnu-as --with-as=/usr/bin/as \
  --with-cpu=ev56 \
  --with-gmp=/usr/local/gmp630 \
  --with-mpfr=/usr/local/mpfr422 \
  --with-mpc=/usr/local/mpc141
```

These configure-time prefixes describe the build configuration. The portable archives can be extracted elsewhere, subject to the runtime library and tool-search conditions described below.

## Build reproducibility notes for Tru64 UNIX

The port required several Tru64-specific build adjustments. These are reproducibility notes, not a complete upstream patch series or a claim that an unmodified GCC 5.5.0 source tree builds on Tru64.

### Build-side C++ flags

The top-level generated `Makefile` should propagate `CXXFLAGS_FOR_BUILD` through `EXTRA_BUILD_FLAGS`:

```makefile
EXTRA_BUILD_FLAGS = \
 CFLAGS="$(CFLAGS_FOR_BUILD)" \
 CXXFLAGS="$(CXXFLAGS_FOR_BUILD)" \
 LDFLAGS="$(LDFLAGS_FOR_BUILD)"
```

This adjustment was present in the modified source `Makefile.tpl` and EV67 successful build tree, but initially missing from the EV56 generated Makefile. Check the generated file after configure. The build used `-mieee -pthread` in build-side and stage-specific compiler flags.

### libcpp unlocked stdio declarations

During EV56 Stage 1, build-side `libcpp` compilation failed because `getc_unlocked`, `putc_unlocked`, `fread_unlocked`, and `fwrite_unlocked` were detected as available but were not declared in the actual C++ compile context. Adding `-mieee -pthread` alone did not consistently resolve the failure.

A local adjustment in the generated **build-side** `build-alphaev68-dec-osf5.1b/libcpp/config.h` disabled these four `HAVE_*_UNLOCKED` definitions. With the correct shared-library search paths, the affected `files.o` and `lex.o` compiled successfully, and the subsequent build progressed. This was a generated-file workaround; preserve it when resuming that build tree, and do not assume it is automatically reproduced by a fresh configure.

### Native archive tools and COFF

The Tru64 linker rejected archives made with the GNU-style `/` symbol-index member as unsupported ELF archives, even though sampled member objects were Alpha COFF. The build therefore used native tools:

```sh
AR=/usr/bin/ar
RANLIB=/usr/bin/ranlib
AR_FOR_TARGET=/usr/bin/ar
RANLIB_FOR_TARGET=/usr/bin/ranlib
```

The top-level generated Makefile and some subdirectory Makefiles needed explicit native `ar`/`ranlib` settings. Previously generated archives had to be rebuilt with native tools, including build- and host-side `libiberty.a`, `libcpp.a`, `libdecnumber.a`, and `libbacktrace.a` as encountered. For libtool archives, use actual `.o` objects, **not** `.lo` metadata files. This distinction was verified while resolving EV56 Stage 1 link failures.

### mips-tfile and stage transitions

`mips-tfile` was not automatically installed into the required GCC helper location. An existing working helper was supplied to the build's `gcc/` directory after an actual missing-helper error. At stage transitions it moved to `prev-gcc/`, so the helper was copied back into `gcc/` when subsequent `libgcc` configure tests failed with `execvp: No such file or directory`. The helper is included in the distributed compiler tree.

### Bootstrap comparison

Do not inadvertently override `BUILD_CONFIG` with an empty value. The builds used `bootstrap-debug`; the Stage 2/3 comparison reported:

```text
Comparing stages 2 and 3
warning: gcc/cc1plus-checksum.o differs
warning: gcc/cc1-checksum.o differs
Comparison successful.
```

The EV67 build used the GCC 4.9.4 `contrib/compare-debug` method, comparing stripped copies. The successful comparison is not a claim that unstripped COFF objects were byte-identical. In the recorded runs, output was piped through `tee`, so a separate make exit status was not captured solely from the pipeline's exit code.

## Portable archives

### EV67

- **Archive:** `gcc-5.5.0-tru64-alphaev67-portable.tar.gz`
- **SHA-256:** `d5e2b862acac7cb57d861ff95325d185aed0c9828b84e7c148d10695deca8062`
- **Top-level directory:** `gcc550-portable-work/`
- **Compiler tree:** `gcc550-portable-work/gcc550/`
- **Bundled dependencies:** `gcc550-portable-work/lib/`
- **Licenses:** `gcc550-portable-work/licenses/`

### EV56

- **Archive:** `gcc-5.5.0-tru64-alphaev56-portable.tar.gz`
- **Archive size recorded on the physical AlphaServer 600:** 22,682,956 bytes
- **SHA-256:** To be recorded from the final release archive; do not reuse the EV67 checksum.
- **Top-level directory:** `gcc550-ev56-release/`
- **Compiler tree:** `gcc550-ev56-release/gcc550-ev56/`
- **Bundled dependencies:** `gcc550-ev56-release/lib/`
- **Licenses:** `gcc550-ev56-release/licenses/`

The EV56 archive was assembled on the physical EV56 machine from the tested GCC tree and EV56-native GMP, MPFR, and MPC shared libraries. The GCC compiler was built on ES40 with `--with-cpu=ev56` and installed into a staging directory using `DESTDIR` before packaging. The physical-machine validation described below was performed on the extracted compiler tree before the release package was assembled; compiler startup was also verified from the assembled release directory with its bundled-library paths first.

Both packages include GCC/G++, compiler helpers such as `cc1`, `cc1plus`, `lto-wrapper`, `mips-tfile`, GCC runtime libraries, and C/C++ headers. The GCC tree includes `libstdc++.so.6` (linked to `libstdc++.so.6.0.21`).

Bundled library names include:

```text
libgmp.so.10  -> libgmp.so.15.5.0
libmpfr.so.6 -> libmpfr.so.8.2.2
libmpc.so.3  -> libmpc.so.7.4.1
libz.so.1.2.8
```

The bundled zlib binary is **zlib 1.2.8, not zlib 1.4**. Tru64 system libraries such as `libc`, `libm`, and `libpthread` are not bundled.

## Extraction and use

Extract the selected archive into a writable directory. The following examples use `/work` as the destination and require the archive to be accessible at the indicated path.

### EV67

```sh
cd /work
gzip -dc /path/to/gcc-5.5.0-tru64-alphaev67-portable.tar.gz | tar xpf -
ROOT=/work/gcc550-portable-work
GCCROOT="$ROOT/gcc550"
LD_LIBRARY_PATH="$ROOT/lib:$GCCROOT/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
PATH="$GCCROOT/bin:$PATH"
export ROOT GCCROOT LD_LIBRARY_PATH PATH
```

### EV56

```sh
cd /work
gzip -dc /path/to/gcc-5.5.0-tru64-alphaev56-portable.tar.gz | tar xpf -
ROOT=/work/gcc550-ev56-release
GCCROOT="$ROOT/gcc550-ev56"
LD_LIBRARY_PATH="$ROOT/lib:$GCCROOT/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
PATH="$GCCROOT/bin:$PATH"
export ROOT GCCROOT LD_LIBRARY_PATH PATH
```

Verify the selected compiler:

```sh
"$GCCROOT/bin/gcc" -v
"$GCCROOT/bin/g++" -v
"$GCCROOT/bin/gcc" -print-prog-name=mips-tfile
```

The basic validation commands used `-mieee -pthread`:

```sh
"$GCCROOT/bin/gcc" -O2 -mieee -pthread hello.c -o hello
"$GCCROOT/bin/g++" -std=c++11 -O2 -mieee -pthread hello.cpp -o hello-cpp
```

Keep the appropriate `LD_LIBRARY_PATH` when running C++ applications built against the bundled `libstdc++`. On the EV67 test, a C++11 program failed with an unresolved `std::__cxx11::basic_string` symbol without the bundled-library search path and ran successfully with it. The packages have been tested under the stated environments; full isolation from other installed local libraries has not been demonstrated.

## Validation on ES40 emulator: EV67

- Three-stage bootstrap reached Stage 2/3 comparison: **PASS** (`Comparison successful.` using `compare-debug`).
- Native C compile, link, execute: **PASS**.
- C++11 `std::string`/iostream compile, link, execute: **PASS**.
- RTTI `dynamic_cast` and `typeid`: **PASS** in a basic test.
- C++ exception handling: **PASS** in a basic test.
- `std::vector`, `std::map`, two threads, mutex and `lock_guard`: **PASS** in basic tests.
- `std::condition_variable`, `std::async` and `std::future`: **PASS** in basic tests.
- Relocation from `/work2` to a separate `/work` filesystem: C and C++11 compile/execute **PASS** with the appropriate library paths.

## Validation on physical AlphaServer 600: EV56

The EV56 compiler was built on ES40 with GCC 5.5.0 EV67 as the initial compiler. Its Stage 2/3 comparison reported `Comparison successful.`. The resulting staged compiler was transferred to a physical AlphaServer 600 running Tru64 UNIX V5.1B and tested from `/work4/gcc550-ev56-test/gcc550-ev56/`.

**Observed physical EV56 results:**

- `gcc -v` and `g++ -v`: **PASS**, both exit code 0; configure output showed `--with-cpu=ev56`.
- Native C compile, link and execute: **PASS** (`compile rc=0`, `run rc=0`).
- C++11 `std::string` and iostream: **PASS** (`compile rc=0`, `run rc=0`).
- RTTI (`dynamic_cast`, `typeid`) and `std::runtime_error` throw/catch: **PASS** (`compile rc=0`, `run rc=0`).
- `std::vector`, `std::map`, two `std::thread` instances, mutex and `lock_guard`, with 2,000 synchronized counter increments: **PASS** (`compile rc=0`, `run rc=0`).
- `std::condition_variable`, `std::async`, `std::future`: **PASS** (`compile rc=0`, `run rc=0`).
- Compiler startup from the assembled release directory with bundled library paths prioritized: **PASS** (`gcc rc=0`, `g++ rc=0`).

The physical tests used `-O2 -mieee -pthread`, with `-std=c++11` for C++ tests. Diagnostic `RTTI-WEAK` lines were emitted during some C++ compilations; the reported exit codes and program outputs are the validation evidence.

## Limitations

- The full GCC testsuite has not been claimed as passing for either build.
- The EV67 release was validated on ES40; physical EV67 validation is not claimed.
- The EV56 release has been tested on a physical AlphaServer 600 with the basic tests listed above; this is not a claim of universal compatibility across all EV56 systems or workloads.
- The port retains Tru64-specific changes and diagnostic `RTTI-WEAK` output on compiler stderr.
- The GCC runtime and third-party shared libraries must be found at execution time. Native Tru64 system libraries are still required.
- These archives are native Tru64/Alpha toolchains, not cross-platform binaries.

## Distribution and licensing

See `NOTICE.md` and `licenses/` in the repository and the archive's `licenses/` directory. GCC, GMP, MPFR, MPC, and zlib have separate upstream notices and licensing terms. The GCC Runtime Library Exception is included.

The zlib license notice in this repository was copied from a zlib 1.4 preservation repository, while the bundled binary is zlib 1.2.8. Verify the appropriate upstream notice and provenance before broader redistribution. Preserve applicable notices and meet source-distribution or source-offer obligations under the relevant licenses. The provenance and redistribution conditions for the separately supplied `mips-tfile` helper should also be documented.

## Repository scope

This repository documents the EV67 and EV56 ports and their distinct portable release archives. Large source-preservation archives and complete bootstrap build trees are maintained separately rather than committed directly to Git. The binary archives are intended to be distributed as GitHub Release assets. Each CPU-specific build has its own filename, checksum, and validation record.
