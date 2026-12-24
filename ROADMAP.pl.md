# Roadmapa

🇬🇧 [English version](ROADMAP.md)

Stan na **23 grudnia 2026**. Terminy to cele, nie obietnice — HBM rozwija jedna osoba, po godzinach.

Legenda: ✅ zrobione i działa produkcyjnie w homelabie autora · 🚧 w trakcie · 📋 zaplanowane · 💡 pomysł na później

## Zrobione — do 1.1.8 (listopad–grudzień 2026)

- ✅ Manager (FastAPI + React) w Dockerze, agent na każdym hoście, komunikacja agenta chroniona TLS
- ✅ Kopie BorgBackup: cały system, foldery domowe, aplikacje kontenerowe, pojedyncze aplikacje
- ✅ LuckyBackup: wykrywanie profili, edycja zadań, harmonogramy
- ✅ Harmonogramy Borg i LuckyBackup na jednej stronie; kolejka zadań
- ✅ Odtwarzanie z GUI z podglądem archiwum, kopią bezpieczeństwa przed odtworzeniem (PreRestore) i rollbackiem
- ✅ Retencja z przebiegiem na sucho
- ✅ Weryfikacja repozytoriów Borg, wykrywanie przerwanych transakcji i nieaktualnych blokad, prowadzona naprawa
- ✅ Dokładna przyczyna błędu w szczegółach zadania; alarmy o nieudanej nocnej kopii i restarcie hosta w trakcie zadania
- ✅ Pulpit, przeglądarka logów, motyw ciemny/jasny, widok mobilny, interfejs PL/EN
- ✅ Podstawowy eksport i import konfiguracji (pełna kopia instalacji zaplanowana w 1.1.9)

## 1.1.9 — domknięcie funkcjonalne i testy (styczeń 2027) 🚧

- ✅ Wykrywanie aplikacji kontenerowych: aplikacje Docker/Compose pogrupowane według stacków, status ochrony, profil ochrony jednym kliknięciem (kopia + pasujące odtwarzanie); potwierdzone pełnym cyklem kopia → odtworzenie na żywo
- ✅ Strona Kopie zapasowe: jeden kalendarz miesięczny dla wszystkich hostów (hosty w dniu, zadania z błędem i ostrzeżeniem), archiwa według dnia i kategorii z przywracaniem i usuwaniem
- ✅ Pulpit: ostatnie zdarzenia rozwijane do wszystkich zadań z ostatnich 7 dni; ikony aplikacji dopasowywane automatycznie
- 🚧 Odwrotna synchronizacja LuckyBackup (dysk kopii → źródło): najpierw podgląd na sucho, bez usuwania, nadpisywane pliki odkładane na bok — w testach
- 🚧 Postęp zadań LuckyBackup na pulpicie na żywo (transfer, wykresy) jak przy zadaniach Borg
- 🚧 Świadomy wybór mechanizmu kopii dla aplikacji (zatrzymaj–kopiuj–uruchom, zrzut bazy na żywo, kopia folderu domowego, wykluczenie). Mechanizm włącza się dopiero po udanej kopii testowej i teście odtworzenia w piaskownicy; po porażce HBM sprawdza i włącza kolejny działający
- 📋 Hosty w rejestrze zamiast nazw na sztywno
- 📋 Ogólny silnik kopii (jeden rdzeń zamiast warstw per host)
- 📋 Cele kopii (dyski, repozytoria Borg) konfigurowane w GUI, z kontrolą montowania
- ✅ Interfejs w sześciu językach: polski, angielski, niemiecki, hiszpański, francuski, włoski; wybór w Ustawienia → Konfiguracja (komunikaty serwera celowo po angielsku)
- ✅ Logowanie przez GitHub (OAuth) konfigurowane w panelu przez administratora: Client ID i sekret wpisywane w Moje konto → OAuth / GitHub, sekret nigdy nie wraca do przeglądarki ani do logów; HBM nie musi być dostępny z internetu
- 📋 Cele lokalne i SMB per host, konfiguracja ścieżek i bezpiecznie przechowywanych poświadczeń; zalecane dedykowane konto dla HBM.
- 📋 Dokończenie odtwarzania HOME (folder i pełny HOME z kopią bezpieczeństwa), blokady archiwów przed retencją, rozmiary archiwów, profile i raportowanie.
- ✅ Test odtwarzania: próbka plików z archiwum odtwarzana do osobnego katalogu na dysku kopii, porównywana z listą archiwum, czytana w całości i usuwana; po ręcznej kopii, osobno dla każdego harmonogramu (domyślnie wyłączony) albo na żądanie; wynik w Kondycji repozytoriów i na pulpicie. Dane produkcyjne nie są zmieniane.
- 🚧 Uruchamianie odtworzonej aplikacji kontenerowej w izolowanej sieci (druga część testu odtwarzania).
- ✅ Wyjaśnienia błędów: przy nieudanym zadaniu ramka „Co się stało” (przyczyna, wpływ na kopię, co zrobić) dla 22 najczęstszych awarii; nierozpoznany komunikat oznaczony wprost. Pełne logi techniczne w panelu administratora.
- ✅ Retencja w kalendarzu: kopie roczne oraz wyjątki hostów i kategorii opisane pod kalendarzem.
- ✅ Role: administrator, operator (kopie i sprawdzenia, bez odtwarzania na produkcji, usuwania i konfiguracji), obserwator (tylko odczyt); uprawnienia sprawdza serwer, panel ukrywa niedostępne strony i przyciski, odmowy trafiają do audytu.
- ✅ Wyszukiwarka sekcji w nagłówku ze skrótem Ctrl+K
- 📋 Ochrona Borg append-only, indywidualne poświadczenia hostów, rozdzielenie uprawnień backupu i retencji, zabezpieczenia przed nieautoryzowanym usuwaniem archiwów. To nie jest pełny WORM; ochrona na lokalnym dysku i zwykłym SMB jest ograniczona.
- 📋 Pełny szyfrowany eksport/import konfiguracji po reinstalacji, z zachowaniem historii, ustawień i powiązań agentów.
- ✅ Strona „O HBM” (menu konta): wersja i ostatnie zmiany, geneza projektu, możliwości i uczciwe ograniczenia (m.in. append-only to nie WORM), podziękowania z licencjami i linkami do [BorgBackup](https://github.com/borgbackup/borg), [LuckyBackup](https://luckybackup.sourceforge.net/) i rsync, krótka nota o autorze, link do tego repozytorium.
- ✅ Podgląd hasła i klucza repozytorium Borg dla administratora (Ustawienia → Cele backupu): ponowne hasło HBM, dane zaszyfrowane na hoście dla managera i odbierane jednorazowo, auto-ukrycie po 60 s, wpis w audycie bez wartości.
- 📋 Testy regresji, poprawki stabilności i automatyczna publikacja zweryfikowanego wydania z opisem zmian.
- Dotychczasowe silniki BorgBackup i LuckyBackup oraz architektura jeden Manager + agent na każdym hoście pozostają. Cel: do 10 hostów. **Bez uniwersalnego obrazu w 1.1.9.**

## 1.2.0 — uniwersalny obraz, parowanie i beta testy, następnie pierwsze publiczne wydanie (cel: I kwartał 2027) 📋

- 📋 „Dodaj host” w panelu: jednorazowy, krótko ważny token i jedno polecenie instalacji agenta
- 📋 Para kluczy na hoście; klucz prywatny nie opuszcza hosta; odłączanie hosta
- 📋 Instalator agenta dla Ubuntu, Debiana, Linux Minta i zgodnych systemów opartych na Debianie, w tym OpenMediaVault (systemd); agent w kontenerze jako opcja


- 📋 Kreator pierwszego uruchomienia: konto administratora, host główny, cel kopii, klucz repozytorium — bez ręcznej edycji plików
- 📋 Uniwersalny obraz amd64/x86_64; najpierw zaproszeni beta testerzy i instrukcje instalacji Managera i agenta, następnie publikacja stabilna w rejestrze po weryfikacji. Rekrutacja testerów m.in. przez LinkedIn.
- 📋 Testy na czystych maszynach Ubuntu 24.04, Debian 12 i Linux Mint 22; instrukcja instalacji i aktualizacji
- 📋 Wybrana i opublikowana licencja

## Później 💡

- 💡 Kopia repozytoriów Borg poza głównym serwerem (druga maszyna albo dysk zewnętrzny)
- 💡 Pełna niezmienialność kopii (WORM): np. magazyn z Object Lock lub równoważne rozwiązanie; niezależnie od ograniczonego append-only w 1.1.9.
- 💡 Więcej kopii baz danych świadomych aplikacji (zrzuty PostgreSQL, MariaDB)
- 💡 Obraz arm64 — dopiero gdy będzie sprzęt do testów
- 💡 **2.0:** Disaster Recovery — odbudowa hosta z kopii

Masz pomysł? [Załóż zgłoszenie](../../issues/new/choose).
