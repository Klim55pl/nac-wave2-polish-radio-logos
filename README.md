# Polskie logotypy stacji radiowych dla PSA NAC Wave 2

Pakiet polskich logotypów radiowych (FM + DAB+) dla systemu multimedialnego **NAC Wave 2**
w autach PSA/Stellantis (Peugeot / Citroën / DS / Opel). Logotypy wyświetlają się na ekranie
radia obok nazwy stacji, zamiast domyślnej, pustej ikony.

Testowane na: **Peugeot 308 II (T9), NAC Wave 2, firmware `21.08.90.52`**.

![podgląd](preview.png)

---

## Co zawiera ten pakiet

11 logotypów przygotowanych w wymaganym formacie (**256×256 px, PNG, 8-bit RGB / 24 bpp, bez przezroczystości**),
nazwanych kodem **PI** (FM, kod RDS) lub **SId** (DAB+) — 4 znaki hex, WIELKIMI literami.

| Plik (PI/SId) | Stacja | Pasmo |
|---|---|---|
| `POL/332C.png` | Meloradio | FM |
| `POL/30C8.png` | Radio GRA Toruń | FM (lokalne) |
| `POL/32BE.png` | TOK FM | FM |
| `POL/3371.png` | Eska2 Toruń | FM (lokalne) |
| `POL/3403.png` | Radio PiK | DAB+ |
| `POL/3666.png` | MC Radio | DAB+ |
| `POL/33B1.png` | Eska ROCK | FM |
| `POL/3A04.png` | Eska ROCK | DAB (mux Toruń) |
| `POL/3003.png` | Eska ROCK | FM (Warszawa) |
| `POL/32A4.png` | Polskie Radio Dzieciom | DAB+ |
| `POL/32A1.png` | Radio Kierowców | DAB+ |

Plus `PI_Code_List.PL-additions.csv` — tylko te 11 wpisów (kolumny `ID,CC,PI,Logo`), do dopisania
na końcu systemowego pliku `PI_Code_List.csv` (nadaj kolejne, wolne `ID`).

> **Kody PI są lokalne/regionalne.** Jedna stacja może mieć różne PI w różnych miastach, a logo pokaże się
> tylko dla PI nadawanego w Twojej okolicy. Jeśli coś się nie wyświetla, sprawdź faktyczny PI/SId swojej stacji
> (np. na radiopolska.pl) i nazwij plik tym kodem.

---

## Jak wgrać (skrót)

Do wgrania potrzebny jest **root po SSH** na NAC-u — zrób to przez projekt
[**ludwig-v/open-my-nac**](https://github.com/ludwig-v/open-my-nac) (exploit USB na ESP32-S3).

Logotypy trafiają do:

```
/media/datastore/radio/stationLogos/POL/<PI>.png
```

Partycja eMMC jest domyślnie **tylko do odczytu** — przed zapisem i po nim użyj fabrycznego skryptu:

```sh
/usr/bin/ovip-ssw-remount-eMMC.sh RORW   # odblokuj zapis
# ...skopiuj pliki POL/*.png, dopisz wiersze do PI_Code_List.csv...
/usr/bin/ovip-ssw-remount-eMMC.sh RWRO   # z powrotem RO
```

### Użycie razem z repo kevinbioj (zalecane, krok po kroku)

Ten pakiet jest celowo kompatybilny z automatycznym skryptem `apply.sh` z repo
**[kevinbioj/psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks)**
(katalog `radio-logos/`), który sam robi backup `stationLogos.orig.tgz`, remount eMMC i kopiowanie.
„Sklejenie" to **2 proste kroki** w jego sklonowanym katalogu `radio-logos/assets/stationLogos/`:

1. **Logotypy:** skopiuj cały katalog `POL/` z tego pakietu obok jego katalogu `FRA/`
   (czyli obok `radio-logos/assets/stationLogos/FRA/` ma powstać `radio-logos/assets/stationLogos/POL/`).
2. **Lista PI:** dopisz 11 wierszy z `PI_Code_List.PL-additions.csv` na końcu jego
   `radio-logos/assets/stationLogos/PI_Code_List.csv`. **Pomiń kolumnę `ID`** z moich wierszy i nadaj kolejne,
   wolne numery (jego plik kończy się na innym `ID` niż Twój) — reszta (`CC,PI,Logo`) zostaje.

Potem jego `apply.sh` / `push_and_apply.sh` wgra całość (FRA + POL) jednym ruchem.
Niczego z jego repo nie trzeba edytować poza dołożeniem plików i dopisaniem wierszy.

### Tylko polskie logotypy, bez francuskich

Repo kevinbioj zawiera 503 francuskie logotypy (ok. 15 MB). W Polsce są zbędne, a `apply.sh` wgrywa wszystko,
co leży w `assets/stationLogos/`. Dlatego **przed wgraniem** usuń katalog `FRA/` ze swojej kopii repo na komputerze.

Poniższe polecenia zastępują oba kroki z poprzedniej sekcji. Zacznij od świeżo sklonowanego repo kevinbioj
i uruchom je **na komputerze, nie na NAC-u** (macOS, Linux lub Git Bash):

```sh
git clone https://github.com/kevinbioj/psa-nac-wave2-system-tweaks.git
git clone https://github.com/Klim55pl/nac-wave2-polish-radio-logos.git

PL="$PWD/nac-wave2-polish-radio-logos"
cd psa-nac-wave2-system-tweaks/radio-logos/assets/stationLogos

rm -r FRA            # bez francuskich logotypów
cp -R "$PL/POL" .    # polskie logotypy

# lista PI: fabryczne wiersze (ID do 717) + 11 polskich (ID 718-728)
{ awk -F, 'NR == 1 || $1 <= 717' PI_Code_List.csv; tail -n +2 "$PL/PI_Code_List.PL-additions.csv"; } \
  | awk '{ sub(/\r$/, ""); printf "%s\r\n", $0 }' > lista.tmp && mv lista.tmp PI_Code_List.csv
```

Sprawdź wynik: `ls` ma pokazać tylko `PI_Code_List.csv` i `POL`, a `tail -n 1 PI_Code_List.csv` wiersz o ID `728`.
Potem wgraj całość jak zwykle, przez `push_and_apply.sh`.

- **Fabryczne logotypy zostają**, także francuskie. Skrypt tylko dodaje i nadpisuje pliki, niczego nie usuwa.
- **Masz już wgrane francuskie z tego moda?** Samo ponowne wgranie ich nie skasuje. Uruchom najpierw jego `revert.sh`
  (przywraca fabryczny stan i usuwa też inne dodane logotypy), zrób power-cycle zapłonem i wgraj wersję polską.
- **Jeździsz do Francji?** Wtedy zostaw `FRA/` i użyj sposobu z poprzedniej sekcji.

> ⚠️ **Nigdy nie restartuj NAC-a komendą `reboot`** (ryzyko boot-loopa) — tylko normalny power-cycle zapłonem.
> Nie ruszaj bootloadera/kernela. Minimalizuj zapisy (NAND się starzeje).

---

## Źródła i licencje

Ten pakiet powstał w ekosystemie open-source'owych modów NAC. Pełna ścieżka źródeł:

| Element | Źródło | Licencja |
|---|---|---|
| Metoda modów Wave 2, format logo, układ plików, skrypt `apply.sh` | [kevinbioj/psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks) | **brak licencji** → wszelkie prawa zastrzeżone (dlatego tu tylko linkujemy, nie kopiujemy jego plików) |
| Root / SSH na NAC (ESP32-S3) | [ludwig-v/open-my-nac](https://github.com/ludwig-v/open-my-nac) | **GPL-2.0-only** |
| Pierwszy exploit usb-serial overflow (podstawa open-my-nac) | [jcmfernandes/psa-nac-usbserial-overflow](https://github.com/jcmfernandes/psa-nac-usbserial-overflow) | wg repozytorium autora |
| Kody PI/SId stacji oraz materiał graficzny logotypów | [radiopolska.pl](https://radiopolska.pl) | dane/grafiki wg warunków serwisu i nadawców |

**Ten pakiet nie zawiera ani nie redystrybuuje żadnych plików z repozytorium kevinbioj** (które nie ma licencji).
Zawiera wyłącznie logotypy przygotowane samodzielnie oraz 11 własnych wierszy listy PI.

### Znaki towarowe

Wszystkie logotypy i nazwy stacji są **znakami towarowymi / własnością odpowiednich nadawców**
(m.in. Grupa RMF, Eurozet, Grupa Eska/Grupa Radiowa Agory, Polskie Radio, Polskie Radio Regionalne i inni).
Udostępniono je **wyłącznie w celu interoperacyjności** — aby prawidłowo wyświetlić markę nadawanej stacji
na ekranie własnego radia. **Brak afiliacji, sponsoringu czy aprobaty** ze strony nadawców.
Każdy właściciel znaku może poprosić o usunięcie jego logo — wtedy zostanie usunięte.

### Licencja tej pracy

- **Tekst README i dane (lista PI)** — [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (domena publiczna), w zakresie, w jakim podlegają prawu autorskiemu.
- **Pliki graficzne (logotypy)** — pozostają własnością odpowiednich nadawców (patrz [`NOTICE`](NOTICE)). Nie są obejmowane CC0.

---

## Zastrzeżenie (disclaimer)

Modyfikacje systemu NAC robisz **na własną odpowiedzialność**. Autor nie odpowiada za uszkodzenie sprzętu,
utratę gwarancji ani inne skutki. To projekt hobbystyczny, niezwiązany z PSA/Stellantis ani żadnym nadawcą.

---

> Całość — root NAC-a, wgranie modów w aucie, przygotowanie logotypów (256×256 RGB) i tego pakietu —
> zrobiona **przy współpracy z Claude (Anthropic)**.

---

<details>
<summary>English summary</summary>

Polish radio station logos (FM + DAB+) for the **PSA/Stellantis NAC Wave 2** head unit, tested on a
Peugeot 308 II (T9), firmware `21.08.90.52`. 11 logos in the required format (256×256, 8-bit RGB PNG, no alpha),
named by **PI code** (FM) or **SId** (DAB+). Copy `POL/*.png` to
`/media/datastore/radio/stationLogos/POL/` and append the rows from `PI_Code_List.PL-additions.csv`
to the system `PI_Code_List.csv`. To skip kevinbioj's 503 French logos, delete `assets/stationLogos/FRA/` in your
local clone before running `push_and_apply.sh` (commands in the Polish section above). Requires root SSH via [open-my-nac](https://github.com/ludwig-v/open-my-nac);
apply flow/tooling from [kevinbioj/psa-nac-wave2-system-tweaks](https://github.com/kevinbioj/psa-nac-wave2-system-tweaks)
(no license — linked, not redistributed). All logos are trademarks of their broadcasters, provided for
interoperability only; README/data are CC0. See [`NOTICE`](NOTICE).
</details>
