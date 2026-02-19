# 🚀 Fakturownia (KSeF Wydatki) -> Slack

Automatyzacja służąca do monitorowania faktur kosztowych z (wielu) kont w serwisie **Fakturownia.pl**, filtrowania dokumentów przesłanych przez **KSeF** i wysyłania eleganckich powiadomień na **Slacka**.

Obecnie (luty 2026) ani aplikacja KSeF, ani serwis Fakturownia nie umożliwiają wysyłania powiadomień o otrzymanej nowej fakturze w KSeF, więc przygotowałem prosty workflow w n8n.

![Podgląd Workflow](screenshot.png)

## ✨ Funkcje

* **Obsługa wielu firm:** Pobieranie danych z wielu subdomen Fakturowni jednocześnie.
* **Filtrowanie KSeF:** Workflow procesuje tylko dokumenty posiadające numer `gov_id`, czyli te, które zostały przeprocesowane przez KSeF.
* **Deduplikacja:** System zapamiętuje wysłane faktury na 90 dni, aby uniknąć powiadomień o tym samym dokumencie przy kolejnych uruchomieniach.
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

### 1. Import Workflow

* Skopiuj treść pliku `.json` z folderu projektu.
* W n8n kliknij **"Import from JSON"** i wklej zawartość.

### 2. Konfiguracja kont (Węzeł: "Konfiguracja kont Fakturownia")

Otwórz pierwszy węzeł typu Code i uzupełnij dane swoich firm w tablicy:

* `subdomain`: Nazwa przed `.fakturownia.pl`.
* `apiToken`: Twój klucz API z Fakturowni (Ustawienia -> API -> API tokeny).
* `companyName`: Nazwa wyświetlana w powiadomieniach.

### 3. Konfiguracja Slack (API)

1. Utwórz aplikację na [api.slack.com](https://api.slack.com/apps).
2. Dodaj `Bot Token Scopes`: `chat:write`.
3. Zainstaluj aplikację w Workspace i skopiuj `Bot User OAuth Token` do kroku `Powiadomienie Slack`, ustawienie `Bearer Auth` -> `Bearer Token`.
4. Pobierz **Channel ID**: Prawy klik na kanał -> View details -> Na samym dole (np. C06ABC123) i podaj w polu JSON kroku `Powiadomienie Slack`.
5. Zaproś bota na kanał wpisując `/invite @NazwaAplikacji`.

### 4. Publikacja

* Przetestuj, czy cały workflow działa ręcznie.
* Jeśli tak, to opublikuj (Active) i ciesz się gotową automatyzacją.

---

## 🏗️ Struktura Logiczna

1. **Schedule Trigger:** Uruchamia proces co 2 godziny (można zmienić w ustawieniach kroku).
2. **Normalizuj listę:** Przekształca surowe dane z API Fakturowni na format czytelny dla n8n.
3. **IF (KSeF):** Sprawdza obecność pola `gov_id`.
4. **Deduplikacja:** Sprawdza unikalny klucz `subdomena::gov_id` w pamięci workflow.
5. **Slack Notify:** Wysyła sformatowaną wiadomość z przyciskami.

---

## ⚠️ Uwagi

* **Okres przechowywania:** Domyślnie kod usuwa wpisy starsze niż 90 dni, aby baza danych nie rosła w nieskończoność.
* **Bezpieczeństwo:** Nigdy nie udostępniaj publicznie wyeksportowanego pliku JSON z wpisanymi `apiTokenami`.
* **Deduplikacja:** Działa trwale **tylko wtedy, gdy Workflow jest przełączony na "Active"** (jest opublikowany). Podczas testów ręcznych dane są resetowane po każdym uruchomieniu.

## Pomoc

Gdybyś potrzebował płatnego wsparcia (bądź integracji z innym systemem czy innego powiadomienia) - jestem dostępny pod adresem: [adam@highsolutions.pl](mailto:adam@highsolutions.pl).