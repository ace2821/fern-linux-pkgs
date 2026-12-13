# triboot — bootloader Fern Linux (fork systemd-boot)

`triboot` is a fork of **systemd-boot** (from the `systemd/systemd`
repository, branch `triboot` of `ace2821/triboot`) used as the UEFI
bootloader of **Fern Linux**.

It is *not* a rewrite. The boot-menu / BLS-entry mechanics, the
`loader.conf` format and the `entries/*.conf` format are intentionally
kept fully compatible with upstream systemd-boot, so existing
systemd-boot-style entries work unchanged. The Fern-specific part is:

* the init system booted by default — entries pass
  `init=/usr/bin/trinit` (Fern's PID 1, see `ace2821/fern-linux-pkgs`),
* user-visible branding: the splash/status/version strings, the
  `LoaderInfo` EFI variable and log prefixes say `triboot` instead of
  `systemd-boot`, and the SBAT metadata identifies the binary as
  `triboot` (`-Dsbat-distro=triboot`, see `build-triboot.sh`).

Intentionally **unchanged** (functional identifiers, changing them could
break detection/interop): the `#### LoaderInfo: systemd-boot … ####`
magic string and the stub `.osrel` `ID=systemd-boot`, the random-seed
hash label, and all `loader.conf` / entry parsing code.

## Building

Requires a meson/ninja toolchain plus systemd's build dependencies
(notably `gperf`, Python 3 with `jinja2` and `pyelftools`, and a
C compiler able to build the x86_64 EFI target). On Arch:
`pacman -S meson ninja gperf python-jinja2 python-pyelftools`
(package names may vary by distribution).

```sh
./build-triboot.sh          # writes ./tribootx64.efi next to the script
# or, manually:
meson setup build-triboot --prefix=/usr --buildtype=release \
    -Defi=true -Dbootloader=enabled -Defi-secondary-arch=disabled \
    -Dukify=disabled -Dtests=false -Dman=disabled -Dhtml=disabled \
    -Dtranslations=false -Dbpf-framework=disabled -Danalyze=false \
    -Dsbat-distro=triboot -Dsbat-distro-pkgname=triboot \
    -Dsbat-distro-summary='triboot (Fern Linux)' \
    -Dsbat-distro-url='https://github.com/ace2821/triboot'
ninja -C build-triboot src/boot/systemd-bootx64.efi
cp build-triboot/src/boot/systemd-bootx64.efi tribootx64.efi
```

Only the EFI bootloader binary is built; `bootctl` is not needed for
Fern (installation is a plain file copy onto the ESP, below).
The meson options above are the *minimal* set used for Fern: EFI on,
secondary (ia32) arch off, ukify/tests/man/translations/BPF-framework/
analyze off — everything else stays at upstream defaults (most
features auto-disable when their libraries are absent).

## Installing on the ESP

Copy the binary and the configuration onto the EFI System Partition:

```
ESP/
└── EFI/
    └── fern/
        ├── tribootx64.efi
        ├── loader/
        │   └── loader.conf
        └── entries/
            └── fern.conf
```

`EFI/fern/loader/loader.conf`:

```
default fern.conf
timeout 3
console-mode max
```

`EFI/fern/entries/fern.conf`:

```
title Fern Linux (trinit)
linux  /vmlinuz-linux
initrd /initramfs-linux.img
options root=UUID=<UUID-of-root-partition> rw init=/usr/bin/trinit
```

Adjust `linux`/`initrd` paths and `root=` to your layout. Then either
point a firmware boot entry at `\EFI\fern\tribootx64.efi`
(`efibootmgr -c -d /dev/<esp> -p 1 -L Fern -l '\EFI\fern\tribootx64.efi'`)
or copy/symlink it as the removable-media fallback
`\EFI\BOOT\BOOTX64.EFI` if your firmware prefers that.

## Packaging

The pacman package `triboot` in the Fern repository
(`ace2821/fern-linux-pkgs`, repo `[fern]`) installs the prebuilt
binary as `/usr/share/triboot/tribootx64.efi`; copy it to the ESP as
shown above. Sources of the package (PKGBUILD) live on the `main`
branch of `ace2821/fern-linux-pkgs` under `triboot/`.

Upstream project: https://github.com/systemd/systemd
This fork: https://github.com/ace2821/triboot (branch `triboot`)
