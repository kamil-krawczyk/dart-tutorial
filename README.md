# Dart

Tutorial o języku Dart i tym, co można w nim zbudować: **od składni i typów, przez narzędzie `dart` i backend dla aplikacji Flutter, po wydajność, parsowanie, generowanie kodu i współpracę z kodem natywnym**. Dla osób, które programują już w innym języku.

Tutorial ma **149 modułów w 7 częściach**. Części 1 i 2 to wspólny fundament, część 3 to ścieżka aplikacyjna (backend), a części 4–7 to zaawansowany Dart obliczeniowy i systemowy. Numery modułów (np. 8.1) liczą się osobno w każdej części.

> **Informacja o sposobie powstania materiału:** Ten tutorial został przygotowany z asystą AI pod nadzorem merytorycznym autora. Przykłady kodu, testy oraz wyniki uruchomień zostały zweryfikowane w praktyce na Dart SDK 3.14. Mimo zachowania wysokiej staranności, zawsze warto podchodzić do materiałów z krytycznym spojrzeniem inżyniera — szczególnie przy wdrażaniu opisanych wzorców w środowiskach produkcyjnych.

## Spis treści

1. [Język Dart](#część-1-język-dart)
2. [Narzędzie `dart` (CLI)](#część-2-narzędzie-dart-cli)
3. [Backend dla aplikacji Flutter](#część-3-backend-dla-aplikacji-flutter)
4. [Debugowanie, profilowanie i wydajność](#część-4-debugowanie-profilowanie-i-wydajność)
5. [Parsowanie danych: tekst, binaria, strumienie](#część-5-parsowanie-danych-tekst-binaria-strumienie)
6. [Generowanie kodu](#część-6-generowanie-kodu)
7. [FFI i integracja natywna](#część-7-ffi-i-integracja-natywna)

## Część 1. Język Dart

Dla osób, które programują w innym języku i chcą dobrze poznać Darta, na przykład przed nauką **Fluttera**. Nie tłumaczy, czym jest pętla czy funkcja. Skupia się na tym, jak Dart działa i dlaczego właśnie tak, oraz na miejscach, w których zawodzą nawyki z innych języków: modelu pamięci, null safety, klasach i mixinach, wyjątkach, `async`/`await`, strumieniach i isolate'ach.

Wszystkie przykłady są zweryfikowane na **Dart SDK 3.14** — każdy blok kodu kompiluje się, uruchamia i wypisuje dokładnie to, co podano w komentarzu `// Oczekiwane wyjście:`.

### Jak korzystać

1. Zainstaluj Darta (osobno albo razem z Flutterem — Flutter zawiera SDK Darta) i sprawdź wersję: `dart --version` (wymagane 3.14 lub nowsze).
2. Zacznij od modułów 0.1 i 0.2 — przegląd języka oraz narzędzia.
3. Każdy przykład skopiuj do pliku i uruchom: `dart run przyklad.dart`. Przykłady z asercjami uruchamiaj z flagą `--enable-asserts`. Bez instalacji możesz też użyć [DartPad](https://dartpad.dev).
4. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań. Szczególnie te typu „Przewidź wynik” i „Znajdź błąd” — celują w nawyki przeniesione z innych języków.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze cechy tematu i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja z innych języków prowadzi do błędu |
| **We Flutterze** | Dlaczego dana cecha języka ma znaczenie przy pisaniu aplikacji we Flutterze |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Dart w pigułce](01-jezyk/00-start/01-dart-w-pigulce.md) | beginner | Przegląd języka: model pamięci, typy, błędy, klasy, współbieżność, pakiety — i gdzie w części 1 każdy temat jest omówiony. |
| 0.2 | [Narzędzia i struktura projektu](01-jezyk/00-start/02-narzedzia-i-projekt.md) | beginner | `dart create`, `run`, `compile exe`, `analyze`, `format`, `test`, `fix`, `migrate` i `pubspec.yaml`. |

### 1. Podstawy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Zmienne i typy danych](01-jezyk/01-basics/01-variables-types.md) | beginner | `var`, `final`, `const`, `late`, liczby, referencje zamiast wartości, brak zero values. |
| 1.2 | [Operatory](01-jezyk/01-basics/02-operators.md) | beginner | Operatory i ich priorytety, `/` kontra `~/`, `%`, kaskady i spread. |
| 1.3 | [Null safety](01-jezyk/01-basics/03-null-safety.md) | beginner | Typy nullable zamiast `nil`, operatory null-aware, promocja typów. |
| 1.4 | [Napisy i Unicode](01-jezyk/01-basics/04-strings.md) | beginner | UTF-16 zamiast UTF-8, `runes`, interpolacja, `StringBuffer`, porównywanie i formatowanie. |
| 1.5 | [Kolekcje: List, Set, Map i Iterable](01-jezyk/01-basics/05-collections.md) | beginner | Kolekcje i semantyka referencji, leniwe `Iterable`, collection if/for, sortowanie. |

### 2. Przepływ sterowania
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Instrukcje warunkowe i pętle](01-jezyk/02-control-flow/01-conditionals-loops.md) | beginner | `if`, `for`, `for-in`, `while`, etykiety i iterowanie z indeksem. |
| 2.2 | [Switch i dopasowywanie wzorców](01-jezyk/02-control-flow/02-switch-patterns.md) | beginner | Instrukcja i wyrażenie `switch`, wzorce stałe, relacyjne i logiczne, `when`. |

### 3. Funkcje
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Deklaracje funkcji i parametry](01-jezyk/03-functions/01-declarations-params.md) | beginner | Parametry nazwane, opcjonalne i domyślne, przekazywanie argumentów przez referencję. |
| 3.2 | [Funkcje anonimowe, typy funkcyjne i typedef](01-jezyk/03-functions/02-lambdas-typedef.md) | intermediate | Lambdy, tear-offy, typy funkcyjne, `typedef` jako alias. |
| 3.3 | [Domknięcia i funkcje wyższego rzędu](01-jezyk/03-functions/03-closures-hof.md) | intermediate | Domknięcia, funkcje wyższego rzędu, typowe wzorce. |
| 3.4 | [Generatory synchroniczne (sync*)](01-jezyk/03-functions/04-generators.md) | intermediate | `sync*` i `yield`, leniwe sekwencje i ich pułapki. |

### 4. Błędy
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Wyjątki i obsługa błędów](01-jezyk/04-errors/01-exceptions.md) | intermediate | `throw`, `try`/`catch`/`finally`, `Exception` kontra `Error` — co łapać, a czego nie. |
| 4.2 | [Asercje](01-jezyk/04-errors/02-assert.md) | beginner | `assert`, kiedy działa i czym różni się od walidacji. |

### 5. Programowanie obiektowe
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Klasy i konstruktory](01-jezyk/05-oop/01-classes-constructors.md) | intermediate | Klasy zamiast struktur, konstruktory zamiast `NewX`, konstruktory główne (Dart 3.13). |
| 5.2 | [Dziedziczenie, interfejsy i równość obiektów](01-jezyk/05-oop/02-inheritance.md) | intermediate | `extends`, interfejsy nominalne, klasy abstrakcyjne, `==` i `hashCode`. |
| 5.3 | [Mixiny](01-jezyk/05-oop/03-mixins.md) | intermediate | Wielokrotne użycie kodu przez `with`, linearyzacja, kompozycja. |
| 5.4 | [Typy wyliczeniowe (enum)](01-jezyk/05-oop/04-enums.md) | intermediate | Enumy z polami, konstruktorami i metodami. |
| 5.5 | [Modyfikatory klas i klasy zapieczętowane](01-jezyk/05-oop/05-class-modifiers.md) | intermediate | `sealed`, `final`, `base`, `interface` — sumy typów z kontrolą wyczerpywalności. |

### 6. Generyki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Klasy generyczne](01-jezyk/06-generics/01-generic-classes.md) | intermediate | Klasy generyczne i reifikacja typów. |
| 6.2 | [Metody generyczne, ograniczenia i wariancja](01-jezyk/06-generics/02-methods-constraints.md) | intermediate | Metody z własnymi parametrami typu, ograniczenia, kowariancja. |

### 7. Rekordy i wzorce
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Rekordy i dopasowywanie wzorców](01-jezyk/07-records-patterns/01-records-patterns.md) | intermediate | Rekordy, destrukturyzacja, wszystkie rodzaje wzorców, if-case. |

### 8. Asynchroniczność i współbieżność
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 8.1 | [Event loop, Future i async/await](01-jezyk/08-async/01-async-await.md) | advanced | Pętla zdarzeń, `Future`, `async`/`await`, `Future.wait`, brak anulowania. |
| 8.2 | [Strumienie (Stream) i async*](01-jezyk/08-async/02-streams.md) | advanced | Strumienie, `StreamController`, generatory `async*`. |
| 8.3 | [Błędy w kodzie asynchronicznym](01-jezyk/08-async/03-async-errors.md) | advanced | Nieobsłużone błędy, `unawaited`, błędy w `Future.wait` i strumieniach. |
| 8.4 | [Isolate'y — prawdziwa równoległość](01-jezyk/08-async/04-isolates.md) | advanced | Isolate'y bez współdzielonej pamięci i komunikacja przez porty. |

### 9. Biblioteki i rozszerzenia
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 9.1 | [Biblioteki, pakiety i widoczność](01-jezyk/09-libraries/01-libraries-packages.md) | intermediate | Biblioteka = plik, prywatność `_`, importy, pakiety i `pubspec.yaml`, adnotacje. |
| 9.2 | [Rozszerzenia: extension methods i extension types](01-jezyk/09-libraries/02-extensions.md) | advanced | Metody dla cudzych typów i zerokosztowe opakowania typów. |

### 10. Biblioteka standardowa
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 10.1 | [dart:core — liczby, daty, Uri i wyrażenia regularne](01-jezyk/10-standard-library/01-dart-core.md) | intermediate | Parsowanie liczb, `BigInt`, `DateTime` i strefy czasowe, `Uri`, `RegExp`. |
| 10.2 | [dart:collection](01-jezyk/10-standard-library/02-dart-collection.md) | intermediate | `Queue`, `SplayTreeMap`, `LinkedHashMap`, widoki niemodyfikowalne. |
| 10.3 | [dart:async — Timer, Zone i kontrola przepływu](01-jezyk/10-standard-library/03-dart-async.md) | advanced | `Timer`, strefy, przeciwciśnienie (backpressure) w strumieniach. |
| 10.4 | [dart:io — pliki, procesy i sieć](01-jezyk/10-standard-library/04-dart-io.md) | advanced | Pliki, procesy, HTTP i TCP. |
| 10.5 | [dart:convert — JSON i kodowania](01-jezyk/10-standard-library/05-dart-convert.md) | intermediate | JSON bez tagów struktur, walidacja wzorcami, UTF-8, Base64. |
| 10.6 | [dart:math i dart:typed_data](01-jezyk/10-standard-library/06-dart-math-typed.md) | intermediate | Liczby losowe, dane binarne, kolejność bajtów. |

### 11–13. Praktyka i dalsze kroki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 11.1 | [Testowanie z package:test](01-jezyk/11-testing/01-testing.md) | intermediate | Testy jednostkowe, asynchroniczne i tabelaryczne, atrapy. |
| 12.1 | [Projekt końcowy: narzędzie CLI](01-jezyk/12-project/01-capstone.md) | advanced | Kompletne narzędzie łączące pliki, strumienie, wzorce, JSON, isolate'y i testy. |
| 13.1 | [Od Darta do Fluttera](01-jezyk/13-next/01-dart-to-flutter.md) | intermediate | Które cechy Darta Flutter wykorzystuje najmocniej i jak zacząć. |

## Część 2. Narzędzie `dart` (CLI)

Praktyczne omówienie **narzędzia wiersza poleceń `dart`** dostarczanego z Dart SDK: opcje globalne, wszystkie komendy i ich najważniejsze podkomendy — od utworzenia projektu, przez testy i kontrolę jakości, po kompilację, publikację i instalację narzędzi.

**Dla kogo.** Dla osób, które programują i chcą poznać narzędzia Darta, także jeśli dopiero zaczynają pracę lub studiują. Potrzebujesz terminala i zainstalowanego Dart SDK. Pojęcia związane z narzędziami są wyjaśniane przy pierwszym użyciu; przykłady kodu są krótkie, a sam język opisuje część 1.

> **Wersja SDK:** Wszystkie komendy, flagi i przykłady wyjścia odnoszą się do **Dart SDK 3.14** i pochodzą z faktycznego uruchomienia na wersji **3.14.0**; przykłady sprawdzono ponownie na **3.14.2** (macOS), a to, co dotyczy Linuksa, w kontenerze z Linuksem. Przy innej wersji SDK lub innym systemie wyjście może się nieznacznie różnić (numery wersji pakietów, ścieżki, dodatkowe flagi). W razie wątpliwości sprawdź `dart help <komenda>`.

### Jak korzystać

- Moduły są ułożone tak, że każdy korzysta tylko z wiedzy z wcześniejszych. Najlepiej przechodzić je po kolei, wpisując komendy samodzielnie w terminalu.
- Każdy moduł ma tę samą strukturę: **cele nauki → wyjaśnienie → przykłady z prawdziwym wyjściem → typowe pułapki → podsumowanie**.
- Przykładowe wyjścia są prawdziwe; ścieżki zastąpiono `/sciezka/...`, a tokeny `<TOKEN>`.
- Moduł 7.1 łączy wszystko w jeden projekt — możesz zajrzeć do niego na początku, żeby zobaczyć, dokąd zmierzasz.

### 1. Wprowadzenie

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Wprowadzenie i opcje globalne](02-cli/01-wprowadzenie/01-wprowadzenie-opcje-globalne.md) | beginner | Składnia wywołań `dart`, sześć opcji globalnych, `dart --version`, `dart help` i ukryte flagi (`dart help -v`), kody wyjścia. |

### 2. Projekty

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Tworzenie projektów — dart create](02-cli/02-projekty/01-dart-create.md) | beginner | Struktura projektu i rola każdego pliku, wzorzec „cienki `bin/`, gruby `lib/`”, pięć szablonów, `--force` i `--[no-]pub`. |

### 3. Uruchamianie, kompilacja i budowanie

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [dart run — uruchamianie programów](02-cli/03-uruchamianie-kompilacja/01-dart-run.md) | intermediate | JIT, uruchamianie plików i pakietów (lokalnych i zdalnych), asercje, `-D`, `-e`, `--observe`, kody wyjścia 254/255. |
| 3.2 | [dart compile — kompilacja do różnych formatów](02-cli/03-uruchamianie-kompilacja/02-dart-compile.md) | intermediate | JIT vs AOT, sześć formatów wyjściowych z porównaniem rozmiarów, nazwy i położenie wyników, kompilacja na Linuksa (`--target-os`). |
| 3.3 | [Budowanie aplikacji — dart build](02-cli/03-uruchamianie-kompilacja/03-dart-build.md) | intermediate | Zasoby kodu i haki budowania (`hook/build.dart`), `dart build cli`, paczka `bundle/`, różnice względem `dart compile`. |

### 4. Jakość kodu

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [dart analyze — analiza statyczna kodu](02-cli/04-jakosc-kodu/01-dart-analyze.md) | intermediate | Poziomy ważności, kody wyjścia 0–3, konfiguracja `analysis_options.yaml`, `// ignore:`, `--format=json\|machine` dla CI. |
| 4.2 | [dart format — formatowanie kodu](02-cli/04-jakosc-kodu/02-dart-format.md) | intermediate | Styl tall i automatyczne przecinki końcowe, wpływ wersji języka, konfiguracja `formatter:`, sprawdzanie w CI. |
| 4.3 | [dart fix — automatyczne poprawki](02-cli/04-jakosc-kodu/03-dart-fix.md) | intermediate | `--dry-run`, `--apply`, `--code`, wpływ konfiguracji lintów, bezpieczny przepływ masowych poprawek. |
| 4.4 | [dart test — uruchamianie testów](02-cli/04-jakosc-kodu/04-dart-test.md) | intermediate | Czytanie wyników, wybór testów po nazwie i tagach, `dart_test.yaml`, współbieżność, reportery, pokrycie kodu. |
| 4.5 | [dart migrate — migracja do nowszej wersji SDK](02-cli/04-jakosc-kodu/05-dart-migrate.md) | intermediate | **Nowość w 3.14.** Wersja języka pakietu, kroki `prepare`/`bump`/`cleanup`, `--target-sdk`. |

### 5. Pakiety

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [dart pub — podstawy zarządzania pakietami](02-cli/05-pakiety/01-dart-pub-podstawy.md) | intermediate | Wersjonowanie semantyczne i ograniczenia, `pubspec.yaml` vs `pubspec.lock`, zależności przechodnie, `get`/`add`/`upgrade`/`outdated`/`deps`, `--enforce-lockfile`. |
| 5.2 | [dart pub — zaawansowane podkomendy](02-cli/05-pakiety/02-dart-pub-zaawansowane.md) | advanced | Pamięć podręczna, publikacja i `.pubignore`, `bump`, `unpack`, uwierzytelnianie (`login`, `token`), przestrzenie robocze (monorepo). |
| 5.3 | [Globalne narzędzia — dart pub global, install, installed, uninstall](02-cli/05-pakiety/03-globalne-narzedzia.md) | advanced | Dwa mechanizmy instalacji i ich techniczne różnice, sekcja `executables`, deskryptory źródeł, `PATH`. |

### 6. Narzędzia deweloperskie

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [dart doc — generowanie dokumentacji API](02-cli/06-narzedzia-deweloperskie/01-dart-doc.md) | intermediate | Komentarze `///` i odwołania `[Nazwa]`, publiczne API, ostrzeżenia, `--dry-run`, `--validate-links`. |
| 6.2 | [Narzędzia diagnostyczne — dart info i dart devtools](02-cli/06-narzedzia-deweloperskie/02-dart-info-devtools.md) | intermediate | `dart info` i maskowanie danych, DevTools, łączenie z programem przez VM Service. |

### 7. Projekt końcowy

| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Projekt końcowy — pełny cykl życia narzędzia CLI](02-cli/07-projekt-koncowy/01-projekt-koncowy.md) | intermediate | Narzędzie `slowa` od `dart create` do `dart install`: testy, bramka jakości, dokumentacja, kompilacja, potok CI oraz ściągawka komend. |

## Część 3. Backend dla aplikacji Flutter

Dla osób, które znają Darta (na przykład z [części 1](#część-1-język-dart)) i chcą zbudować **własny backend dla aplikacji Flutter**: z REST API, bazą danych SQLite, logowaniem, szyfrowaniem TLS, aktualizacjami na żywo przez WebSocket, synchronizacją offline i powiadomieniami. Nie powtarza podstaw języka, tylko odsyła do odpowiednich modułów części 1. Wyjaśnia za to od zera wszystko, co dotyczy backendu, i skupia się na pułapkach: blokowaniu pętli zdarzeń, bezpieczeństwie i zachowaniu klientów mobilnych w słabej sieci.

Wszystkie przykłady są zweryfikowane na **Dart SDK 3.14**. Każdy blok kodu kompiluje się i uruchamia, każde `// Oczekiwane wyjście:` i każda pokazana odpowiedź serwera pochodzą z prawdziwego uruchomienia.

### Wszystko na jednym komputerze

Tę część przechodzisz w całości na `localhost`. Nie potrzebujesz telefonu, emulatora ani kont w Google, Apple czy Firebase. Tam, gdzie produkcja wymaga zewnętrznych usług (logowanie przez Google i Apple, powiadomienia push), ćwiczenia korzystają z lokalnych odpowiedników, a różnice opisują ramki **„W produkcji”**.

| Narzędzie | Status |
|-----------|--------|
| Dart SDK 3.14+, `curl` | wymagane |
| `sqlite3` (CLI) | zalecane (na macOS jest w systemie) |
| `openssl` | od modułu 4.1 (na macOS i Linuksie zwykle jest w systemie) |
| Flutter SDK | opcjonalny, tylko moduł 9.2 |
| `jq` | opcjonalny, tylko moduł 9.2 (`tool/local_config.sh`; na macOS 15+ jest w systemie) |
| Docker albo Podman | opcjonalny, tylko część modułu 8.3 |

### Projekt: tablica zadań

Przez całą tę część budujesz jeden projekt, **tablicę zadań** (`taskboard`): użytkownicy zakładają projekty, a w nich zadania. To monorepo oparte na pub workspaces:

```
taskboard/
└── packages/
    ├── taskboard_shared/   ← modele, walidacja, protokół (czysty Dart, bez dart:io i Fluttera)
    ├── taskboard_server/   ← serwer: shelf + SQLite
    ├── taskboard_client/   ← klient wiersza poleceń do ćwiczeń
    ├── taskboard_idp/      ← minimalny lokalny dostawca tożsamości OIDC (od modułu 4.4)
    └── taskboard_app/      ← minimalna aplikacja Flutter, desktop lub web (moduł 9.2)
```

Identyfikatory w kodzie projektu są po angielsku, a komentarze, komunikaty i krótkie przykłady w modułach po polsku.

### Jak korzystać

1. Zacznij od modułów 0.1–0.3. Przygotowują środowisko i szkielet projektu.
2. Krótkie przykłady uruchamiasz w projekcie-brudnopisie `proba` (moduł 0.2). Pliki tablicy zadań mają w pierwszej linii komentarz `// Plik: ścieżka`. Gdy moduł zmienia plik, który już znasz, tekst pokazuje tylko zmiany, a aktualna wersja całego pliku czeka w rozwijanym bloku pod nimi.
3. Przykłady HTTP mają postać „komenda `curl` + dokładna odpowiedź”. Nagłówki zmienne w czasie, jak `date`, będą u ciebie inne.
4. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań. Wiele z nich rozbudowuje tablicę zadań.

#### Jak testować przykłady

| Narzędzie | Od kiedy | Do czego |
|-----------|----------|----------|
| `curl -i` | od początku | każde żądanie HTTP, z podglądem statusu i nagłówków |
| Klient CLI (`taskboard_client`) | moduł 0.3, kilku użytkowników od 3.4, WebSockety od 5.1 | scenariusze wieloetapowe i połączenia na żywo |
| `dart test` | rozwiązania od początku, cała sekcja 7 | automatyczne sprawdzanie ćwiczeń |
| Aplikacja Flutter na hoście | moduł 9.2 | demonstracja całości |

Przykłady w modułach 1–3 i większość ćwiczeń po module 4.1 używają zwykłego HTTP, żeby komendy `curl` były krótkie i czytelne. Serwer ma przełącznik TLS, a projekt końcowy działa domyślnie po HTTPS.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze elementy tematu i to, co może zaskoczyć, w jednej tabeli do szybkiego powrotu |
| **Pułapka** | Miejsce, w którym intuicja prowadzi do błędu |
| **We Flutterze** | Jak temat wygląda po stronie aplikacji, także na telefonie (tylko notka, bez ćwiczenia) |
| **W produkcji** | Czym prawdziwe wdrożenie różni się od wersji ćwiczeniowej |
| `// Plik: ścieżka` | Plik projektu tablicy zadań, ścieżka względem katalogu `taskboard/` |
| blok `diff` | Zmiany w pliku znanym z wcześniejszego modułu: linie z `+` dochodzą, z `-` znikają, reszta to kontekst. Pełny plik po zmianach jest pod diffem, w rozwijanym bloku „Pełny plik po zmianach” |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |

Moduły oznaczone *(opcjonalny)* można pominąć bez straty dla głównego wątku.

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Backend w Darcie w pigułce](03-backend/00-start/01-backend-w-pigulce.md) | beginner | Pętla zdarzeń w serwerze i co ją blokuje, ekosystem (shelf, Dart Frog, Serverpod, Firebase), mapa części. |
| 0.2 | [Narzędzia i środowisko](03-backend/00-start/02-narzedzia-i-srodowisko.md) | beginner | `curl`, zmienne środowiskowe, adres nasłuchu, zajęte porty, hot reload serwera, `sqlite3` CLI. |
| 0.3 | [Monorepo i wspólny kod](03-backend/00-start/03-monorepo-i-wspolny-kod.md) | beginner | Pub workspaces, pakiet wspólny bez `dart:io`, szkielet tablicy zadań: serwer, klient CLI, testy. |

### 1. HTTP od podstaw
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Model shelf: Handler, Request, Response](03-backend/01-http/01-model-shelf.md) | beginner | Handler jako funkcja, niezmienny `Request`, `request.context`, treść czytana tylko raz. |
| 1.2 | [Pipeline i middleware](03-backend/01-http/02-pipeline-middleware.md) | intermediate | Middleware jako funkcja wyższego rzędu, kolejność warstw, identyfikator żądania, pomiar czasu. |
| 1.3 | [Routing](03-backend/01-http/03-routing.md) | beginner | `shelf_router`: parametry ścieżki i zapytania, `mount`, 404 i 405, pliki statyczne. |

### 2. REST i JSON API
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Projektowanie REST API](03-backend/02-rest/01-projektowanie-rest.md) | intermediate | Zasoby, metody, kody statusu, idempotencja, paginacja, filtrowanie, `ETag`. |
| 2.2 | [Modele i JSON we wspólnym pakiecie](03-backend/02-rest/02-modele-json.md) | intermediate | Ręczny JSON kontra `json_serializable`, daty, `null` kontra brak pola w `PATCH`. |
| 2.3 | [Walidacja i obsługa błędów](03-backend/02-rest/03-walidacja-bledy.md) | intermediate | Walidacja w `shared` i ponownie na serwerze, `sealed class ApiError`, Problem Details (RFC 9457). |
| 2.4 | [Dokumentacja API: OpenAPI](03-backend/02-rest/04-openapi.md) | intermediate | Opis API jako kontrakt, generowanie i serwowanie specyfikacji. |
| 2.5 | [Pliki i zewnętrzne API](03-backend/02-rest/05-pliki-zewnetrzne-api.md) | intermediate | Upload multipart, limity rozmiaru, miniatury; `package:http` z timeoutem. |

### 3. Bazy danych: SQLite
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [`package:sqlite3`](03-backend/03-sqlite/01-sqlite3.md) | intermediate | Prepared statements, parametry kontra SQL injection, typy, `ResultSet`. |
| 3.2 | [Schemat i migracje](03-backend/03-sqlite/02-migracje.md) | intermediate | `PRAGMA user_version`, migracje jako lista, klucze obce, tabele `STRICT`. |
| 3.3 | [Repozytorium i transakcje](03-backend/03-sqlite/03-repozytorium.md) | intermediate | Mapowanie wierszy na modele, `BEGIN IMMEDIATE`, baza w pamięci w testach. |
| 3.4 | [Optimistic locking](03-backend/03-sqlite/04-optimistic-locking.md) | intermediate | Kolumna `version` i `409 Conflict` przy równoczesnej edycji. |
| 3.5 | [Współbieżność i wydajność](03-backend/03-sqlite/05-wydajnosc.md) | advanced | Synchroniczne API a pętla zdarzeń, WAL, `busy_timeout`, isolate, indeksy, FTS5. |
| 3.6 | [Przegląd: Drift](03-backend/03-sqlite/06-drift.md) *(opcjonalny)* | intermediate | Kiedy biblioteka z typowanymi zapytaniami zamiast czystego SQL-a. |

### 4. Uwierzytelnianie i bezpieczeństwo
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [TLS: szyfrowanie transportu](03-backend/04-security/01-tls.md) | advanced | Własne CA, certyfikaty z SAN, `SecurityContext`, `wss://`, diagnostyka, HSTS, mTLS. |
| 4.2 | [Hasła i konta](03-backend/04-security/02-hasla-konta.md) | advanced | Argon2id/PBKDF2, rejestracja, weryfikacja e-maila, reset hasła, limit prób logowania. |
| 4.3 | [Tokeny dla aplikacji](03-backend/04-security/03-tokeny.md) | advanced | Access i rotowany refresh token, sesje per urządzenie, wylogowanie, unieważnianie. |
| 4.4 | [Logowanie przez zewnętrznego dostawcę (OIDC)](03-backend/04-security/04-oidc.md) | advanced | Lokalny dostawca tożsamości, JWKS, weryfikacja ID tokenu; Google i Apple w produkcji. |
| 4.5 | [Autoryzacja](03-backend/04-security/05-autoryzacja.md) | intermediate | Role w projekcie, sprawdzanie właściciela zasobu (IDOR), klucze API. |
| 4.6 | [Bezpieczeństwo w praktyce](03-backend/04-security/06-bezpieczenstwo-w-praktyce.md) | intermediate | Rate limiting, nagłówki bezpieczeństwa, sekrety, audyt zależności, CORS, CSRF, XSS. |

### 5. Dane na żywo
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Podstawy WebSocket](03-backend/05-live/01-websocket.md) | intermediate | `shelf_web_socket`, klient `web_socket_channel`, ping, kody zamknięcia. |
| 5.2 | [Protokół wiadomości w `shared`](03-backend/05-live/02-protokol.md) | intermediate | Koperta JSON z typem, wiadomości jako `sealed class`, wersjonowanie protokołu. |
| 5.3 | [Rozgłaszanie i stan połączeń](03-backend/05-live/03-rozglaszanie.md) | advanced | Pokoje, zmiany z REST do WebSocket, auth przy połączeniu, `Origin`, wolni klienci. |
| 5.4 | [Ponowne łączenie i nadrabianie](03-backend/05-live/04-nadrabianie.md) | advanced | Numery sekwencyjne zdarzeń, resynchronizacja, reconnect z backoffem. |
| 5.5 | [Server-Sent Events](03-backend/05-live/05-sse.md) *(opcjonalny)* | intermediate | Prostsza alternatywa dla przepływu od serwera do klienta. |

### 6. Klienci aplikacyjni: niestabilna sieć i stare wersje
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Wersjonowanie API i wymuszanie aktualizacji](03-backend/06-apps/01-wersjonowanie.md) | intermediate | `X-App-Version`, zmiany wstecznie zgodne, minimalna wersja aplikacji. |
| 6.2 | [Offline i synchronizacja](03-backend/06-apps/02-synchronizacja.md) | advanced | Synchronizacja przyrostowa, tombstones, rozwiązywanie konfliktów. |
| 6.3 | [Idempotencja i ponawianie](03-backend/06-apps/03-idempotencja.md) | advanced | `Idempotency-Key`, retry z timeoutem, middleware „chaos” w trybie deweloperskim. |
| 6.4 | [Powiadomienia poza aplikacją](03-backend/06-apps/04-powiadomienia.md) | advanced | Wzorzec outbox, wysyłka w tle, interfejs `Notifier`; FCM i APNs w produkcji. |

### 7. Testowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 7.1 | [Testy handlerów i repozytoriów](03-backend/07-testing/01-testy-jednostkowe.md) | intermediate | Handler bez sieci, baza w pamięci, testy middleware i auth, atrapy. |
| 7.2 | [Testy integracyjne](03-backend/07-testing/02-testy-integracyjne.md) | advanced | Serwer na porcie `0`, klient z `shared`, WebSockety, synchronizacja, testy pod „chaosem”. |

### 8. Produkcja
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 8.1 | [Logi, monitoring i zamykanie](03-backend/08-production/01-logi-zamykanie.md) | intermediate | Logi strukturalne, log audytowy, health check, graceful shutdown. |
| 8.2 | [Wiele rdzeni](03-backend/08-production/02-wiele-rdzeni.md) *(opcjonalny)* | advanced | `bind(shared: true)` i jego ograniczenia przy SQLite i WebSocketach. |
| 8.3 | [Wdrożenie](03-backend/08-production/03-wdrozenie.md) | advanced | `dart build cli`, TLS w produkcji, Let's Encrypt, kopie zapasowe SQLite, obraz kontenera. |

### 9–10. Projekt końcowy i dalsze kroki
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 9.1 | [Backend tablicy zadań](03-backend/09-capstone/01-backend.md) | advanced | Wszystko razem po HTTPS, przegląd architektury, lista kontrolna bezpieczeństwa. |
| 9.2 | [Podłączenie aplikacji Flutter](03-backend/09-capstone/02-aplikacja-flutter.md) *(opcjonalny)* | intermediate | Aplikacja desktop lub web na hoście: klient API, tokeny, WebSocket, synchronizacja. |
| 10.1 | [Co dalej](03-backend/10-next/01-co-dalej.md) | beginner | Serverpod, Dart Frog, PostgreSQL, zewnętrzni dostawcy tożsamości, gRPC, prawdziwe urządzenia. |

## Część 4. Debugowanie, profilowanie i wydajność

Dla zaawansowanych programistów, którzy używają Darta jako **backendu obliczeniowego i parsującego** dla aplikacji graficznych: rasteryzacja, filtry obrazu, geometria, parsowanie dużych plików. Skupia się na tym, czego nie pokrywają poprzednie części: debugowaniu na poziomie maszyny wirtualnej, rzetelnym mierzeniu, profilowaniu CPU, pamięci i osi czasu oraz na tym, jak Dart VM wykonuje kod i jak pisać kod, który da się dobrze skompilować.

Ta część zakłada znajomość języka z [części 1](#część-1-język-dart) i narzędzia `dart` z [części 2](#część-2-narzędzie-dart-cli). Nie powtarza ich, tylko linkuje do odpowiednich modułów.

Każdy blok kodu kompiluje się i uruchamia. Wyniki deterministyczne podano pod `// Oczekiwane wyjście:`, a czasy, adresy i liczby próbek pod `// Przykładowe wyjście (zależy od maszyny):`. Te drugie również pochodzą z prawdziwych uruchomień, ale na twojej maszynie liczby będą inne. Porównuj stosunki, nie wartości bezwzględne.

### Środowisko

- Przykłady sprawdzono na **macOS (Apple Silicon, arm64)** z **Dart SDK 3.14.2** z Homebrew. Maszyna: Apple A18 Pro, 2 rdzenie wydajnościowe + 4 energooszczędne, 8 GB RAM.
- Narzędzia systemowe pochodzą z macOS i Xcode Command Line Tools (`lldb`, `xcrun xctrace`, `sample`, `atos`, `nm`, `clang`). Pozostałe uruchamiane są doraźnie przez `nix-shell -p <pakiet>` (np. `llvm` dla `llvm-symbolizer`, `flamegraph`, `zig` do kompilacji C pod Linuksa), bez instalowania czegokolwiek na stałe.
- Platformy docelowe to **macOS i Linux** (arm64 i x86_64). Programy dla Linuksa powstają na Macu przez kompilację skrośną (`dart compile exe --target-os linux --target-arch arm64|x64`). Uruchamiane są w kontenerach Podman Linux arm64 (`podman run --platform linux/arm64 ...`, obrazy `debian:bookworm` i `dart:stable`). Tak sprawdzono `perf`, `gdb` i dekodowanie stosów w modułach [1.4, część 4](04-debugowanie-i-wydajnosc/01-debugowanie/04-debugowanie-aot.md), [2.1, część 4](04-debugowanie-i-wydajnosc/02-profilowanie/01-rzetelny-pomiar.md) i [2.5, część 4](04-debugowanie-i-wydajnosc/02-profilowanie/05-profilery-natywne.md). Kontener działa w maszynie wirtualnej Podmana, więc czasy z Linuksa są orientacyjne, a liczniki sprzętowe procesora są tam niedostępne.
- Moduły mocno zależne od narzędzi mają na początku ramkę **Środowisko** z listą tego, czego używają i skąd to wziąć.
- Windows jest poza zakresem tej części.

### Jak korzystać

1. Sprawdź wersję: `dart --version` (3.14 lub nowsza). Edytor: Antigravity albo VS Code z rozszerzeniem Dart.
2. Utwórz projekt roboczy i dodaj pakiety używane w tej części:
   ```console
   $ dart create -t console warsztat && cd warsztat
   $ dart pub add vm_service benchmark_harness stack_trace native_stack_traces path ffi
   $ dart pub add dev:test dev:lints
   ```
   Wersje, z którymi sprawdzono przykłady: `vm_service ^15.4.0`, `benchmark_harness ^2.4.0`, `stack_trace ^1.12.2`, `native_stack_traces ^0.7.2`, `path ^1.9.0`, `ffi ^2.2.0` (moduł 1.4), `test ^1.34.0`, `lints ^6.0.0`.
3. Przykłady zapisuj w `bin/` i uruchamiaj: `dart run bin/przyklad.dart`. Pomiary wydajności powtarzaj także po kompilacji AOT (`dart compile exe`), bo JIT i AOT potrafią dać zupełnie inne wyniki.
4. Wewnętrzne flagi VM (`--profile-period`, `--old_gen_heap_size`, `--print-flow-graph-optimized`, `--trace-deoptimization` itd.) podawaj jako `dart <flagi> plik.dart`. `dart run` przyjmuje tylko własne opcje (`dart help -v run`: m.in. `--observe`, `--enable-vm-service`, `--pause-isolates-on-*`, `--timeline-streams`, `--timeline-recorder`) i na każdą inną odpowiada `Could not find an option named ...`. Listę wszystkich flag VM z opisami wypisuje `dart --print-flags plik.dart`.
5. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze narzędzia i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja prowadzi do złego wniosku lub złego pomiaru |
| **W aplikacji graficznej** | Jak temat przekłada się na backend obliczeniowy aplikacji graficznej |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Prawdziwe wyjście z jednego uruchomienia; u ciebie liczby będą inne |
| *(nie klikane w GUI)* | Opis interfejsu graficznego (DevTools, debuger edytora), którego nie dało się sprawdzić automatycznie |

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Debugowanie i wydajność w pigułce](04-debugowanie-i-wydajnosc/00-start/01-mapa-narzedzi.md) | intermediate | Mapa narzędzi (VM Service, DevTools, debuger edytora, `vm_service`, profilery systemowe), co działa w JIT, a co w AOT, i od objawu do narzędzia. |

### 1. Debugowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Debuger w edytorze (Antigravity / VS Code)](04-debugowanie-i-wydajnosc/01-debugowanie/01-debuger-w-edytorze.md) | intermediate | `launch.json` (program, args, `toolArgs`, `vmAdditionalArgs`, testy, attach), breakpointy warunkowe i logpointy, wyjątki, Watch, wiele isolate'ów, kod SDK i pakietów. |
| 1.2 | [Debugowanie z kodu i z wiersza poleceń](04-debugowanie-i-wydajnosc/01-debugowanie/02-debugowanie-z-kodu-i-cli.md) | advanced | `dart:developer` (`debugger`, `log`, `postEvent`, `registerExtension`), flagi pauz i VM Service, stosy asynchroniczne, `package:stack_trace`. |
| 1.3 | [Programowe sterowanie VM: package:vm_service](04-debugowanie-i-wydajnosc/01-debugowanie/03-vm-service-programowo.md) | advanced | Połączenie, isolate'y, breakpointy, pauza i wznowienie, ewaluacja wyrażeń, zrzut stosów zawieszonego procesu, własny mini-debuger. |
| 1.4 | [Debugowanie programów AOT](04-debugowanie-i-wydajnosc/01-debugowanie/04-debugowanie-aot.md) | advanced | Czego nie ma w AOT, `-S`/`--save-debugging-info`, `build_id`, dekodowanie stosów `native_stack_traces` (także z programu dla Linuksa), awaria w FFI, `lldb` i `gdb`. |

### 2. Pomiar i profilowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Rzetelny pomiar wydajności](04-debugowanie-i-wydajnosc/02-profilowanie/01-rzetelny-pomiar.md) | advanced | Rozgrzewka JIT, martwy kod, mediana i percentyle, `benchmark_harness` (z komendą `bench`), JIT kontra AOT, strażnik regresji w CI. |
| 2.2 | [Profiler CPU](04-debugowanie-i-wydajnosc/02-profilowanie/02-profiler-cpu.md) | advanced | Profiler próbkujący VM, DevTools, `getCpuSamples` i własne podsumowanie self/inclusive, `--profile-period`, `UserTag`, profilowanie fragmentu kodu z wnętrza programu. |
| 2.3 | [Timeline i śledzenie zdarzeń](04-debugowanie-i-wydajnosc/02-profilowanie/03-timeline.md) | advanced | `Timeline`, `TimelineTask`, `Flow`, strumienie i rejestratory, zapis do pliku i Perfetto, `NativeRuntime.streamTimelineTo` także w AOT. |
| 2.4 | [Pamięć i odśmiecanie (GC)](04-debugowanie-i-wydajnosc/02-profilowanie/04-pamiec-i-gc.md) | advanced | Model sterty i GC, RSS a sterta, profil alokacji, zrzuty sterty i ścieżki zatrzymania, typowe wycieki, `Finalizer`, `WeakReference`, flagi sterty. |
| 2.5 | [Profilowanie AOT narzędziami systemowymi](04-debugowanie-i-wydajnosc/02-profilowanie/05-profilery-natywne.md) | advanced | `sample` i `xctrace` (Time Profiler) na macOS, symbole w plikach AOT, Linux `perf` (`stat`, `record`, `report`), nazwy funkcji Darta z pliku `-S`, flame graph, mapy symboli `perf` w JIT. |

### 3. Wydajność kodu
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Jak VM wykonuje kod](04-debugowanie-i-wydajnosc/03-wydajnosc/01-jak-vm-wykonuje-kod.md) | advanced | JIT warstwowy i deoptymalizacja, AOT z analizą całego programu, Smi/Mint/pakowany `double`, koszt `dynamic`, dewirtualizacja, `late` — z pomiarami i IL. |
| 3.2 | [Pragmy i inspekcja kodu maszynowego](04-debugowanie-i-wydajnosc/03-wydajnosc/02-pragmy-i-kod-maszynowy.md) | advanced | Pragmy VM istniejące w 3.14 (`vm:prefer-inline`, `vm:never-inline`, `vm:unsafe:no-bounds-checks` i inne), IL i asembler w JIT oraz AOT. |
| 3.3 | [Struktury danych pod wydajność](04-debugowanie-i-wydajnosc/03-wydajnosc/03-struktury-danych.md) | advanced | `Float64List` kontra `List<double>`, ukryte alokacje, `StringBuffer`, parsowanie na bajtach, tablica zamiast mapy, SoA kontra AoS. |
| 3.4 | [SIMD: Float32x4 i spółka](04-debugowanie-i-wydajnosc/03-wydajnosc/04-simd.md) | advanced | `Float32x4`, `Float64x2`, `Int32x4`, maski i `shuffle`, mieszanie RGBA i transformacja punktów macierzą 4×4, kiedy SIMD nie pomaga. |
| 3.5 | [Wydajność współbieżności](04-debugowanie-i-wydajnosc/03-wydajnosc/05-wspolbieznosc.md) | advanced | Zmierzony koszt isolate'ów i kopiowania, `TransferableTypedData`, `Isolate.exit`, pułapka widoków, podział pracy i granulacja, profil wielu isolate'ów. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt końcowy: od wolnego programu do szybkiego](04-debugowanie-i-wydajnosc/04-projekt/01-projekt-koncowy.md) | advanced | Rasteryzator trójkątów: pomiar, profil, hipotezy, sześć kroków optymalizacji (14× w AOT), JIT kontra AOT, test poprawności i strażnik regresji. |

## Część 5. Parsowanie danych: tekst, binaria, strumienie

Dla zaawansowanych programistów, którzy używają Darta jako zaplecza obliczeniowego aplikacji graficznych: wczytywanie scen, siatek i obrazów, własne języki opisu (DSL), formaty binarne i duże pliki. Zaczynamy od ręcznie pisanego leksera i parsera, przez kombinatory i `petitparser`, po czytanie i zapis formatów binarnych (glTF-Binary, PNG), parsowanie strumieniowe i równoległe w isolate'ach, testowanie (pliki wzorcowe, testy właściwości, fuzzing) — i kończymy kompilatorem sceny do buforów gotowych dla GPU.

Ta część nie powtarza podstaw opisanych w [części 1](#część-1-język-dart) (`RegExp`, `dart:convert`, `ByteData`, strumienie, isolate'y) — linkuje do nich tam, gdzie są potrzebne.

Wszystkie przykłady są zweryfikowane z pakietami `petitparser` 7.3.0 i `glados` 1.1.7 — każdy blok kodu kompiluje się, uruchamia i wypisuje to, co podano w komentarzu `// Oczekiwane wyjście:`.

### Środowisko

- Przykłady sprawdzono na macOS (Apple Silicon, arm64) z **Dart SDK 3.14.2** z Homebrew. Pomiary czasu (`// Przykładowe wyjście (zależy od maszyny):` i bloki `console`) pochodzą z laptopa z procesorem Apple A18 Pro (2 rdzenie wydajne + 4 energooszczędne) i mają charakter orientacyjny.
- Kod parserów nie zależy od systemu: ten sam program działa na macOS i na Linuksie (arm64 i x86_64). Narzędzia pomocnicze to standardowe narzędzia uniksowe (`file`, `xxd`) i ImageMagick (`nix-shell -p imagemagick`); `sips` z modułów 3.1–3.2 jest tylko w macOS i ma tam podany odpowiednik.
- Uwagę o parsowaniu równoległym w kontenerze z limitem CPU (moduł 4.2) sprawdzono, uruchamiając binarkę skompilowaną skrośnie (`dart compile exe --target-os linux`) w kontenerze Linux arm64 (Podman).
- Windows jest poza zakresem tej części.

### Jak korzystać

1. Sprawdź wersję Darta: `dart --version` (wymagane 3.14 lub nowsze).
2. Utwórz projekt, w którym będzie rósł kod z kolejnych modułów:
   ```console
   $ dart create -t console parsowanie
   $ cd parsowanie
   $ dart pub add petitparser
   $ dart pub add --dev glados test
   ```
3. Bloki zaczynające się od `// plik: lib/...` zapisuj pod podaną ścieżką — kolejne moduły z nich korzystają (`import 'package:parsowanie/...'`). Pozostałe przykłady zapisuj w `bin/` i uruchamiaj `dart run --enable-asserts bin/przyklad.dart`.
4. Moduły czytaj po kolei — sekcje 1 i 3 budują bibliotekę, z której korzystają sekcje 4–6. Moduł 5.1 wprowadza poprawki do kodu z sekcji 1 (znalezione fuzzerem); projekt końcowy zakłada, że są naniesione.
5. Rób ćwiczenia, zanim zajrzysz do rozwiązań.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: techniki i decyzje z modułu w jednej tabeli |
| **Pełny plik** | Długie pliki pokazujemy najpierw we fragmentach z objaśnieniem, a w całości w rozwijanym bloku pod nimi |
| **Pułapka** | Miejsce, w którym łatwo o błąd |
| **W aplikacji graficznej** | Co dany temat oznacza dla aplikacji renderującej: isolate UI, pamięć, GPU |
| `// plik: lib/...` | Kod biblioteki — zapisz pod tą ścieżką, następne moduły go importują |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Pomiary czasu i inne wyniki zależne od sprzętu |

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Parsowanie w Darcie w pigułce](05-parsowanie/00-start/01-w-pigulce.md) | intermediate | Mapa technik: ręczny parser, kombinatory, `petitparser`, binaria, strumienie — kiedy którą wybrać. |

### 1. Parsery pisane ręcznie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Lekser pisany ręcznie](05-parsowanie/01-reczne-parsery/01-lekser.md) | advanced | Tokeny, `codeUnitAt`, liczby, napisy i ucieczki, pozycje w źródle; pomiar wobec `RegExp`. |
| 1.2 | [Parser rekurencyjny zstępujący](05-parsowanie/01-reczne-parsery/02-parser-rekurencyjny.md) | advanced | Gramatyka → funkcje, AST na klasach `sealed`, priorytety i łączność operatorów. |
| 1.3 | [Parsowanie Pratta](05-parsowanie/01-reczne-parsery/03-pratt.md) | advanced | Moce wiązania, prefiksy i infiksy, test różnicowy z parserem rekurencyjnym. |
| 1.4 | [Błędy i ich raportowanie](05-parsowanie/01-reczne-parsery/04-bledy.md) | advanced | Komunikaty z podkreśleniem, zbiory oczekiwanych tokenów, odzyskiwanie po błędach bez kaskad. |
| 1.5 | [Przetwarzanie AST](05-parsowanie/01-reczne-parsery/05-przetwarzanie-ast.md) | advanced | Ewaluator na `switch`, drukarka z minimalnymi nawiasami, zwijanie stałych, test w obie strony. |

### 2. Kombinatory parserów
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Kombinatory parserów od zera](05-parsowanie/02-kombinatory/01-kombinatory-od-zera.md) | advanced | Własna mini-biblioteka: sekwencja, alternatywa, powtórzenia, najdalszy błąd, koszt nawrotów. |
| 2.2 | [`petitparser` w praktyce](05-parsowanie/02-kombinatory/02-petitparser.md) | advanced | `GrammarDefinition`, `ExpressionBuilder`, narzędzia diagnostyczne, wydajność wobec `jsonDecode`. |

### 3. Formaty binarne
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Formaty binarne: czytanie](05-parsowanie/03-binaria/01-formaty-binarne.md) | advanced | Czytnik z kursorem, LEB128, widoki bez kopii, GLB i PNG, obrona przed złośliwymi danymi. |
| 3.2 | [Zapis binarny i serializacja](05-parsowanie/03-binaria/02-zapis-binarny.md) | advanced | Pisarz z rosnącym buforem, łatanie długości, koder GLB i PNG z filtrami, koszt metod zapisu. |

### 4. Duże dane
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Parsowanie strumieniowe dużych plików](05-parsowanie/04-strumienie/01-parsowanie-strumieniowe.md) | advanced | OBJ z bajtów w kawałkach, liczby bez `String`, `Converter`, pomiar czasu i `maxRss`. |
| 4.2 | [Parsowanie równoległe w isolate'ach](05-parsowanie/04-strumienie/02-parsowanie-rownolegle.md) | advanced | Podział na zakresy, łączenie fragmentów, `Isolate.exit` kontra kopie, realne przyspieszenie. |

### 5. Testowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 5.1 | [Testowanie parserów](05-parsowanie/05-testowanie/01-testowanie-parserow.md) | advanced | Pliki wzorcowe, testy właściwości w `glados` (i jego ograniczenia), fuzzing z minimalizacją, pokrycie. |

### 6. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 6.1 | [Projekt końcowy: kompilator sceny](05-parsowanie/06-projekt/01-projekt-koncowy.md) | advanced | DSL → AST → walidacja → bufory `Float32List` dla GPU → plik binarny; CLI, testy, fuzzing, pomiary. |

## Część 6. Generowanie kodu

Dla zaawansowanych programistów, którzy używają Darta jako **backendu parsującego i obliczeniowego dla aplikacji graficznych** i chcą przestać pisać ręcznie kod powtarzalny: modele danych i ich serializację, klasy węzłów AST z wizytatorami, dekodery i enkodery formatów binarnych, tablice przeglądowe. Pokazuje całą drogę: od skryptu w `tool/`, przez `build_runner` i gotowe generatory, po własne buildery na `source_gen`, `analyzer` i `code_builder`, z testami, debugowaniem i pomiarami.

Nie powtarza podstaw języka ani narzędzia `dart` — odsyła do [części 1](#część-1-język-dart), [części 2](#część-2-narzędzie-dart-cli) i, przy JSON-ie i `drift`, do [części 3](#część-3-backend-dla-aplikacji-flutter).

Wszystkie przykłady zweryfikowano z pakietami `build` 5.0.0, `build_runner` 2.17.1, `build_test` 3.5.23, `source_gen` 4.3.1, `analyzer` 14.7.0, `code_builder` 4.13.0, `dart_style` 3.1.14, `json_serializable` 6.15.2 i `freezed` 4.0.3. Każdy blok kodu był uruchomiony, a wygenerowany kod pochodzi z wykonanych buildów.

### Środowisko

- Przykłady sprawdzono na macOS (Apple Silicon, arm64) z **Dart SDK 3.14.2** z Homebrew. Czasy buildów pochodzą z tej maszyny i są orientacyjne.
- Generowany kod nie zależy od systemu — pliki `.g.dart` wygenerowane na macOS przechodzą `build_runner build --only-check` na Linuksie. Części linuksowe modułu 3.2 (`--dart-aot-perf` z `perf`, polecenia CI) uruchomiono w kontenerze Linux arm64 (Podman, obraz `dart:stable` z Dartem 3.14.3).
- Windows jest poza zakresem tej części.

### Jak korzystać

1. Sprawdź wersję: `dart --version` (3.14 lub nowsza). API `analyzer` i `source_gen` zmienia się szybko — przy innych wersjach pakietów nazwy mogą się różnić (moduł 0.1 opisuje najważniejsze zmiany).
2. Zacznij od 0.1 i 1.1 — przegląd i model działania `build_runner`. Moduły 2.1–2.5 czytaj po kolei: każdy dokłada jedną warstwę.
3. Przykłady wieloplikowe (pakiet adnotacji, pakiet generatora, aplikacja) są pokazane jako kilka bloków z nazwą pliku w komentarzu na górze. Odtwórz je w osobnym katalogu roboczym, połącz zależnościami `path:` i uruchom `dart run build_runner build`.
4. Pierwszy build w każdym projekcie kompiluje buildery (kilkanaście–kilkadziesiąt sekund). Kolejne trwają ułamki sekundy.
5. Rób ćwiczenia na końcu modułów, zanim zajrzysz do rozwiązań.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze cechy tematu i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja (albo stary przykład z internetu) prowadzi do błędu |
| **W aplikacji graficznej** | Jak temat przekłada się na backend obliczeniowy aplikacji graficznej |
| `// Plik: lib/...` | Nazwa pliku w przykładzie wieloplikowym |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny — z dosłownym komunikatem |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Prawdziwe wyjście z pomiarów; u ciebie liczby będą inne |

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [Generowanie kodu w Darcie w pigułce](06-generowanie-kodu/00-start/01-generowanie-kodu-w-pigulce.md) | intermediate | Dlaczego Dart generuje kod, cztery drogi, status makr i augmentacji w 3.14.2, koszt/zysk, co commitować. |

### 1. build_runner
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [Jak działa build_runner](06-generowanie-kodu/01-build-runner/01-jak-dziala-build-runner.md) | intermediate | Buildery, fazy, `build.yaml` (`targets`, `generate_for`, `options`), części współdzielone, `watch`/`stop`/`clean`, `--only-check`, usunięte `-d`, typowe błędy. |
| 1.2 | [Gotowe generatory w praktyce: json_serializable i freezed](06-generowanie-kodu/01-build-runner/02-gotowe-generatory.md) | intermediate | Konwertery, `fieldRename`, `checked`, generyki, brak obsługi `sealed`, `freezed` 4: unie, głęboki `copyWith`, konstruktory główne, koszt kodu. |

### 2. Własne generatory
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Najprostszy generator: skrypt w tool/](06-generowanie-kodu/02-wlasne-generatory/01-skrypt-generujacy.md) | intermediate | DSL → kod Darta, `DartFormatter`, tablice przeglądowe (CRC, gamma) a obliczenia w runtime, test aktualności w CI. |
| 2.2 | [Pierwszy własny builder bez source_gen](06-generowanie-kodu/02-wlasne-generatory/02-pierwszy-builder.md) | advanced | `Builder`, `BuildStep`, `buildExtensions`, wejścia niedartowe, rejestracja w `build.yaml`, opcje, użycie w drugim pakiecie. |
| 2.3 | [source_gen i adnotacje](06-generowanie-kodu/02-wlasne-generatory/03-source-gen-adnotacje.md) | advanced | `GeneratorForAnnotation`, `SharedPartBuilder`/`PartBuilder`/`LibraryBuilder`, `ConstantReader`, `TypeChecker`, błędy z pozycją; generator wizytatorów AST. |
| 2.4 | [package:analyzer w generatorze — model elementów i typów](06-generowanie-kodu/02-wlasne-generatory/04-analyzer-elementy.md) | advanced | Model elementów i typów analyzer 14, nullability, generyki, adnotacje na polach, typy z innych bibliotek, `AnalysisContextCollection` poza `build_runner`. |
| 2.5 | [code_builder i dart_style — kod jako drzewo, nie napis](06-generowanie-kodu/02-wlasne-generatory/05-code-builder.md) | advanced | Kod jako drzewo zamiast sklejania napisów: `Library`, `Class`, `Method`, `refer`, importy z prefiksami, formatowanie. |

### 3. Testy i debugowanie
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Testowanie generatorów](06-generowanie-kodu/03-testy-i-debugowanie/01-testowanie-generatorow.md) | advanced | `build_test`: `testBuilder`, `resolveSource`, testy złote, testy błędów, testy kompilujące wygenerowany kod. |
| 3.2 | [Debugowanie i wydajność generatorów](06-generowanie-kodu/03-testy-i-debugowanie/02-debugowanie-wydajnosc.md) | advanced | `log`, program budujący w `.dart_tool`, AOT/JIT, debugger przez VM Service, czasy buildów, inkrementalność, CI. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt końcowy: generator dekoderów i enkoderów binarnych](06-generowanie-kodu/04-projekt/01-generator-dekoderow-binarnych.md) | advanced | `@BinaryStruct` z polami `@U16`/`@F32`/`@Array` → `fromBytes`/`writeTo`/`sizeInBytes`, walidacja w czasie generowania, testy, porównanie z kodem ręcznym i dynamicznym. |

## Część 7. FFI i integracja natywna

Dla osób, które znają Darta i chcą użyć go jako **backendu obliczeniowego** aplikacji graficznej, czyli warstwy, która liczy, przetwarza obrazy i trzyma stan, a nie rysuje. Frontend może być napisany we Flutterze albo natywnie (C, C++, Swift, silnik gry). Ta część pomaga wybrać między tymi drogami i pokazuje obie: od `dart:ffi` i haków budowania, przez backend jako osobny proces z gniazdem i pamięcią współdzieloną, po wariant Flutter, debugowanie na styku Dart–C i projekt końcowy.

Nie powtarza podstaw języka, isolate'ów ani `dart:typed_data`. Tam, gdzie są potrzebne, odsyła do [części 1](#część-1-język-dart).

### Środowisko

- Przykłady sprawdzono na **macOS (Apple Silicon, arm64)** z **Dart SDK 3.14.2** z Homebrew i **Flutter 3.50.2**. Wersje pakietów: `hooks` 2.2.0, `code_assets` 2.2.0, `native_toolchain_c` 0.19.6, `ffigen` 23.0.0, `ffi` 2.2.0, `protobuf` 6.1.0, `flat_buffers` 25.9.23.
- Narzędzia systemowe pochodzą z macOS i Xcode Command Line Tools (`clang`, `lldb`, `nm`, `otool`, `leaks`, `sample`). Pozostałe uruchamiane są doraźnie przez `nix-shell -p <pakiet>`: `protobuf`, `protobufc`, `flatbuffers`, `flatcc` (moduł 2.2) i `zig` jako kompilator C dla Linuksa (moduł 1.7). Nic nie jest instalowane na stałe.
- Platformy docelowe to **macOS i Linux** (arm64 i x86_64). Programy dla Linuksa powstają na Macu przez kompilację skrośną (`dart compile exe` i `dart build cli` z `--target-os linux`, kod C przez `zig cc`). Uruchamiane są w kontenerach Podman Linux arm64 (`podman run --platform linux/arm64 ...`, obrazy `debian:bookworm` i `dart:stable` oraz dwa obrazy pochodne z modułu [1.7, część 7](07-ffi-i-integracja/01-ffi/07-kompilacja-na-linuksa.md)). Tak sprawdzono różnice ABI i ładowania bibliotek (1.1), ASan i LeakSanitizer (1.2), `ffigen` (1.5), haki budowania (1.7), hosta i backend (2.1), pamięć współdzieloną (2.3), `gdb` i `perf` (3.2) oraz projekt końcowy (4.1). x86_64 działa w kontenerach przez emulację. Kontener działa w maszynie wirtualnej Podmana, więc czasy z Linuksa są orientacyjne.
- Moduły mocno zależne od narzędzi mają na początku ramkę **Środowisko** z listą tego, czego używają i skąd to wziąć.
- Windows jest poza zakresem tej części.

### Jak korzystać

1. Zainstaluj Darta 3.14 lub nowszego (`dart --version`) i kompilator C (`clang` z Xcode Command Line Tools). Do modułu 3.1 potrzebny jest Flutter z obsługą desktopu, a do części linuksowych Podman i `nix-shell` (albo `zig` zainstalowany w inny sposób).
2. Zacznij od modułu 0.1: opisuje trzy warianty architektury, mierzy je i wskazuje, które moduły są obowiązkowe dla wybranej drogi (sekcja [Którą drogę wybrać](#którą-drogę-wybrać) niżej to skrót).
3. Każdy przykład ma w pierwszej linii komentarz `// plik: ...` z położeniem w pakiecie. Pliki C kompiluj poleceniem podanym w module, programy Darta uruchamiaj `dart run`, a pomiary powtarzaj na programach AOT (`dart build cli` lub `dart compile exe`), bo JIT daje inne liczby.
4. Rób ćwiczenia na końcu modułów przed zajrzeniem do rozwiązań. W tej części „Znajdź błąd” często oznacza błąd, który nie rzuca wyjątku, tylko psuje pamięć albo po cichu kończy proces.

#### Konwencje

| Oznaczenie | Znaczenie |
|------------|-----------|
| **Ściągawka** | Na końcu modułu, przed podsumowaniem: najważniejsze fakty i to, co może zaskoczyć, w jednej tabeli |
| **Pułapka** | Miejsce, w którym intuicja (z Darta albo z C) prowadzi do błędu, często do błędu pamięci |
| **W aplikacji graficznej** | Co temat oznacza dla backendu obliczeniowego aplikacji graficznej: budżet klatki, bufory obrazu, izolacja awarii |
| `// plik: ...` | Ścieżka pliku w pakiecie przykładu |
| `// ❌ BŁĄD KOMPILACJI` | Kod celowo niepoprawny, z dosłownym komunikatem kompilatora |
| `// Oczekiwane wyjście:` | Dokładnie to, co wypisze program |
| `// Przykładowe wyjście (zależy od maszyny):` | Czasy, adresy, PID-y i kolejność zależna od wątków: wynik z jednego uruchomienia, u ciebie liczby będą inne |
| `/sciezka/...` | Zamaskowana ścieżka lokalna w wyjściu konsoli |

### Którą drogę wybrać

Pełne porównanie z liczbami jest w module [0.1, część 7](07-ffi-i-integracja/00-start/01-w-pigulce-i-decyzja.md). Skrót:

| Droga | Kiedy | Obowiązkowe moduły | Pomiń lub przejrzyj |
|-------|-------|--------------------|---------------------|
| **A: Flutter + backend w isolate'cie** | Interfejs bogaty w kontrolki, jeden zespół piszący w Darcie, jedna paczka do dystrybucji | 0.1, 1.4, 1.6, 3.1, 3.2 (oraz 1.1–1.3, jeśli backend woła C) | 2.1–2.3 |
| **B: natywny frontend + backend Darta jako osobny proces** | Istniejący renderer lub silnik gry w C/C++/Swift, cudzy kod C, którego crash nie może zabić okna | 0.1, 1.7, 2.1, 2.2, 2.3, 3.2, 4.1 | 3.1 |
| **C: FFI do biblioteki C** (wewnątrz A albo B) | Zmierzone wąskie gardło obliczeniowe albo gotowa biblioteka C | 1.1–1.7 | — |

Backend ma działać na macOS i na Linuksie. Na tej różnicy zależy więcej, niż sugeruje kod: `char` bez znaku na Linuksie arm64, inne stałe systemowe, inne ścieżki wyszukiwania bibliotek i inna widoczność symboli po `DynamicLibrary.open`. Tabela różnic jest w module [1.1, część 7](07-ffi-i-integracja/01-ffi/01-typy-struktury-abi.md) (sekcja 10), a budowanie dla Linuksa na Macu w module [1.7, część 7](07-ffi-i-integracja/01-ffi/07-kompilacja-na-linuksa.md). W drodze B backend i host buduje się dla Linuksa z tego samego repozytorium (sekcje linuksowe w 2.1, 2.3 i 4.1). W drodze A pakiet z logiką i hakiem da się sprawdzić na Linuksie w kontenerze, ale samą aplikację Flutter dla Linuksa buduje się na Linuksie (`flutter build linux` nie działa na macOS).

Trzy fakty, od których zwykle zależy wybór:

- **Dart nie kompiluje się do biblioteki współdzielonej**, którą host C mógłby załadować i wołać. Natywny frontend rozmawia z Dartem przez IPC (droga B) albo osadza VM, czego SDK oficjalnie nie wspiera (moduł 0.1, sekcja 2).
- **Crash w kodzie C zabija cały proces Darta**, a `try`/`catch` nic tu nie pomoże. W drodze A oznacza to zamknięcie aplikacji. W drodze B host zauważa śmierć backendu i go restartuje (moduły 2.1 i 4.1).
- **Koszt transportu:** wywołanie FFI to nanosekundy, wiadomość między isolate'ami to ułamek milisekundy, a 8 MiB przez gniazdo Unix w obie strony to 2,5–5 ms. W drodze B duże bufory przesyła się przez pamięć współdzieloną (moduł 2.3).

Jeśli jeszcze nie wiesz, którą drogę wybrać, trzymaj logikę w pakiecie bez importu Fluttera i bez transportu (moduł 0.1, sekcja 4). Ten sam pakiet obsłuży wtedy obie drogi, co pokazuje projekt końcowy.

### 0. Start
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 0.1 | [W pigułce: architektura i decyzja](07-ffi-i-integracja/00-start/01-w-pigulce-i-decyzja.md) | advanced | Trzy warianty (Flutter, osobny proces, FFI), czego nie ma (Dart jako biblioteka dla hosta C), kryteria wyboru na zmierzonych liczbach, logika niezależna od transportu. |

### 1. FFI
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 1.1 | [FFI dogłębnie: typy, struktury i ABI](07-ffi-i-integracja/01-ffi/01-typy-struktury-abi.md) | advanced | `@Native` i `DynamicLibrary`, typy natywne i ABI, wskaźniki, struktury przez wartość i wskaźnik, unie i tablice w strukturach, napisy UTF-8, `@Packed` i `sizeOf`. |
| 1.2 | [FFI: pamięć i własność](07-ffi-i-integracja/01-ffi/02-pamiec-i-wlasnosc.md) | advanced | `malloc`/`calloc`/`Arena`, `asTypedList` i `.address`, `NativeFinalizer`, kontrakty własności, ASan na programach AOT. |
| 1.3 | [Wywołania zwrotne z C do Darta](07-ffi-i-integracja/01-ffi/03-wywolania-zwrotne.md) | advanced | `Pointer.fromFunction`, `NativeCallable.isolateLocal` i `listener`, `exceptionalReturn`, `Dart_PostCObject` z dowolnego wątku C. |
| 1.4 | [Wątki, isolate'y i FFI](07-ffi-i-integracja/01-ffi/04-watki-i-isolatey.md) | advanced | Blokujące wywołania FFI, co isolate'y współdzielą w świecie C, przekazywanie buforów natywnych, pthread kontra isolate'y, *thread affinity*. |
| 1.5 | [ffigen: wiązania z nagłówków](07-ffi-i-integracja/01-ffi/05-ffigen.md) | advanced | `ffigen` 23 z konfiguracją w Darcie (`FfiGenerator`), wygenerowany kod, styl `@Native` kontra klasa z `DynamicLibrary`, prawdziwy nagłówek `stb_image.h`, granice generatora. |
| 1.6 | [Native assets i haki budowania](07-ffi-i-integracja/01-ffi/06-haki-budowania.md) | advanced | `hook/build.dart` z `CBuilder`, cache, `dart test`, `dart build cli` i przenośny bundle, `user_defines`, gotowe biblioteki, ograniczenia. |
| 1.7 | [Linux jako platforma docelowa: kompilacja skrośna z macOS](07-ffi-i-integracja/01-ffi/07-kompilacja-na-linuksa.md) | advanced | `dart compile exe --target-os linux`, `zig cc`, `dart build cli --target-os linux` z hakiem `CBuilder`, gotowa `.so` z kontenera, testy i `ffigen` w kontenerze z Dartem. |

### 2. Backend jako osobny proces
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 2.1 | [Dart jako osobny proces backendu](07-ffi-i-integracja/02-osobny-proces/01-backend-jako-proces.md) | advanced | Host C uruchamia backend AOT, potoki i gniazda Unix, ramkowanie wiadomości, przepustowość, restart po awarii, host w Swifcie, ten sam host i backend na Linuksie. |
| 2.2 | [Formaty wymiany danych](07-ffi-i-integracja/02-osobny-proces/02-formaty-wymiany.md) | advanced | JSON, własny format binarny z widokami, Protocol Buffers i FlatBuffers po obu stronach; pomiary rozmiaru i czasu. |
| 2.3 | [Pamięć współdzielona między procesami](07-ffi-i-integracja/02-osobny-proces/03-pamiec-wspoldzielona.md) | advanced | `shm_open` (funkcja wariadyczna, `VarArgs`) i `mmap` z Darta, układ segmentu, atomowe liczniki przez pomocnik C, protokół sekwencyjny, podwójne buforowanie klatek, różnice na Linuksie (`/dev/shm`, stałe, limity). |

### 3. Flutter i diagnostyka
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 3.1 | [Wariant Flutter: backend w procesie aplikacji](07-ffi-i-integracja/03-flutter-i-diagnostyka/01-wariant-flutter.md) | advanced | Pakiet silnika z hakiem budowania we Flutterze, worker w isolate'cie, wyświetlanie bufora przez `ImageDescriptor.raw`, budowanie na macOS. |
| 3.2 | [Debugowanie i profilowanie na styku](07-ffi-i-integracja/03-flutter-i-diagnostyka/02-debugowanie-i-profilowanie.md) | advanced | Crash w C, `lldb` na programach AOT (na Linuksie `gdb`), VM Service w backendzie uruchamianym przez host, profiler CPU i `perf`, Timeline w AOT, koszty FFI. |

### 4. Projekt
| Nr | Moduł | Poziom | Opis |
|----|-------|--------|------|
| 4.1 | [Projekt końcowy](07-ffi-i-integracja/04-projekt/01-projekt-koncowy.md) | advanced | Silnik filtrów obrazu w C za FFI, backend Darta z gniazdem i pamięcią współdzieloną, host C z restartem i weryfikacją wyników, paczka dla Linuksa, ten sam silnik we Flutterze. |
