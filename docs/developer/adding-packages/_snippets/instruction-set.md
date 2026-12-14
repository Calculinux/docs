## ARM vs Thumb-2

Calculinux builds for the Luckfox Lyra with `DEFAULTTUNE = "cortexa7thf-neon-vfpv4"`,
so every recipe compiles to Thumb-2 by default (work directories are named
`cortexa7t2hf-*`). The Cortex-A7 also runs full ARM (A32) code, and a recipe can
choose either.

Thumb-2 is the distro-wide default: code is roughly 25–30% smaller and usually
close to ARM mode's speed, which matters on the RAM-limited Lyra. Other armhf
distributions build the same way.

A recipe can opt out:

```bitbake
ARM_INSTRUCTION_SET = "arm"
```

Do this when:

- the package has CPU-bound hot loops (emulators, codecs) and benchmarking shows
  ARM mode is faster, or
- ARM inline assembly fails to build in Thumb mode with
  `'asm' operand has impossible constraints` (Thumb reserves `r7` as the frame
  pointer, leaving fewer free registers).

Add a comment to the recipe explaining why. `dosbox-x` in `meta-calculinux-apps`
is an example; `picoarch` deliberately stays in Thumb mode and passes
`-Wa,-mimplicit-it=thumb` instead.

!!! warning "An ARM-mode recipe publishes to a different feed directory"
    The package architecture loses the Thumb suffix: an ARM-mode recipe's IPKs
    land in `cortexa7hf-neon-vfpv4`, not the default's
    `cortexa7t2hf-neon-vfpv4`. The distro lists both in `PACKAGE_FEED_ARCHS`
    (`CALCULINUX_ARM_ISA_ARCH` in `calculinux-distro.conf`), so current images
    query both directories and `opkg install` works as usual.

    Images built before that entry existed only queried the Thumb directory:
    the package is in the feed but `opkg` cannot find it. Update or rebuild
    such an image, or add `cortexa7hf-neon-vfpv4` to `PACKAGE_FEED_ARCHS` in
    its configuration.
