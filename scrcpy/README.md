# scrcpy

[scrcpy](https://github.com/Genymobile/scrcpy), packaged from the [`boobaa/scrcpy`](https://copr.fedorainfracloud.org/coprs/boobaa/scrcpy/) COPR (scrcpy is not in Fedora), with `android-tools` (`adb`, `fastboot`, …). The sysext is self-contained: it assumes no library on the host besides glibc.

- `dnf` downloads the full dependency closure (`dnf_alldeps`), not only what the base image lacks. `install-rpms` keeps only the ELF libraries the binaries need, plus the ones SDL3 `dlopen`s for Wayland, X11, PulseAudio and libdecor. They go to `/usr/lib/scrcpy/lib`, so the sysext never shadows a host library and the host never feeds scrcpy a mismatched one.
- Every ELF from the two packages moves to `/usr/lib/scrcpy/bin`. `/usr/bin/<tool>` is a symlink to `/usr/lib/scrcpy/run`, which sets `LD_LIBRARY_PATH` and runs the real binary.
- ffmpeg comes from RPM Fusion's `ffmpeg-libs`: Fedora's `ffmpeg-free` only decodes H.264 through `openh264`, which can not be bundled. This means the published image redistributes RPM Fusion's ffmpeg.
- Not bundled: glibc, and GPU drivers (`libEGL`/`libGL` and their vendor libraries come from the host when present; SDL falls back to software rendering otherwise).
- Audio defaults to `SDL_AUDIO_DRIVER=pulseaudio` (works with `pipewire-pulse`): the bundled `libpipewire` would need its plugins at host paths.
- USB access to the device comes from systemd's `70-uaccess.rules`. Enable USB debugging on the phone.
- The bundled libraries are frozen at build time and only affect scrcpy and adb. CI republishes when the scrcpy version changes; run the workflow with `force` to refresh them sooner.
- License texts of the bundled packages are in `/usr/lib/scrcpy/licenses`.

## Status

Built for Fedora 45 x86_64 (scrcpy 5.0.1) up to `validate`: 380 libraries, 277 MiB uncompressed, ~165 MiB compressed. In a `fedora-minimal:45` container (no SDL, ffmpeg, Wayland, Pulse or libusb), every bundled library resolves inside the bundle, `adb` and `fastboot` run, and `scrcpy` starts the adb server. On a Wayland host, the bundled SDL3 opens a window on Wayland and X11, PulseAudio initializes, and `libavcodec` has native H.264, HEVC and AV1 decoders.

Not tested: the SELinux relabel and EROFS steps, merging the sysext, mirroring a device, and aarch64.
