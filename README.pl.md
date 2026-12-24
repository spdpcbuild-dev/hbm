# HomeLab Backup Manager (HBM)

**Panel WWW, który uruchamia, planuje, weryfikuje i odtwarza kopie BorgBackup i LuckyBackup w całym homelabie — razem z aplikacjami kontenerowymi.**

🇬🇧 [English version](README.md) · 🗺️ [Roadmapa](ROADMAP.pl.md) · ☕ [Buy me a coffee](https://buymeacoffee.com/spdpc)

> **Status: w aktywnym rozwoju, jeszcze bez wydania.** Kod powstaje w prywatnym repozytorium i jest testowany codziennie w homelabie autora (dwa hosty x86_64). To repozytorium dostanie pierwsze publiczne wydanie do instalacji — cel to **I kwartał 2027**. Do tego czasu są tu założenia projektu, roadmapa i miejsce na Twój feedback.

![HomeLab Backup Manager dashboard](docs/screenshots/dashboard.png)

*Pulpit (motyw ciemny, interfejs angielski). Zrzut z bieżącej wersji rozwojowej na danych demonstracyjnych.*

---

## Po co

Kopie w homelabie zwykle kończą jako stos skryptów i wpisów w cronie: trudno sprawdzić, czy nocna kopia się udała, a jeszcze trudniej odtworzyć jedną aplikację, nie psując innej. HBM zbiera to w jednym panelu — kopia i odtworzenie każdej aplikacji to jedna para, testowana razem.

## Co już działa

Budowane od połowy listopada 2026, działa produkcyjnie w homelabie autora:

- **Pełne pokrycie kopiami BorgBackup** — cały system, foldery domowe i aplikacje kontenerowe, do tego zadania synchronizacji LuckyBackup. Uruchamiane na żądanie albo z harmonogramów zarządzanych w panelu.
- **Wykrywanie aplikacji kontenerowych** — nowa aplikacja Docker / Compose sama pojawia się w panelu; jednym kliknięciem dostaje profil ochrony: mechanizm kopii połączony z pasującym mechanizmem odtwarzania.
- **Odtwarzanie z GUI** — wybór archiwum, podgląd, odtworzenie jednej aplikacji. Najpierw powstaje kopia bezpieczeństwa bieżącego stanu, a odtworzenie można cofnąć.
- **Strona Kopie zapasowe** — jeden kalendarz miesięczny dla wszystkich hostów: które hosty miały kopię danego dnia, ile zadań skończyło się błędem lub ostrzeżeniem; po kliknięciu dnia archiwa systemu, folderów domowych i aplikacji zachowane przez retencję, z przywracaniem i usuwaniem.
- **Retencja** z przebiegiem na sucho przed usunięciem czegokolwiek.
- **Kondycja repozytoriów** — weryfikacja repozytoriów Borg, wykrywanie przerwanych transakcji i nieaktualnych blokad, prowadzona naprawa.
- **Czytelne błędy** — dokładna przyczyna nieudanego zadania (wyjście Borga i silnika) w szczegółach; alarmy o nieudanej nocnej kopii i o restarcie hosta w trakcie zadania.
- **Wiele hostów** — manager w Dockerze i lekki agent na każdym hoście; komunikacja agenta chroniona TLS.
- Pulpit z ostatnimi zdarzeniami (10 najnowszych albo wszystkie zadania z ostatnich 7 dni), ikony aplikacji pobierane automatycznie.
- Motyw ciemny i jasny, widok mobilny; interfejs w sześciu językach: polski, angielski, niemiecki, hiszpański, francuski, włoski (wybór w Ustawienia → Konfiguracja).

## W budowie (najbliższe wydania)

- **Obraz uniwersalny** — bez nazw hostów na sztywno; hosty, cele kopii i repozytoria konfigurowane w GUI.
- **Parowanie hostów** — dodanie maszyny z panelu: jednorazowy token + jedno polecenie instalacji agenta.
- **Świadomy wybór mechanizmu kopii** — dowolny mechanizm dla aplikacji; włącza się dopiero, gdy przejdzie kopia testowa *i* test odtworzenia w piaskownicy. Jeśli zawiedzie, HBM sprawdza kolejny mechanizm i włącza pierwszy działający.
- **Odwrotna synchronizacja LuckyBackup** — przywrócenie plików z dysku kopii do źródła: obowiązkowy podgląd na sucho, nic nie jest usuwane, nadpisywane pliki są odkładane na bok. W testach.
- **Postęp zadań LuckyBackup na pulpicie na żywo** — transfer i wykresy jak przy zadaniach Borg, dla uruchomień z harmonogramu, testowych i odwrotnych.
- **Role użytkowników** — administrator, operator (uruchamia kopie i sprawdzenia, bez odtwarzania na produkcji i usuwania), obserwator (tylko odczyt); uprawnienia sprawdza serwer, odmowy trafiają do audytu. Panel pozwala nadać rolę i ukrywa niedostępne akcje.
- **Logowanie przez GitHub** — administrator konfiguruje aplikację GitHub OAuth w panelu (Moje konto → OAuth / GitHub); każdy użytkownik może połączyć swoje konto. Sekret nie jest nigdy pokazywany, a HBM nie musi być dostępny z internetu.
- **Hasło i klucz repozytorium Borg** — administrator może je wyświetlić w Ustawienia → Cele backupu po ponownym podaniu hasła HBM; dane są szyfrowane na hoście, znikają po 60 s i nie trafiają do bazy ani logów.
- **Test odtwarzania** — HBM odtwarza próbkę plików z archiwum do osobnego katalogu na dysku kopii, sprawdza je i usuwa; po ręcznej kopii, dla wybranych harmonogramów albo na żądanie. Wynik w Kondycji repozytoriów i na pulpicie.
- **Wyjaśnienia błędów** — przy nieudanym zadaniu: co się stało, jaki ma to wpływ na kopię i co zrobić.

Pełny plan: [ROADMAPA](ROADMAP.pl.md).

## Planowana platforma

- Manager: obraz Docker (amd64 / x86_64)
- Hosty: Ubuntu, Debian, Linux Mint (agent systemd; agent w kontenerze jako opcja)
- Silnik kopii: BorgBackup (szyfrowanie Borga, bez dodatkowej warstwy); LuckyBackup opcjonalnie

## Feedback

Pomysły, pytania i przypadki użycia są mile widziane — załóż [zgłoszenie](../../issues/new/choose). Gdy pojawią się wersje testowe, najcenniejszą pomocą będą zgłoszenia błędów z prawdziwych homelabów.

## Wsparcie projektu

HBM powstaje po godzinach, rozwija go jedna osoba. Jeśli projekt Ci się przydaje, możesz [postawić kawę](https://buymeacoffee.com/spdpc) ☕ — wpłaty idą bezpośrednio w rozwój: narzędzia AI do programowania i dodatkowy mini-PC do testów instalacji na czystych maszynach.

## Licencja

Licencja zostanie wybrana przed pierwszym publicznym wydaniem. Do tego czasu wszelkie prawa zastrzeżone przez autora.
