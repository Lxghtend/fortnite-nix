# Fortnite on NixOS — restore notes

This is the companion backup for the [Fortnite NixOS configuration](https://github.com/Lxghtend/nixos/tree/371ab24). It does not contain the game, launcher, EAC binary, logs, profiles, or private firmware keys.

## Boot artifacts

Build from the NixOS checkout:

```sh
nix build --no-write-lock-file 'path:/etc/nixos#nixosConfigurations.nixos.config.system.build.fortnite' --out-link "$HOME/fortnite-boot"
```

Keep the output link as a GC root. On the mounted EFI partition, install the generated `fortnite.conf` into `loader/entries/`; put `systemd-bootx64.efi`, `system/kernel` as `bzImage.efi`, and `system/initrd` as `initrd` in `EFI/nixos-fortnite/`. Use the generated entry, not a copy containing an old Nix store path. Register the signed loader as a separate UEFI entry without changing the normal boot order. Check the current ESP and boot number rather than reusing a disk name or boot number from another installation.

`opensuse-ca.der` is the public openSUSE Secure Boot CA. Where needed, append it to firmware `db` without replacing existing keys. Select both the Fortnite EFI loader and `fortnite.conf` for the test boot, and verify Secure Boot is enabled with `bootctl status`.

## Launcher and EAC

Download Epic's AppImage from Epic. Copy `epic-games-launcher.desktop` into `~/.local/share/applications/` and adjust its AppImage path if the filename or user has changed. The shortcut uses Python for Proton and starts from the home directory.

The tested GE-Proton10-34 runtime needed `libgnutls.so.30` in Wine's library search path. With Epic closed, if the library is absent there:

```sh
nix build nixpkgs#gnutls --out-link "$HOME/fortnite-gnutls"
ln -sT -- "$HOME/fortnite-gnutls/lib/libgnutls.so.30" \
  "$HOME/.local/share/com.epicgames.eglv2/compat/runtime/GE-Proton10-34/files/lib/x86_64-linux-gnu/libgnutls.so.30"
```

Keep the output link; check the runtime directory again after a Proton update. Do not disable TLS verification.

Start a Polkit agent, create the installer directories with `sudo install -d -m 0755 /usr/local/bin /usr/lib/systemd/system/sockets.target.d`, and accept Epic's EAC install prompt. Use Epic's installer for `/usr/local/bin/easyanticheat_eos`. The `systemd/` directory backs up the installed service, socket, and socket target drop-in for reference. Verify the installed units and listening socket with `systemctl list-unit-files 'easyanticheat*'` and `systemctl is-active easyanticheat_eos.socket`.
