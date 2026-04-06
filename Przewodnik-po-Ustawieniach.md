# Przewodnik po Ustawieniach

W tej sekcji znajduje się szczegółowy opis każdej funkcji dostępnej w menu ustawień aplikacji JellyDawtyl.

## Odtwarzanie
* **Autoodtwarzanie**: Gdy ta opcja jest włączona, aplikacja po zakończeniu odcinka serialu automatycznie spróbuje załadować i odtworzyć następny element z listy.

## Pobieranie
* **Folder zapisu wideo**: Pozwala wybrać lokalizację na urządzeniu, w której będą składowane pobrane pliki. Można wskazać pamięć wewnętrzną lub kartę SD. Ikona folderu służy do wyboru nowej ścieżki, a ikona odświeżania weryfikuje dostępność aktualnej lokalizacji.
* **Jednoczesne pobierania**: Określa maksymalną liczbę plików, które mogą być pobierane w tym samym momencie.
* **Pobieraj tylko przez Wi-Fi**: Funkcja chroniąca pakiet danych komórkowych. Jeśli urządzenie straci połączenie z siecią Wi-Fi, proces pobierania zostanie wstrzymany do czasu ponownego połączenia.
* **Użyj menedżera Android**: Przekazuje proces pobierania do systemowego menedżera pobierania systemu Android. Zapewnia to wyższą stabilność pobierania w tle, nawet po zamknięciu aplikacji przez użytkownika.

## Zaawansowane transkodowanie

**Ważna informacja**: Poniższe ustawienia mają zastosowanie wyłącznie do procesu pobierania materiałów wideo na urządzenie. Parametry te pozwalają na dostosowanie jakości pliku wynikowego oraz obciążenia serwera podczas generowania wersji offline. Ustawienia te nie wpływają na parametry strumieniowania podczas bezpośredniego odtwarzania w aplikacji (streaming), które jest obsługiwane niezależnie.

* **Akceleracja sprzętowa**: Pozwala wymusić na serwerze Jellyfin użycie konkretnego dekodera sprzętowego podczas przygotowywania pliku do pobrania. Wybranie opcji "Automat (Serwer)" pozwala serwerowi na samodzielny wybór najbardziej optymalnej metody kodowania dostępnej na maszynie hostującej.
* **Limit rdzeni CPU**: Pozwala określić maksymalną moc procesora serwera, jaką Jellyfin może wykorzystać do transkodowania materiału podczas pobierania. Jest to przydatne w celu zachowania zasobów serwera dla innych użytkowników lub procesów systemowych.
* **Limit FPS**: Umożliwia wymuszenie zrzucania nadmiarowych klatek na sekundę w pobieranym pliku. Pozwala to na znaczne przyspieszenie procesu przygotowywania pliku przez serwer oraz redukcję końcowego rozmiaru wideo na dysku telefonu.

## Prywatność
* **Wsparcie Twórcy (Reklamy)**: JellyDawtyl jest projektem darmowym. Włączenie tej opcji powoduje wyświetlanie niewielkiego banera reklamowego. Jest to całkowicie dobrowolny sposób wsparcia dalszego rozwoju i utrzymania projektu.
* **Zarządzaj prywatnością (RODO)**: Otwiera systemowy panel konfiguracji zgód (Consent SDK), umożliwiając wybór między reklamami spersonalizowanymi a ogólnymi.

## Administracja
* **Panel serwera**: Uruchamia pulpit nawigacyjny serwera Jellyfin w trybie przeglądarki wewnątrz aplikacji (WebView). Pozwala to na pełne zarządzanie bibliotekami, użytkownikami i ustawieniami serwera bez konieczności przełączania się do zewnętrznej przeglądarki internetowej.


![Screenshot_20260406_180724](https://github.com/user-attachments/assets/d6689e8b-5445-4f47-a532-de68499e4d44)
