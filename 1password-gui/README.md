# 1password-gui

[1Password](https://1password.com/) desktop app and `op` CLI, repacked from the official x86_64 RPMs (no aarch64 build exists). The RPM signatures are verified against 1Password's key during the build.

- The version is `<app version>_op<CLI version>`, so a new release of either one triggers a rebuild.
- `op` must be setgid `onepassword-cli` (GID 1502) to unlock through the desktop app. The build sets it like the helpers below.

- 1Password ships in `/opt/1Password`, which a sysext can not provide, so the build moves it to `/usr/lib/1Password`.
- The browser helper `1Password-BrowserSupport` (and `1password-mcp`, when present) must be setgid `onepassword` (GID 1500) / `onepassword-mcp` (GID 1501), otherwise it aborts with "running without libc's security". The RPM scriptlets that do this never run for a sysext, so the build sets the group and mode in the image and `usr/lib/sysusers.d/1password-gui.conf` creates the groups with the same fixed GIDs on the host.
- `/etc/1password/custom_allowed_browsers` and the polkit policy are left to the host.
