# zlib 1.4 for Tru64 UNIX V5.1B / Alpha

Native build and portable development/runtime package of zlib 1.4 for Tru64 UNIX V5.1B on Alpha.

## Environment

- Tru64 UNIX V5.1B
- Alpha EV56
- GCC 4.9.4
- zlib 1.4

The installed zlib 1.4 tree is located under:

    /usr/local/zlib14

## Portable package

The portable package is:

    zlib-1.4-tru64-alphaev56-portable.tar.gz

It contains both runtime and development components:

    lib/libz.so.1.4
    lib/libz.so.1 -> libz.so.1.4
    lib/libz.so -> libz.so.1.4
    lib/libz.a
    include/zlib.h
    include/zconf.h
    LICENSE
    README

This permits the package to be used both as a shared-library runtime and
as a development package for building software against zlib 1.4 on Tru64.

## Validation

The zlib 1.4 shared library has been used successfully by the native
Tru64/Alpha build of curl 7.88.1 with OpenSSL 3.5.10.

The resulting curl build reports:

    curl 7.88.1 (alphaev56-dec-osf5.1b) libcurl/7.88.1 OpenSSL/3.5.10 zlib/1.4

HTTPS validation completed successfully against GitHub, the Microsoft
identity platform, and Microsoft Graph using TLS 1.3.

## SHA256

    b55023f58107be9cf2b7f77fa96dde6e5a94efbf394549d605ae18ef50304a47  zlib-1.4-tru64-alphaev56-portable.tar.gz

The checksum is also preserved in:

    checksums/SHA256SUMS

## License

zlib remains copyright its upstream authors and is distributed under the
upstream zlib license.

A copy of the upstream license from the zlib 1.4 source distribution is
preserved in:

    licenses/zlib-LICENSE.txt

## Purpose

This package is intended to make a current zlib implementation available
to software built natively on Tru64 UNIX while preserving the historical
operating system and existing software environment.
