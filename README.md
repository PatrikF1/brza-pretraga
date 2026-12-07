# Brza pretraga

Brza pretraga datoteka za Windows, u stilu Spotlighta.

## Preuzimanje

- **Windows:** [⬇ BrzaPretraga.exe](../../releases/latest/download/BrzaPretraga.exe)
- **Linux:** [⬇ BrzaPretraga-linux-x86_64](../../releases/latest/download/BrzaPretraga-linux-x86_64) (upute su [niže](#linux))

### Windows

Exe se ne instalira i ne treba administratorska prava. Potreban je .NET Framework 4.8, koji Windows 10 i 11 već imaju.

1. Spremi `BrzaPretraga.exe` u mapu gdje će trajno stajati, npr. `Documents\BrzaPretraga`.
2. Pokreni ga. Ako Windows javi „Windows je zaštitio vaše računalo”, klikni **Više informacija → Svejedno pokreni**.
3. Kraj sata se pojavi ikona. Prvo indeksiranje diskova traje nekoliko minuta, a pretraga radi i za to vrijeme.

## Korištenje

| Tipka | Radnja |
|---|---|
| `Ctrl+Space` | otvori / zatvori pretragu (ako je zauzet, `Alt+Space`) |
| `Enter` | otvori datoteku |
| `Shift+Enter` | otvori s… (odaberi program) |
| `Ctrl+Enter` | prikaži u mapi |
| `→` ili desni klik | izbornik: Notepad, VS Code, kopiraj datoteku ili putanju, svojstva |
| `Ctrl+Shift+C` | kopiraj putanju |
| `Ctrl+Shift+D` | kopiraj datoteku (zalijepi s `Ctrl+V`) |
| `Tab` / `Ctrl+1..6` | kategorije: Sve, Dokumenti, SQL i kod, Slike, Programi, Mape |
| `F3` | pregled sadržaja |
| `Esc` | obriši upit / zatvori |

Mišem rezultat možeš povući u drugi program (drag & drop). Prozor se razvlači za rub, a pomiče povlačenjem za povećalo.

## Upit

| Primjer | Značenje |
|---|---|
| `izvjestaj 2026` | sve riječi moraju biti u nazivu, bilo kojim redom |
| `mojdokument` | ne moraš znati gdje su `_` `-` `.` |
| `sifra` | ne moraš pisati č ć š ž đ |
| `%dok%` `*.sql` | zamjenski znakovi kao u SQL-u: `%` ili `*` je bilo što, `?` je jedan znak |
| `-backup` | izbaci rezultate koji sadrže tu riječ |
| `d:\projekti plan` | traži samo unutar te putanje |

Prazan upit prikazuje nedavno otvarane i izmijenjene datoteke.

## Postavke

- Kvačica **Pokreni s Windowsima** (gore desno ili desni klik na ikonu kraj sata) uključuje i isključuje automatsko pokretanje.
- Desni klik na ikonu → **Osvježi indeks** ponovno skenira diskove.
- Indeksiraju se lokalni i mapirani mrežni diskovi. Lokalni se prate uživo, a mrežni se osvježavaju svakih 12 sati.
- Podaci (indeks, povijest, veličina prozora) spremaju se u `%LOCALAPPDATA%\BrzaPretraga`.

## Uklanjanje

1. Odznači **Pokreni s Windowsima**.
2. Desni klik na ikonu kraj sata → **Izlaz**.
3. Obriši exe i mapu `%LOCALAPPDATA%\BrzaPretraga`.

## Linux

Treba 64-bitni (x86_64) Linux s glibc 2.35 ili novijim: **Ubuntu 22.04+**, Debian 12+, Fedora 36+, Linux Mint 21+, RHEL/Rocky 10.

Ako se na X11 pojavi greška o „xcb” dodatku, instaliraj: `sudo apt install libxkbcommon-x11-0 libxcb-icccm4 libxcb-keysyms1 libxcb-render-util0 libxcb-image0`

```bash
mkdir -p ~/.local/bin
mv ~/Downloads/BrzaPretraga-linux-x86_64 ~/.local/bin/
chmod +x ~/.local/bin/BrzaPretraga-linux-x86_64
~/.local/bin/BrzaPretraga-linux-x86_64
```

- Pri prvom pokretanju program se doda u automatsko pokretanje pri prijavi. To se mijenja kvačicom **Pokreni pri prijavi**.
- **Prečac Ctrl+Space** se na GNOME-u (Ubuntu) postavi sam. Na KDE-u, XFCE-u i ostalima jednom ga veži u *Postavke → Tipkovnica → Prečaci* na naredbu:
  `~/.local/bin/BrzaPretraga-linux-x86_64 --prikazi`
- Ista naredba prikazuje i skriva prozor, pa radi i bez prečaca.
- Indeksiraju se lokalni diskovi i mrežni mountovi (NFS, SMB/CIFS, SSHFS). Kućni direktorij se prati uživo.
- Izuzimanja i dodatne mape postavljaju se u `~/.config/BrzaPretraga/postavke.json` (`"izuzeto"`, `"dodatno"`).
- Podaci se spremaju u `~/.cache/BrzaPretraga`.
- Razlike od Windows verzije: **Otvori s…** prikazuje popis programa koji podržavaju tu vrstu datoteke, dodano je **Otvori terminal ovdje**, a **Svojstva** nema.

## Antivirus

Program prolazi kroz sve datoteke, upisuje se u autostart i koristi globalni prečac tipkovnice, a exe nije potpisan. Zbog toga ga neki korporativni antivirusi (npr. Trend Micro Apex One) mogu označiti kao sumnjiv. Ako se to dogodi, zatraži od IT-a iznimku za datoteku.
