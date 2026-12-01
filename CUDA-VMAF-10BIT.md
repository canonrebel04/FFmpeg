# Native 10-bit 4:2:0 CUDA VMAF

This branch accepts `yuv420p10le` CUDA frames in `libvmaf_cuda`. Use
`scale_cuda=format=yuv420p10le` on both inputs; NVDEC's `p010le` surfaces
are not directly accepted. Keep the reference and distorted frames aligned.

## Required libvmaf fix

Build against Netflix/vmaf with commit
[`4991d2b5aeb26391fbb85b63e3e86e7ad7a94b6e`](https://github.com/Netflix/vmaf/commit/4991d2b5aeb26391fbb85b63e3e86e7ad7a94b6e)
or backport that commit to the installed libvmaf revision. Older CUDA builds
can read the wrong rows or out of bounds in the high-bit-depth motion kernel:
the source stride is in bytes, not `uint16_t` elements. This is independent
of FFmpeg's format allowlist. Do not deploy the allowlist change by itself.

Leave `n_threads` unset for `libvmaf_cuda` with libvmaf revision `6375a4b`
plus the backport. Explicit `n_threads=4` failed in `vmaf_read_pictures` in
local testing; the CPU comparison used `n_threads=4`.

## Validation

RTX 3060, FFmpeg n8.1.1 with this branch's format change, libvmaf `6375a4b`
plus the motion-stride fix, model `vmaf_v0.6.1`, 120 frames per test from
one 10-bit HEVC clip. Both paths used `settb=AVTB`, `setpts=PTS-STARTPTS`,
`shortest=1`, and `ts_sync_mode=nearest`.

- CPU 89.112131; CUDA 89.112091; max per-frame difference 0.000819.
- CPU 94.348347; CUDA 94.348341; max per-frame difference 0.000057.

These cases validate the stride fix, not VFR behavior or production FileFlows
integration.

## Matched v3.2.1 build

Netflix/vmaf `v3.2.1` (`f85a853692a8c730d0270cd733c8bb30b5b93b7c`)
includes the stride fix, batch threading, and picture pooling. Build libvmaf
with Meson `-Denable_cuda=true`, and rebuild FFmpeg against that build's own
headers and library (`--enable-libvmaf --enable-ffnvcodec --enable-cuda-llvm`).
Do not swap the shared library under an existing FFmpeg binary.

Matched build comparison, same 120-frame fixture and `vmaf_v0.6.1`:

| Path | Prior backport | v3.2.1 | Wall time old → new | Peak host RSS old → new |
| --- | ---: | ---: | ---: | ---: |
| CUDA | 94.348341 | 94.348341 | 2.780 → 2.837 s | 1,002,892 → 1,002,548 KiB |
| CPU (4 threads) | 94.348347 | 94.348331 | 15.763 → 17.733 s | 2,959,720 → 3,491,584 KiB |

Single-run measurements, not a throughput benchmark. No CUDA speedup or
host-memory reduction established. Keep the existing FileFlows CPU fallback
and explicit scoring model; this build was validated as a standalone scorer.
