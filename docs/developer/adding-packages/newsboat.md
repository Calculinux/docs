# Packaging a mixed C++/Rust program: Newsboat

[Newsboat](https://newsboat.org/) is a terminal RSS/Atom reader. It is a
useful second example because it is **not** a pure Rust program: the
front-end is C++17 and the core is Rust, built by GNU Make. A recipe that
only inherits `cargo` will not produce the `newsboat` binary.

For a Rust-only utility, work through
[Example: Packaging a simple Rust Utility](rust-example.md) first. This page
covers what changes when the upstream build system is the real driver.

## What upstream requires

From the upstream `README.md` (checked against `master`, 2026-12):

- GNU Make 4.0 or newer, and a C++17 compiler
- Stable Rust and Cargo (upstream currently asks for 1.97 or newer)
- **STFL 0.21 or newer** - upstream points at the project's own fork,
  because the original STFL is unmaintained
- SQLite3, libcurl (with the SSL headers for the libcurl flavour), libxml2,
  json-c, GNU gettext, pkg-config
- Asciidoctor, at build time
- License: MIT, in the `LICENSE` file

!!! warning "Two things bite first"
    - **STFL has no recipe in the pinned layers** here, and its upstream is
      dead. You have to package the fork (or find a maintained recipe)
      before `newsboat` can build.
    - The tree pins `PREFERRED_VERSION_rust = "1.92%"` in `kas-base.yaml`,
      while upstream `master` asks for 1.97 or newer. Pin an older
      Newsboat release, or raise the Rust version deliberately.

## Recipe shape

The important differences from a plain `cargo` recipe:

```bitbake
SUMMARY = "Terminal RSS/Atom feed reader"
HOMEPAGE = "https://newsboat.org/"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=<fill-after-bitbake>"

SRC_URI = "git://github.com/newsboat/newsboat.git;protocol=https;branch=master"
SRCREV = "<pinned commit>"
S = "${WORKDIR}/git"

# pkg-config finds the C/C++ dependencies. The Makefile, not the cargo
# class, drives cargo, so inherit rust (rust-native) rather than cargo.
inherit pkgconfig rust

DEPENDS = "stfl sqlite3 curl libxml2 json-c gettext-native asciidoctor-native \
           cargo-native"

# The Makefile keys its output path off this variable; without it cargo
# builds for the build host.
export CARGO_BUILD_TARGET = "${RUST_HOST_SYS}"

do_compile() {
    oe_runmake
}

do_install() {
    oe_runmake install prefix=${prefix} DESTDIR=${D}
}
```

Notes:

- Cross-compiling needs `CARGO_BUILD_TARGET` set (the upstream README calls
  this out; the Makefile switches its output path on that variable),
  otherwise cargo builds for the host architecture. `cargo.bbclass` passes
  `--target ${RUST_HOST_SYS}` on the command line, which a Make-driven build
  cannot use, so export `CARGO_BUILD_TARGET` in the recipe instead.
- The Makefile takes lowercase `prefix=` and honours `DESTDIR`, so
  `oe_runmake install prefix=${prefix} DESTDIR=${D}` works. The `install`
  target also installs docs and completions, which is why `asciidoctor-native`
  is in `DEPENDS`.
- Because Make drives the build, the `cargo-update-recipe-crates` /
  `require ${BPN}-crates.inc` workflow described in the Rust example does
  not apply directly: the crates are compiled through the Makefile.
- `STFL`, `json-c` and the rest need to exist as recipes. Check with
  `bitbake -s | grep -w stfl` before you start.

### Licensing workflow

--8<-- "developer/adding-packages/_snippets/licensing-workflow.md"

--8<-- "developer/adding-packages/_snippets/dependencies.md"

## Tips

- Keep `SRCREV` pinned to a commit for reproducibility; use `${AUTOREV}`
  only during development.
- Build the package alone first (`bitbake newsboat`), then add it to the
  image (`calculinux-image.bb`) or to the feed
  (`packagegroup-meta-calculinux-apps.bb`) as described in the Rust
  example. `calculinux-bundle.bb` is only the RAUC wrapper and installs
  nothing.
- Terminal applications like this one are good candidates for the feed:
  users install them with `opkg install newsboat` instead of carrying them
  in every image.
