# Updating from upstream

FreeRDP-M follows the release tags of FreeRDP and merges them:

```bash
git remote add upstream https://github.com/FreeRDP/FreeRDP.git
git fetch upstream --tags
git merge <new tag>
git push origin <new tag>  # pkgver() in the PKGBUILD counts the commits since the tag
```

Update `pkgver` in [packaging/archlinux/PKGBUILD](../packaging/archlinux/PKGBUILD)
and the version in the [README](../README.md) as well.

## What the fork changes

`git diff <tag of the merged release> main` shows all of it. The changes are kept
small to make merging easy:

| Files | Change |
|---|---|
| `libfreerdp/codec/av1_ffmpeg.c`, `av1_ffmpeg.h` | NVENC/NVDEC and VAAPI, only in the fork |
| `libfreerdp/codec/av1.c`, `include/freerdp/codec/av1.h` | Use the GPU when possible, additional options |
| `libfreerdp/gdi/gfx.c` | Nothing is drawn when the decoder has no new picture |
| `server/shadow/shadow_client.c` | AV1 is only confirmed with an encoder |
| `channels/rdpgfx/server/rdpgfx_main.c` | Only a comment |
| `winpr/libwinpr/utils/wlog/ConsoleAppender.c` | INFO messages are written at once |
| `cmake/ConfigOptions.cmake`, `libfreerdp/codec/CMakeLists.txt` | Build options `WITH_AV1_HWACCEL` and `WITH_AV1_VAAPI` |
| `libfreerdp/codec/test/`, `winpr/libwinpr/utils/test/` | Tests of the above |
| `.github/workflows/` | Five workflows only run in the repository of FreeRDP |
| `README.md`, `packaging/archlinux/` | Only for the fork |

The fork adds these files to `docs/`: `installation.md`, `av1-gpu.md`,
`av1-api.md` and `updating-from-upstream.md`. The others come from FreeRDP.

`client/SDL/SDL3/sdl_utils.cpp` has a fix from the master branch of FreeRDP that
is not in 3.34.1.
