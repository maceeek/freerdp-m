# AV1 API

FreeRDP-M extends the AV1 codec of FreeRDP in `freerdp/codec/av1.h`. The header
defines `FREERDP_AV1_HARDWARE_SUPPORT`, so a program can check for FreeRDP-M when
it is built.

## Options

These options are added to `freerdp_av1_context_set_option()` and
`freerdp_av1_context_get_option()`:

| Option | |
|---|---|
| `FREERDP_AV1_CONTEXT_OPTION_QUALITY` | 0 (worst) to 100 (best), for the rate controls `FREERDP_AV1_CQ` and `FREERDP_AV1_Q` |
| `FREERDP_AV1_CONTEXT_OPTION_KEYFRAME` | Set only: encode the next frame as a key frame |
| `FREERDP_AV1_CONTEXT_OPTION_HARDWARE` | Get only: 1 if the context encodes or decodes with the GPU (NVENC/NVDEC or VAAPI) |

`FREERDP_AV1_CONTEXT_OPTION_CQ_LEVEL` of FreeRDP sets the quality too, on the
scale of libaom. The one set last applies.

[AV1 on the GPU](av1-gpu.md#rate-control) describes the rate controls.

The values of these options changed with FreeRDP 3.34, which added options of its
own. Rebuild programs that use them when you update FreeRDP-M from an older
version. FreeRDP 3.35 did not change them.

## Decoding

`freerdp_av1_decompress()` returns a negative value on errors. Since FreeRDP 3.35,
`freerdp_av1_context_get_last_decode()` tells whether the data gave a picture, and
which decoder was used: `NVDEC`, `VAAPI` or `dav1d`. FreeRDP-M 3.34 and older
returned 0 from `freerdp_av1_decompress()` when there was no picture.

## Encoding in a server

A server, e.g. [KRdp-M](https://github.com/maceeek/krdp-m), encodes like this:

```c
FREERDP_AV1_CONTEXT* av1 = freerdp_av1_context_new(TRUE); /* nullptr: no GPU encodes AV1, use H.264 */
freerdp_av1_context_reset(av1, width, height);
freerdp_av1_context_set_option(av1, FREERDP_AV1_CONTEXT_OPTION_RATECONTROL, FREERDP_AV1_CQ);
freerdp_av1_context_set_option(av1, FREERDP_AV1_CONTEXT_OPTION_QUALITY, 80);
...
RDPGFX_AVC420_BITMAP_STREAM stream = { 0 };
if (freerdp_av1_compress(av1, bgra, PIXEL_FORMAT_BGRX32, stride, width, height, &rect,
                         &stream.data, &stream.length, &stream.meta) > 0)
{
    /* send a surface command with codecId RDPGFX_CODECID_AV1 and extra = &stream */
}
free_h264_metablock(&stream.meta);
```

When FreeRDP-M is built with libaom (`-DWITH_AOM=ON`), the context is also created
without a GPU. Check `FREERDP_AV1_CONTEXT_OPTION_HARDWARE` then.

Confirm `RDPGFX_CAPVERSION_FRDP_1` only when the client advertises it and the
context could be created. Otherwise confirm a standard capability set and send
H.264.

The flag `RDPGFX_CAPS_FLAG_AV1_I444_DISABLED` of that capability set means that
the client wants 4:2:0 only. Set `FREERDP_AV1_CONTEXT_OPTION_PROFILE` to 0 then.
