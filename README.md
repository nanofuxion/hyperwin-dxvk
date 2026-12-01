# hyperwin-dxvk

**Experimental.** These Android builds and the HyperWin patches on top of them are a work in
progress. The speed patch is compile-tested only. The Mali shader workaround is not proven as
the cause of the crashes it targets. Expect breakage, and do not treat a zip from this repo as
a finished graphics stack.

Android arm64 HwD3D DXVK build harness for **HyperWin** (ABI 1). It clones an upstream DXVK
(2.1+) or DXVK-Sarek tag, applies the patches below, cross-compiles for `arm64-v8a`, and writes
a zip HyperWin can import.

## Requirements

- Android NDK (r27+ recommended; set `ANDROID_NDK` or `ANDROID_HOME`)
- `git`, `meson`, `ninja`, `zip`, `python3`

## Building

### Upstream DXVK 2.1+

```bash
./build.sh upstream v3.1.1
./build.sh upstream v3.2
./build.sh upstream v2.7.1
./build.sh upstream v2.4.1 https://github.com/doitsujin/dxvk.git
```

### DXVK-Sarek

```bash
./build.sh sarek v1.14.1
./build.sh sarek v1.14.1 https://github.com/pythonlover02/DXVK-Sarek.git
```

Output lands in `out/`. `work/` holds the clone and the build. Both directories are gitignored.

`meta.json` is ABI 1 (`"abi": 1`). The `.so` files are stripped and linked with a 16 KB max page size.

Skip the speed patch with `DXVK_NO_SPEED=1 ./build.sh ...`. The other patches always apply. If
one does not fit the tag, the script stops with `PATCH FAILED` and does not produce a zip.

## Patches

Upstream (`./build.sh upstream <tag>`), in order:

1. `patches/dxvk-android-<tag>.patch` when that file exists, otherwise `patches/dxvk-android.patch`.
   v3.2 uses `patches/dxvk-android-v3.2.patch`. v2.7.1 and v3.1.1 use `patches/dxvk-android.patch`.
   This is the Android WSI port and the HwD3D exports `hwd3d_abi_version` and `hwd3d_set_program`.
2. `patches/dxvk-hyperwin-exports.patch`. `hwd3d11_blit_swap_rb` is required. HyperWin calls it
   with no null check. `hwd3d9_get_vk_handles` and `hwd3d9_blit_to_vkimage` are the D3D9 zero-copy
   scanout path.
3. `patches/dxvk-mali-compat.patch`. On Arm GPUs this turns off 16-bit arithmetic and float-control
   execution modes that have crashed Arm's shader compiler on some DXVK 3.x shaders. That those
   two groups are the real cause is not proven. `setprop debug.hwd3d.arm16 1` and
   `debug.hwd3d.armfloatctl 1` put DXVK's choice back for a comparison.
4. `patches/dxvk-wait-fix.patch`. `DxvkSubmissionQueue::synchronizeUntil` re-checks its condition
   every 1 ms so a D3D9 readback does not sleep with the resource already idle.
5. `patches/dxvk-speed.patch`, unless `DXVK_NO_SPEED=1`. On tile-based GPUs, render targets and
   depth buffers declare the fragment shader as their only stage, and the write-after-read part of
   the end-of-pass barrier is deferred until a compute dispatch or a pipeline that can write memory.
   `setprop debug.hwd3d.narrow 0` turns that off without a rebuild. Written against 3.1.1 and applied
   unchanged to 3.2. Compile-tested only. No game has been measured with it.

Sarek (`./build.sh sarek <tag>`): copy `overlays/sarek/`, then `patches/sarek-android.patch`, then
`patches/sarek-speed.patch` (unless `DXVK_NO_SPEED=1`), then `patches/sarek-cached-readback.patch`.
The Sarek speed patch is the D3D9 clip-plane specialization constant (SpecId 1236), the narrowed
end-of-pass dependency, and the `debug.hwd3d.dxvkstats` counters. Sarek is DXVK 1.10-era code. Do
not copy hunks between the Sarek and upstream speed patches.

## When a patch does not apply

1. Delete `work/src-<tag>/.hyperwin-patched`, or delete the clone, and rerun so the tree is clean.
2. `git -C work/src-<tag> apply --reject <patch>` and read each `.rej`. Most failures are context drift.
3. For the speed patch, re-check its safety assumptions in the new version before forcing old hunks in.
   A wrong barrier shows up as flicker or stale frames.
4. Keep exported C names and signatures. HyperWin looks them up with `dlsym`. Add each export to the
   matching `src/<api>/<api>.sym`.
5. Regenerate each patch against a clean clone that already has the earlier patches applied, so the
   chain stays ordered.
6. If one Android patch cannot serve two tags, add `patches/dxvk-android-<tag>.patch`. `build.sh`
   picks that file when it exists.

DXVK 3.2 added XCB and Wayland WSI options that default to on. `build.sh` turns `native_xcb` and
`native_wayland` off when the source declares them. A later native WSI needs the same treatment.

## Installing in HyperWin

Import the zip in HyperWin (**Settings → Graphics → DXVK → Import**), or push it to a debug build:

```bash
./install-to-phone.sh out/dxvk-sarek-v1.14.1.zip
```

## License

The build scripts and HyperWin patches in this repository are under the [zlib license](LICENSE),
the same license as upstream DXVK. A build clones DXVK or DXVK-Sarek, which keep their own
licenses. The MinGW DirectX headers under `overlays/sarek/` keep the notices in
`overlays/sarek/include/native/directx/COPYING.MinGW-w64.txt`.
