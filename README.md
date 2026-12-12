# GCC 5.5.0 for Tru64 UNIX V5.1B / DEC Alpha EV67

Native GCC 5.5.0 C/C++ toolchain and relocatable-layout runtime package for Tru64 UNIX V5.1B on DEC Alpha, built and tested on an ES40 emulator. This repository currently distributes the EV67 build. An EV56 build is planned separately; EV56 compatibility of this archive is not verified.


## Verified build environment
- **OS:** Tru64 UNIX V5.1B
- **Architecture:** DEC Alpha
- **GCC target:** alphaev68-dec-osf5.1b
- **CPU configure flag:** --with-cpu=ev67
- **GCC version:** 5.5.0
- **Languages:** C, C++
- **Bootstrap compiler:** GCC 4.9.4
- **Assembler:** /usr/bin/as (native)
- **Linker:** /usr/ccs/bin/ld (native)
- **Thread model:** posix
- **Dependencies:** GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1


## Build configuration
The installed compiler reports the following configure arguments:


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

The installed compiler reports GCC 5.5.0, target alphaev68-dec-osf5.1b, and POSIX thread model. The configure-time dependency paths describe the build machine, not mandatory installation locations for bundled libraries.

## Build reproducibility notes for Tru64 UNIX

GCC 5.5.0 on Tru64 UNIX V5.1B requires careful propagation of C and C++ flags to programs built for the build machine, as well as to the bootstrap stages and target libraries.

The top-level build Makefile should include the following in `EXTRA_BUILD_FLAGS`:

```makefile
EXTRA_BUILD_FLAGS = \
 CFLAGS="$(CFLAGS_FOR_BUILD)" \
 CXXFLAGS="$(CXXFLAGS_FOR_BUILD)" \
 LDFLAGS="$(LDFLAGS_FOR_BUILD)"
```

The `CXXFLAGS` line is part of the Tru64 port's build-system adjustment. During preparation of a separate EV56 build, this line was present in the modified source `Makefile.tpl` and in the successful EV67 build tree, but absent from the EV56 build tree's generated top-level `Makefile`. The generated Makefile was backed up and the missing line was added locally.

The EV56 Stage 1 build initially failed while compiling build-side `libcpp` objects, reporting that `getc_unlocked`, `putc_unlocked`, `fread_unlocked`, and `fwrite_unlocked` were not declared. The relevant `HAVE_*_UNLOCKED` values in the build-side `libcpp/config.h` were enabled in both EV67 and EV56 trees.

Adding `-mieee -pthread` to the build-side C++ compile command did not, by itself, consistently resolve the errors during the full bootstrap attempt. After the generated top-level Makefile adjustment, a focused test succeeded:

```sh
cd /work2/build-gcc-5.5.0-ev56-modern/build-alphaev68-dec-osf5.1b/libcpp
make files.o lex.o CXXFLAGS="-O2 -mieee -pthread"
# make rc=0
```

This establishes successful compilation of `files.o` and `lex.o` under the stated test conditions. It does not establish that the Makefile adjustment alone was responsible, or that the full EV56 bootstrap has completed.

For a reproducible build, record the actual `CFLAGS_FOR_BUILD`, `CXXFLAGS_FOR_BUILD`, stage-specific C/C++ flags, and target-library flags. Do not set `BUILD_CONFIG=` to an empty value unintentionally: when supported by the configure-time check, GCC's default `bootstrap-debug` configuration uses `contrib/compare-debug` for the Stage 2/3 comparison. The EV67 port's Stage 2/3 comparison reported `Comparison successful.` using that method, which compares stripped object copies rather than raw COFF files byte for byte.

The EV56 build remains under validation. These notes describe observed build requirements and a focused passing test, not a verified EV56 release.

## Portable archive
**File:** `gcc-5.5.0-tru64-alphaev67-portable.tar.gz`

**SHA-256:**

```text
d5e2b862acac7cb57d861ff95325d185aed0c9828b84e7c148d10695deca8062
```

The archive has a top-level directory named gcc550-portable-work/. Its contents include:


```text
gcc550-portable-work/gcc550/     GCC installed tree (bin, lib, libexec, ...)
gcc550-portable-work/lib/        Bundled dependency shared libraries
gcc550-portable-work/licenses/   GCC and dependency license notices
```

Notable GCC components include gcc, g++, cc1, cc1plus, lto-wrapper, libgcc, libstdc++, C/C++ headers, and mips-tfile. The mips-tfile helper was manually supplied from the working GCC build environment because it was not installed automatically; it is present in the packaged libexec tree. This is a packaging workaround, not a claim that GCC 5.5.0 builds mips-tfile from source on Tru64.

Bundled shared-library dependencies include:

```text
libgmp.so.10  -> libgmp.so.15.5.0
libmpfr.so.6 -> libmpfr.so.8.2.2
libmpc.so.3  -> libmpc.so.7.4.1
libz.so.1.2.8
```
The GCC tree also contains libstdc++.so.6 -> libstdc++.so.6.0.21. The bundled zlib runtime is libz.so.1.2.8, NOT zlib 1.4. Tru64 system libraries (including libc, libm and pthread) remain OS requirements and are not bundled here.


## Extraction and use
Extract into a writable directory. Example:


```sh
cd /work
gzip -dc /path/to/gcc-5.5.0-tru64-alphaev67-portable.tar.gz | tar xpf -
```

Set ROOT to the actual extraction location of gcc550-portable-work:


```sh
ROOT=/work/gcc550-portable-work
PATH="$ROOT/gcc550/bin:$PATH"
LD_LIBRARY_PATH="$ROOT/lib:$ROOT/gcc550/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export ROOT PATH LD_LIBRARY_PATH
```

Then verify:


```sh
"$ROOT/gcc550/bin/gcc" -v
"$ROOT/gcc550/bin/g++" -v
"$ROOT/gcc550/bin/gcc" -print-prog-name=mips-tfile
```

For C/C++ builds, the validated options included -mieee and -pthread:


```sh
"$ROOT/gcc550/bin/gcc" -O2 -mieee -pthread hello.c -o hello
"$ROOT/gcc550/bin/g++" -std=c++11 -O2 -mieee -pthread hello.cpp -o hello-cpp
```

Keep LD_LIBRARY_PATH set when running C++ programs built against the bundled libstdc++. An observed C++11 program failed to load with an unresolved std::__cxx11::basic_string symbol without this environment, then ran successfully when the bundled library directories were added. The exact required paths depend on the extraction directory.


## Validation on ES40 emulator
- GCC 5.5.0 three-stage build reached Stage 2/Stage 3 comparison.
- Stage 2/3 comparison: "Comparison successful." using GCC 4.9.4's contrib/compare-debug method (comparison of stripped copies). This does NOT assert byte-for-byte identity of unstripped COFF objects.
- Subsequent bootstrap make output reached its end without a later reported make error; the make process exit status was not separately captured because output was piped through tee.
- Installed GCC: native C compile, link, execute: PASS.
- Installed G++: C++11 string/iostream compile, link, execute: PASS.
- RTTI dynamic_cast and typeid: PASS in a basic test.
- C++ exception throw/catch and rethrow: PASS in a basic test.
- vector/map and two-thread mutex/lock_guard test: PASS.
- condition_variable and async/future test: PASS.
- Portable copy under /work2: C and C++11 compile/execute: PASS with appropriate library search paths.
- Copy relocated to a separate /work filesystem: C and C++11 compile/execute: PASS with appropriate library search paths.


## Limitations
- Validation was performed on the ES40 emulator running Tru64 V5.1B; no EV56 physical-machine validation is claimed for this EV67 build.
- The original /usr/local/gcc550 installation remained present during relocation tests. Complete independence from that installation and all other local libraries has not been demonstrated.
- Full GCC testsuite results are not claimed.
- The port includes Tru64-specific changes and currently retains diagnostic RTTI-WEAK output in compiler stderr.
- The portable archive is a native Tru64 toolchain, not a cross-platform binary package.


## Distribution and licensing
See NOTICE and the licenses/ directory in the package or repository. GCC, GMP, MPFR, MPC, and zlib have separate upstream notices and terms. The GCC Runtime Library Exception is included. The zlib license notice bundled with the repository was sourced from its zlib 1.4 preservation repository, while the bundled GCC dependency binary is zlib 1.2.8; verify the corresponding upstream notice and provenance before broader redistribution. Preserve all applicable notices and meet source-offer or source-provision obligations as required by the relevant licenses.


## Repository scope
This repository documents the EV67 port and portable runtime package. Large source-preservation and full bootstrap build-tree archives are maintained separately rather than committed directly to Git. The portable archive may be distributed as a release asset. An EV56 build will use a distinct filename and separate validation record.
