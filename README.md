GCC 5.5.0 for Tru64 UNIX V5.1B / DEC Alpha EV67
================================================

Native GCC 5.5.0 C/C++ toolchain and relocatable-layout runtime package
for Tru64 UNIX V5.1B on DEC Alpha, built and tested on an ES40 emulator.
This repository currently distributes the EV67 build. An EV56 build is
planned separately; EV56 compatibility of this archive is not verified.

Verified build environment
--------------------------
OS:                 Tru64 UNIX V5.1B
Architecture:       DEC Alpha
GCC target:         alphaev68-dec-osf5.1b
CPU configure flag: --with-cpu=ev67
GCC version:        5.5.0
Languages:          C, C++
Bootstrap compiler: GCC 4.9.4
Assembler:          /usr/bin/as (native)
Linker:             /usr/ccs/bin/ld (native)
Thread model:       posix
Dependencies:       GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1

Build configuration
-------------------
The installed compiler reports the following configure arguments:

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

The installed compiler reports GCC 5.5.0, target alphaev68-dec-osf5.1b,
and POSIX thread model. The configure-time dependency paths describe the
build machine, not mandatory installation locations for bundled libraries.

Portable archive
----------------
File: gcc-5.5.0-tru64-alphaev67-portable.tar.gz
SHA-256:
  d5e2b862acac7cb57d861ff95325d185aed0c9828b84e7c148d10695deca8062

The archive has a top-level directory named gcc550-portable-work/.
Its contents include:

  gcc550-portable-work/gcc550/     GCC installed tree (bin, lib, libexec, ...)
  gcc550-portable-work/lib/        Bundled dependency shared libraries
  gcc550-portable-work/licenses/   GCC and dependency license notices

Notable GCC components include gcc, g++, cc1, cc1plus, lto-wrapper,
libgcc, libstdc++, C/C++ headers, and mips-tfile. The mips-tfile helper
was manually supplied from the working GCC build environment because it
was not installed automatically; it is present in the packaged libexec
tree. This is a packaging workaround, not a claim that GCC 5.5.0 builds
mips-tfile from source on Tru64.

Bundled shared-library dependencies include:
  libgmp.so.10  -> libgmp.so.15.5.0
  libmpfr.so.6 -> libmpfr.so.8.2.2
  libmpc.so.3  -> libmpc.so.7.4.1
  libz.so.1.2.8
The GCC tree also contains libstdc++.so.6 -> libstdc++.so.6.0.21.
The bundled zlib runtime is libz.so.1.2.8, NOT zlib 1.4.
Tru64 system libraries (including libc, libm and pthread) remain OS
requirements and are not bundled here.

Extraction and use
------------------
Extract into a writable directory. Example:

  cd /work
  gzip -dc /path/to/gcc-5.5.0-tru64-alphaev67-portable.tar.gz | tar xpf -

Set ROOT to the actual extraction location of gcc550-portable-work:

  ROOT=/work/gcc550-portable-work
  PATH="$ROOT/gcc550/bin:$PATH"
  LD_LIBRARY_PATH="$ROOT/lib:$ROOT/gcc550/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
  export ROOT PATH LD_LIBRARY_PATH

Then verify:

  "$ROOT/gcc550/bin/gcc" -v
  "$ROOT/gcc550/bin/g++" -v
  "$ROOT/gcc550/bin/gcc" -print-prog-name=mips-tfile

For C/C++ builds, the validated options included -mieee and -pthread:

  "$ROOT/gcc550/bin/gcc" -O2 -mieee -pthread hello.c -o hello
  "$ROOT/gcc550/bin/g++" -std=c++11 -O2 -mieee -pthread hello.cpp -o hello-cpp

Keep LD_LIBRARY_PATH set when running C++ programs built against the
bundled libstdc++. An observed C++11 program failed to load with an
unresolved std::__cxx11::basic_string symbol without this environment,
then ran successfully when the bundled library directories were added.
The exact required paths depend on the extraction directory.

Validation on ES40 emulator
--------------------------
- GCC 5.5.0 three-stage build reached Stage 2/Stage 3 comparison.
- Stage 2/3 comparison: "Comparison successful." using GCC 4.9.4's
  contrib/compare-debug method (comparison of stripped copies).
  This does NOT assert byte-for-byte identity of unstripped COFF objects.
- Subsequent bootstrap make output reached its end without a later
  reported make error; the make process exit status was not separately
  captured because output was piped through tee.
- Installed GCC: native C compile, link, execute: PASS.
- Installed G++: C++11 string/iostream compile, link, execute: PASS.
- RTTI dynamic_cast and typeid: PASS in a basic test.
- C++ exception throw/catch and rethrow: PASS in a basic test.
- vector/map and two-thread mutex/lock_guard test: PASS.
- condition_variable and async/future test: PASS.
- Portable copy under /work2: C and C++11 compile/execute: PASS with
  appropriate library search paths.
- Copy relocated to a separate /work filesystem: C and C++11
  compile/execute: PASS with appropriate library search paths.

Limitations
-----------
- Validation was performed on the ES40 emulator running Tru64 V5.1B;
  no EV56 physical-machine validation is claimed for this EV67 build.
- The original /usr/local/gcc550 installation remained present during
  relocation tests. Complete independence from that installation and
  all other local libraries has not been demonstrated.
- Full GCC testsuite results are not claimed.
- The port includes Tru64-specific changes and currently retains
  diagnostic RTTI-WEAK output in compiler stderr.
- The portable archive is a native Tru64 toolchain, not a cross-platform
  binary package.

Distribution and licensing
--------------------------
See NOTICE and the licenses/ directory in the package or repository.
GCC, GMP, MPFR, MPC, and zlib have separate upstream notices and terms.
The GCC Runtime Library Exception is included. The zlib license notice
bundled with the repository was sourced from its zlib 1.4 preservation
repository, while the bundled GCC dependency binary is zlib 1.2.8;
verify the corresponding upstream notice and provenance before broader
redistribution. Preserve all applicable notices and meet source-offer
or source-provision obligations as required by the relevant licenses.

Repository scope
----------------
This repository documents the EV67 port and portable runtime package.
Large source-preservation and full bootstrap build-tree archives are
maintained separately rather than committed directly to Git. The
portable archive may be distributed as a release asset. An EV56 build
will use a distinct filename and separate validation record.

