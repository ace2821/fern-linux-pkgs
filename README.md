# Pakiety Fern Linux

Ta gałąź zawiera przepisy i źródła do budowania pakietów. Pliki dla pacmana
oraz indeksy znajdują się na gałęzi `gh-pages`.

- `trinit` zawiera PID 1, menedżer usług, trictl i parser.
- `fe-installer` instaluje system z obrazu live.
- `fern-setup` zakłada konto podczas pierwszego uruchomienia.
- `fern-settings` służy do zmiany ustawień pulpitu.
- `fern-panel` należy do testowej sesji BlinkWC.
- `fern-snap` zawiera narzędzia do obsługi migawek Btrfs i fpkg.
- [Triboot](README-triboot.md) jest dostępny na x86_64.

Do przebudowania wybranego pakietu użyj `makepkg -s` w jego katalogu
na maszynie budującej z Arch Linux. Przykład dla Trinita

```sh
cd trinit
makepkg -s
```

[Profile ISO](https://github.com/ace2821/fern-linux/tree/master/iso)
wskazują serwery dla poszczególnych architektur. Pakiety Fern są testowe
i nie mają jeszcze podpisów. Ustawienie zaufania w profilu dotyczy tylko
sekcji `[fern]`. Nie wyłączaj sprawdzania podpisów pakietów Arch Linux.
