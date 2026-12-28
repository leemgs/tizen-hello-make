<p align="center">
  <img src="assets/repo-logo.svg" alt="tizen-hello-make logo" width="100%">
</p>

# hello
It is a github repository to help newbies that don't know how to make RPM spec file.

The repository contains the source tree of **GNU Hello 2.8** (an Autotools/gettext
sample program that prints a friendly greeting) together with a Tizen packaging
directory (`packaging/`): an RPM spec file and a sample GBS (Git Build System)
configuration. It shows how a normal `./configure && make` project is turned into an
RPM package for Tizen.

## Directory structure

```
.
├── packaging/
│   ├── hello.spec        # RPM spec file (Name: hello, Version: 2.8, Distribution: Tizen)
│   └── .gbs.conf         # sample GBS configuration (profile.tizen, Tizen base/unified repos)
├── configure.ac, Makefile.am, configure, Makefile.in, aclocal.m4   # Autotools build files
├── src/                  # hello.c, system.h
├── lib/, m4/             # gnulib modules
├── po/                   # translations (gettext)
├── doc/                  # Texinfo manual (hello.texi, hello.info)
├── man/                  # hello.1 man page
├── tests/                # greeting-1, greeting-2, hello-1, last-1, traditional-1
├── contrib/              # extra material from the GNU distribution
├── README                # original GNU Hello README
└── COPYING               # GPLv3
```

## Requirements

- C compiler, `make`, `sh` (to build and test from source)
- `gettext` (build requirement listed in `packaging/hello.spec`)
- For RPM packages: `rpmbuild`, or `gbs` with access to the Tizen repositories
- `help2man` / `makeinfo` are only needed if you change the man page or the manual

## Build and run from source

```bash
$ ./configure
$ make
$ ./src/hello
Hello, world!
$ ./src/hello --traditional
hello, world
$ ./src/hello --help
```

`sudo make install` installs `hello`, its man page, info manual and translations
(under `/usr/local` by default; use `./configure --prefix=...` to change it).

## Test

```bash
$ make check
```

`tests/greeting-2` is skipped (exit code 77) except on full moon nights, as in the
upstream GNU Hello test suite.

## Build an RPM package

The spec file runs `%autosetup`, `%configure`, `make` and `%make_install`, packages the
binary, man page, info manual and translations, and registers the info manual with
`install-info` in `%post` / `%preun`.

With `rpmbuild` (the spec expects the source tarball `hello-2.8.tar.gz`; `make dist`
needs the gettext tools `xgettext` and `msgfmt` because it regenerates the translations):

```bash
$ ./configure && make dist            # creates hello-2.8.tar.gz
$ mkdir -p ~/rpmbuild/SOURCES
$ cp hello-2.8.tar.gz ~/rpmbuild/SOURCES/
$ rpmbuild -ba packaging/hello.spec
```

With Tizen GBS:

```bash
$ cp packaging/.gbs.conf ~/.gbs.conf  # then edit the [profile.tizen] section
$ gbs build -A armv7l --include-all
```

## Configuration

`packaging/.gbs.conf` contains placeholders that you must replace in your own copy
(never commit real values): `user` and `passwd` in `[profile.tizen]`. Other settings:
`profile`, `tmpdir`, `packaging_branch`, `workdir`, `buildroot`, the OBS API `url`
and the `repo.base` / `repo.unified` repository URLs.

## License

GNU Hello is released under the GNU General Public License version 3 or later
(see `COPYING`); the spec file declares `License: GPLv3+`.
