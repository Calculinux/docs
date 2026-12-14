# Screen Capture

The image ships `kmsgrab`, a small tool that reads the DRM/KMS scanout
framebuffer and writes a PNG. It needs no display server, because Calculinux
has none: it captures exactly what the panel is showing, console, TUI or game.

## Screenshots

```shell
sudo kmsgrab shot.png
```

That is the whole command. The result is a 320×320 RGB PNG of a couple of
kilobytes:

```shell
file shot.png
# shot.png: PNG image data, 320 x 320, 8-bit/color RGB, non-interlaced
```

Timestamped names are easier to sort later:

```shell
sudo kmsgrab "shot-$(date +%Y%m%d-%H%M%S).png"
```

!!! warning "It needs root"
    `/dev/dri/card0` is group-`video`, but exporting a scanout buffer
    (`DRM PRIME` handle → dmabuf) is restricted to root or `CAP_SYS_ADMIN`.
    Being in `video`/`render` is **not** enough — as `pico` the tool stops with
    `Failed to retrieve prime handler: Operation not permitted`. Use `sudo`.

The screenshot lands wherever you point it, so write into a writable place:
`/home/pico`, `/tmp`, or `/data`.

## Short clips and animations

`kmsgrab` captures single frames. To get a clip, take frames in a loop and let
`ffmpeg` assemble them. About six frames a second is realistic on the RK3506,
so a 10-second clip is roughly 60 frames:

```shell
mkdir -p ~/frames && cd ~/frames
for i in $(seq 1 60); do
    sudo kmsgrab "$(printf 'f%04d.png' "$i")"
    sleep 0.1
done

ffmpeg -framerate 10 -i 'f%04d.png' -c:v mpeg4 -q:v 5 clip.mp4
```

`-c:v mpeg4` is deliberate: the image's ffmpeg is built without `libx264`, so
the `-c:v libx264 -preset …` lines found in older notes fail with
`Unrecognized option 'preset'`. MPEG-4 Part 2 plays anywhere and is cheap to
encode. For a lossless intermediate, use `-c:v ffv1`; for an animation,
`-c:v gif`.

The frame rate is whatever you manage to capture; `-framerate` only sets how
fast the result plays back. Capture every 100 ms and encode at 10 to keep the
timing honest.

!!! note "Why not `ffmpeg -f kmsgrab` directly?"
    ffmpeg's own kmsgrab input does find the display
    (`Template framebuffer is 36: 320x320`), but downloading the captured
    frames fails on this build with `Function not implemented` — see issue 292
    in the meta-calculinux repository, which also covers the missing
    `libx264`. Until that is resolved, the two-step path above is the one that
    works.

## Capturing something specific

The tool reads the active scanout, so whatever is on the panel is what you
get:

- a TUI or `pico-config` screen, for a bug report;
- a game frame under `retrorun` or `picoarch`;
- the boot sequence — start `kmsgrab` from a serial console or over SSH while
  the panel is still booting.

Nothing here can capture a window or an off-screen surface: everything draws
to the one framebuffer.

## Related

- [Display & Input](../hardware/display-input.md) — how the panel and its
  driver work
- [System Configuration](configuration.md) — console font and backend, which
  change what a capture looks like
