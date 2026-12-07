# Brza pretraga

Brza pretraga datoteka za Windows, u stilu Spotlighta.

## Preuzimanje

**[⬇ Preuzmi BrzaPretraga.exe](../../releases/latest/download/BrzaPretraga.exe)**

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

## Antivirus

Program prolazi kroz sve datoteke, upisuje se u autostart i koristi globalni prečac tipkovnice, a exe nije potpisan. Zbog toga ga neki korporativni antivirusi (npr. Trend Micro Apex One) mogu označiti kao sumnjiv. Ako se to dogodi, zatraži od IT-a iznimku za datoteku.
