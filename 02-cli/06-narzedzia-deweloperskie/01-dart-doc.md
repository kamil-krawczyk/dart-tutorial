---
id: "6.1"
title: "dart doc — generowanie dokumentacji API"
difficulty: "intermediate"
section: "06-narzedzia-deweloperskie"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 6.1 dart doc — generowanie dokumentacji API

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Pisać komentarze dokumentacyjne (`///`) z odwołaniami do kodu (`[Nazwa]`) i przykładami.
  2. Generować dokumentację HTML komendą `dart doc` i rozumieć, które elementy API są dokumentowane.
  3. Stosować flagi `-o`/`--output`, `--validate-links` i `--dry-run`.
  4. Interpretować ostrzeżenia `dart doc` (np. nierozwiązane odwołania).
  5. Znać rolę pliku `dartdoc_options.yaml`.

Ktoś, kto chce użyć twojego pakietu, pyta: jakie są tu klasy i funkcje, co przyjmują, co zwracają i czego się po nich spodziewać. Mógłby czytać źródła, ale szybciej znajdzie odpowiedź na stronie z opisem. Utrzymywana osobno, taka strona szybko przestaje zgadzać się z kodem.

Dart rozwiązuje to tak, że opis piszesz w komentarzach tuż nad kodem, a `dart doc` buduje z nich stronę. W tym module napiszesz takie komentarze, wygenerujesz dokumentację i sprawdzisz, czy nie ma w niej odwołań prowadzących donikąd.

Tak powstaje dokumentacja, której nikt nie ufa: opisuje parametr, którego już nie ma, albo przemilcza wyjątek dodany miesiąc temu. Komentarz stojący tuż nad funkcją łatwiej poprawić razem z nią, bo widać go w tym samym przeglądzie zmian. Korzysta z niego także edytor, który pokazuje opis po najechaniu na nazwę, więc czyta go każda osoba używająca twojego kodu, nawet jeśli nigdy nie otworzy wygenerowanej strony.

> Ścieżki skrócono do `/sciezka/...`.

---

## Jak to działa

`dart doc` generuje **statyczną witrynę HTML z dokumentacją publicznego API** pakietu na podstawie komentarzy dokumentacyjnych. To ten sam generator (*dartdoc*), którego używa pub.dev do budowania zakładki „API reference” każdego opublikowanego pakietu.

**Składnia:** `dart doc [arguments] [<directory>]`

Bez argumentu działa w bieżącym katalogu. Wynik trafia domyślnie do `doc/api/` (punkt wejścia: `doc/api/index.html`).

### Co jest dokumentowane

Dokumentowane jest **publiczne API**: biblioteki z `lib/` (ale nie z `lib/src/`, chyba że są eksportowane przez publiczną bibliotekę) oraz ich publiczne elementy — klasy, funkcje, pola. Elementy prywatne (z `_` na początku nazwy) i pliki z `bin/` czy `test/` są pomijane. Dlatego konwencja „implementacja w `lib/src/`, publiczne API przez `export`” (moduł 2.1) przekłada się bezpośrednio na dokumentację.

**Biblioteka** to w Darcie z grubsza jeden plik `.dart`, który można zaimportować. Publiczne API to wszystko, czego może użyć ktoś spoza pakietu.

### Komentarze dokumentacyjne

```dart
/// Kalkulator wykonujący proste działania.
///
/// Zobacz też [Kalkulator.dodaj].
///
/// ```dart
/// final k = Kalkulator();
/// print(k.dodaj(2, 3)); // 5
/// ```
class Kalkulator {
  /// Zwraca sumę [a] i [b].
  int dodaj(int a, int b) => a + b;
}
```

- Komentarz zaczyna się od `///` i stoi bezpośrednio nad deklaracją.
- **Pierwsze zdanie** to podsumowanie wyświetlane na listach — powinno być krótkie i kończyć się kropką; dalsze akapity oddziela pusty wiersz `///`.
- Treść to **Markdown** (listy, pogrubienia, bloki kodu).
- **`[Nazwa]`** w nawiasach kwadratowych to odwołanie do elementu kodu (klasy, metody, parametru) — w HTML staje się linkiem. Analizator i `dart doc` sprawdzają, czy odwołanie wskazuje istniejący element.

Dobry komentarz nie powtarza nazwy. „Zwraca sumę” przy metodzie `dodaj` niewiele wnosi; przydają się informacje, których nie widać w sygnaturze: co dzieje się dla pustej listy czy liczby ujemnej, jakie wyjątki można dostać, w jakich jednostkach jest wynik.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--output=<katalog>` | `-o` | Katalog wyjściowy. | `doc/api` |
| `--validate-links` | — | Dodatkowo sprawdza linki w wygenerowanej dokumentacji i ostrzega o zerwanych. Nie można łączyć z `--dry-run`. | wyłączone |
| `--dry-run` | — | Przeprowadza generację (wraz z ostrzeżeniami) bez zapisywania plików dokumentacji. | wyłączone |

### Plik `dartdoc_options.yaml`

Opcjonalny plik obok `pubspec.yaml` pozwala dostosować generowanie, np. pogrupować API w kategorie, dołączyć dodatkowe strony Markdown, wskazać, które biblioteki dokumentować, czy zmienić poziom wybranych ostrzeżeń. Brak pliku oznacza ustawienia domyślne. Opis opcji: <https://dart.dev/go/dartdoc-options-file>.

---

## Przykłady użycia

Przykłady dotyczą pakietu `my_pkg` utworzonego szablonem `package`, w którym `lib/my_pkg.dart` zawiera `export 'src/my_pkg_base.dart';`.

### Przykład 1 — generowanie dokumentacji

Komenda najpierw analizuje kod, potem zapisuje strony. Najważniejsze są ostatnie trzy wiersze: liczba ostrzeżeń, liczba udokumentowanych bibliotek i katalog z wynikiem.

```console
$ dart doc
Documenting my_pkg...
Discovering libraries...
Linking elements...
Precaching local docs for 138535 elements...
Initialized dartdoc with 52 libraries
Generating docs for library my_pkg.dart from package:my_pkg/my_pkg.dart...
Found 0 warnings and 0 errors.
Documented 1 public library in 2.6 seconds
Success! Docs generated into /sciezka/my_pkg/doc/api
```

`dart doc` analizuje 52 biblioteki (także SDK, żeby móc linkować np. do `String`), ale **dokumentuje 1 publiczną bibliotekę** — `my_pkg.dart`. Plik z `lib/src/` nie ma osobnej strony; jego klasy pojawiają się w dokumentacji `my_pkg`, bo są eksportowane.

Zawartość katalogu wyjściowego:

```console
$ ls doc/api
__404error.html  categories.json  index.html  index.json  my_pkg  search.html  static-assets
```

Otwórz `doc/api/index.html` w przeglądarce. Wyszukiwarka witryny wczytuje indeks z pliku `index.json`, a przeglądarki często blokują takie odczyty dla plików otwieranych bezpośrednio z dysku (`file://`). Jeśli wyszukiwanie nie działa, zaserwuj katalog przez lokalny serwer HTTP, np. `python3 -m http.server -d doc/api`.

### Przykład 2 — ostrzeżenia o nierozwiązanych odwołaniach

Dodajmy do komentarza odwołanie do nieistniejącej klasy: `/// Zobacz też [Kalkulator.dodaj] oraz [NieIstniejacaKlasa].`

```console
$ dart doc --dry-run
  warning: unresolved doc reference [NieIstniejacaKlasa]
    from my_pkg_base.Kalkulator: (file:///sciezka/my_pkg/lib/src/my_pkg_base.dart:9:7)
Found 1 warning and 0 errors.
$ echo $?
0
```

`--dry-run` to szybki sposób na sprawdzenie dokumentacji bez generowania plików. Ostrzeżenia nie zmieniają kodu wyjścia — sam `dart doc` w CI ich nie zatrzyma. Trzeba przeszukać wyjście (np. `dart doc --dry-run 2>&1 | grep -q "Found 0 warnings"`) albo włączyć lint `comment_references`, wtedy nierozwiązane odwołania zgłosi `dart analyze`. Jest to diagnostyka `info`, więc kod wyjścia zmieni się dopiero z `--fatal-infos` (moduł 4.1). Zapis plików przy `--dry-run` jest pomijany, ale pusty katalog `doc/api` zostaje utworzony.

### Przykład 3 — sprawdzanie linków

```console
$ dart doc --validate-links
Documenting my_pkg...
...
Generating docs for library my_pkg.dart from package:my_pkg/my_pkg.dart...
Validating links...
Found 0 warnings and 0 errors.
Documented 1 public library in 2.9 seconds
Success! Docs generated into /sciezka/my_pkg/doc/api
```

Połączenie z `--dry-run` jest niedozwolone:

```console
$ dart doc --dry-run --validate-links
'dart doc' can not validate links when dry-running.
...
$ echo $?
64
```

### Przykład 4 — inny katalog wyjściowy

```console
$ dart doc -o build/docs
```

Dokumentacja trafi do `build/docs/`. Przydatne, gdy CI publikuje dokumentację (np. na GitHub Pages) z katalogu artefaktów.

---

## Typowe pułapki

- **Commitowanie `doc/api/`.** To wygenerowane pliki — dodaj `doc/api/` do `.gitignore` (szablony `dart create` tego nie robią).
- **„Moja klasa nie ma dokumentacji”.** Klasa w `lib/src/`, której nie eksportuje żadna publiczna biblioteka, nie jest częścią publicznego API i nie zostanie udokumentowana.
- **Odwołania jako zwykły tekst.** Pisanie `` `dodaj` `` zamiast `[dodaj]` daje ładne formatowanie, ale bez linku i bez sprawdzania, czy element istnieje.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart doc` generuje witrynę HTML z publicznego API (biblioteki z `lib/` i to, co eksportują) na podstawie komentarzy `///`; domyślnie do `doc/api/`.
2. Komentarze dokumentacyjne to Markdown; pierwsze zdanie jest podsumowaniem, a `[Nazwa]` tworzy sprawdzany link do elementu kodu.
3. `--dry-run` pokazuje ostrzeżenia bez zapisu plików, `--validate-links` sprawdza linki (nie łączy się z `--dry-run`), `-o` zmienia katalog wyjściowy.
4. Ostrzeżenia nie zmieniają kodu wyjścia (`0`); błędne użycie flag daje `64`.
5. `dartdoc_options.yaml` jest opcjonalny i służy do dostosowania wyniku.

<!-- nawigacja -->

---

**Poprzedni moduł:** [Globalne narzędzia — dart pub global, install, installed, uninstall](../05-pakiety/03-globalne-narzedzia.md) · **Następny moduł:** [Narzędzia diagnostyczne — dart info i dart devtools](02-dart-info-devtools.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
