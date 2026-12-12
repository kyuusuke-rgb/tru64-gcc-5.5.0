NOTICE
======

GCC 5.5.0 for Tru64 UNIX V5.1B / DEC Alpha EV67

This is an independent preservation and porting effort providing a native
GCC 5.5.0 C/C++ toolchain for Tru64 UNIX V5.1B on DEC Alpha. It is not
affiliated with or endorsed by the GNU Project, Digital Equipment
Corporation, Compaq Computer Corporation, or Hewlett-Packard.

Upstream software and licenses
------------------------------
- GCC 5.5.0 and its runtime libraries: GNU Project. GCC is distributed
  under the applicable GNU GPL and other terms for individual components;
  the GCC Runtime Library Exception applies where specified. See
  licenses/GCC/COPYING, COPYING3, COPYING.LIB and COPYING.RUNTIME.
- GMP 6.3.0: see licenses/GMP/ for upstream license texts.
- MPFR 4.2.2: see licenses/MPFR/ for license and author notices.
- MPC 1.4.1: see licenses/MPC/ for license and author notices.
- zlib: see licenses/zlib/ for the upstream license notice. The binary
  included as a GCC dependency is libz.so.1.2.8; the notice in this
  repository was copied from a zlib 1.4 preservation repository. This
  distinction is documented and the binary's original source/license
  provenance should be checked before further redistribution.

The package contains the mips-tfile helper taken from the working
Tru64/GCC build environment; it is not claimed to be a newly built
GCC 5.5.0 helper. Its source and applicable redistribution terms should
be documented and verified before public release.

The runtime archive includes dynamically linked third-party libraries.
Bundling binaries and license copies does not remove any applicable
source distribution, attribution, modification notice, or other license
obligations. Distributors should review the actual component licenses
and provide corresponding source or required offers where applicable.

Validation and scope
--------------------
The EV67 package was tested on an ES40 emulator with Tru64 UNIX V5.1B.
C and C++11 compile/link/execute tests passed, including basic RTTI,
exceptions, containers and concurrency tests. Stage 2/3 comparison
reported "Comparison successful." using the compare-debug method,
which compares stripped copies. This does not claim that unstripped
COFF object files were byte-identical. Full GCC testsuite success,
EV56 physical-hardware validation and complete independence from the
original build machine are not claimed.

Large upstream source archives and complete bootstrap build trees are
preserved separately from the Git repository. The portable binary
archive is intended for distribution as a separate release asset.

