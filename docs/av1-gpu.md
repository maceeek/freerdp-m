# AV1 on the GPU

AV1 is a FreeRDP extension of the RDP graphics pipeline ([MS-RDPEGFX]). The
client advertises the capability set `RDPGFX_CAPVERSION_FRDP_1` and the server
sends surface commands with the codec `RDPGFX_CODECID_AV1`.

FreeRDP has a slow software encoder (libaom) and, on Linux, software decoders
(dav1d, libaom) for it. AV1 is off in its default build and in the `freerdp`
package of Arch Linux. FreeRDP-M adds encoding and decoding with the GPU: NVENC
and NVDEC on NVIDIA GPUs, VAAPI on AMD and Intel GPUs.

## Compatibility

AV1 is an addition to the standard codecs. H.264 (AVC420/AVC444) works as before,
its code is not changed.

- The client advertises `RDPGFX_CAPVERSION_FRDP_1` *in addition* to the standard
  capability sets. Servers that do not know it (Windows, xrdp, FreeRDP without
  AV1, KRdp) pick a standard one and send H.264.
- The server only confirms `RDPGFX_CAPVERSION_FRDP_1` when the client advertised
  it *and* an AV1 encoder could be created. Otherwise it confirms a standard
  capability set and encodes H.264, also for FreeRDP-M clients. The shadow server
  of FreeRDP 3.35.0 confirms AV1 without an encoder, that is fixed here.
- Clients that do not advertise AV1 (mstsc, Remmina and KRDC with the FreeRDP of
  other distributions) get H.264.
- The colour conversion is the one of the other AV1 implementations in FreeRDP
  (BT.709, full range). FreeRDP clients built with AV1 show NVENC streams
  correctly, and the other way around.

## Encoders and decoders

The implementation is picked when a context is created:

| | Used first | Then | Otherwise |
|---|---|---|---|
| Encoding (server) | NVENC | VAAPI | AV1 is not offered, H.264 is used (libaom if built with `-DWITH_AOM=ON`) |
| Decoding (client) | NVDEC | VAAPI | dav1d |

- Which GPU can encode AV1 is checked once per process.
- VAAPI uses the first render node (`/dev/dri/renderD*`) whose driver can encode
  or decode AV1.
- On Linux, NVDEC is only tried when the NVIDIA kernel driver is loaded.
- If the GPU reports an unsupported pixel format or a device failure before its
  first picture, dav1d takes over. Invalid AV1 input alone does not rule the GPU
  out: a later key frame can still start decoding.
- If the GPU does not encode a certain size, libaom takes over with the same
  settings, when it is built in.
- dav1d uses several threads, but holds back at most one frame.

## Supported GPUs

| GPU | Encodes AV1 | Decodes AV1 |
|---|---|---|
| NVIDIA | GeForce RTX 40 series and newer | GeForce RTX 30 series and newer |
| AMD, with Mesa | VCN 4 or newer, see below | VCN 4 or newer, RDNA 2 |
| Intel, with the Intel media driver | Arc and Core Ultra | Arc and Core Ultra |

AMD GPUs with VCN 4 or newer are the Radeon RX 7000 series and the Radeon
700M/800M of the Ryzen 7040, 8040 and Ryzen AI 300 series, e.g. the Radeon
860M/840M of the Ryzen AI 350.

### 4:4:4

AV1 4:4:4 is the default profile. The server encodes it when NVENC can, and 4:2:0
otherwise. VAAPI always encodes 4:2:0.

The GPUs only decode 4:2:0. A 4:4:4 stream from another server is decoded with
dav1d.

## Client options

`xfreerdp3` and `sdl-freerdp3` offer AV1 and H.264 when none of `/gfx`, `/rfx`
and `/bpp` is given. The server chooses. As soon as `/gfx` names a codec, the
codecs it does not name are off:

| Option | Offers |
|---|---|
| `/gfx:AV1` | AV1, without H.264 |
| `/gfx:AV1:i420` | AV1, only 4:2:0 |
| `/gfx:AV1:i444` | AV1, also 4:4:4 (default) |
| `/gfx:AV1,AVC444` | AV1 and H.264 |
| `/gfx:AVC444` | H.264, without AV1 |

FreeRDP 3.32 turned AV1 *off* with a plain `/gfx:AV1`. That is fixed since 3.33.

## Environment variables

| Variable | Effect |
|---|---|
| `FREERDP_AV1_HWACCEL=0` | Do not use the GPU, e.g. to compare with the software implementation |
| `FREERDP_AV1_HWACCEL=nvidia` | Only use NVENC and NVDEC. Also tries NVDEC when the NVIDIA kernel driver does not seem to be loaded. |
| `FREERDP_AV1_HWACCEL=vaapi` | Only use VAAPI |
| `FREERDP_AV1_VAAPI_DEVICE=/dev/dri/renderD129` | Use this render node for VAAPI |

## Rate control

- `FREERDP_AV1_CQ` keeps a constant quality, up to the bitrate if one is set.
  With VAAPI and a bitrate it uses VBR, so that the limit is kept without QVBR
  support in the driver. With VAAPI and no bitrate it uses a constant quantizer.
- `FREERDP_AV1_Q` uses a constant quantizer.
- Encoders with a bitrate limit use a buffer of 100 ms, to avoid bursts of half a
  second.

A program sets these through the [API](av1-api.md).

## Diagnostics

The normal log level (INFO) shows which implementation is used. INFO messages are
written at once, also to a pipe or to journald.

| Message | Meaning |
|---|---|
| `AV1 encoding with NVENC (...)`, `AV1 encoding with VAAPI on ...` | The GPU that encodes |
| `No GPU encodes AV1` | The server uses H.264, or libaom if built in |
| `VAAPI decodes AV1 on ...` | The render node and driver picked for decoding |
| `AV1 decoder: VAAPI (GPU), first picture ...` | The GPU really decoded a picture, the same with `NVDEC` |
| `AV1 decoder: dav1d (software, automatic threads, frame delay 1)` | Software decoding |
| `AV1 VAAPI decode: ... frames in ... ms, GPU readback ... ms` | Statistics, every 5 seconds |

A picked GPU does not mean that it decodes: look for the first picture, and for
errors with the first packets.

GPU readback is the time to copy the pictures to the memory of the CPU. The
buffer for them is reused, but the colour conversion and the display still go
through the CPU. This is not a zero-copy path.

[wlog.md](wlog.md) describes how to change the log level. The messages above are
from `com.freerdp.codec.av1`.

[MS-RDPEGFX]: https://learn.microsoft.com/openspecs/windows_protocols/ms-rdpegfx/
