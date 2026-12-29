# FFmpegBuild for Lorca

This is upstream's [4.4.0](https://github.com/superuser404notfound/FFmpegBuild/tree/4.4.0) with these changes, for
macOS only:

- **H.266 / VVC** plays: FFmpeg's own `vvc` decoder and parser are switched on.
- **Intel Macs decode with assembly.** Upstream builds every x86_64 slice in plain C, which is fine for simulators.
  On a Core i7-9750H, plain C takes 1.4 times the cycles for 1080p VVC, 2.2 times for MPEG-2 and 2.8 times for VP9.

The sources and patches are the same as upstream's. `./build.sh macos` rebuilds the changed libraries, and needs only
Xcode and `nasm`:

| Framework | Slices | Built |
|---|---|---|
| AetherLibavcodec, AetherLibavformat, AetherLibavutil, AetherLibswresample, AetherLibswscale | macOS only | Here |
| AetherLibavfilter, AetherLibdav1d, AetherLibzimg, AetherLibzvbi | All | By upstream, unchanged |

`BUILD-INFO.txt` is upstream's, so it describes only the second row. The first row was built on macOS 26.7.3 (x86_64)
with Xcode 26.6 (17F113) and nasm 3.02.

FFmpeg stays under the LGPL: nothing here switches on its GPL or non-free parts.
