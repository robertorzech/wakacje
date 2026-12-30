# Grosz do grosza (PWA)

Domowy budżet na telefon: wpisujesz „paliwo 200 zł” albo robisz zdjęcie paragonu, a aplikacja dobiera kategorię i podsumowuje miesiąc.

To repozytorium jest publiczne i zawiera **tylko kod**. Wydatki są w telefonie, a po włączeniu synchronizacji także w osobnym, prywatnym repozytorium.

> **Aplikacja działa pod adresem https://robertorzech.github.io/kalorie/kasa/** i jest rozwijana w repo
> [`kalorie`](https://github.com/robertorzech/kalorie), w katalogu `kasa/`. Tutaj jest jej pierwsza wersja; Pages w tym repo nie trzeba włączać.

## Ikona na ekranie głównym

- **iPhone:** Safari → Udostępnij → *Do ekranu początkowego*
- **Android:** Chrome → menu → *Zainstaluj aplikację*

Na iPhonie aplikacja z ekranu głównego ma osobną pamięć niż Safari, więc kopię, klucz i token wpisuj już w niej.

## Ustawienia

- **Kopia wydatków:** zapis i wczytanie pliku `.json`. Wczytanie tylko dodaje brakujące wpisy.
- **Claude (opcjonalnie):** klucz z Claude Console włącza kategorie od Claude i odczyt paragonów. Bez klucza kategorie są dobierane według słów kluczowych. Domyślny Opus 5.6 wymaga 30-dniowego przechowywania danych po stronie API; model można zmienić.
- **Synchronizacja (opcjonalnie):** utwórz prywatne repo, np. `grosz-dane`, i fine-grained token tylko do niego z uprawnieniem *Contents: Read and write*. Dane trafią do pliku `grosz.json`. Publicznego repozytorium aplikacja nie przyjmie.

Klucz i token są zapisane w pamięci przeglądarki, wspólnej dla wszystkich stron pod `robertorzech.github.io`. Nie trafiają do kopii ani do repozytorium.

## Kod

| Plik | Co robi |
|---|---|
| `app.js` | interfejs |
| `store.js` | zapis w telefonie, łączenie zmian, synchronizacja z GitHubem |
| `claude.js` | zapytania do Claude |
| `sw.js` | działanie offline; po dodaniu pliku dopisz go do `FILES` i podnieś numer `CACHE` |
| `vendor/anthropic.js` | oficjalne SDK (Apache-2.0), odświeżane przez `npm install && npm run build:vendor` |

Uruchomienie lokalne: `npm start` → `http://localhost:8080`.
