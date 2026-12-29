---
id: "7.1"
title: "Projekt końcowy — pełny cykl życia narzędzia CLI"
difficulty: "intermediate"
section: "07-projekt-koncowy"
prerequisites:
  - "Wszystkie poprzednie moduły tej części"
---

# 7.1 Projekt końcowy — pełny cykl życia narzędzia CLI

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** moduły 1.1–6.2
- **Cele nauki:**
  1. Przejść z jednym projektem przez wszystkie etapy: utworzenie, implementację, testy, kontrolę jakości, dokumentację, kompilację i instalację.
  2. Połączyć komendy `dart` w jeden przepływ pracy.
  3. Zbudować lokalną bramkę jakości i potok CI.

Poprzednie moduły pokazywały komendy po kolei, każdą na osobnym małym przykładzie. W prawdziwym projekcie działają razem i jedna korzysta z tego, co zostawiła poprzednia. W tym module przejdziesz całą drogę z jednym programem: od pustego katalogu do narzędzia, które uruchamiasz po nazwie, z automatycznym sprawdzaniem każdej zmiany.

Razem wychodzą też na jaw zależności, których osobne przykłady nie pokazują. Testy wymagają logiki wyjętej z `bin/`, instalacja potrzebuje wpisu w `pubspec.yaml`, a potok CI przechodzi tylko z zacommitowanym plikiem wersji. Warto przejść tę drogę raz na małym programie, bo poprawianie układu projektu w połowie pracy kosztuje więcej niż dobry początek.

Kod programu jest podany w całości. Nie musisz znać wszystkich użytych elementów języka, żeby wykonać kolejne etapy; tam, gdzie coś wpływa na zachowanie narzędzia, jest to wyjaśnione. Sam język opisuje [część 1 o języku Dart](../../README.md#część-1-język-dart).

---

## Cel projektu

Zbudujemy narzędzie `slowa`, które wypisuje najczęstsze słowa w pliku tekstowym lub w tekście podanym na wejściu standardowym:

```console
$ slowa -n 3 tekst.txt
    3  ma
    2  ala
    2  kot
```

| Etap | Komendy | Moduł |
|------|---------|-------|
| 1. Utworzenie projektu | `dart create -t cli` | 2.1 |
| 2. Logika i testy | `dart test` | 4.4 |
| 3. Interfejs CLI i uruchamianie | `dart run` | 3.1 |
| 4. Kontrola jakości | `dart analyze`, `dart format`, `dart fix` | 4.1–4.3 |
| 5. Dokumentacja | `dart doc` | 6.1 |
| 6. Kompilacja i dystrybucja | `dart compile exe`, `dart build cli`, `dart install` | 3.2, 3.3, 5.3 |
| 7. Automatyzacja | skrypt bramki jakości, CI | — |

---

## Etap 1 — utworzenie projektu

```console
$ dart create -t cli slowa
$ cd slowa
```

Szablon `cli` daje nam zależność `args` i gotowy szkielet parsera argumentów, ale nie ma katalogów `lib/` i `test/` — utworzymy je, stosując wzorzec „cienki `bin/`, gruby `lib/`”.

Parser argumentów rozbiera to, co wpisano po nazwie programu, na opcje (`-n 3`), flagi (`--help`) i pozostałe argumenty, czyli u nas ścieżkę pliku.

Uzupełnij metadane w `pubspec.yaml` i dodaj sekcję `executables`, żeby narzędzie dało się zainstalować globalnie:

```yaml
name: slowa
description: Zlicza najczęstsze słowa w tekście.
version: 1.0.0

environment:
  sdk: ^3.14.0

dependencies:
  args: ^2.7.0

dev_dependencies:
  lints: ^6.0.0
  test: ^1.25.6

executables:
  slowa:
```

---

## Etap 2 — logika w `lib/` i testy

Logika nie wie nic o terminalu ani plikach — przyjmuje tekst, zwraca dane. Dzięki temu łatwo ją przetestować.

Są w niej trzy publiczne funkcje. `policzSlowa` liczy słowa w gotowym napisie i zwraca **mapę**: słowo i liczbę jego wystąpień. `policzSlowaWLiniach` robi to samo dla **strumienia** (`Stream`), czyli danych, które przychodzą po kawałku, tutaj linia po linii; wynik dostaniesz dopiero po odczytaniu całości, stąd typ `Future` i słowo `await`. `najczestsze` sortuje liczniki i obcina listę. Funkcja `_dodajSlowa` i wzorzec `_wzorzec` mają nazwy od `_`, więc są prywatne. **Wyrażenie regularne** (`RegExp`) to wzorzec opisujący, jakie ciągi znaków uznać za słowo.

Zapisz logikę jako `lib/slowa.dart`:

```dart
// lib/slowa.dart
/// Narzędzia do analizy częstości słów w tekście.
library;

/// Zlicza wystąpienia słów w [tekst], ignorując wielkość liter.
///
/// Słowem jest ciąg liter (także polskich) lub cyfr.
///
/// ```dart
/// policzSlowa('Ala ma kota, kota ma Ala'); // {ala: 2, ma: 2, kota: 2}
/// ```
Map<String, int> policzSlowa(String tekst) {
  final wynik = <String, int>{};
  _dodajSlowa(tekst, wynik);
  return wynik;
}

/// Działa jak [policzSlowa], ale czyta tekst linia po linii.
///
/// W pamięci są tylko liczniki, więc rozmiar wejścia nie ma znaczenia.
Future<Map<String, int>> policzSlowaWLiniach(Stream<String> linie) async {
  final wynik = <String, int>{};
  await for (final linia in linie) {
    _dodajSlowa(linia, wynik);
  }
  return wynik;
}

final _wzorzec = RegExp(r'[\p{L}\p{N}][\p{L}\p{M}\p{N}]*', unicode: true);

void _dodajSlowa(String tekst, Map<String, int> wynik) {
  for (final dopasowanie in _wzorzec.allMatches(tekst.toLowerCase())) {
    final slowo = dopasowanie.group(0)!;
    wynik[slowo] = (wynik[slowo] ?? 0) + 1;
  }
}

/// Zwraca [n] najczęstszych słów z [liczniki], od najczęstszego.
///
/// Przy równej liczbie wystąpień słowa są sortowane alfabetycznie.
List<MapEntry<String, int>> najczestsze(Map<String, int> liczniki, int n) {
  final wpisy = liczniki.entries.toList()
    ..sort((a, b) {
      final porownanie = b.value.compareTo(a.value);
      return porownanie != 0 ? porownanie : a.key.compareTo(b.key);
    });
  return wpisy.take(n).toList();
}
```

Klasy `\p{L}` (litery) i `\p{N}` (cyfry) z flagą `unicode: true` obejmują dowolny alfabet — zwykłe `\w` nie obejmuje polskich znaków. Klasa `\p{M}` dodaje znaki łączące: „ż” bywa zapisane jako `z` i osobna kropka, np. w tekstach kopiowanych z PDF-ów, i bez niej takie słowo rozpadłoby się na dwa.

Testy w `test/slowa_test.dart` sprawdzają przypadki, w których łatwo o pomyłkę: wielkość liter, polskie znaki, znak łączący, pusty tekst i kolejność przy remisie. `'z\u0307aba'` to słowo „żaba” zapisane z kropką jako osobnym znakiem.

```dart
// test/slowa_test.dart
import 'package:slowa/slowa.dart';
import 'package:test/test.dart';

void main() {
  group('policzSlowa', () {
    test('ignoruje wielkość liter i interpunkcję', () {
      expect(policzSlowa('Ala ma kota, kota ma Ala!'), {
        'ala': 2,
        'ma': 2,
        'kota': 2,
      });
    });

    test('obsługuje polskie znaki', () {
      expect(policzSlowa('Żółw żółw'), {'żółw': 2});
    });

    test('nie dzieli słów na znakach łączących', () {
      expect(policzSlowa('z\u0307aba'), {'z\u0307aba': 1});
    });

    test('pusty tekst daje pustą mapę', () {
      expect(policzSlowa(''), isEmpty);
    });
  });

  test('policzSlowaWLiniach sumuje słowa ze wszystkich linii', () async {
    final linie = Stream.fromIterable(['Ala ma', 'kota ala']);
    expect(await policzSlowaWLiniach(linie), {'ala': 2, 'ma': 1, 'kota': 1});
  });

  group('najczestsze', () {
    test('sortuje malejąco, a przy remisie alfabetycznie', () {
      final wynik = najczestsze({'b': 2, 'a': 2, 'c': 5}, 2);
      expect(wynik.map((e) => e.key), ['c', 'a']);
    });
  });
}
```

```console
$ dart test
00:00 +0: loading test/slowa_test.dart
00:00 +0: test/slowa_test.dart: policzSlowa ignoruje wielkość liter i interpunkcję
00:00 +1: test/slowa_test.dart: policzSlowa obsługuje polskie znaki
00:00 +2: test/slowa_test.dart: policzSlowa nie dzieli słów na znakach łączących
00:00 +3: test/slowa_test.dart: policzSlowa pusty tekst daje pustą mapę
00:00 +4: test/slowa_test.dart: policzSlowaWLiniach sumuje słowa ze wszystkich linii
00:00 +5: test/slowa_test.dart: najczestsze sortuje malejąco, a przy remisie alfabetycznie
00:00 +6: All tests passed!
```

---

## Etap 3 — interfejs CLI i uruchamianie

Program ma trzy standardowe strumienie. Z **stdin** czyta dane, gdy ktoś przekaże mu je potokiem, na **stdout** wypisuje wynik, a na **stderr** komunikaty o błędach. Znak `|` w powłoce łączy stdout jednego programu ze stdin następnego.

`bin/` zajmuje się tylko argumentami, wejściem/wyjściem i kodami wyjścia. Kody pochodzą z konwencji `sysexits.h` opisanej w module 1.1: `64` — błędne użycie, `65` — niepoprawne dane, `66` — brak pliku wejściowego, `74` — inny błąd odczytu. `main` wykonuje po kolei pięć kroków: parsuje argumenty, obsługuje `--help` i `--version`, sprawdza wartość `--top`, czyta wejście i wypisuje raport. Zastąp wygenerowany plik `bin/slowa.dart`:

```dart
// bin/slowa.dart
import 'dart:convert';
import 'dart:io';

import 'package:args/args.dart';
import 'package:slowa/slowa.dart';

const String version = '1.0.0';

ArgParser buildParser() {
  return ArgParser()
    ..addFlag('help', abbr: 'h', negatable: false, help: 'Wyświetla tę pomoc.')
    ..addFlag('version', negatable: false, help: 'Wyświetla wersję narzędzia.')
    ..addOption(
      'top',
      abbr: 'n',
      defaultsTo: '10',
      help: 'Liczba najczęstszych słów do wyświetlenia.',
    );
}

Future<void> main(List<String> arguments) async {
  final parser = buildParser();
  final ArgResults wyniki;
  try {
    wyniki = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln(e.message);
    stderr.writeln('Użycie: slowa [opcje] [plik]\n${parser.usage}');
    exit(64);
  }

  if (wyniki.flag('help')) {
    stdout.writeln('Użycie: slowa [opcje] [plik]\n${parser.usage}');
    return;
  }
  if (wyniki.flag('version')) {
    stdout.writeln('slowa $version');
    return;
  }

  final top = int.tryParse(wyniki.option('top')!);
  if (top == null || top < 1) {
    stderr.writeln('Opcja --top wymaga dodatniej liczby całkowitej.');
    exit(64);
  }

  final bajty = wyniki.rest.isEmpty
      ? stdin
      : File(wyniki.rest.first).openRead();
  final Map<String, int> liczniki;
  try {
    liczniki = await policzSlowaWLiniach(
      bajty.transform(utf8.decoder).transform(const LineSplitter()),
    );
  } on FormatException {
    stderr.writeln('Wejście nie jest tekstem UTF-8.');
    exit(65);
  } on PathNotFoundException catch (e) {
    stderr.writeln('Nie znaleziono pliku: ${e.path}');
    exit(66);
  } on FileSystemException catch (e) {
    stderr.writeln('Nie można odczytać pliku ${e.path}: ${e.message}');
    exit(74);
  }

  final raport = StringBuffer();
  for (final wpis in najczestsze(liczniki, top)) {
    raport.writeln('${wpis.value.toString().padLeft(5)}  ${wpis.key}');
  }
  try {
    stdout.write(raport);
    await stdout.flush();
  } on IOException {
    // Odbiorca zamknął potok, np. `slowa ... | head -1`.
  }
}
```

Komunikaty o błędach trafiają na `stderr`, a wyniki na `stdout` — dzięki temu wynik można przekierować do pliku lub kolejnego programu, a błędy nadal widać w terminalu.

Plik i standardowe wejście przechodzą przez ten sam dekoder UTF-8, więc ten sam tekst daje ten sam wynik niezależnie od źródła. `systemEncoding` dałoby na Windows inny. Program czyta linia po linii, więc duży plik nie zajmuje pamięci. Ostatni `try` obsługuje `slowa duzy.txt | head -1`: `head` zamyka potok, zanim program skończy pisać, i bez tego bloku użytkownik zobaczyłby ślad stosu z `Broken pipe`.

**UTF-8** to najpowszechniejszy sposób zapisu znaków w bajtach. Wejście zapisane inaczej, na przykład w starym polskim kodowaniu Windows-1250, program odrzuca z kodem `65`, zamiast wypisać przekręcone słowa.

Plik testowy `tekst.txt`:

```text
Ala ma kota.
Kot ma Alę, a Ala ma psa.
Pies i kot to przyjaciele Ali.
```

```console
$ dart run bin/slowa.dart -n 3 tekst.txt
    3  ma
    2  ala
    2  kot

$ echo "ala ma kota ala" | dart run bin/slowa.dart
    2  ala
    1  kota
    1  ma

$ dart run bin/slowa.dart --top abc tekst.txt
Opcja --top wymaga dodatniej liczby całkowitej.
$ echo $?
64

$ dart run bin/slowa.dart brak.txt
Nie znaleziono pliku: brak.txt
$ echo $?
66

$ printf '\xbf\xf3\xb3w' | dart run bin/slowa.dart
Wejście nie jest tekstem UTF-8.
$ echo $?
65

$ dart run bin/slowa.dart --nieznana
Could not find an option named "--nieznana".
Użycie: slowa [opcje] [plik]
-h, --help       Wyświetla tę pomoc.
    --version    Wyświetla wersję narzędzia.
-n, --top        Liczba najczęstszych słów do wyświetlenia.
                 (defaults to "10")
```

„Alę” i „Ali” są liczone osobno od „ala” — narzędzie nie zna polskiej odmiany.

Jedno ograniczenie zostaje: „ż” zapisane jako jeden znak i jako `z` z kropką to dla programu dwa różne słowa. Trzeba by znormalizować tekst (NFC), a biblioteka standardowa Darta tego nie potrafi. Na pub.dev są do tego osobne pakiety.

---

## Etap 4 — kontrola jakości

Testy pokazują, że program liczy poprawnie. Nie powiedzą nic o kodzie, który działa, ale jest mylący, ani o tym, że dwie osoby formatują go inaczej. Tym zajmują się analizator i formater.

Zestaw z szablonu łapie typowe błędy. Dodajemy do niego dwa tryby ścisłe i trzy reguły z modułu 4.1:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

analyzer:
  language:
    strict-casts: true
    strict-raw-types: true

linter:
  rules:
    - prefer_single_quotes
    - prefer_final_locals
    - avoid_print
```

W pierwszej wersji `bin/slowa.dart` (jak w szablonie `cli`) pomoc i wersję wypisywał `print`. Analizator to wychwycił:

```console
$ dart analyze
Analyzing slowa...

   info - bin/slowa.dart:38:5 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print
   info - bin/slowa.dart:42:5 - Don't invoke 'print' in production code. Try using a logging framework. - avoid_print

2 issues found.
```

W narzędziu CLI wypisywanie wyników to właściwe zachowanie, a nie „debugowy” `print` — dlatego zamiast wyłączać regułę zamieniliśmy `print(...)` na `stdout.writeln(...)`, spójnie z `stderr.writeln` dla błędów.

Formater również miał uwagi:

```console
$ dart format -o none --set-exit-if-changed .
Changed bin/slowa.dart
Formatted 3 files (1 changed) in 0.00 seconds.
$ dart format .
```

Zmienił wywołanie, które ręcznie podzieliliśmy na kilka wierszy, choć mieściło się w 80 znakach:

```diff
-    ..addFlag(
-      'help',
-      abbr: 'h',
-      negatable: false,
-      help: 'Wyświetla tę pomoc.',
-    )
+    ..addFlag('help', abbr: 'h', negatable: false, help: 'Wyświetla tę pomoc.')
```

To styl tall w działaniu (moduł 4.2): formater sam decyduje o podziale i usuwa zbędny przecinek końcowy.

```console
$ dart analyze
Analyzing slowa...
No issues found!
```

---

## Etap 5 — dokumentacja

Opis API jest dla każdego, kto zaimportuje bibliotekę z tego projektu, także dla ciebie za kilka miesięcy.

Komentarze `///` w `lib/slowa.dart` już istnieją. Zawierają odwołania w nawiasach, np. `[tekst]` i `[policzSlowa]`, które przestają działać po zmianie nazwy parametru lub funkcji. Sprawdzamy, czy są poprawne:

```console
$ dart doc --dry-run
Found 0 warnings and 0 errors.
```

---

## Etap 6 — kompilacja i dystrybucja

Do tej pory narzędzie uruchamiało się przez `dart run`, czyli wymagało SDK i katalogu projektu. Żeby dać je komuś innemu albo wpisywać `slowa` w dowolnym katalogu, trzeba je skompilować i dostarczyć. Sposób zależy od odbiorcy: jeden plik do skopiowania, paczka z katalogiem bibliotek albo instalacja na własnym koncie.

Samodzielny plik wykonywalny i porównanie czasu startu z `dart run`:

```console
$ dart compile exe bin/slowa.dart -o slowa_exe
Generated: /sciezka/slowa/slowa_exe

$ time ./slowa_exe -n 1 tekst.txt
    3  ma
./slowa_exe -n 1 tekst.txt  0.01s user 0.00s system 73% cpu 0.015 total

$ time dart run bin/slowa.dart -n 1 tekst.txt
    3  ma
dart run bin/slowa.dart -n 1 tekst.txt  0.25s user 0.05s system 122% cpu 0.246 total
```

W tym pomiarze plik AOT zakończył pracę kilkanaście razy szybciej. Przy jednym wywołaniu różnica to ćwierć sekundy, ale w skrypcie, który uruchamia narzędzie dla każdego z tysiąca plików — kilka minut.

`time` to polecenie powłoki; ostatnia liczba w wierszu to czas zmierzony zegarem. Mierz drugie lub trzecie uruchomienie, bo na macOS pierwsze uruchomienie świeżo skompilowanego pliku potrafi trwać wyraźnie dłużej, gdy system go sprawdza.

`dart build cli` przygotowuje paczkę do przekazania innym, a `dart install` kompiluje narzędzie i umieszcza je na twoim koncie:

```console
$ dart build cli
...
Generated: /sciezka/slowa/build/cli/macos_arm64/bundle/bin/slowa

$ dart install 'slowa@{path: /sciezka/slowa}'
...
Installed: /Users/<user>/Library/Application Support/Dart/install/bin/slowa

$ slowa --version
slowa 1.0.0

$ dart installed
slowa 1.0.0 from "/sciezka/slowa" at 2026-11-28 21:50:23.147798
```

(Wywołanie po samej nazwie `slowa` wymaga katalogu instalacji w `PATH` — moduł 5.3.)

---

## Etap 7 — automatyzacja

### Lokalna bramka jakości

**Bramka jakości** to zestaw kontroli, który zmiana musi przejść, zanim trafi do wspólnej gałęzi. Zapisana jako skrypt powłoki działa tak samo u każdego. `set -e` kończy skrypt po pierwszej komendzie, która zwróci kod inny niż zero. `$(...)` przechwytuje wyjście komendy do zmiennej, `2>&1` dołącza do niego komunikaty ze stderr, a `grep -q` niczego nie wypisuje i tylko zwraca kod: `0`, gdy znalazł tekst.

```sh
#!/bin/sh
# tool/sprawdz.sh — bramka jakości: przerywa przy pierwszym niepowodzeniu.
set -e

dart pub get --enforce-lockfile
dart format -o none --set-exit-if-changed .
dart analyze --fatal-infos
dart test
# dart doc zwraca 0 także przy ostrzeżeniach, więc sprawdzamy treść.
wynik=$(dart doc --dry-run 2>&1)
echo "$wynik"
echo "$wynik" | grep -q "Found 0 warnings and 0 errors"

echo "Wszystkie kontrole przeszły."
```

```console
$ chmod +x tool/sprawdz.sh
$ ./tool/sprawdz.sh
Resolving dependencies...
Downloading packages...
Got dependencies!
Formatted 3 files (0 changed) in 0.00 seconds.
Analyzing slowa...
No issues found!
00:00 +0: loading test/slowa_test.dart
...
00:00 +6: All tests passed!
Found 0 warnings and 0 errors.
Wszystkie kontrole przeszły.
```

Gdy ktoś wprowadzi np. łańcuch w podwójnym cudzysłowie, skrypt zatrzyma się na `dart analyze --fatal-infos` i zakończy kodem `1`:

```console
$ ./tool/sprawdz.sh
...
   info - bin/slowa.dart:7:24 - Unnecessary use of double quotes. Try using single quotes unless the string contains single quotes. - prefer_single_quotes

1 issue found.
$ echo $?
1
```

Najtańsze kontrole (formatowanie, analiza) idą przed wolniejszymi testami, żeby drobny błąd wyszedł od razu. `dart pub get` jest pierwsze, bo z jego wyniku korzystają wszystkie następne kroki, także formater (moduł 4.2).

`dart doc --dry-run` zwraca `0` także przy ostrzeżeniach (moduł 6.1), dlatego skrypt szuka w wyniku linii bez ostrzeżeń. Gdy jej nie ma, `grep` zwraca `1`, a `set -e` przerywa skrypt.

```mermaid
flowchart LR
    A["pub get<br/>--enforce-lockfile"] --> B["format<br/>--set-exit-if-changed"] --> C["analyze<br/>--fatal-infos"] --> D["test"] --> E["doc<br/>--dry-run"] --> OK(["Wszystkie kontrole<br/>przeszły."])
    A & B & C & D & E -.-> X(["błąd w dowolnym kroku:<br/>set -e przerywa skrypt,<br/>kod wyjścia ≠ 0"])
```

Potok CI poniżej wykonuje te same kroki w tej samej kolejności. Zamiast `dart doc` kończy się kompilacją pliku wykonywalnego.

### Potok CI (GitHub Actions)

Lokalny skrypt ktoś może zapomnieć uruchomić, dlatego te same kontrole uruchamiamy w CI przy każdym pushu i pull requeście. W GitHub Actions opisuje to plik `.github/workflows/ci.yml`: `on` mówi, kiedy uruchomić potok, `runs-on` wybiera maszynę, `uses` włącza gotową akcję (tu: pobranie repozytorium i instalację Darta), a `run` wykonuje komendę. Niezerowy kod dowolnego kroku oznacza potok jako nieudany.

```yaml
name: CI

on:
  push:
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: dart-lang/setup-dart@v1
        with:
          sdk: 3.14.0
      - run: dart pub get --enforce-lockfile
      - run: dart format -o none --set-exit-if-changed .
      - run: dart analyze --fatal-infos
      - run: dart test
      - run: dart compile exe bin/slowa.dart -o slowa
```

W GitHub Actions `dart test` automatycznie używa reportera `github`, który oznacza niezaliczone testy bezpośrednio w interfejsie pull requesta (moduł 4.4). Przypięcie wersji SDK (`sdk: 3.14.0`) sprawia, że wydanie nowego SDK nie zmieni wyniku CI z dnia na dzień; lokalnie używaj tej samej wersji. Zacommituj `pubspec.lock` — bez niego `--enforce-lockfile` się nie powiedzie.

---

## Ściągawka — najważniejsze komendy

| Zadanie | Komenda |
|---------|---------|
| Nowy projekt CLI | `dart create -t cli nazwa` |
| Uruchomienie | `dart run [plik] [args]` |
| Uruchomienie z asercjami / debugowaniem | `dart run --enable-asserts plik.dart` / `dart run --observe plik.dart` |
| Testy | `dart test`, `dart test -n "nazwa"`, `dart test -x wolne` |
| Analiza (CI) | `dart analyze --fatal-infos` |
| Formatowanie / sprawdzenie | `dart format .` / `dart format -o none --set-exit-if-changed .` |
| Poprawki | `dart fix --dry-run` → `dart fix --apply` |
| Migracja SDK | `dart migrate --dry-run` → `dart migrate --apply` |
| Zależności | `dart pub add pakiet`, `dart pub add dev:pakiet`, `dart pub get --enforce-lockfile` |
| Aktualizacje | `dart pub outdated`, `dart pub upgrade`, `dart pub upgrade --major-versions` |
| Plik wykonywalny | `dart compile exe bin/main.dart -o nazwa` |
| Paczka z zasobami kodu | `dart build cli` |
| Instalacja narzędzia | `dart install pakiet`, `dart installed`, `dart uninstall pakiet` |
| Publikacja (podgląd) | `dart pub publish --dry-run` |
| Dokumentacja | `dart doc`, `dart doc --dry-run` |
| Diagnostyka | `dart info`, `dart devtools` |
| Ukryte flagi | `dart help -v <komenda>` |

---

## Podsumowanie

### Kluczowe wnioski

1. Komendy `dart` tworzą spójny przepływ: `create` → `run`/`test` → `analyze`/`format`/`fix` → `doc` → `compile`/`build` → `install`.
2. Podział na logikę w `lib/` i cienki interfejs w `bin/` ułatwia testowanie i dokumentowanie.
3. Narzędzie CLI powinno komunikować się przez kody wyjścia, wypisywać wyniki na `stdout`, a błędy na `stderr`.
4. Ten sam zestaw kontroli warto uruchamiać lokalnie (skrypt) i w CI, z przypiętą wersją SDK i zacommitowanym `pubspec.lock`.

<!-- nawigacja -->

---

**Poprzedni moduł:** [Narzędzia diagnostyczne — dart info i dart devtools](../06-narzedzia-deweloperskie/02-dart-info-devtools.md) · **Następna część:** [3. Backend dla aplikacji Flutter](../../03-backend/00-start/01-backend-w-pigulce.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
