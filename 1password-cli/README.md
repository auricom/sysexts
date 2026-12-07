# 1password-cli

[1Password CLI](https://developer.1password.com/docs/cli/) (`op`), repacked from the official RPM. The RPM signature is verified against 1Password's key during the build.

- `op` must be setgid `onepassword-cli` (GID 1502) to unlock through the desktop app (the `1password-gui` sysext). The RPM scriptlet that does this never runs for a sysext, so the build sets the group and mode in the image and `usr/lib/sysusers.d/1password-cli.conf` creates the group with the same fixed GID on the host.
