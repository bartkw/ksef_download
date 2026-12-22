# Pobieranie faktur z KSeF 2.0

Skrypt w Pythonie pobierający faktury (sprzedażowe i zakupowe) z Krajowego
Systemu e-Faktur (KSeF 2.0) przy użyciu **certyfikatu KSeF** (podpis XAdES) lub —
do końca 2026 — **tokena KSeF**. Obsługuje wiele firm,
zapis XML lub PDF (oficjalna wizualizacja MF), podział na miesiące, rejestr CSV
i pracę przyrostową.

## Spis treści

- [Wymagania](#wymagania)
- [Instalacja](#instalacja)
- [Konfiguracja](#konfiguracja)
- [Uruchomienie](#uruchomienie)
- [Format zapisu (XML / PDF)](#format-zapisu-xml--pdf)
- [Tryby pobierania (single / export)](#tryby-pobierania-single--export)
- [Zestawienia i wygoda](#zestawienia-i-wygoda)
- [Automatyzacja (cron)](#automatyzacja-cron)
- [Log i weryfikacja integralności](#log-i-weryfikacja-integralności)
- [Jak to działa (KSeF 2.0)](#jak-to-działa-ksef-20)
- [Uwagi](#uwagi)

## Wymagania

- Python 3.10+
- Certyfikat KSeF typu **Uwierzytelnianie** (plik `.crt` + klucz prywatny `.key`)
  z Aplikacji Podatnika KSeF — albo, do końca 2026, token KSeF
- Dla `KSEF_FORMAT=pdf`: Node.js ≥ 20 + generator MF (patrz „Format zapisu")

## Instalacja

Skrypt działa tak samo na macOS, Linux i Windows. Różni się tylko sposób
instalacji zależności.

### macOS / Linux

Jednym poleceniem:

```bash
bash setup.sh
```

`setup.sh` wykonuje kolejno:

1. sprawdza `python3` (3.10+),
2. instaluje zależności Pythona (`requests`, `cryptography`, `pypdf`) — z
   fallbackami dla środowisk „externally-managed" (`--user` /
   `--break-system-packages`, a w ostateczności podpowiada `venv`),
3. wykrywa Node.js (Homebrew Apple Silicon `/opt/homebrew`, Intel `/usr/local`,
   `PATH`, nvm) — wymagany tylko dla `KSEF_FORMAT=pdf`,
4. klonuje generator PDF `CIRFMF/ksef-pdf-generator` (jeśli go brak)
   i uruchamia `npm install` **na tej maszynie**,
5. tworzy `.env` z `env.example.txt` (istniejącego nie nadpisuje),
6. robi self-check (moduł się ładuje, Node wykryty, generator gotowy).

Node dla trybu `pdf`: `brew install node` (macOS) lub menedżer pakietów / nvm
(Linux). Jeśli `node` jest poza `PATH`, wskaż go zmienną `KSEF_NODE=/ścieżka/do/node`.

### Windows

Najszybciej — skryptem PowerShell (odpowiednik `setup.sh`):

```powershell
powershell -ExecutionPolicy Bypass -File setup.ps1
```

`setup.ps1` robi to samo co `setup.sh`: sprawdza Pythona i Node, instaluje
zależności (`requests`, `cryptography`, `pypdf`), klonuje generator PDF
i uruchamia `npm install`, tworzy `.env` i wykonuje self-check. Node dla trybu
`pdf` zainstaluj wcześniej z <https://nodejs.org> (≥ 20).

**Ręcznie** (jeśli wolisz):

1. Zależności Pythona:
   ```
   pip install -r requirements.txt
   ```
2. Skopiuj konfigurację:
   ```
   copy env.example.txt .env
   ```
   (opcjonalnie wiele firm: `copy firmy.example.json firmy.json`)
3. **Tylko dla `KSEF_FORMAT=pdf`** — Node.js + generator MF:
   - zainstaluj Node.js ≥ 20 z <https://nodejs.org> (instalator dodaje `node` do `PATH`),
   - w katalogu projektu:
     ```
     git clone https://github.com/CIRFMF/ksef-pdf-generator vendor\ksef-pdf-generator
     cd vendor\ksef-pdf-generator
     npm install
     ```

> Zamiast `setup.ps1` możesz też uruchomić `bash setup.sh` w **WSL** lub **Git Bash**.

Po instalacji uzupełnij `.env` (i/lub `firmy.json`) i uruchom
`python ksef_pobierz.py`. Bez Node.js tryb `pdf` nie zadziała, ale `xml` owszem.

## Konfiguracja

Ustawienia dzielą się na **firmy** (certyfikaty + NIP-y) i **opcje wspólne** (`.env`).

### Firmy (`firmy.json`) — obsługa wielu firm

Skopiuj `firmy.example.json` do `firmy.json` i wpisz swoje firmy:

```json
{
  "firmy": [
    {
      "nazwa": "Moja Firma", "nip": "8792408754", "env": "prod",
      "certyfikat": "certyfikaty/moja-firma.crt",
      "klucz": "certyfikaty/moja-firma.key",
      "haslo_klucza": "env:KSEF_HASLO_MOJA_FIRMA"
    },
    { "nazwa": "Testowa (demo)", "nip": "1111111111", "token": "…", "env": "demo" }
  ]
}
```

#### Uwierzytelnienie certyfikatem

Tokeny KSeF tracą ważność z końcem 2026 — docelowo używaj certyfikatu KSeF
typu **Uwierzytelnianie** (Aplikacja Podatnika → Certyfikaty). Pola firmy:

- `certyfikat` – plik certyfikatu (`.crt`/`.cer`/`.pem`, PEM lub DER) albo
  jeden plik `.p12`/`.pfx` z certyfikatem i kluczem,
- `klucz` – klucz prywatny (`.key`/`.pem`), pomiń przy `.p12`,
- `haslo_klucza` – hasło do klucza; najlepiej `env:NAZWA_ZMIENNEJ` (hasło
  w zmiennej środowiskowej / `.env`, nie w `firmy.json`). Bez hasła skrypt
  zapyta o nie w terminalu (w cronie musi być podane),
- `typ_identyfikatora` – `certificateSubject` (domyślnie) albo
  `certificateFingerprint` (gdy uprawnienia nadano na odcisk certyfikatu).

Ścieżki względne liczone są od folderu skryptu — wygodnie trzymać pliki w
`certyfikaty/` (folder jest w `.gitignore`, podobnie jak `*.key`, `*.p12`,
`*.pfx`). Jeśli firma ma i certyfikat, i token, używany jest certyfikat.
Skrypt ostrzega, gdy certyfikat wygasa w ciągu 30 dni.

Przy uruchomieniu skrypt **zapyta, dla której firmy** pobrać faktury. Każda firma
ma własny folder wyników: `faktury/<nazwa firmy>/…`.

> Jeśli nie utworzysz `firmy.json`, skrypt użyje pojedynczej firmy z `.env`
> (`KSEF_NIP` + `KSEF_CERT`/`KSEF_KEY`/`KSEF_KEY_PASSWORD`, albo `KSEF_TOKEN`).

### Opcje wspólne (`.env`)

Skopiuj `env.example.txt` do `.env` i ustaw:

- `KSEF_DATE_TYPE` – typ daty filtrowania: `Issue` (wystawienia, domyślnie),
  `Invoicing` (przyjęcia w KSeF) lub `PermanentStorage` (trwałego zapisu),
- `KSEF_MODE` – tryb pobierania: `single` (domyślnie) lub `export`,
- `KSEF_FORMAT` – format zapisu: `xml` (domyślnie) lub `pdf`,
- `KSEF_PRINT` – druk nowych PDF: `ask` (domyślnie; pyta `[t/N]` po pobraniu), `yes`, `no`.
  macOS/Linux używa `lp`, Windows – czasownika „print” domyślnej aplikacji do PDF
  (np. Adobe Reader). `KSEF_PRINT_CMD` pozwala podać własne polecenie (np. SumatraPDF),
- `KSEF_DATE_FROM`, `KSEF_DATE_TO` – zakres dat dla uruchomień
  **nieinteraktywnych** (np. cron); interaktywnie skrypt pyta o daty.

> ⚠️ Nie commituj `firmy.json`, `.env` ani plików certyfikatów/kluczy. Wszystkie są w `.gitignore`.

## Uruchomienie

```bash
python ksef_pobierz.py
```

Skrypt zapyta o **firmę** i **zakres dat**, po czym pobierze faktury do folderu
danej firmy (w podziale na sprzedaż/zakup i podfoldery **rok-miesiąc**).

### Wybór firmy i zakresu dat

- **Firma** — menu z listą firm z `firmy.json`; opcja `0) Wszystkie firmy`
  przetwarza po kolei każdą firmę.
- **Zakres dat**:
  1. **Nowe z bieżącego miesiąca** (domyślne) — istniejące pomijane,
  2. **Od ostatniego pobrania** — od daty poprzedniego uruchomienia dla danej
     firmy (zapamiętanej w `.stan.json`), do dziś,
  3. **Ręcznie** — własny zakres `RRRR-MM-DD`.

Struktura wyników:

```
faktury/
└── Moja_Firma/                 # osobny folder na każdą firmę
    ├── sprzedaz/               # faktury wystawione przez tę firmę (subject1)
    │   ├── 2026-07/            # faktury z lipca 2026
    │   └── 2026-08/
    ├── zakup/                  # faktury wystawione na tę firmę (subject2)
    │   └── 2026-08/
    ├── rejestr_2026-08.csv     # zestawienie faktur miesiąca (dla księgowości)
    └── _do_druku/              # scalone PDF-y miesiąca (tylko KSEF_FORMAT=pdf)
        ├── sprzedaz_2026-08.pdf
        └── zakup_2026-08.pdf
```

Miesiąc ustalany jest według wybranego `KSEF_DATE_TYPE` (domyślnie data
wystawienia). Skrypt pomija faktury już zapisane na dysku (po numerze KSeF),
więc można go uruchamiać wielokrotnie – działa przyrostowo.

### Argumenty wiersza poleceń (opcjonalne)

```
python ksef_pobierz.py [-q|--quiet] [--firma X] [--od RRRR-MM-DD] [--do RRRR-MM-DD] [--od-ostatniego]
```

- `--quiet` — bez wypisywania na konsolę (nadal loguje do pliku); tryb nieinteraktywny,
- `--firma` — numer, nazwa lub `all` (pomija menu),
- `--od` / `--do` — zakres dat bez pytania,
- `--od-ostatniego` — pobierz od ostatniego pobrania.

## Format zapisu (XML / PDF)

Ustawiany przez `KSEF_FORMAT`:

- **`xml`** (domyślny) – zapisuje oryginalny plik XML faktury.
- **`pdf`** – generuje **PDF do druku identyczny z tym z Aplikacji Podatnika
  KSeF**. Faktura KSeF to dokument XML (API nie udostępnia PDF-ów), więc skrypt
  konwertuje ją **oficjalnym generatorem MF**
  [`CIRFMF/ksef-pdf-generator`](https://github.com/CIRFMF/ksef-pdf-generator)
  (ten sam, którego używają wystawcy) uruchamianym lokalnie przez Node.js.
  Skrypt liczy też link weryfikacyjny QR (`qr.ksef.mf.gov.pl`).

  Pliki zapisywane są jako `{numerKSeF}.pdf`. XML nie jest trzymany: nowe faktury
  konwertowane są w pamięci, a ewentualny istniejący `{numerKSeF}.xml` (np. z
  wcześniejszych uruchomień w trybie `xml`) jest usuwany po zapisaniu PDF.
  Jeśli konwersja pojedynczej faktury się nie powiedzie, skrypt to zgłasza
  i kontynuuje z pozostałymi.

### Generator PDF

Instalację generatora (Node.js ≥ 20 + `npm install`) opisuje sekcja
[Instalacja](#instalacja) — osobno dla macOS/Linux i Windows. Wsadowy konwerter
(`convert-cli.cjs`) skrypt sam dopisze do `vendor/ksef-pdf-generator/` przy
pierwszym uruchomieniu w trybie `pdf`.

> **Przy przenoszeniu między systemami (Windows ↔ macOS):** `node_modules` jest
> zależny od systemu — na nowej maszynie uruchom `npm install` ponownie
> (jest w `.gitignore`, więc i tak nie trafia do repo).

## Tryby pobierania (single / export)

Ustawiane przez `KSEF_MODE`:

- **`single`** (domyślny) – dla każdej faktury osobne `GET /invoices/ksef/{num}`.
  Prosty i wystarczający dla typowej firmy.
- **`export`** – asynchroniczny eksport **zaszyfrowanej paczki ZIP**
  (`POST /invoices/exports`). Zalecany do **masowego** pobierania dużych
  wolumenów. Skrypt:
  1. generuje klucz AES-256 + IV, szyfruje klucz kluczem publicznym MF
     (RSA-OAEP SHA-256, certyfikat `SymmetricKeyEncryption`),
  2. zleca eksport i odpytuje status aż do zakończenia (`200`),
  3. pobiera części paczki (bez tokenu – osobny storage), weryfikuje ich skróty
     SHA-256, odszyfrowuje (AES-256-CBC) i zapisuje faktury (XML lub PDF)
     do folderu firmy, tak samo jak tryb `single`.

  Uwaga: jedna paczka mieści do **10 000 faktur**; przy przekroczeniu limitu
  (`isTruncated`) skrypt to zgłasza – zawęź wtedy zakres dat.

## Zestawienia i wygoda

Po pobraniu skrypt dodatkowo:

- **Rejestr CSV** (`rejestr_RRRR-MM.csv` per firma/miesiąc) — numer KSeF, numer
  faktury, kontrahent, daty, netto/VAT/brutto, waluta. Format PL (średnik,
  przecinek dziesiętny, `utf-8-sig`) — otwiera się wprost w Excelu. Kolejne
  uruchomienia **dokładają** wpisy (scalanie po numerze KSeF).
- **Scalony PDF miesiąca** (`_do_druku/<typ>_RRRR-MM.pdf`) — wszystkie faktury
  danego miesiąca w jednym pliku, wygodne do druku jednym zleceniem
  (tylko przy `KSEF_FORMAT=pdf`; wymaga `pypdf`).
- **Podsumowanie kwot** na koniec — sumy netto/VAT/brutto osobno dla sprzedaży
  i zakupu.

## Automatyzacja (cron)

Do uruchomień bez pytań (np. w cronie) użyj argumentów lub zmiennych:

- `--firma` / `KSEF_FIRMA` – numer, nazwa firmy z `firmy.json` albo `all`,
- `--od`/`--do` / `KSEF_DATE_FROM`/`KSEF_DATE_TO` – zakres dat,
- `--od-ostatniego` / `KSEF_SINCE_LAST=1` – od ostatniego pobrania,
- `--quiet` – cicho, tylko log do pliku.

Przykład (wszystkie firmy, przyrostowo, cicho):

```bash
python3 ksef_pobierz.py --firma all --od-ostatniego --quiet
```

## Log i weryfikacja integralności

- **Log** — każdy przebieg jest dopisywany do `logs/ksef.log` (z datą i godziną),
  przydatne pod crona i do diagnostyki.
- **Weryfikacja integralności** — po pobraniu skrypt porównuje `invoiceHash`
  z metadanych z SHA-256 pobranego XML; przy niezgodności wypisuje ostrzeżenie
  (nie przerywa pracy).

## Jak to działa (KSeF 2.0)

1. `POST /auth/challenge` – pobranie wyzwania i znacznika czasu.
2. **Certyfikat:** dokument `AuthTokenRequest` (challenge + NIP) podpisany
   XAdES-BES (enveloped, RSA-SHA256 lub ECDSA-SHA256).
   **Token:** szyfrowanie `token|timestamp` kluczem publicznym MF (RSA-OAEP SHA-256).
3. `POST /auth/xades-signature` (certyfikat) albo `POST /auth/ksef-token` (token).
4. `GET /auth/{referenceNumber}` – oczekiwanie na sukces.
5. `POST /auth/token/redeem` – pobranie `accessToken` (Bearer).
6. `POST /invoices/query/metadata` – lista numerów KSeF (osobno sprzedaż/zakup).
7. `GET /invoices/ksef/{ksefNumber}` – pobranie XML każdej faktury.

W trybie `export` kroki 6–7 zastępuje: `POST /invoices/exports` (ze zaszyfrowanym
kluczem AES) → `GET /invoices/exports/{referenceNumber}` (poll statusu) →
pobranie i odszyfrowanie części paczki ZIP.

## Uwagi

Przepływ został przetestowany end-to-end na środowisku **demo** — potwierdzone:

- prefix ścieżki API: `/api/v2`,
- pola JSON w `camelCase` (`subjectType`, `subject1`/`subject2`, `ksefNumber`),
- `dateType` przyjmuje `Issue` / `Invoicing` / `PermanentStorage`
  (metadane akceptują też małe litery; eksport wymaga `Subject1`/`Subject2`),
- challenge zwraca gotowe `timestampMs` (używane do szyfrowania tokena),
- `token` do zaszyfrowania = **pełny** string wygenerowany w Aplikacji
  Podatnika (format `numer|nip-XXX|sekret`), a nie sama jego część,
- eksport paczki: klucz AES-256 szyfrowany certyfikatem `SymmetricKeyEncryption`,
  paczka to ZIP zaszyfrowany **AES-256-CBC** (pliki części `*.zip.aes`),
- `invoiceHash` z metadanych = `base64(SHA-256(XML))` (podstawa weryfikacji).

**Limit zakresu dat:** pojedyncze zapytanie o metadane nie może przekraczać
**3 miesięcy** (błąd `21405`). Skrypt automatycznie dzieli dowolny zakres na
okna < 3 mies. (`date_windows`), więc zakres dat może być dowolnie szeroki.

**Przyrostowe pobieranie spójnych danych:** warto filtrować po
`KSEF_DATE_TYPE=PermanentStorage` (dane poniżej tego znacznika już się nie
zmieniają).

Swagger poszczególnych środowisk:

- prod: <https://api.ksef.mf.gov.pl/docs/v2>
- demo: <https://api-demo.ksef.mf.gov.pl/docs/v2>
- test: <https://api-test.ksef.mf.gov.pl/docs/v2>

Źródło flow: oficjalna dokumentacja MF – <https://github.com/CIRFMF/ksef-docs>
