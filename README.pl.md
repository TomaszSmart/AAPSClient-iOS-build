# AAPSClient na iPhone'a – budowanie bez Maca

[🇬🇧 English version](README.md)

Ta instrukcja pokazuje, jak zbudować **AAPSClient** (aplikację AAPS 4 do podglądu i zdalnego
sterowania pętlą) na własnego iPhone'a. Budowa odbywa się w GitHub Actions, a aplikacja trafia
do Twojego TestFlight. Nie potrzebujesz Maca.

> **To nieoficjalna droga.** Twórcy AAPS jej nie przygotowali i nie wspierają. Nie zgłaszaj im
> problemów z tym sposobem budowania. Budujesz z oficjalnego kodu AAPS, bez zmian w działaniu
> aplikacji, ale za instalację i używanie odpowiadasz sam. Oficjalny opis AAPSClient:
> [dokumentacja AAPS](https://androidaps.readthedocs.io/en/latest/RemoteFeatures/AapsClient.html).

## Czego potrzebujesz

- **Płatnego konta Apple Developer** (Apple Developer Program). Darmowe konto Apple nie wystarczy.
- **Konta na GitHubie** (darmowe).
- **AAPS w wersji 4** na telefonie z pętlą. AAPSClient musi mieć tę samą wersję co AAPS.
- **Nightscouta** z włączonymi websocketami, tak jak dla AAPSClient na Androidzie.
- Około godziny na pierwszą konfigurację. Każdy kolejny build to jedno kliknięcie i około 40–60 minut czekania.

Budowanie w GitHub Actions jest darmowe, bo Twój fork jest publiczny.

> **Budujesz już Trio, Loop albo iAPS przez przeglądarkę?** Masz już repozytorium `Match-Secrets`
> i wszystkie sześć sekretów pod tymi samymi nazwami. Pomiń kroki 3–5 i w kroku 6 wpisz te same
> wartości.

## Krok 1. Fork oficjalnego AAPS

1. Otwórz https://github.com/nightscout/AndroidAPS i kliknij **Fork**.
2. Zostaw zaznaczone „Copy the master branch only” i kliknij **Create fork**.

Jeśli masz już fork AndroidAPS na tym koncie (np. do budowania AAPS na Androida), użyj go.
GitHub pozwala na jeden fork danego repozytorium na konto.

## Krok 2. Dodaj plik workflow

1. W swoim forku kliknij **Add file → Create new file**.
2. W polu nazwy wpisz dokładnie: `.github/workflows/aapsclient-ios-fork.yml`
3. Otwórz plik [`aapsclient-ios-fork.yml`](aapsclient-ios-fork.yml) z tego repozytorium, kliknij
   **Copy raw file** (ikona kopiowania) i wklej całość do edytora.
4. Kliknij **Commit changes… → Commit changes** (do gałęzi `master`).

To jedyna zmiana w forku. Niczego więcej w kodzie AAPS nie edytujesz.

## Krok 3. Repozytorium na certyfikaty: `Match-Secrets`

Tu workflow będzie przechowywał zaszyfrowany certyfikat i profil podpisywania.

1. Na GitHubie kliknij **+ → New repository**.
2. Nazwa: `Match-Secrets`. Zaznacz **Private**. Nic więcej nie dodawaj.
3. Kliknij **Create repository**.

## Krok 4. Token GitHub (`GH_PAT`)

Dzięki niemu workflow może zapisywać certyfikaty w `Match-Secrets`.

1. GitHub → zdjęcie profilu → **Settings → Developer settings → Personal access tokens →
   Tokens (classic) → Generate new token (classic)**.
2. Note: np. `AAPSClient build`. Expiration: **No expiration**. Inaczej token wygaśnie i build
   przestanie działać.
3. Zaznacz uprawnienia **repo** i **workflow**.
4. Kliknij **Generate token** i od razu skopiuj token (`ghp_…`). GitHub pokaże go tylko raz.

## Krok 5. Dane z konta Apple

**Team ID (`TEAMID`):** https://developer.apple.com/account → **Membership details** → Team ID
(10 znaków, np. `A1B2C3D4E5`).

**Klucz API App Store Connect** (`FASTLANE_KEY_ID`, `FASTLANE_ISSUER_ID`, `FASTLANE_KEY`):

1. https://appstoreconnect.apple.com → **Users and Access → Integrations → App Store Connect API**.
   Za pierwszym razem właściciel konta musi kliknąć **Request Access**.
2. W **Team Keys** kliknij **+**. Nazwa: np. `FastLane API Key`, dostęp: **App Manager**
   (albo Admin). Kliknij **Generate**.
3. Skopiuj **Issuer ID** (nad tabelą) → to `FASTLANE_ISSUER_ID`.
4. Skopiuj **Key ID** nowego klucza → to `FASTLANE_KEY_ID`.
5. Kliknij **Download** i pobierz plik `AuthKey_XXXXXXXXXX.p8`. Apple pozwala pobrać go tylko
   raz, więc przechowaj go bezpiecznie. Otwórz go w edytorze tekstu i skopiuj **całą** treść,
   razem z liniami `-----BEGIN PRIVATE KEY-----` i `-----END PRIVATE KEY-----` → to `FASTLANE_KEY`.

**Hasło Match (`MATCH_PASSWORD`):** wymyśl dowolne hasło i zapisz je. Szyfruje certyfikaty w
`Match-Secrets`. Później musisz używać zawsze tego samego.

## Krok 6. Sekrety w forku

W swoim forku: **Settings → Secrets and variables → Actions → zakładka Secrets →
New repository secret**. Dodaj sześć sekretów, dokładnie pod tymi nazwami:

| Nazwa | Wartość |
|---|---|
| `TEAMID` | Team ID z kroku 5 |
| `FASTLANE_ISSUER_ID` | Issuer ID z kroku 5 |
| `FASTLANE_KEY_ID` | Key ID z kroku 5 |
| `FASTLANE_KEY` | cała treść pliku `.p8` z kroku 5 |
| `GH_PAT` | token z kroku 4 |
| `MATCH_PASSWORD` | hasło z kroku 5 |

**Zmienne (Variables) nie są potrzebne.** Jedyna opcjonalna to `MATCH_REPO`: ustaw ją tylko
wtedy, gdy Twoje repozytorium certyfikatów nie nazywa się `<Twoje konto>/Match-Secrets`
(wartość w postaci `konto/nazwa`).

## Krok 7. Pierwsze uruchomienie i aplikacja w App Store Connect

1. W forku otwórz zakładkę **Actions**. Jeśli GitHub pyta, kliknij **I understand my workflows,
   go ahead and enable them**.
2. Po lewej wybierz **AAPSClient iOS - build to TestFlight (fork)** → **Run workflow** → gałąź
   `master` → **Run workflow**.
3. Przy pierwszym uruchomieniu workflow po kilku minutach **zatrzyma się z błędem**. To
   normalne: zarejestrował identyfikator aplikacji `org.nightscout.<TEAMID>.aapsclient`, ale
   aplikację w App Store Connect musisz założyć sam, bo Apple nie pozwala zrobić tego
   automatycznie.
4. https://appstoreconnect.apple.com → **Apps → + → New App**:
   - Platforms: **iOS**
   - Name: dowolna, ale unikalna w całym App Store, np. `AAPSClient Kowalski`
   - Primary Language: dowolny
   - Bundle ID: wybierz **`org.nightscout.<TEAMID>.aapsclient`**
   - SKU: dowolny tekst, np. `aapsclient`
   - User Access: **Full Access**
   - Kliknij **Create**.
5. Uruchom workflow jeszcze raz (punkt 2). Teraz zbuduje aplikację i wyśle ją do TestFlight
   (około 40–60 minut).

## Krok 8. TestFlight i instalacja

1. W App Store Connect otwórz swoją aplikację → **TestFlight → Internal Testing → +**.
   Utwórz grupę (np. `Rodzina`) i dodaj do niej siebie. Inne osoby najpierw dodaj w
   **Users and Access**.
2. Zaznacz automatyczną dystrybucję nowych buildów do tej grupy.
3. Na iPhonie zainstaluj aplikację **TestFlight** z App Store i przyjmij zaproszenie z maila.
4. Build pojawia się w TestFlight 5–15 minut po zakończeniu workflow. Zainstaluj AAPSClient.
5. Sparuj AAPSClient z AAPS na telefonie z pętlą, jak opisuje
   [dokumentacja AAPS](https://androidaps.readthedocs.io/en/latest/RemoteFeatures/AapsClient.html).
   iPhone może zeskanować kod QR aparatem.

## Aktualizacja do nowej wersji AAPS

1. W forku kliknij **Sync fork → Update branch**. Plik workflow zostaje, bo nie zmienia nic w
   kodzie AAPS.
2. **Actions → Run workflow.**
3. Zaktualizuj AAPS na telefonie z pętlą do tej samej wersji.

**Build w TestFlight jest ważny 90 dni.** Przed upływem tego czasu uruchom workflow ponownie,
nawet bez nowej wersji AAPS.

## Ważne

- **iOS usypia aplikacje w tle.** Alarmy z AAPSClient na iPhonie nie są tak niezawodne jak na
  Androidzie. Ważne alarmy niech ma też ktoś inny albo coś innego (np. Nightscout, xDrip,
  Home Assistant).
- Raporty awarii trafiają do twórców AAPS (Firebase Crashlytics), tak jak w oficjalnych buildach.
- AAPSClient to tylko podgląd i zdalne sterowanie. Pętla dalej działa w AAPS na telefonie z Androidem.

## Gdy coś nie działa

| Objaw | Co zrobić |
|---|---|
| `Missing secrets: …` | Brakuje sekretu albo ma literówkę w nazwie (krok 6). Sekrety muszą być w **tym** forku. |
| `There is no app for org.nightscout.… in App Store Connect` | Załóż aplikację (krok 7.4) i uruchom ponownie. |
| Zadanie stoi „Queued” i po ok. 15 minutach jest anulowane | GitHubowi zabrakło maszyn macOS. Uruchom **nowy** przebieg przez Run workflow, a nie „Re-run”. |
| Błąd o maksymalnej liczbie certyfikatów | Twój zespół Apple ma już za dużo certyfikatów dystrybucyjnych. Usuń nieużywany na developer.apple.com → Certificates albo wskaż w `MATCH_REPO` repozytorium certyfikatów, którego już używasz (np. do Trio). |
| Błąd uwierzytelnienia do `Match-Secrets` | Token `GH_PAT` wygasł albo nie ma uprawnień `repo` i `workflow` (krok 4). |
| `Unauthorized` / `401` od Apple | Sprawdź `FASTLANE_KEY_ID`, `FASTLANE_ISSUER_ID` i czy `FASTLANE_KEY` to cała treść pliku `.p8`. |

## Licencja

Plik workflow jest objęty licencją AGPL-3.0, tak jak AAPS, na podstawie którego powstał.
Instrukcję i workflow przygotowano z pomocą asystenta AI (Claude).
