---
id: "2.1"
title: "Tworzenie projektów — dart create"
difficulty: "beginner"
section: "02-projekty"
prerequisites:
  - "Wprowadzenie i opcje globalne"
---

# 2.1 Tworzenie projektów — dart create

## Informacje o module

- **Poziom trudności:** beginner
- **Wymagania wstępne:** [Wprowadzenie i opcje globalne](../01-wprowadzenie/01-wprowadzenie-opcje-globalne.md)
- **Cele nauki:**
  1. Zrozumieć przeznaczenie komendy `dart create`, jej składnię oraz strukturę generowanego projektu.
  2. Wiedzieć, do czego służy każdy wygenerowany plik i jak `bin/`, `lib/` i `test/` współpracują ze sobą.
  3. Stosować opcje `-t`/`--template`, `--[no-]pub` oraz `--force` i znać ich wartości domyślne.
  4. Rozróżniać pięć szablonów (`console`, `cli`, `package`, `server-shelf`, `web`) i wybierać właściwy.
  5. Przewidzieć zachowanie `dart create` przy próbie utworzenia projektu w istniejącym katalogu.

Program w Darcie, który ma korzystać z bibliotek, mieć testy i dać się zbudować, musi być **pakietem**: katalogiem z plikiem `pubspec.yaml`, w którym zapisano jego nazwę i zależności, oraz z ustalonym układem podkatalogów. Narzędzia `dart` polegają na tym układzie, na przykład testów szukają w `test/`, a programów do uruchomienia w `bin/`.

Taki katalog można założyć ręcznie, ale łatwo coś pominąć. `dart create` robi to za ciebie i od razu pokazuje, jak autorzy Darta dzielą kod. W tym module utworzysz projekt, poznasz rolę każdego pliku i wybierzesz szablon dla innych rodzajów programów.

Układ nie jest sprawą gustu. Logika trzymana w `bin/` nie jest dostępna przez `package:`, więc testy i inne programy nie mają jak po nią sięgnąć bez obchodzenia tej umowy. Katalog nazwany inaczej, niż wymaga Dart, daje pakiet o innej nazwie niż folder i importy, które dziwią przy każdym czytaniu. Poprawianie tego po miesiącu oznacza przenoszenie plików i zmiany w wielu miejscach, a na początku kosztuje jedno polecenie z dobrze dobranym szablonem.

> Liczba pobieranych zależności i ich wersje zmieniają się w czasie, więc twoje wyjście może się od nich różnić.

---

## Jak to działa

Komenda `dart create` **tworzy nowy projekt Dart w oparciu o wybrany szablon**. Zamiast ręcznie zakładać katalogi i pisać od zera `pubspec.yaml`, otrzymujesz poprawnie skonfigurowany szkielet z przykładowym kodem, testem i konfiguracją analizatora.

**Składnia:**

```console
dart create [arguments] <directory>
```

Ostatni argument (`<directory>`) to nazwa katalogu, który zostanie utworzony. Z niej wyprowadzana jest **nazwa pakietu** (pole `name` w `pubspec.yaml`), która musi być poprawnym identyfikatorem Dart w konwencji `snake_case`. `snake_case` to małe litery ze słowami rozdzielonymi podkreśleniem. Nazwa pakietu pojawia się potem w kodzie, w instrukcjach `import`, dlatego obowiązują ją reguły identyfikatorów języka. `dart create` sam ją normalizuje — `dart create MojaApka` i `dart create moja-apka` utworzą katalogi o podanych nazwach, ale pakiet nazwie się `moja_apka`. Nazwy, których nie da się zamienić na identyfikator (np. `123abc`, słowo kluczowe `class`), są odrzucane komunikatem `"123abc" is not a valid Dart project name.`

### Struktura generowanego projektu i rola każdego pliku

Dla domyślnego szablonu `console`:

```
moja_apka/
├── pubspec.yaml              # manifest pakietu: nazwa, wersja, wymagany SDK, zależności
├── pubspec.lock              # (po pub get) dokładne wersje zależności — moduł 5.1
├── analysis_options.yaml     # konfiguracja analizatora i lintów — moduł 4.1
├── CHANGELOG.md              # historia zmian (ważna przy publikacji pakietu)
├── README.md
├── .gitignore                # ignoruje .dart_tool/ (build/ warto dopisać samodzielnie)
├── .dart_tool/               # (po pub get) pliki robocze narzędzi — nie commitujemy
├── bin/
│   └── moja_apka.dart        # punkt wejścia: funkcja main()
├── lib/
│   └── moja_apka.dart        # kod biblioteczny — logika programu
└── test/
    └── moja_apka_test.dart   # test jednostkowy logiki z lib/
```

`bin/` zawiera programy, czyli pliki z funkcją `main`, które da się uruchomić. `lib/` zawiera kod biblioteczny: funkcje i klasy bez `main`, z których korzystają programy i testy.

Wygenerowany kod pokazuje podział, do którego będziemy wracać — **cienki `bin/`, gruby `lib/`**:

```dart
// lib/moja_apka.dart — logika, którą da się przetestować
int calculate() {
  return 6 * 7;
}
```

```dart
// bin/moja_apka.dart — tylko „klej”: wywołuje logikę z lib/
import 'package:moja_apka/moja_apka.dart' as moja_apka;

void main(List<String> arguments) {
  print('Hello world: ${moja_apka.calculate()}!');
}
```

```dart
// test/moja_apka_test.dart — test importuje lib/, nie bin/
import 'package:moja_apka/moja_apka.dart';
import 'package:test/test.dart';

void main() {
  test('calculate', () {
    expect(calculate(), 42);
  });
}
```

W teście `test` nazywa przypadek testowy, a `expect` porównuje wynik z oczekiwaną wartością (więcej w module 4.4). `as moja_apka` w imporcie nadaje bibliotece przedrostek, dlatego wywołanie ma postać `moja_apka.calculate()`.

Import ma postać `package:moja_apka/...`: pliki z `lib/` są dostępne pod nazwą pakietu, a pliki z `bin/` i `test/` — nie. Dlatego logikę umieszcza się w `lib/`: wtedy mogą z niej korzystać zarówno `bin/`, jak i testy.

`pubspec.yaml` to manifest pakietu w formacie YAML, w którym o strukturze decydują wcięcia. Rozróżnia dwa rodzaje zależności: `dependencies` są potrzebne działającemu programowi, a `dev_dependencies` tylko tobie podczas pracy, na przykład do testów. Zapis `^1.9.0` to ograniczenie wersji, rozpisane w module 5.1. Wygenerowany plik (bez komentarzy) wygląda tak:

```yaml
name: moja_apka
description: A sample command-line application.
version: 1.0.0

environment:
  sdk: ^3.14.0          # projekt wymaga Darta >=3.14.0 <4.0.0

dependencies:
  path: ^1.9.0          # zależność potrzebna w czasie działania

dev_dependencies:
  lints: ^6.0.0         # zestaw reguł lintera (używany w analysis_options.yaml)
  test: ^1.25.6         # framework testów (dart test — moduł 4.4)
```

Ograniczenie `sdk: ^3.14.0` jest ustawiane na wersję SDK, którą tworzysz projekt, a więc wyklucza każdego, kto ma starszą. W aplikacji to nie przeszkadza; w publikowanym pakiecie obniż dolną granicę do najstarszej wersji, na której faktycznie uruchamiasz testy. Ograniczenie wpływa nie tylko na to, kto może użyć pakietu, ale też na **wersję języka** (language version), w której analizowany jest kod — do tego wrócimy przy `dart migrate` (moduł 4.5).

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--template` | `-t` | Wybiera szablon projektu (`console`, `cli`, `package`, `server-shelf`, `web`). | `console` |
| `--[no-]pub` | — | Czy po utworzeniu projektu uruchomić `pub get` (pobranie zależności); `--no-pub` pomija ten krok, np. gdy pracujesz offline. | włączona |
| `--force` | — | Wymusza wygenerowanie projektu, nawet gdy katalog docelowy już istnieje. | wyłączona |

### Dostępne szablony projektu

Szablon wybierasz według tego, jak program będzie używany: ktoś uruchamia go w terminalu, inny programista importuje go jako bibliotekę, klienci wysyłają do niego żądania HTTP albo ma działać w przeglądarce.

| Szablon | Do czego | Co generuje (pliki Dart) | Zależności |
|---------|----------|---------------------------|------------|
| `console` (domyślny) | prosty program konsolowy | `bin/`, `lib/`, `test/` | `path`; dev: `lints`, `test` |
| `cli` | narzędzie CLI z parsowaniem flag | tylko `bin/<nazwa>.dart` (bez `lib/` i `test/`) | `args`; dev: `lints`, `test` |
| `package` | biblioteka do współdzielenia/publikacji | `lib/<nazwa>.dart`, `lib/src/<nazwa>_base.dart`, `example/`, `test/` | dev: `lints`, `test` |
| `server-shelf` | serwer HTTP | `bin/server.dart`, `test/server_test.dart` oraz `Dockerfile` i `.dockerignore` | `shelf`, `shelf_router`; dev: `http`, `lints`, `test` |
| `web` | aplikacja w przeglądarce | `web/index.html`, `web/main.dart`, `web/styles.css` | `web`; dev: `build_runner`, `build_web_compilers`, `lints` |

Szablon `cli` zawiera gotowy przykład użycia pakietu `args` (`ArgParser` z flagami `--help`, `--verbose`, `--version`), więc nadaje się na początek własnego narzędzia. Nie ma katalogów `lib/` i `test/`, ale `test` jest już w `dev_dependencies`: pliki testów można dodać bez zmiany konfiguracji.

Parser ze szablonu to punkt wyjścia, nie gotowe rozwiązanie. Po nieznanej fladze wypisuje komunikat i pomoc, ale kończy się kodem `0`, więc skrypt uzna wywołanie za udane. Zanim oprzesz na nim własne narzędzie, ustaw w tym miejscu kod `64` (tak robi projekt w module 7.1).

W szablonie `package` widać konwencję `lib/src/`: wszystko w `lib/src/` jest **prywatną implementacją**, a publiczne API wystawia plik `lib/<nazwa>.dart` za pomocą `export 'src/...';`. To umowa, a nie blokada: import cudzego `lib/src/` się skompiluje, tylko analizator go zgłosi. Autor pakietu może jednak zmienić te pliki w dowolnej wersji.

Szablon `package` dopisuje też `pubspec.lock` do `.gitignore`. To plik z dokładnymi wersjami zależności; w bibliotece się go nie commituje, bo wersje dobiera dopiero projekt, który jej używa (moduł 5.1).

### Zachowanie przy istniejącym katalogu i flaga `--force`

- **Bez `--force`:** gdy katalog `<directory>` już istnieje (nawet pusty), `dart create` odmawia działania, wypisuje błąd z **pełną ścieżką** katalogu i kończy się kodem wyjścia `73`. Istniejąca zawartość nie jest modyfikowana.
- **Z `--force`:** generacja przebiega mimo to — pliki szablonu są zapisywane w istniejącym katalogu, **nadpisując** pliki o tych samych nazwach. Pozostałe pliki zostają nietknięte.

Odmowa jest domyślna, bo utraconej treści pliku nie da się odzyskać, jeśli nie ma jej w repozytorium. Kod `73` pozwala skryptowi odróżnić „katalog zajęty” od powodzenia.

---

## Przykłady użycia

### Przykład 1: Utworzenie projektu z domyślnego szablonu

Komenda wypisuje utworzone pliki, a potem sama uruchamia `pub get`, czyli pobiera zależności z internetowego repozytorium pakietów pub.dev. Na końcu podpowiada, co zrobić dalej.

```console
$ dart create moja_apka
Creating moja_apka using template console...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/moja_apka.dart
  lib/moja_apka.dart
  test/moja_apka_test.dart

Running pub get...
  Resolving dependencies...
  Downloading packages...
  Changed 50 dependencies!

Created project moja_apka in moja_apka! In order to get started, run the following commands:

  cd moja_apka
  dart run
```

Skąd 50 zależności, skoro `pubspec.yaml` wymienia tylko trzy? To **zależności przechodnie** — `test` potrzebuje wielu innych pakietów, a te kolejnych. Liczba zależy od aktualnych wersji pakietów.

Sprawdźmy, czy projekt działa:

```console
$ cd moja_apka
$ dart run
Hello world: 42!
```

`dart run` bez argumentów uruchamia plik `bin/<nazwa_pakietu>.dart` (moduł 3.1).

### Przykład 2: Szablon `cli` bez pobierania zależności

```console
$ dart create -t cli --no-pub moje_narzedzie
Creating moje_narzedzie using template cli...

  .gitignore
  analysis_options.yaml
  CHANGELOG.md
  pubspec.yaml
  README.md
  bin/moje_narzedzie.dart

Created project moje_narzedzie in moje_narzedzie! In order to get started, run the following commands:

  cd moje_narzedzie
  dart run bin/moje_narzedzie.dart
```

Brak sekcji „Running pub get...” to efekt `--no-pub`. Przed pierwszym uruchomieniem trzeba więc wykonać `dart pub get` (choć `dart run` zrobi to automatycznie, jeśli wykryje brak zależności).

`--no-pub` przydaje się bez dostępu do sieci i w skryptach, które pobierają zależności osobnym krokiem.

### Przykład 3: Konflikt istniejącego katalogu i flaga `--force`

```console
$ dart create moja_apka
Directory '/sciezka/do/biezacego/katalogu/moja_apka' already exists (use '--force' to force project generation).
$ echo $?
73

$ dart create --force moja_apka
Creating moja_apka using template console...
  ...
Created project moja_apka in moja_apka! ...
```

---

## Typowe pułapki

- **Rozjazd nazwy katalogu i pakietu.** Po `dart create MojaApka` katalog nazywa się `MojaApka`, ale importujesz `package:moja_apka/...`, a plik wejścia to `bin/moja_apka.dart`. Żeby uniknąć zamieszania, od razu nazywaj katalog w `snake_case`.
- **`--force` w katalogu z twoim kodem.** `--force` nadpisze m.in. `pubspec.yaml`, `README.md` i `bin/<nazwa>.dart` bez pytania. Przed użyciem zacommituj zmiany, żeby dało się je przywrócić.
- **Logika w `bin/`.** Kod umieszczony w `bin/` jest trudny do przetestowania, bo test nie może go zaimportować przez `package:`. Trzymaj w `bin/` tylko parsowanie argumentów i wywołanie funkcji z `lib/`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart create [arguments] <directory>` generuje szkielet projektu; z nazwy katalogu wyprowadzana jest nazwa pakietu (normalizowana do `snake_case`).
2. Wzorzec „cienki `bin/`, gruby `lib/`”: logika w `lib/` jest dostępna przez `package:<nazwa>/...` dla `bin/` i testów.
3. Szablon wybiera się flagą `-t`/`--template` (domyślnie `console`); `--pub` (domyślnie włączona) uruchamia `pub get`.
4. Istniejący katalog powoduje odmowę z kodem `73`; `--force` generuje projekt mimo to, nadpisując pliki szablonu.

<!-- nawigacja -->

---

**Poprzedni moduł:** [Wprowadzenie i opcje globalne](../01-wprowadzenie/01-wprowadzenie-opcje-globalne.md) · **Następny moduł:** [dart run — uruchamianie programów](../03-uruchamianie-kompilacja/01-dart-run.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
