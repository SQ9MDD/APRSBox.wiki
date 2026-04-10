# Moje ustawienia

W tej sekcji konfigurujemy parametry identyfikacyjne stacji, jej położenie geograficzne oraz zasady wysyłania ramek Beacon i Statusu APRS.

### Spis treści:
* [Beacon pozycji](#beacon-pozycji)
* [Lokalizacja i Mapa](#lokalizacja-i-mapa)
* [Status APRS](#status-aprs)
* [Log TX stacji](#log-tx-stacji)

<br>

<img width="1000" alt="Moje ustawienia" src="https://github.com/user-attachments/assets/457d6b27-4344-45a4-900c-ebd0b5ad8a01" />

---

<a name="beacon-pozycji"></a>
## Beacon pozycji

Sekcja ta definiuje, jak Twoja stacja będzie widoczna w sieci APRS.

* **Znak** – Twój znak krótkofalarski (np. SP5ME).
* **SSID** – wybór odpowiedniego identyfikatora (np. -9 dla stacji mobilnej, -10 dla bramki internetowej).
* **Interfejs** – wybór TNC, przez który ma być wysyłany beacon.
* **Komentarz beaconu** – krótki tekst tekstowy wysyłany wraz z pozycją.
* **Beacon co** – interwał czasowy wysyłania ramki pozycji.
* **Ścieżka beaconu** – ścieżka pakietu w sieci (np. `WIDE2-2`).
* **Tablica symboli / Kod symbolu** – pozwala wybrać ikonę, która będzie wyświetlana na mapach APRS (np. dom, samochód, cyfra).

<br>

> [!IMPORTANT]
> Dla stacji nieruchomych interwał powinien być minimum 30 minut!

<a name="lokalizacja-i-mapa"></a>
## Lokalizacja i Mapa

Współrzędne można wpisać ręcznie w pola **Szerokość** i **Długość geograficzna** lub skorzystać z interaktywnego wyboru.

* **Pobierz lokalizację** – naciśnięcie tego przycisku otwiera okno z mapą.
* **Wybór na mapie** – na środku mapy znajduje się celownik. Aby wyznaczyć pozycję stacji, należy przesuwać mapę tak, aby celownik wskazał dokładnie miejsce umieszczenia stacji. Po zatwierdzeniu, współrzędne zostaną automatycznie uzupełnione w formularzu.

> [!TIP]
> Precyzyjne ustawienie lokalizacji jest kluczowe dla poprawnego raportowania pozycji stacji na mapach takich jak aprs.fi.

<br>

<img width="1000" alt="Beacon pozycji" src="https://github.com/user-attachments/assets/6cd4f972-b10e-4455-8e64-443d0aa2edef" />

<a name="status-aprs"></a>
## Status APRS

Status to osobna ramka tekstowa wysyłana niezależnie od pozycji, informująca np. o parametrach pracy stacji.

* **Treść statusu** – dowolny komunikat tekstowy (maksymalnie 62 znaki).
* **Status APRS co** – częstotliwość wysyłania ramki statusu.
* **Włącz okresowe nadawanie statusu** – checkbox aktywujący tę funkcję.
> [!IMPORTANT]
> Status powinien być wysyłany co minimum 30 minut!
<br>

<img width="1000" alt="Status APRS" src="https://github.com/user-attachments/assets/0019b8b3-a748-4560-914c-6cce7a2beedf" />

<a name="log-tx-stacji"></a>
## Log TX stacji

Na dole strony znajduje się tabela zawierająca historię ostatnio wysłanych ramek.

* **Status** – informacja, czy ramka została poprawnie wysłana (np. zielone pole "WYŁANE").
* **Ramka** – podgląd surowego tekstu ramki AX.25, która trafiła do eteru.

> [!IMPORTANT]
> Po zmianie jakichkolwiek parametrów należy kliknąć przycisk **Zapisz ustawienia stacji**. Możesz również użyć przycisku **Wyślij beacon**, aby wymusić natychmiastowe nadanie ramki pozycji w celu przetestowania konfiguracji.