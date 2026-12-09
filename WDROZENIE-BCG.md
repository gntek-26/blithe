# BLITHE: przekazanie na hosting Beauty Care Global

To statyczny katalog (HTML, CSS, JS), bez WordPressa, bazy i procesu backendowego. Python 3 jest potrzebny tylko do wygenerowania plików. Prywatne repozytorium pozostaje u BCG; Antoni powinien mieć osobny dostęp do aktualizacji kodu. Nie udostępniajcie poświadczeń hostingu w repozytorium.

## Konfiguracja wdrożenia
1. Przypiszcie adres docelowy katalogu do Waszego hostingu (z HTTPS). Ustalcie jeden adres główny i przekierujcie drugi wariant domeny na główny.
2. Ustawcie automat hostingu tak, aby po zatwierdzeniu zmiany na gałęzi produkcyjnej (np. main) pobierał prywatne repozytorium, uruchamiał komendę poniżej i publikował wyłącznie zawartość dist/ jako katalog główny serwisu. Hosting musi obsługiwać index.html w podkatalogach i najlepiej użyć dostarczonego 404.html. Dostęp automatu do repozytorium tylko do odczytu; dane dostępowe trzymajcie w ustawieniach hostingu lub w sekretach CI.
3. Uruchomcie pierwszy test na podglądzie, na którym nie włączamy indeksowania. Przed finalną publikacją uzgodnijcie operatora i kontakt w stopce/dokumentach, zapisy o prywatności i moment zdjęcia banera podglądu oraz blokady indeksowania. Nie wyłączajcie blokad w ciemno.
4. Sprawdźcie na adresie docelowym certyfikat, przekierowanie, stronę główną, podstronę produktu, rutyny i przyciski do ScentCorner. Automat warto potwierdzić jedną kontrolowaną aktualizacją. Zachowajcie możliwość powrotu do poprzedniego udanego wdrożenia.

Przykład komendy (podmieńcie adres na potwierdzony adres główny):
```sh
SITE_ORIGIN=https://www.blithe.pl python3 build.py
```

Dostarczone pliki w dist/ są wygenerowane jako wersja odbiorowa w trybie podglądu. Sposób połączenia automatu zależy od hostingu BCG; w paczce nie ma danych dostępowych, włączonego wdrożenia ani konfiguracji DNS.

## Aktualizacje
Treść produktów i rutyn: content.py oraz data/. Style, skrypty i obrazy: dist/. Szablony dokumentów: templates/. Pełny opis źródeł: README.md. Nie edytujcie ręcznie wygenerowanych stron HTML, bo następne budowanie je nadpisze.
