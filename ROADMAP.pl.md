# Roadmapa

🇬🇧 [English version](ROADMAP.md)

Stan na **20 grudnia 2026**. Terminy to cele, nie obietnice — HBM rozwija jedna osoba, po godzinach.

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
- ✅ Eksport i import konfiguracji

## 1.1.9 — obraz uniwersalny dla zaproszonych testerów 🚧

- ✅ Wykrywanie aplikacji kontenerowych: aplikacje Docker/Compose pogrupowane według stacków, status ochrony, profil ochrony jednym kliknięciem (kopia + pasujące odtwarzanie); potwierdzone pełnym cyklem kopia → odtworzenie na żywo
- ✅ Strona Kopie zapasowe: jeden kalendarz miesięczny dla wszystkich hostów (hosty w dniu, zadania z błędem i ostrzeżeniem), archiwa według dnia i kategorii z przywracaniem i usuwaniem
- ✅ Pulpit: ostatnie zdarzenia rozwijane do wszystkich zadań z ostatnich 7 dni; ikony aplikacji dopasowywane automatycznie
- 🚧 Odwrotna synchronizacja LuckyBackup (dysk kopii → źródło): najpierw podgląd na sucho, bez usuwania, nadpisywane pliki odkładane na bok — w testach
- 🚧 Postęp zadań LuckyBackup na pulpicie na żywo (transfer, wykresy) jak przy zadaniach Borg
- 🚧 Świadomy wybór mechanizmu kopii dla aplikacji (zatrzymaj–kopiuj–uruchom, zrzut bazy na żywo, kopia folderu domowego, wykluczenie). Mechanizm włącza się dopiero po udanej kopii testowej i teście odtworzenia w piaskownicy; po porażce HBM sprawdza i włącza kolejny działający
- 📋 Hosty w rejestrze zamiast nazw na sztywno
- 📋 Ogólny silnik kopii (jeden rdzeń zamiast warstw per host)
- 📋 Cele kopii (dyski, repozytoria Borg) konfigurowane w GUI, z kontrolą montowania
- 📋 Pełne tłumaczenie interfejsu: polski, angielski, niemiecki, hiszpański, francuski, włoski
- Dystrybucja: prywatna, dla zaproszonych testerów

## 1.1.10 — parowanie hostów 📋

- 📋 „Dodaj host” w panelu: jednorazowy, krótko ważny token i jedno polecenie instalacji agenta
- 📋 Para kluczy na hoście; klucz prywatny nie opuszcza hosta; odłączanie hosta
- 📋 Instalator agenta dla Ubuntu, Debiana, Linux Minta (systemd); agent w kontenerze jako opcja

## 1.2.0 — pierwsze publiczne wydanie (cel: I kwartał 2027) 📋

- 📋 Kreator pierwszego uruchomienia: konto administratora, host główny, cel kopii, klucz repozytorium — bez ręcznej edycji plików
- 📋 Obraz (amd64 / x86_64) opublikowany w rejestrze
- 📋 Testy na czystych maszynach Ubuntu 24.04, Debian 12 i Linux Mint 22; instrukcja instalacji i aktualizacji
- 📋 Wybrana i opublikowana licencja

## Później 💡

- 💡 Kopia repozytoriów Borg poza głównym serwerem (druga maszyna albo dysk zewnętrzny)
- 💡 Kopia niezmienialna (WORM): repozytorium Borg w trybie append-only na osobnej maszynie albo S3 z Object Lock — retencją zajmuje się zaufana maszyna
- 💡 Więcej kopii baz danych świadomych aplikacji (zrzuty PostgreSQL, MariaDB)
- 💡 Obraz arm64 — dopiero gdy będzie sprzęt do testów
- 💡 **2.0:** Disaster Recovery — odbudowa hosta z kopii

Masz pomysł? [Załóż zgłoszenie](../../issues/new/choose).
