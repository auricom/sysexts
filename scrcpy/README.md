# scrcpy

[scrcpy](https://github.com/Genymobile/scrcpy), packaged from the [`zeno/scrcpy`](https://copr.fedorainfracloud.org/coprs/zeno/scrcpy/) COPR (scrcpy is not in Fedora). `android-tools` (`adb`, `fastboot`) comes along as a dependency.

- `dnf` only downloads what base-atomic lacks. Some derived images (Zirconium) drop `libavdevice-free`, so the justfile lists it and its library closure explicitly. Because of that, the sysext also ships the matching `ffmpeg-free` libraries, which take the place of the host's copies while it is merged.
- Fedora's `ffmpeg-free` decodes H.264 through `libopenh264`. The host needs the real `openh264` (from the `fedora-cisco-openh264` repo), not the `noopenh264` stub. The sysext does not ship it.
- USB access to the device comes from systemd's `70-uaccess.rules`: no extra udev rules needed. Enable USB debugging on the phone.

## Status

Download stage built for Fedora 45 x86_64 (scrcpy 5.0.1). The extracted `scrcpy --version` and `adb version` run on a Zirconium 45 host with every library resolved.

Not tested: building the `.raw` locally, merging the sysext, mirroring a device, and aarch64.
