# 🚀 Fakturownia (KSeF Wydatki) -> Slack

Automatyzacja służąca do monitorowania faktur kosztowych z (wielu) kont w serwisie **Fakturownia.pl**, filtrowania dokumentów przesłanych przez **KSeF** i wysyłania eleganckich powiadomień na **Slacka**.

Obecnie (luty 2026) ani aplikacja KSeF, ani serwis Fakturownia nie umożliwiają wysyłania powiadomień o otrzymanej nowej fakturze w KSeF, więc przygotowałem prosty workflow w n8n.

![Podgląd Workflow](screenshot.png)

## ✨ Funkcje

* **Obsługa wielu firm:** Pobieranie danych z wielu subdomen Fakturowni jednocześnie.
* **Filtrowanie KSeF:** Workflow procesuje tylko dokumenty posiadające numer `gov_id`, czyli te, które zostały przeprocesowane przez KSeF.
* **Deduplikacja:** System zapamiętuje wysłane faktury w n8n Data Table, aby uniknąć powiadomień o tym samym dokumencie przy kolejnych uruchomieniach.
* **Interaktywne powiadomienia:** Linki do podglądu faktury i bezpośredniego pobrania PDF bezpośrednio w wiadomości Slack.

---

## 🛠️ Jak zacząć (Jeśli nie masz n8n)

### Opcja 1: n8n Cloud (Najprostsza)

Idealna, jeśli nie chcesz zarządzać serwerem.

1. Załóż konto na [n8n.io](https://n8n.io/).
2. Wybierz plan (dostępny jest darmowy okres próbny).
3. Po zalogowaniu otrzymasz gotową instancję dostępną pod Twoim adresem URL.

### Opcja 2: Self-hosted (Docker - Rekomendowane)

Jeśli masz własny serwer (VPS) lub chcesz uruchomić to lokalnie.

1. Zainstaluj **Docker** oraz **Docker Compose**.
2. Stwórz plik `docker-compose.yml` i dodaj:
```yaml
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    volumes:
      - ~/.n8n:/home/node/.n8n
    environment:
      - N8N_SECURE_COOKIE=false
```

3. Uruchom komendę: `docker-compose up -d`.
4. Wejdź na `http://localhost:5678`.

---

## 🔧 Instrukcja konfiguracji Workflow

### 1. Utwórz tabelę deduplikacji (Data Table)

Przed importem workflow utwórz tabelę w n8n:

* W lewym menu kliknij **Tables** (lub **Data**).
* Kliknij **Create table** i nazwij ją `Invoices history`.
* Dodaj dwie kolumny:
  * `key` — typ **String**
  * `seen` — typ **DateTime**
* Zapisz tabelę i skopiuj jej **ID** z adresu URL (np. `AeDc8P490L4g4sfq`).

### 2. Import Workflow

* Skopiuj treść pliku `.json` z folderu projektu.
* W n8n kliknij **"Import from JSON"** i wklej zawartość.

### 3. Podpięcie tabeli (Węzły: "IF: nowa faktura" i "Zapisz w bazie")

Po imporcie otwórz każdy z tych dwóch węzłów i w polu **Data Table** wybierz z listy swoją tabelę `Invoices history` (lub wpisz jej ID ręcznie zastępując wartość `WPISZ_ID_TABELI`).

### 4. Konfiguracja kont (Węzeł: "Konfiguracja kont Fakturownia")

Otwórz pierwszy węzeł typu Code i uzupełnij dane swoich firm w tablicy:

* `subdomain`: Nazwa przed `.fakturownia.pl`.
* `apiToken`: Twój klucz API z Fakturowni (Ustawienia -> API -> API tokeny).
* `companyName`: Nazwa wyświetlana w powiadomieniach.

### 5. Konfiguracja Slack (API)

1. Utwórz aplikację na [api.slack.com](https://api.slack.com/apps).
2. Dodaj `Bot Token Scopes`: `chat:write`.
3. Zainstaluj aplikację w Workspace i skopiuj `Bot User OAuth Token` do kroku `Powiadomienie Slack`, ustawienie `Bearer Auth` -> `Bearer Token`.
4. Pobierz **Channel ID**: Prawy klik na kanał -> View details -> Na samym dole (np. C06ABC123) i podaj w polu JSON kroku `Powiadomienie Slack` zastępując wartość `WPISZ_ID_KANALU_SLACK`.
5. Zaproś bota na kanał wpisując `/invite @NazwaAplikacji`.

### 6. Publikacja

* Przetestuj, czy cały workflow działa ręcznie.
* Jeśli tak, to opublikuj (Active) i ciesz się gotową automatyzacją.

---

## 🏗️ Struktura Logiczna

1. **Schedule Trigger:** Uruchamia proces co 2 godziny (można zmienić w ustawieniach kroku).
2. **Normalizuj listę:** Przekształca surowe dane z API Fakturowni na format czytelny dla n8n.
3. **IF (KSeF):** Sprawdza obecność pola `gov_id`.
4. **IF: nowa faktura:** Sprawdza unikalny klucz `subdomena::gov_id` w tabeli — przepuszcza tylko faktury, których jeszcze nie ma w bazie.
5. **Zapisz w bazie:** Dodaje nową fakturę do tabeli deduplikacji.
6. **Slack Notify:** Wysyła sformatowaną wiadomość z przyciskami.

---

## ⚠️ Uwagi

* **Trwałość danych:** Deduplikacja opiera się na **n8n Data Table**, dzięki czemu dane są zachowane między restartami n8n — w odróżnieniu od `staticData`, które mogło być tracone.
* **Czyszczenie tabeli:** Tabela `Invoices history` rośnie z każdą nową fakturą. Możesz co jakiś czas ręcznie usunąć stare rekordy (starsze niż 90 dni) bezpośrednio z poziomu n8n Tables.
* **Bezpieczeństwo:** Nigdy nie udostępniaj publicznie wyeksportowanego pliku JSON z wpisanymi `apiTokenami`.
* **Testy:** Podczas ręcznych testów workflow faktury będą dodawane do tabeli — jeśli chcesz przetestować ponownie tę samą fakturę, usuń jej wpis z tabeli `Invoices history`.

## Pomoc

Gdybyś potrzebował płatnego wsparcia (bądź integracji z innym systemem czy innego powiadomienia) - jestem dostępny pod adresem: [adam@highsolutions.pl](mailto:adam@highsolutions.pl).