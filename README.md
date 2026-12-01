# Planer posiłków (aplikacja PWA)

Pliki:
- `index.html`: cała aplikacja
- `manifest.webmanifest`: nazwa, ikona i tryb pełnoekranowy
- `sw.js`: działanie bez internetu
- `icons/`: ikony

## Gdzie są dane
Wszystko zostaje na telefonie, w pamięci przeglądarki (IndexedDB) i nic nie trafia na żaden serwer.
Strona służy tylko do pobrania aplikacji.
Kopię zapasową zrobisz w zakładce **Przepisy → Zapisz kopię do pliku**.

## Publikacja (jednorazowo, za darmo): GitHub Pages
Instalacja na telefonie wymaga adresu `https://`. Otwarcie pliku z dysku nie wystarczy.

1. Załóż konto na github.com i utwórz nowe repozytorium **publiczne**, np. `planer`.
2. Wybierz **Add file → Upload files** i przeciągnij całą zawartość tego folderu razem z folderem `icons`. Potem kliknij **Commit**.
3. Otwórz **Settings → Pages → Branch: main / (root) → Save**.
4. Po około minucie aplikacja będzie pod adresem `https://TWOJA-NAZWA.github.io/planer/`.

Repozytorium jest publiczne, ale zawiera tylko kod aplikacji. Twoje przepisy i plan zostają na telefonie.

## Instalacja na telefonie
- **Android (Chrome):** otwórz adres, potem **⋮ → Zainstaluj aplikację**. Możesz też użyć przycisku w zakładce Przepisy.
- **iPhone (Safari):** otwórz adres, potem **Udostępnij → Do ekranu początkowego**.
  Na iPhonie dane są bezpieczne dopiero wtedy, gdy aplikacja działa z ekranu początkowego.
  Zwykła karta Safari może je usunąć po kilku dniach nieużywania.

## Przeniesienie danych ze starej wersji
W starej stronie otwórz zakładkę Przepisy → Kopia zapasowa → **Kopiuj**.
W nowej aplikacji wybierz Przepisy → „Kopia jako tekst” → wklej → **Wczytaj kopię**. Zdjęcia trzeba dodać ponownie.

## Import przepisów
Plik z listą przepisów (JSON) możesz dodać na dwa sposoby:
- wklej jego zawartość w **Przepisy → Importuj przepisy → Dodaj przepisy**,
- albo wybierz plik w **Wczytaj kopię z pliku**.

Przepisy zostaną dopisane do Twoich, a plan się nie zmieni. Przepisy, które już masz, zostaną pominięte.
Nie wrzucaj plików z przepisami do tego folderu: wszystko, co tu jest, trafia do publicznego repozytorium.

## Plan automatyczny
Plan zawsze obejmuje dziś i 7 kolejnych dni.
Cały ten okres losuje się raz po imporcie przepisów.
Potem przy otwarciu aplikacji losują się tylko dni całkiem puste, np. nowy dzień na końcu tygodnia.
Dni, w których jest choć jeden posiłek, zostają bez zmian.
Ustawienia są w zakładce **Przepisy → Plan automatyczny**: włączenie, wybór typów posiłków i przycisk ponownego losowania.
Przycisk **Zmień** przy posiłku pokazuje listę przepisów danego typu do wyboru, bez losowania.

## Aktualizacja aplikacji
Po zmianie plików podbij `VERSION` w `sw.js` (np. `planer-v2`) i wgraj pliki ponownie.
