# Adding Packages

This section is for contributors who want to package a program for
Calculinux: a new application, a library, or something you built yourself.

## Guides

- [Packaging a simple Rust utility](adding-packages/rust-example.md) -
  the `cargo` class, vendored crates, and how to install the result.
- [Packaging a mixed C++/Rust program](adding-packages/newsboat.md) -
  what changes when the upstream Makefile, not the cargo class, drives the
  build (Newsboat as the worked example).
- [Packaging a Python application](adding-packages/python-example.md) -
  `pyproject.toml` with the flit backend, and runtime dependencies that are
  packaged separately.
- [Packaging a CMake project](adding-packages/cmake-example.md) -
  `inherit cmake`, plus how a tag-pinned `SRC_URI` replaces `SRCREV`.
- [Packaging a Meson project](adding-packages/meson-example.md) -
  `inherit meson pkgconfig`, with a real upstream that needs both.
- [Packaging a Go program](adding-packages/go-example.md) -
  `inherit go-mod` and the `destsuffix`/`GO_IMPORT` layout the class expects.

Every example points at a recipe in the layer that builds today; the snippets
are the recipes themselves, so they cannot drift from what ships without the
build failing.

## Where a package goes

Two recipes decide delivery, and they are not interchangeable:

| Goal | Recipe |
|------|--------|
| Ship in every image | `IMAGE_INSTALL` in `calculinux-image.bb` |
| Publish to the `opkg` feed | `packagegroup-meta-calculinux-apps.bb` |

`calculinux-bundle.bb` is neither: it wraps the finished image into a RAUC
update bundle (`RAUC_SLOT_rootfs = "calculinux-image"`), so an
`IMAGE_INSTALL:append` there installs nothing anywhere.

## Before you start

- A working build environment (see [Building Calculinux](building.md))
  on Yocto 5.2, codename `walnascar`.
- A layer for your recipes: your own `meta-<name>` layer added to
  `kas-base.yaml`, or `meta-calculinux-apps` if you want to contribute the
  recipe back.
- A pinned `SRCREV` and a real `LIC_FILES_CHKSUM`. BitBake refuses to build
  a recipe with a placeholder checksum; the first failure prints the
  correct value.

--8<-- "developer/adding-packages/_snippets/instruction-set.md"

## Common mistakes

- **Adding a package to the bundle recipe.** It is the RAUC wrapper, not
  an image.
- **Putting `require ${BPN}-crates.inc` in the recipe before generating
  it.** `require` is a hard include, so the generation task cannot even
  parse the recipe. Add the include after `bitbake -c update_crates <pkg>`.
- **Assuming a Rust program is a cargo-class package.** Programs with a
  C++ front-end and a Rust core (Newsboat is one) are built by their own
  build system; see the [mixed-language guide](adding-packages/newsboat.md).
- **Copying `edition = "2026"` from an old draft.** Rust editions are
  2015/2018/2021/2024; use the one your toolchain supports.
