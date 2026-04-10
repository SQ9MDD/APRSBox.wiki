# Interfejsy TNC

Interfejsy TNC to urządzenia znajdujące się pomiędzy aplikacją klienta APRS (APRSBox) a torem RF (radiotelefonem).

### Spis treści:
* [Skonfigurowane TNC](#skonfigurowane-tnc)
* [Dodaj TNC](#dodaj-tnc)
* [Udostępnianie portu](#udostepnianie-portu)

---

Interfejsów TNC może być kilka w konfiguracji APRSBox, na przykład oddzielnie na:
* 2m (144.800MHz)
* 70cm (432.500MHz)
* LoRa 
* itd.

Poniżej zrzut ekranu z zakładki TNC z panelu głównego APRSBox, który składa się z dwóch elementów:

* **Skonfigurowane TNC**: pole z zapisanymi interfejsami TNC.
* **Dodaj TNC**: w tym polu wprowadza się interfejsy do konfiguracji.

<br>

<img src="https://github.com/user-attachments/assets/43fe158c-a1dd-42fc-a2a9-de0e316d999a" width="800" alt="Zakładka TNC">

<a name="skonfigurowane-tnc"></a>
## Skonfigurowane TNC 

W tym polu widzimy zapisane interfejsy TNC. Przy każdym interfejsie znajdują się ikony, które informują o jego stanie i aktywnych funkcjach tego TNC.

<a name="dodaj-tnc"></a>
## Dodaj TNC 

W tym polu konfigurujemy interfejs TNC, wpisując następujące parametry:

* **Nazwa** – unikalna nazwa własna interfejsu.
* **Pasmo** – pasmo, na którym pracuje radiotelefon (np. 2m, 70cm lub 6m).
* **Typ** – wybór rodzaju transmisji: port szeregowy (fizyczny/Bluetooth) lub sieciowy (TCP/IP).
* **Ścieżka/Adres** – ścieżka do urządzenia w systemie (np. `/dev/ttyUSB0` lub `/dev/ttyACM0`) lub adres IP urządzenia sieciowego i port (`ADRES_IP:PORT`).
* **Prędkość** – prędkość połączenia szeregowego (Baudrate).

**Opcje dodatkowe:**
* **Włączone** – aktywuje interfejs zaraz po zapisaniu.
* **Blokuj TX na tym interfejsie** – wyłącza możliwość nadawania przez to TNC (tryb tylko do odbioru).
* **Udostępnij port** – włącza funkcję serwera TCP dla tego interfejsu.

<br>

<img width="466" height="389" alt="Dodaj TNC" src="https://github.com/user-attachments/assets/6b7021b3-6126-4198-9d4f-e850ec9fa0b5" />

<a name="udostepnianie-portu"></a>
## Udostępnianie portu

Sekcja ta pozwala na udostępnienie strumienia danych z TNC dla zewnętrznych klientów w sieci lokalnej (LAN).

* **Adres nasłuchu** – adres IP, na którym usługa będzie oczekiwać na połączenia (np. `0.0.0.0`).
* **Port** – numer portu TCP (maksymalnie 3 jednoczesnych klientów).
* **Biała lista** – lista adresów IP z uprawnieniami do połączenia (oddzielone nową linią lub przecinkiem).
* **Notatki** – własne uwagi do danej konfiguracji.

<br>

<img width="470" height="520" alt="Udostepnianie portu" src="https://github.com/user-attachments/assets/b6055cb9-0e7b-42ac-8124-66864c196348" />

> [!IMPORTANT]
> Po wprowadzeniu wszystkich danych należy kliknąć przycisk **Zapisz**, aby zatwierdzić i zastosować nową konfigurację.