# Example: Packaging a simple Rust Utility

This guide walks through creating a small Rust command-line utility and
packaging it into a Yocto recipe so it ships in Calculinux images.

## Prerequisites

- Calculinux build environment ready (Yocto 5.2, codename `walnascar`)
- A working layer where you place custom recipes: your own `meta-<name>`
  layer added to `kas-base.yaml`, or `meta-calculinux-apps` if you want to
  contribute the recipe back to us.

## 1) Create the Rust utility

Make a minimal CLI called `hello-calculinux`:

```shell
cargo new hello-calculinux --bin
cd hello-calculinux
```

Edit `src/main.rs`:

```rust
fn main() {
    println!("hello, Calculinux!");
}
```

Add a `Cargo.lock` and set a version in `Cargo.toml`:

```toml
[package]
name = "hello-calculinux"
version = "0.1.0"
edition = "2021"
```

Commit the project to a Git repo (local or hosted):

```shell
git init && git add .
git commit -m "Initial Rust utility"
# If hosting, push to e.g., GitHub
```

## 2) Add sources to your layer

Create a recipe folder in your custom layer (example paths):

```text
meta-hello-calculinux/
  recipes-utils/
    hello-calculinux/
      hello-calculinux_0.1.0.bb
```

You can fetch sources by using `git` or retrieve them from a .tar file. Git is
simplest during development, but if you are packaging an upstream project,
your options are limited by how they ship. The protocol part of the SRC_URI
(`git://` in this example) determines how the sources are retrieved.

## 3) Write the Yocto recipe

Create `hello-calculinux_0.1.0.bb` with this content (include the
license file path but omit the checksum initially; BitBake will prompt
you with the exact value to add):

```bitbake
SUMMARY = "Simple Rust CLI that prints a greeting"
HOMEPAGE = "https://github.com/Calculinux/hello-calculinux"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=<fill-after-bitbake>"

# Fetch from your repo; replace URL/branch/SRCREV with your details
SRC_URI = "git://github.com/Calculinux/hello-calculinux;branch=main;\
protocol=https"
SRCREV = "${AUTOREV}"

S = "${WORKDIR}/git"

inherit cargo

# Build in release mode for smaller/faster binaries
CARGO_BUILD_FLAGS += "--release"

# Install the compiled binary into /usr/bin
# The Cargo class sets up the target directory; copy the release binary
do_install() {
    install -d ${D}${bindir}
    # Find the built binary from the cargo target dir and install it
    BIN_PATH=$(find ${B}/target -type f -name hello-calculinux -path "*/release/*" -print -quit)
    if [ -z "$BIN_PATH" ]; then
        bbfatal "hello-calculinux binary not found in target/release"
    fi
    install -m 0755 "$BIN_PATH" ${D}${bindir}/hello-calculinux
}

# Package contents
FILES:${PN} += "${bindir}/hello-calculinux"

# Optionally strip the binary if desired
INHIBIT_PACKAGE_STRIP = "0"
```

Notes:

- Use `SRC_URI` pointing to your Git repo. For local development, you
  can use `file://` sources and `externalsrc`.
- The `cargo` class handles Rust toolchain configuration for the target.
- The `do_install()` step copies the compiled binary to `${bindir}`.

### Vendoring the crates (offline builds)

The `cargo` class does not fetch crates from the network during a build.
Generate the crates include with `cargo-update-recipe-crates`, in this
order - the generated file must exist before BitBake sees the `require`
line, because `require` is a hard include and a missing file fails
parsing:

1. Add the class, but no `require` line yet:

    ```bitbake
    inherit cargo cargo-update-recipe-crates
    ```

2. Generate the file (it lands next to the recipe):

    ```shell
    bitbake -c update_crates hello-calculinux
    ```

3. Add the include and commit the generated file with the recipe:

    ```bitbake
    require ${BPN}-crates.inc
    ```

`glkcli` in `meta-calculinux-apps/recipes-games/glkcli/` is a working
example: the recipe carries the `require` and the generated
`glkcli-crates.inc` is committed next to it.

### Licensing workflow

--8<-- "developer/adding-packages/_snippets/licensing-workflow.md"

## 4) Add the package to your image or to the feed

Two delivery paths exist, and they are different recipes:

- **Into the image** - append to `IMAGE_INSTALL` in
  `meta-calculinux-distro/recipes-core/image/calculinux-image.bb`:

    ```bitbake
    IMAGE_INSTALL:append = " hello-calculinux"
    ```

- **Into the package feed** (installable with `opkg` after flashing) - add
  it to `meta-calculinux-apps/recipes-core/packagegroups/packagegroup-meta-calculinux-apps.bb`.
  That packagegroup is a kas build target, so the packages it pulls in get
  published to `opkg.calculinux.org`.

Do **not** add it to `calculinux-bundle.bb`: that recipe does nothing but
wrap the finished image into a RAUC update bundle
(`RAUC_SLOT_rootfs = "calculinux-image"`), so an `IMAGE_INSTALL` there
installs nothing.

## 5) Build and test

Build the package and the image:

```shell
# Build just the package (faster for iteration)
bitbake hello-calculinux

# Or build the image that includes it
bitbake calculinux-image
```

After flashing and booting, verify on the target:

```shell
hello-calculinux
# Output: hello, Calculinux!
```

--8<-- "developer/adding-packages/_snippets/sd-card-install.md"

## Troubleshooting

- If Rust is not available, you do not need an extra layer: this tree takes
  Rust and Cargo from poky and pins `PREFERRED_VERSION_rust = "1.92%"`
  through the meta-lts-mixins block in `kas-base.yaml`. Adding the archived
  `meta-rust` layer on top can shadow those pinned recipes.
- If the binary is not found during `do_install()`, check the
  `B/target/*/release/` path in the build logs and adjust the `find`
  command as needed.
- For crates with dependencies, ensure `Cargo.lock` is present to avoid
  network fetches during builds.

--8<-- "developer/adding-packages/_snippets/dependencies.md"

## Next steps

- Add CLI options with `clap` or `argparse` for richer utilities.
- Package libraries and services (systemd units) in recipe sections.
- Create a `-dev` subpackage if you plan to expose headers or examples.
