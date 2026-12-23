# FreeRDP-M

FreeRDP-M is a library for the Remote Desktop Protocol (RDP) with command line
clients. It is a fork of [FreeRDP](https://github.com/FreeRDP/FreeRDP) 3.34.1
that encodes and decodes AV1 video with the GPU.

Compared with FreeRDP, it adds:

- AV1 encoding on NVIDIA, AMD and Intel GPUs, for servers such as
  [KRdp-M](https://github.com/maceeek/krdp-m)
- AV1 decoding on the same GPUs, in software otherwise
- H.264 instead of AV1 when the GPU of the server cannot encode AV1
- Log messages that tell whether the GPU or the CPU decodes the video

AV1 needs less bandwidth than H.264 for the same quality. It is only used when
both sides support it, e.g. KRdp-M and
[KRDC-M](https://github.com/maceeek/krdc-m). Others, such as Windows, use H.264
as before.

## Installation

On Arch Linux, CachyOS and other distributions based on Arch. The installers of
[KRdp-M](https://github.com/maceeek/krdp-m#installation) and
[KRDC-M](https://github.com/maceeek/krdc-m#installation) install FreeRDP-M along
with them. To install it on its own:

```bash
git clone --depth 1 https://github.com/maceeek/freerdp-m.git
cd freerdp-m/packaging/archlinux
makepkg -si
```

Run `git pull` and `makepkg -si` there again to update. It replaces the stock
`freerdp` package; answer `y` when pacman asks.

Other ways to install: [docs/installation.md](https://github.com/maceeek/freerdp-m/blob/main/docs/installation.md).

## Usage

Programs that use FreeRDP, such as KRdp-M, KRDC and Remmina, use FreeRDP-M after
you restart them. To connect from the command line:

```bash
xfreerdp3 /v:<address> /u:<user> /dynamic-resolution
```

`sdl-freerdp3` takes the same options. AV1 is on by default. When the GPU decodes
it, the client logs `AV1 decoder: VAAPI (GPU), first picture ...`, or `NVDEC` on
NVIDIA.

## Documentation

- [Installation](https://github.com/maceeek/freerdp-m/blob/main/docs/installation.md): the package, building from source, build options
- [AV1 on the GPU](https://github.com/maceeek/freerdp-m/blob/main/docs/av1-gpu.md): compatibility, supported GPUs, environment variables, diagnostics
- [AV1 API](https://github.com/maceeek/freerdp-m/blob/main/docs/av1-api.md): encoding AV1 in your own server
- [Updating from upstream](https://github.com/maceeek/freerdp-m/blob/main/docs/updating-from-upstream.md): merging FreeRDP releases, what the fork changes
- [FreeRDP wiki](https://github.com/FreeRDP/FreeRDP/wiki): everything else, from FreeRDP
- [KRdp-M](https://github.com/maceeek/krdp-m): the RDP server for KDE Plasma
- [KRDC-M](https://github.com/maceeek/krdc-m): the matching client

## License

[Apache License 2.0](https://github.com/maceeek/freerdp-m/blob/main/LICENSE),
like [FreeRDP](https://github.com/FreeRDP/FreeRDP), which is developed by the
FreeRDP project and its contributors.
