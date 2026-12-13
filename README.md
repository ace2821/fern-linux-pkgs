# Fern Linux — repozytorium pakietów (pacman)

Repozytorium pacmanowe dystrybucji Fern Linux. Obecnie zawiera pakiety **`trinit`** (własny init: PID 1 + menedżer usług)
oraz **`triboot`** (UEFI bootloader, fork systemd-boot; patrz
`README-triboot.md`).

## Użycie

W `/etc/pacman.conf` dopisz przed `[core]` ekrany repo:

```ini
[fern]
SigLevel = Optional TrustAll
Server = https://ace2821.github.io/fern-linux-pkgs
```

i zainstaluj np.: `sudo pacman -Sy trinit triboot`

Uwaga: `TrustAll` jest tymczasowe (v0.1). Podpisywanie pakietów
kluczem GPG repo jest planowane; do tego czasu repo jest niepodpisane.

## Publikowanie nowej wersji trinita

Z checkoutu FernLinux: `./scripts/publish-pkgs.sh` — buduje pakiet
z `trinit/`, wrzuca źródła na gałąź `main`, a pakiet i bazę repo
(`fern.db.tar.gz`) na gałąź `gh-pages` (GitHub Pages).
