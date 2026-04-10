# Instalacja APRSBox

Poniższa instrukcja zakłada, że system Alpine, Debian, Ubuntu albo Raspberry Pi OS jest już zainstalowany i działa poprawnie.

## Wymagania wstępne

- działający system Linux
- dostęp do terminala lokalnie albo przez SSH
- aktywne połączenie z internetem
- uprawnienia roota albo możliwość użycia `sudo`

## Kroki instalacji

1. Zaloguj się do systemu.

2. Zaktualizuj listę pakietów i system.

   Alpine:
   `apk update && apk upgrade`

   Debian, Ubuntu, Raspberry Pi OS:
   `sudo apt update && sudo apt upgrade -y`

3. Zainstaluj narzędzia wymagane do pobrania instalatora.

   Alpine:
   `apk add bash curl git`

   Debian, Ubuntu, Raspberry Pi OS:
   `sudo apt install -y bash curl git`

4. Pobierz i uruchom instalator APRSBox.

**Alpine Linux** (pracuj jako użytkownik root):

```bash
curl -fsSL https://raw.githubusercontent.com/SQ9MDD/APRSBox/main/scripts/install.sh | \
  env APRSBOX_GIT_URL=https://github.com/SQ9MDD/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

**Raspberry Pi OS / Debian / Debian** (polecenie używa `sudo` użytkownik musi mieć możliwość użycia `sudo`):

```bash
curl -fsSL https://raw.githubusercontent.com/SQ9MDD/APRSBox/main/scripts/install.sh | \
  sudo env APRSBOX_GIT_URL=https://github.com/SQ9MDD/APRSBox.git APRSBOX_GIT_BRANCH=main sh
```

5. Poczekaj na zakończenie instalacji.

6. Po instalacji otwórz przeglądarkę i wejdź na adres IP urządzenia z odpowiednim portem interfejsu WWW.

   Przykład:
   `http://192.168.1.100:8000`

* domyślny login: **admin **
* domyślne hasło: **aprs**

7. Zaloguj się do panelu WWW i wykonaj podstawową konfigurację:
   - znak stacji
   - pozycja
   - interfejs TNC
   - beacon
   - pozostałe ustawienia pracy

## Po instalacji warto sprawdzić

- czy usługi APRSBox uruchomiły się poprawnie
- czy interfejs WWW jest dostępny
- czy system widzi urządzenie TNC, jeśli jest podłączone
- czy odbiór pakietów działa prawidłowo

## Uwaga

Przed instalacją na zdalnej stacji warto upewnić się, że masz awaryjny dostęp do urządzenia na wypadek problemów z siecią albo konfiguracją.