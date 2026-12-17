# GCC 5.5.0 for Tru64 UNIX V5.1B / DEC Alpha EV56 and EV67

Native GCC 5.5.0 C/C++ toolchains for Tru64 UNIX V5.1B on DEC Alpha. Two CPU-configured builds are documented: EV67, built and tested on the ES40 emulator, and EV56, built on ES40 and tested on a physical AlphaServer 600 (EV56). Both reached a successful Stage 2/3 bootstrap comparison. The builds have distinct release archives and validation scopes.

IMPORTANT UPDATE (December 17, 2026): A reproducible GCC internal compiler error was discovered during Nettle 3.8.1 compilation with -fpic on ES40. A targeted -fPIC test successfully compiled unmodified Serpent encrypt/decrypt sources at -O2 -mcpu=ev56. The investigation points to Alpha small-data section selection, but a complete Nettle rebuild, testsuite, and physical-machine confirmation with -fPIC have not yet been reported. See "Nettle 3.8.1 ICE investigation" below.

## Verified build environments

| Item | EV67 build | EV56 build |
| --- | --- | --- |
| OS | Tru64 UNIX V5.1B | Tru64 UNIX V5.1B |
| Architecture | DEC Alpha | DEC Alpha |
| GCC target | alphaev68-dec-osf5.1b | alphaev68-dec-osf5.1b |
| CPU configuration | --with-cpu=ev67 | --with-cpu=ev56 |
| GCC version | 5.5.0 | 5.5.0 |
| Languages | C, C++ | C, C++ |
| Bootstrap compiler | GCC 4.9.4 | GCC 5.5.0 EV67 build |
| Build machine | ES40 emulator | ES40 emulator |
| Runtime test machine | ES40 emulator | Physical AlphaServer 600 / EV56 |
| Assembler | /usr/bin/as | /usr/bin/as |
| Linker | /usr/ccs/bin/ld | /usr/ccs/bin/ld |
| Thread model | POSIX | POSIX |
| Build dependencies | GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1 | GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1 |

The target triplet contains alphaev68 in both builds; the explicit --with-cpu argument distinguishes their default CPU configurations. This target string alone does not identify the physical CPU instruction requirements of the generated compiler executable.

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

The EV56 build used GCC 5.5.0 EV67 as the initial compiler, with CC and CXX explicitly set during configuration.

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

These configure-time prefixes describe the build configuration. Portable archives can be extracted elsewhere, subject to runtime library and tool-search conditions.

## Build reproducibility notes for Tru64 UNIX

These are documented local build adjustments, not a complete upstream patch series or proof that unmodified GCC 5.5.0 builds on Tru64.

### Build-side C++ flags

The top-level generated Makefile should propagate CXXFLAGS_FOR_BUILD through EXTRA_BUILD_FLAGS:

```makefile
EXTRA_BUILD_FLAGS = \
 CFLAGS="$(CFLAGS_FOR_BUILD)" \
 CXXFLAGS="$(CXXFLAGS_FOR_BUILD)" \
 LDFLAGS="$(LDFLAGS_FOR_BUILD)"
```

This adjustment was present in the modified source Makefile.tpl and successful EV67 build tree, but initially missing from the EV56 generated Makefile. Check after configure. The build used -mieee -pthread in build-side and stage-specific flags.

### libcpp unlocked stdio declarations

During EV56 Stage 1, build-side libcpp compilation failed because getc_unlocked, putc_unlocked, fread_unlocked, and fwrite_unlocked were detected but not declared in the actual C++ compile context. Adding -mieee -pthread alone did not consistently resolve it. A local adjustment in generated build-alphaev68-dec-osf5.1b/libcpp/config.h disabled the four HAVE_*_UNLOCKED definitions. With appropriate shared-library search paths, files.o and lex.o compiled and the build progressed. This generated-file workaround is not automatically reproduced by a fresh configure.

### Native archive tools and COFF

The Tru64 linker rejected GNU-style archives containing a / symbol-index member as unsupported ELF archives even though sampled members were Alpha COFF. Native tools were used:

```sh
AR=/usr/bin/ar
RANLIB=/usr/bin/ranlib
AR_FOR_TARGET=/usr/bin/ar
RANLIB_FOR_TARGET=/usr/bin/ranlib
```

The top-level and some subdirectory Makefiles needed explicit settings. Previously generated build- and host-side libiberty.a, libcpp.a, libdecnumber.a, and libbacktrace.a were rebuilt with native tools as encountered. For libtool archives use actual .o objects, not .lo metadata files.

### mips-tfile and stage transitions

mips-tfile was not automatically installed into the required GCC helper location. An existing working helper was supplied to gcc/ after a missing-helper error. At stage transitions it moved to prev-gcc/, so it was copied back into gcc/ when libgcc configure tests failed with execvp: No such file or directory. The helper is included in the distributed compiler tree.

### Bootstrap comparison

Do not override BUILD_CONFIG with an empty value. The builds used bootstrap-debug. The Stage 2/3 comparison reported:

```text
Comparing stages 2 and 3
warning: gcc/cc1plus-checksum.o differs
warning: gcc/cc1-checksum.o differs
Comparison successful.
```

The EV67 build used GCC 4.9.4 contrib/compare-debug comparing stripped copies. Successful comparison does not imply unstripped COFF objects were byte-identical. Because output was piped through tee, a separate make exit status was not captured solely from the pipeline exit code. Bootstrap success does not establish that all compiler code-generation paths work.

## Portable archives

### EV67

- Archive: gcc-5.5.0-tru64-alphaev67-portable.tar.gz
- SHA-256: d5e2b862acac7cb57d861ff95325d185aed0c9828b84e7c148d10695deca8062
- Top-level directory: gcc550-portable-work/
- Compiler tree: gcc550-portable-work/gcc550/
- Bundled dependencies: gcc550-portable-work/lib/
- Licenses: gcc550-portable-work/licenses/

### EV56

- Archive: gcc-5.5.0-tru64-alphaev56-portable.tar.gz
- Archive size recorded on physical AlphaServer 600: 22,682,956 bytes
- SHA-256: Not recorded in the supplied documentation; do not reuse EV67 checksum.
- Top-level directory: gcc550-ev56-release/
- Compiler tree: gcc550-ev56-release/gcc550-ev56/
- Bundled dependencies: gcc550-ev56-release/lib/
- Licenses: gcc550-ev56-release/licenses/

The EV56 archive was assembled on the physical machine from the tested GCC tree and EV56-native GMP, MPFR, MPC shared libraries. GCC was built on ES40 with --with-cpu=ev56, staged via DESTDIR, then tested on the physical AlphaServer 600 before release packaging. Compiler startup was also checked from the assembled release directory with bundled library paths prioritized.

Both packages include gcc, g++, cc1, cc1plus, lto-wrapper, mips-tfile, runtime libraries, and C/C++ headers. libstdc++.so.6 links to libstdc++.so.6.0.21. Bundled dependency names include:

```text
libgmp.so.10 -> libgmp.so.15.5.0
libmpfr.so.6 -> libmpfr.so.8.2.2
libmpc.so.3 -> libmpc.so.7.4.1
libz.so.1.2.8
```

Bundled zlib is 1.2.8, not 1.4. Tru64 system libc, libm and libpthread are not bundled.

## Extraction and use

Extract the selected archive into a writable directory. These examples use /work.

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

Verify:

```sh
"$GCCROOT/bin/gcc" -v
"$GCCROOT/bin/g++" -v
"$GCCROOT/bin/gcc" -print-prog-name=mips-tfile
"$GCCROOT/bin/gcc" -O2 -mieee -pthread hello.c -o hello
"$GCCROOT/bin/g++" -std=c++11 -O2 -mieee -pthread hello.cpp -o hello-cpp
```

Keep LD_LIBRARY_PATH correct for bundled libstdc++. On EV67, a C++11 program failed to resolve std::__cxx11::basic_string without the bundled library path, then ran successfully with it. Full isolation from other installed libraries was not demonstrated.

## Validation on ES40 emulator: EV67

- Stage 2/3 bootstrap comparison: PASS using compare-debug.
- Native C compile/link/execute: PASS.
- C++11 std::string/iostream: PASS.
- Basic RTTI dynamic_cast/typeid: PASS.
- Basic C++ exceptions: PASS.
- std::vector, std::map, two threads, mutex, lock_guard: PASS.
- std::condition_variable, std::async, std::future: PASS.
- Relocation from /work2 to /work: C and C++11 compile/execute PASS with appropriate library paths.

## Validation on physical AlphaServer 600: EV56

The EV56 compiler was built on ES40 using GCC 5.5.0 EV67 as initial compiler. Stage 2/3 comparison reported Comparison successful. The staged compiler was transferred to a physical AlphaServer 600 with Tru64 V5.1B and tested at /work4/gcc550-ev56-test/gcc550-ev56/.

- gcc -v, g++ -v: PASS, exit 0, --with-cpu=ev56 verified.
- Native C compile/link/run: PASS, compile rc=0, run rc=0.
- C++11 std::string/iostream: PASS, compile rc=0, run rc=0.
- RTTI dynamic_cast/typeid and std::runtime_error throw/catch: PASS.
- std::vector, std::map, two std::thread instances, mutex and lock_guard, 2,000 synchronized increments: PASS.
- std::condition_variable, std::async, std::future: PASS.
- Compiler startup from assembled release directory with bundled library paths prioritized: PASS.

Physical tests used -O2 -mieee -pthread, and -std=c++11 for C++ tests. RTTI-WEAK diagnostic lines were emitted in some C++ builds. These tests are not a full GCC testsuite.

## Nettle 3.8.1 ICE investigation (December 17, 2026)

### Scope and observed failures

During work toward newer Samba via GnuTLS and Nettle, GCC 5.5.0 on ES40 compiled Nettle 3.8.1 with -O2 -mieee -pthread -mcpu=ev56 -fpic and encountered repeated cc1 internal compiler errors (SIGSEGV). Files encountered included Base64 sources, Camellia key setup, siv-cmac.c, eax.c, ghash-set-key.c, cmac.c, cmac64.c, serpent-encrypt.c and serpent-decrypt.c. Several source-local runtime-constant workarounds allowed compilation of individual files, but cryptographic correctness was not yet validated. Those workarounds are not established as necessary when using -fPIC.

GCC 4.7.4, built on physical EV56, compiled unmodified Serpent encrypt/decrypt at -O2 -mcpu=ev56 under ES40. GCC 4.8.5 (normal and --with-cpu=ev56), 4.9.4, and 5.5.0 failed on serpent-encrypt.c with -fpic. GCC 4.8.5 EV56 also failed at -O0. This comparison does not by itself distinguish GCC version changes from compiler-build provenance.

GCC 5.5.0 cc1 reported GMP 6.3.0, MPFR 4.2.2, MPC 1.4.1 with no version mismatch warning. Older GCC 4.7.4 and 4.8.5 cc1 reported header/runtime GMP and MPC version differences, yet 4.7.4 compiled Serpent. Thus a simple dependency-version mismatch does not explain the 5.5.0 failure.

### Debugger evidence

Tru64 dbx 5.1 caught SIGSEGV while compiling serpent-encrypt.c with GCC 5.5.0 cc1:

```text
switch_to_section(section *)
  <- output_constant_pool_contents(rtx_constant_pool *)
  <- compile_file()
  <- toplev::main()
  <- main()

PC = 0x120232508
$r16_a0 = 0x0
faulting instruction: ldl a1, 0(a0)
```

The instruction dereferenced a zero address. This directly establishes a NULL dereference in switch_to_section at the crash, not the origin of the NULL section pointer. GCC 4.8.5 RTL dumps reached 244r.dfinish, consistent with a late output-stage failure. The native assembler was not implicated by the -S failure.

### Source-level mechanism and hypothesis

In gcc/varasm.c, output_constant_pool_contents() calls:

```c
switch_to_section (targetm.asm_out.select_rtx_section
                   (desc->mode, desc->constant, desc->align));
```

switch_to_section() dereferences new_section->common.flags without a NULL guard after comparing it with in_section.

In gcc/config/alpha/alpha.c, the target hook is registered as alpha_elf_select_rtx_section. Its small-data branch returns sdata_section for TARGET_SMALL_DATA and constants of at most g_switch_value bytes; the fallback uses default_elf_select_rtx_section. The Alpha option initialization sets g_switch_value to 8 by default, enables MASK_SMALL_DATA for -fpic (flag_pic == 1), and disables it for -fPIC (flag_pic == 2).

In gcc/config/alpha/osf5.h, READONLY_DATA_SECTION_ASM_OP is defined as "\t.rdata"; no SDATA_SECTION_ASM_OP definition appeared in the inspected osf5.h. The source-level hypothesis is that -fpic enables the small-data branch on this Tru64/ECOFF configuration while sdata_section is NULL, causing switch_to_section(NULL). The precise return value and section initialization state have not yet been instrumented directly; other included headers or configuration effects must be accounted for before declaring the full root cause proven.

### Verified -fPIC workaround on unmodified Serpent

With GCC 5.5.0 on ES40, -mcpu=ev56 and -fPIC:

| File | Optimization | Result | Object size |
| --- | --- | --- | --- |
| serpent-encrypt.c | -O0 | PASS compile | 25,680 bytes |
| serpent-encrypt.c | -O2 | PASS compile | 10,464 bytes |
| serpent-decrypt.c | -O2 | PASS compile | 11,312 bytes |

The original -fpic path produced ICE for both Serpent sources. The -fPIC result strongly supports a small-data/section-selection relationship, but does not prove that all Nettle sources compile or execute correctly with -fPIC.

### Recommended next validation, not yet completed

1. Preserve source-local workaround copies. Restore original Nettle 3.8.1 sources from the ten .before-tru64 backups (base64-meta.c, base64url-meta.c, base64-encode.c, camellia128-set-encrypt-key.c, camellia256-set-encrypt-key.c, siv-cmac.c, eax.c, ghash-set-key.c, cmac.c, cmac64.c).
2. Change the Nettle build setting CCPIC from -fpic to -fPIC; verify the generated Makefile uses the new setting. Preserve -O2 -mieee -pthread -mcpu=ev56, /usr/bin/ar, /usr/bin/ranlib, and visible logs via 2>&1 | tee.
3. Run make clean and rebuild Nettle without the local cryptographic workarounds. Do not install before the build and testsuite succeed.
4. Run Nettle's full relevant tests, particularly Base64, Camellia, CMAC, SIV-CMAC, EAX, GHASH/GCM and Serpent; then validate on physical EV56 where feasible.
5. If a compiler-side fix is desired, investigate Alpha/Tru64 target hook and sdata_section initialization in a separate test build. Do not silently replace NULL with an arbitrary section or modify the installed /usr/local/gcc550 compiler without regression testing.

The documented -fPIC workaround is a build-flag mitigation, not yet a certified GCC patch or a completed Nettle port. A full GCC re-bootstrap is not required merely to test the flag change.

## Limitations

- Full GCC testsuite PASS is not claimed for either build.
- EV67 release validated on ES40; physical EV67 validation is not claimed.
- EV56 release validated on physical AlphaServer 600 for the listed basic C/C++ workloads, not all possible EV56 workloads.
- The new Nettle -fpic ICE is a confirmed limitation for the tested GCC 5.5.0 EV67-installed compiler running on ES40, even with -mcpu=ev56 as a generated-code flag. It is not yet demonstrated on the separately packaged GCC 5.5.0 EV56 compiler running on physical EV56.
- -fPIC Serpent compilation succeeded, but full Nettle rebuild and cryptographic runtime tests are pending.
- The port retains Tru64-specific changes and RTTI-WEAK diagnostics on stderr.
- GCC runtime and third-party shared libraries must be found at execution time; native Tru64 system libraries are required.
- These are native Tru64/Alpha toolchains, not cross-platform binaries.

## Distribution and licensing

See NOTICE.md and licenses/ in the repository and archive. GCC, GMP, MPFR, MPC and zlib have separate upstream notices and licensing terms; GCC Runtime Library Exception is included. The zlib license notice was copied from a zlib 1.4 preservation repository, while the bundled binary is 1.2.8. Verify the matching notice and provenance before broader redistribution. Preserve applicable notices and comply with source-distribution/source-offer obligations. The separately supplied mips-tfile helper also needs provenance and redistribution-condition documentation.

## Repository scope

This repository documents EV67 and EV56 ports and their separate portable release archives. Large source-preservation archives and complete bootstrap trees are maintained separately rather than committed directly to Git. Binary archives are intended for GitHub Release assets; each CPU-specific build has its own filename, checksum and validation record.

## References

- GCC port: https://github.com/kyuusuke-rgb/tru64-gcc-5.5.0
- MPC port and validated numerical stack: https://github.com/kyuusuke-rgb/tru64-mpc-1.4.1
- Nettle/GCC ICE observations: user-provided ES40 terminal logs, December 17, 2026.
