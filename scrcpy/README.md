# scrcpy

[scrcpy](https://github.com/Genymobile/scrcpy), packaged from the [`zeno/scrcpy`](https://copr.fedorainfracloud.org/coprs/zeno/scrcpy/) COPR (scrcpy is not in Fedora). `android-tools` (`adb`, `fastboot`) comes along as a dependency.

- `dnf` only downloads what base-atomic lacks. Some derived images (Zirconium) drop `libavdevice-free`, so the justfile lists it and its library closure explicitly. `libavdevice-free` pins the exact `ffmpeg-free` release, which makes `dnf` pull the rest of the stack too: `download-manual` drops those RPMs so scrcpy uses the host's `libavcodec` and the sysext never shadows it. `libavdevice` only has to match the host's ffmpeg major version (`.so.63`).
- The packages the sysext does ship (`android-tools`, `protobuf-cpp`, `libavdevice-free`, the 1394/caca/klvanc/glut libraries) are frozen at build time. CI only republishes when the scrcpy version changes. Run the workflow manually with `force` to pick up their updates sooner. `protobuf-cpp` does shadow the host's copy when the host has it (base-atomic does not).
- Fedora's `ffmpeg-free` decodes H.264 through `libopenh264`. The host needs the real `openh264` (from the `fedora-cisco-openh264` repo), not the `noopenh264` stub. The sysext does not ship it.
- USB access to the device comes from systemd's `70-uaccess.rules`: no extra udev rules needed. Enable USB debugging on the phone.

## Status

Download stage built for Fedora 45 x86_64 (scrcpy 5.0.1). The extracted `scrcpy --version` and `adb version` run on a Zirconium 45 host with every library resolved.

Not tested: building the `.raw` locally, merging the sysext, mirroring a device, and aarch64.
