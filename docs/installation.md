# Installation

FreeRDP-M replaces the `freerdp` package. Programs that use FreeRDP, such as
KRdp-M, KRDC and Remmina, use it after they are restarted.

## Together with KRdp-M or KRDC-M

The installers of [KRdp-M](https://github.com/maceeek/krdp-m#installation), the
server, and [KRDC-M](https://github.com/maceeek/krdc-m#installation), the client,
build and install FreeRDP-M first. Run them again to update both. If you use one
of them, you do not need the steps below.

## On its own on Arch Linux

This works on Arch Linux, CachyOS and other distributions based on Arch, on
x86-64. It needs the packages `base-devel` and `git`.

```bash
git clone --depth 1 https://github.com/maceeek/freerdp-m.git
cd freerdp-m/packaging/archlinux
makepkg -si
```

This builds the `freerdp-m-git` package from the `main` branch on GitHub, not
from your local changes. pacman asks before it replaces the `freerdp` package.
Answer `y`, the default is no.

To update it, run the same in the same directory again:

```bash
cd freerdp-m/packaging/archlinux
git pull
makepkg -si
```

An update of FreeRDP-M can change its ABI. Rebuild KRdp-M and KRDC-M after it, or
use their installers, which do that when it is needed.

To build another branch, append `#branch=<name>` to `source` in the
[PKGBUILD](../packaging/archlinux/PKGBUILD).

### GPU drivers

AV1 on the GPU needs one of these optional packages:

| GPU | Package |
|---|---|
| NVIDIA | `nvidia-utils` |
| AMD | `mesa` |
| Intel | `intel-media-driver` |

[AV1 on the GPU](av1-gpu.md#supported-gpus) lists the GPUs that support it.

## Building from source

There are no packages for other distributions. Build FreeRDP-M like FreeRDP, see
[README.building.md](README.building.md) and the
[FreeRDP wiki](https://github.com/FreeRDP/FreeRDP/wiki/Compilation), and turn AV1
on:

```bash
git clone https://github.com/maceeek/freerdp-m.git
cd freerdp-m
cmake -B build -DWITH_GFX_AV1=ON -DWITH_DAV1D=ON
cmake --build build
sudo cmake --install build
```

| Option | Default | |
|---|---|---|
| `WITH_GFX_AV1` | `OFF` | AV1 in the graphics pipeline. KRdp-M and KRDC-M need it. |
| `WITH_AV1_HWACCEL` | `ON` | AV1 with the GPU, through FFmpeg. Needs `WITH_GFX_AV1` and `WITH_VIDEO_FFMPEG`. |
| `WITH_AV1_VAAPI` | `ON` on Linux | AV1 with VAAPI on AMD and Intel GPUs. Needs libva. |
| `WITH_DAV1D` | `OFF` | Software decoder, for computers whose GPU does not decode AV1. |
| `WITH_AOM` | `OFF` | libaom, a slow software encoder. Without it, servers use H.264 when no GPU encodes AV1. |

The [PKGBUILD](../packaging/archlinux/PKGBUILD) lists all dependencies, with the
names of the Arch Linux packages, and the options of the package.
