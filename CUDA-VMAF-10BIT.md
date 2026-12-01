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
