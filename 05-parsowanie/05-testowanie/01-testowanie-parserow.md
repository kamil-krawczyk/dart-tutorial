---
id: "5.1"
title: "Testowanie parserów"
difficulty: "advanced"
section: "05-testowanie"
prerequisites:
  - "Błędy i ich raportowanie"
  - "Przetwarzanie AST"
  - "Testowanie w Darcie"
---

# 5.1 Testowanie parserów

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Testowanie w Darcie](../../01-jezyk/11-testing/01-testing.md), [`dart test`](../../02-cli/04-jakosc-kodu/04-dart-test.md), moduły [1.4](../01-reczne-parsery/04-bledy.md) i [1.5](../01-reczne-parsery/05-przetwarzanie-ast.md)
- **Cele nauki:**
  1. Utrzymywać pliki wzorcowe (*golden files*) z przełącznikiem aktualizacji i czytać ich różnice w przeglądzie kodu.
  2. Pisać testy właściwości w `glados` z własnym generatorem rekurencyjnego AST i własnym zmniejszaniem (*shrinking*) — i znać ograniczenia biblioteki.
  3. Zbudować mutacyjny fuzzer z minimalizacją przypadków i znaleźć nim błędy w parserze z modułów 1.x.
  4. Naprawić znalezione błędy (zakres `\u{...}`, limit zagnieżdżenia) i sprawdzić pokrycie kodu.

---

Parser ma nieskończoną dziedzinę wejść, z czego zdecydowana większość jest niepoprawna. Testy przykładowe sprawdzają kilka punktów; potrzebne są narzędzia, które same szukają problemów.

Osoba pisząca parser testuje zwykle to, o czym pomyślała podczas pisania. Błędy siedzą tam, gdzie nie pomyślała: w napisie uciętym w połowie sekwencji ucieczki, w tysiącu otwartych nawiasów, w kodzie znaku spoza zakresu Unicode. W programie przyjmującym cudze pliki taki przypadek kończy się w najlepszym razie nieczytelnym wyjątkiem, a w gorszym przepełnieniem stosu. Zobaczysz tu cztery narzędzia: zapisane wzorce wyników, testy właściwości, automatyczne psucie poprawnych wejść i pomiar pokrycia, który pokazuje ścieżki nieodwiedzone przez żaden test.

W tym module testy znajdują **trzy błędy** w kodzie z wcześniejszych modułów. Nie zostały podłożone celowo, choć na dwa z nich wskazywały uwagi w modułach 1.1 i 1.2.

---

Wejście, które coś zepsuło, warto potem zmniejszyć do kilku znaków i zostawić w testach na stałe, żeby ten sam błąd nie wrócił po następnej zmianie.

## 1. Pliki wzorcowe

Test tabelaryczny z modułu 1.4 sprawdza pierwszą linię komunikatu. Pełny wynik — sformatowaną scenę po odzyskiwaniu po błędach i wszystkie komunikaty z podkreśleniami — wygodniej trzymać w plikach: `test/golden/nazwa.scn` (wejście) i `nazwa.wzorzec` (oczekiwany wynik).

```dart
// plik: test/golden_test.dart
import 'dart:io';

import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/odporny.dart';
import 'package:test/test.dart';

/// Wszystko, co parser „widzi” w pliku: sformatowana scena + komunikaty.
String raport(String nazwa, String zrodlo) {
  final (scena, bledy) = analizuj(zrodlo);
  return [
    drukujScene(scena).trimRight(),
    for (final b in bledy) '\n${formatujBlad(b, plik: nazwa)}',
  ].join('\n');
}

void main() {
  final aktualizuj = Platform.environment['AKTUALIZUJ_WZORCE'] == '1';
  final pliki =
      Directory('test/golden')
          .listSync()
          .whereType<File>()
          .where((f) => f.path.endsWith('.scn'))
          .toList()
        ..sort((a, b) => a.path.compareTo(b.path));

  for (final plik in pliki) {
    final nazwa = plik.uri.pathSegments.last;
    test(nazwa, () {
      final wynik = raport(nazwa, plik.readAsStringSync());
      final wzorzec = File(
        plik.path.replaceFirst(RegExp(r'\.scn$'), '.wzorzec'),
      );
      if (aktualizuj || !wzorzec.existsSync()) {
        wzorzec.writeAsStringSync('$wynik\n');
        markTestSkipped('zapisano nowy wzorzec: ${wzorzec.path}');
        return;
      }
      expect(wynik, wzorzec.readAsStringSync().trimRight());
    });
  }
}
```

Zapisz jako `test/golden_test.dart` i utwórz katalog `test/golden` z trzema plikami wejściowymi:

```text
# test/golden/01-poprawna.scn
let r = 2;
sphere kula {
  center: (0, r, 0);
  radius: r * (1 + 0.5);
  color: rgb(1, 0.5, 0);
}

# test/golden/02-brak-srednika.scn
let a = 1
let b = a ^ 2 ^ 3;
box pudlo { min: (-1, -1, -1); max: (1, 1 1); }

# test/golden/03-ucieczki.scn
let s = "zła \q sekwencja";
let t = "dobra \u{41}";
```

(Linie `# ...` to tylko nazwy plików — nie wpisuj ich do środka.) Pierwsze uruchomienie zapisuje wzorce i oznacza testy jako pominięte; drugie już porównuje. Tak wygląda `test/golden/02-brak-srednika.wzorzec`:

```text
let b = a ^ 2 ^ 3;
box pudlo {
  min: (-1, -1, -1);
}

02-brak-srednika.scn:1:10: błąd: brakuje ";"
  |
1 | let a = 1
  |          ^

02-brak-srednika.scn:3:43: błąd: oczekiwano: ",", ")" albo operator; jest: liczba "1"
  |
3 | box pudlo { min: (-1, -1, -1); max: (1, 1 1); }
  |                                           ^
```

Gdy ktoś zmieni treść komunikatu, test pokaże różnicę:

```console
$ dart test test/golden_test.dart
+2 -1: 03-ucieczki.scn [E]
  Expected: 'let t = "dobra A";\n'
              '\n'
              '03-ucieczki.scn:1:14: błąd: nieznana ucieczka\n'
  ...
    Actual: 'let t = "dobra A";\n'
              '\n'
              '03-ucieczki.scn:1:14: błąd: nieznana sekwencja ucieczki\n'
  ...
     Which: is different.
            Expected: ...  nieznana ucieczka\n ...
              Actual: ...  nieznana sekwencja  ...
                                    ^
             Differ at offset 59
$ AKTUALIZUJ_WZORCE=1 dart test test/golden_test.dart
zapisano nowy wzorzec: test/golden/03-ucieczki.wzorzec
+0 ~3: All tests skipped.
$ dart test test/golden_test.dart
+3: All tests passed!
```

(Wynik przycięty w miejscach `...`.) Zasady pracy z wzorcami:

- **Zmiana wzorca jest częścią zmiany kodu.** Wzorce idą do repozytorium, a w przeglądzie kodu ich różnica pokazuje, co zobaczy użytkownik. Asercje w kodzie testu tego nie dają.
- **Aktualizacja tylko jawnie** (zmienna środowiskowa), nigdy automatycznie w CI — inaczej test, który „sam się naprawia”, niczego nie sprawdza.
- **Brakujący wzorzec to pominięty test, nie zaliczony.** `markTestSkipped` widać w raporcie, ale `dart test` kończy się wtedy kodem 0, więc CI będzie zielone, jeśli ktoś zapomni dodać wzorzec do repozytorium. W CI zamień ten przypadek na błąd, np. przez `fail(...)`, gdy ustawiona jest zmienna `CI`.

Wzorzec `03-ucieczki` ujawnia niedoskonałość leksera: po błędzie `\q` lekser zgłasza drugi błąd, „niezakończony napis” w kolumnie 26 — to **kaskada**: po nieznanej ucieczce lekser wznawia pracę za `\q`, więc zamykający cudzysłów traktuje jak otwarcie nowego napisu. Plik wzorcowy utrwala takie zachowanie w repozytorium, więc widać je przy przeglądzie i można je poprawić (ćwiczenie dla chętnych: po błędzie ucieczki dokończ napis do zamykającego cudzysłowu).

---

## 2. Testy właściwości z `glados`

Moduł 1.5 sprawdza `parse(drukuj(w)) == w` pętlą po losowych wyrażeniach. `glados` (wersja 1.1.7) daje dwie rzeczy, których pętla nie ma: integrację z `package:test` i **zmniejszanie** — po znalezieniu kontrprzykładu szuka najmniejszego, który nadal zawodzi.

Dla typów rekurencyjnych wbudowane generatory nie wystarczą. Piszemy własny przez `any.simple(generate:, shrink:)`: `generate` buduje losowe drzewo, `shrink` podaje prostsze warianty — poddrzewa i drzewa z uproszczonym jednym dzieckiem.

```dart
// plik: test/wlasnosci_test.dart
import 'dart:math' show min;

import 'package:glados/glados.dart';
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';
import 'package:parsowanie/scena/pratt.dart';

const _nazwy = ['a', 'b', 'x', 'kolor'];
const _funkcje = ['f', 'rgb', 'sqrt'];
const _znakiNapisow = 'ab "\\\n\t\r{}';

/// Losowe drzewo o głębokości ≤ [glebokosc].
Wyr losoweWyr(Random r, int glebokosc) {
  if (glebokosc <= 0 || r.nextInt(4) == 0) {
    return switch (r.nextInt(3)) {
      0 => Liczba([0.0, 1.0, 2.5, 1e-7, 1e21][r.nextInt(5)], 0, 0),
      1 => Nazwa(_nazwy[r.nextInt(_nazwy.length)], 0, 0),
      _ => Napis(
        String.fromCharCodes([
          for (var i = r.nextInt(4); i > 0; i--)
            _znakiNapisow.codeUnitAt(r.nextInt(_znakiNapisow.length)),
        ]),
        0,
        0,
      ),
    };
  }
  Wyr pod() => losoweWyr(r, glebokosc - 1);
  return switch (r.nextInt(5)) {
    0 => Negacja(pod(), 0, 0),
    1 => Binarny(OpBin.values[r.nextInt(5)], pod(), pod(), 0, 0),
    2 => Wektor([for (var i = 2 + r.nextInt(2); i > 0; i--) pod()], 0, 0),
    3 => Wywolanie(
      _funkcje[r.nextInt(3)],
      [for (var i = r.nextInt(3); i > 0; i--) pod()],
      0,
      0,
    ),
    _ => Skladowa(pod(), ['x', 'y'][r.nextInt(2)], 0, 0),
  };
}

/// Prostsze warianty węzła: jego poddrzewa i uproszczone liście.
Iterable<Wyr> uprosc(Wyr w) sync* {
  switch (w) {
    case Liczba(:final wartosc) when wartosc != 0:
      yield const Liczba(0, 0, 0);
    case Napis(:final wartosc) when wartosc.isNotEmpty:
      yield Napis(wartosc.substring(1), 0, 0);
      yield Napis(wartosc.substring(0, wartosc.length - 1), 0, 0);
    case Negacja(:final arg):
      yield arg;
      for (final a in uprosc(arg)) {
        yield Negacja(a, 0, 0);
      }
    case Binarny(:final op, :final lewy, :final prawy):
      yield lewy;
      yield prawy;
      for (final l in uprosc(lewy)) {
        yield Binarny(op, l, prawy, 0, 0);
      }
      for (final p in uprosc(prawy)) {
        yield Binarny(op, lewy, p, 0, 0);
      }
    case Wektor(:final skladowe) || Wywolanie(argumenty: final skladowe):
      yield* skladowe;
      for (var i = 0; i < skladowe.length; i++) {
        for (final s in uprosc(skladowe[i])) {
          final nowe = [...skladowe]..[i] = s;
          yield w is Wektor
              ? Wektor(nowe, 0, 0)
              : Wywolanie((w as Wywolanie).funkcja, nowe, 0, 0);
        }
      }
    case Skladowa(:final obiekt, :final nazwa):
      yield obiekt;
      for (final o in uprosc(obiekt)) {
        yield Skladowa(o, nazwa, 0, 0);
      }
    default:
  }
}

final dowolneWyr = any.simple<Wyr>(
  // `size` rośnie z każdą próbą (10, 11, 12, …) — bez limitu drzewa
  // rosłyby wykładniczo. Głębokość 1–6.
  generate: (r, size) => losoweWyr(r, min(6, 1 + size ~/ 100)),
  shrink: uprosc,
);

void main() {
  Glados(dowolneWyr, ExploreConfig(numRuns: 2000)).test(
    'parsuj(drukuj(w)) == w',
    (w) {
      final tekst = drukuj(w);
      expect(parsujWyrazenie(tekst).toString(), w.toString(), reason: tekst);
    },
  );

  // Test różnicowy: dwa parsery tej samej gramatyki muszą się zgadzać.
  Glados(dowolneWyr, ExploreConfig(numRuns: 2000)).test(
    'rekurencyjny == Pratt',
    (w) {
      final tekst = drukuj(w);
      expect(
        ParserScenyPratt(tekst).wyrazenie().toString(),
        ParserSceny(tekst).wyrazenie().toString(),
        reason: tekst,
      );
    },
  );
}
```

Zapisz jako `test/wlasnosci_test.dart`. Drugi test to test różnicowy z modułu 1.3 (parser rekurencyjny kontra Pratt) w postaci właściwości.

```console
$ dart test test/wlasnosci_test.dart
+2: All tests passed!
```

Żeby zobaczyć, jak działa zmniejszanie, zepsuj drukarkę — prawy argument potęgi bez nawiasów — w tymczasowym pliku testowym (usuń go po eksperymencie, bo celowo nie przechodzi):

```dart
// plik: test/demo/drukarka_z_bledem_test.dart
import 'package:glados/glados.dart';
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';

import '../wlasnosci_test.dart' show dowolneWyr;

/// Drukarka z błędem: prawy argument potęgi bez nawiasów.
String zBledem(Wyr w) => switch (w) {
  Binarny(op: OpBin.potega, :final lewy, :final prawy) =>
    '(${drukuj(lewy)}) ^ ${drukuj(prawy)}',
  _ => drukuj(w),
};

void main() {
  Glados(dowolneWyr, ExploreConfig(numRuns: 2000)).test('round-trip', (w) {
    final tekst = zBledem(w);
    expect(parsujWyrazenie(tekst).toString(), w.toString(), reason: tekst);
  });
}
```

```console
$ dart test test/demo/drukarka_z_bledem_test.dart
+0: round-trip (testing 2000 inputs)
Tested 224 inputs, shrunk 30 times.
Failing for input: (^ x (- 0 ""))
+0 -1: round-trip (testing 2000 inputs) [E]
  Expected: '(^ x (- 0 ""))'
    Actual: '(- (^ x 0) "")'
  ...
  (x) ^ 0 - ""
```

Pierwsze znalezione drzewo (224. próba) było duże; po 30 krokach zmniejszania zostało `x ^ (0 - "")` — trzy liście, od razu widać, że chodzi o nawias po prawej stronie `^`. Bez zmniejszania dostalibyśmy drzewo z kilkudziesięcioma węzłami.

### Ograniczenia `glados` 1.1.7

Wynikają ze źródeł (`~/.pub-cache/hosted/pub.dev/glados-1.1.7/lib/src/anys.dart`, `utils.dart`), a część potwierdza ten program:

```dart
import 'dart:math' show max, min;

import 'package:glados/glados.dart';

void main() {
  final r = Random(1);
  var maks = 0;
  for (var i = 0; i < 10000; i++) {
    final v = any.uint8(r, 1000).value;
    if (v > maks) maks = v;
  }
  print('any.uint8: największa wartość $maks');
  print('2 << 8 = ${2 << 8}, 2 << 63 = ${2 << 63}');
  final male = [for (var i = 0; i < 2000; i++) any.int(r, 10 + i).value];
  print('any.int przy 2000 próbach: ${male.reduce(min)}..${male.reduce(max)}');
  try {
    any.int64(r, 10);
    print('int64: działa');
  } on AssertionError catch (e) {
    print('int64: AssertionError (${e.message})');
  } catch (e) {
    print('int64: ${e.runtimeType}');
  }
}
// Oczekiwane wyjście:
// any.uint8: największa wartość 511
// 2 << 8 = 512, 2 << 63 = 0
// any.int przy 2000 próbach: -1980..1896
// int64: AssertionError (null)
```

- `any.uint8` to `intInRange(0, 2 << 8)`, czyli 0–511, a nie 0–255 (`2 << 8` = 512; miało być `1 << 8`). Analogicznie `uint16`, `uint32`, `int8`… są dwa razy za szerokie, a `int64` (`2 << 63` = 0) w ogóle nie działa: z asercjami `AssertionError`, bez nich `RangeError`.
- `any.int` generuje liczby w zakresie `±size`, a `size` rośnie o 1 na próbę — przy 2000 próbach to ok. ±2000. Duże liczby nie są testowane.
- `intInRange` dla zakresów ≥ 2^32 zwraca **zawsze `min`** — w `_nextIntUpTo` jest `upperPart << 32 + lowerPart`, a `+` wiąże mocniej niż `<<`.
- Zmniejszanie liczb całkowitych odejmuje po 1 — dla kontrprzykładu rzędu miliardów trwa w praktyce w nieskończoność (nasz test z dużymi liczbami trzeba było przerwać po 3 minutach).
- `size` rośnie z każdą próbą bez górnej granicy; generator rekurencyjny musi sam ograniczyć głębokość (stąd `min(6, …)`), inaczej drzewa rosną wykładniczo; bez tego limitu powyższy test nie skończył się w 3 minuty.

Wniosek: dla parserów i tak piszesz własne generatory — i wtedy te problemy znikają. Każdy generator, własny też, najpierw **sprawdź pod kątem tego, co produkuje** (min, max, rozkład). Zielony test na wąskim zakresie danych niewiele mówi.

---

## 3. Fuzzing mutacyjny

Testy właściwości generują **poprawne** drzewa. Fuzzer robi odwrotnie: bierze poprawne wejścia (korpus) i psuje je — usuwa fragmenty, wstawia „ciekawe” sekwencje, duplikuje, skleja. Szukamy wejścia, na którym parser rzuca czymś innym niż kontrolowany błąd składni.

```dart
// plik: lib/testowanie/fuzzer.dart
import 'dart:math';

/// Mutacyjny fuzzer tekstu: bierze poprawne wejścia i psuje je na kilka
/// sposobów naraz. Deterministyczny dla danego ziarna.
class Fuzzer {
  Fuzzer(this.korpus, {int ziarno = 1}) : _r = Random(ziarno);

  final List<String> korpus;
  final Random _r;

  /// Fragmenty, które często psują parsery: granice, ucieczki, zagnieżdżenia.
  static const ciekawe = [
    '(',
    ')',
    '{',
    '}',
    ';',
    ',',
    '"',
    r'\',
    r'\u{',
    '}',
    r'\u{110000}',
    r'\u{D800}',
    '1e999',
    '-',
    '^',
    '.',
    '0x',
    '\n',
    '\t',
    '\r',
    '\u0000',
    'let',
    'sphere',
    '((((((((',
    '))))))))',
    'é',
    '😀',
  ];

  String nastepny() {
    var s = korpus[_r.nextInt(korpus.length)];
    for (var k = 1 + _r.nextInt(4); k > 0; k--) {
      s = _mutuj(s);
    }
    return s;
  }

  String _mutuj(String s) {
    final i = s.isEmpty ? 0 : _r.nextInt(s.length + 1);
    switch (_r.nextInt(5)) {
      case 0: // usuń fragment
        final j = min(s.length, i + 1 + _r.nextInt(8));
        return s.substring(0, i) + s.substring(j);
      case 1: // wstaw ciekawy fragment
        return s.substring(0, i) +
            ciekawe[_r.nextInt(ciekawe.length)] +
            s.substring(i);
      case 2: // zamień znak na losowy ASCII
        if (i >= s.length) return s;
        return s.substring(0, i) +
            String.fromCharCode(32 + _r.nextInt(95)) +
            s.substring(i + 1);
      case 3: // zduplikuj fragment
        final j = min(s.length, i + 1 + _r.nextInt(16));
        return s.substring(0, j) + s.substring(i, j) + s.substring(j);
      default: // wklej kawałek innego wejścia
        final inny = korpus[_r.nextInt(korpus.length)];
        final a = _r.nextInt(inny.length);
        return s.substring(0, i) +
            inny.substring(a, min(inny.length, a + 20)) +
            s.substring(i);
    }
  }
}

/// Zmniejsza [wejscie], dopóki [nadalPada] zwraca true (usuwanie fragmentów
/// coraz mniejszej długości — uproszczony „delta debugging”).
String minimalizuj(String wejscie, bool Function(String) nadalPada) {
  var s = wejscie;
  for (var dl = s.length ~/ 2; dl >= 1; dl ~/= 2) {
    var i = 0;
    while (i + dl <= s.length) {
      final krotszy = s.substring(0, i) + s.substring(i + dl);
      if (nadalPada(krotszy)) {
        s = krotszy;
      } else {
        i += dl;
      }
    }
  }
  return s;
}
```

Zapisz jako `lib/testowanie/fuzzer.dart`. `minimalizuj` to uproszczony *delta debugging*: usuwa coraz krótsze fragmenty, dopóki błąd nadal występuje. Predykat `pada` w teście poniżej przyjmuje dowolny wyjątek, więc minimalizacja może po drodze przeskoczyć na inny błąd; gdy zależy ci na konkretnym, porównuj też typ wyjątku. Dla odpornego parsera z modułu 1.4 właściwość jest prosta: `analizuj` **nigdy** nie rzuca — wszystkie błędy wracają w liście.

```dart
// plik: test/fuzz_test.dart
import 'package:parsowanie/scena/odporny.dart';
import 'package:parsowanie/testowanie/fuzzer.dart';
import 'package:test/test.dart';

const korpus = [
  'let r = 2;\nsphere kula {\n  center: (0, r, 0);\n  radius: r * 1.5;\n'
      '  color: rgb(1, 0.5, 0);\n}\n',
  'let s = "napis \\"z\\" \\u{41}\\n";\n'
      'box b { min: (-1, -1, -1); max: (1, 1, 1) ^ 2; }\n',
  'plane p { normal: normalize((0, 1, 0)); offset: -a.y; }\n',
];

/// `analizuj` nie może rzucić niczym — wszystkie błędy wracają w liście.
bool pada(String s) {
  try {
    analizuj(s);
    return false;
  } catch (_) {
    return true;
  }
}

void main() {
  test('analizuj nie rzuca wyjątków (fuzzing, 50 000 wejść)', () {
    final f = Fuzzer(korpus, ziarno: 1);
    for (var i = 0; i < 50000; i++) {
      final s = f.nastepny();
      if (pada(s)) {
        final minimalny = minimalizuj(s, pada);
        try {
          analizuj(minimalny);
        } catch (e) {
          fail('próba $i: ${e.runtimeType} dla ${_pokaz(minimalny)}\n$e');
        }
      }
    }
  });

  test('głębokie zagnieżdżenie to błąd składni, nie przepełnienie stosu', () {
    for (final s in [
      'let a = ${'(' * 100000}1;',
      'let a = ${'-' * 100000}1;',
    ]) {
      expect(pada(s), isFalse);
    }
  });
}

String _pokaz(String s) => '"${s.replaceAll('\n', r'\n')}"';
```

Zapisz jako `test/fuzz_test.dart` i uruchom na kodzie z modułów 1.x:

```console
$ dart test test/fuzz_test.dart
+0 -1: analizuj nie rzuca wyjątków (fuzzing, 50 000 wejść) [E]
  próba 1333: RangeError dla ""\u{110000}"
  RangeError: Invalid value: Not in inclusive range 0..1114111: 1114112
+0 -2: głębokie zagnieżdżenie to błąd składni, nie przepełnienie stosu [E]
  Expected: false
    Actual: <true>
+0 -2: Some tests failed.
```

Dwa błędy:

1. **`\u{110000}`** — odpowiedź na pytanie z modułu [1.1](../01-reczne-parsery/01-lekser.md): lekser sprawdzał, że to poprawna liczba szesnastkowa, ale nie, że to poprawny punkt kodowy. `String.fromCharCode(0x110000)` rzuca `RangeError`. Minimalizacja skróciła przypadek do 11 znaków.
2. **Głębokie zagnieżdżenie** — zapowiadane w module [1.2](../01-reczne-parsery/02-parser-rekurencyjny.md): `let a = ((((…1` z 5000 nawiasów daje `StackOverflowError`. Przy 1000 nawiasach parser jeszcze działa; granica zależy od platformy i rozmiaru ramek, więc nie można na niej polegać.

Poprawka leksera:

```diff
         final kod = int.tryParse(hex, radix: 16);
-        if (kod == null || hex.isEmpty) {
+        if (kod == null ||
+            hex.isEmpty ||
+            kod < 0 ||
+            kod > 0x10FFFF ||
+            (kod >= 0xD800 && kod <= 0xDFFF)) {
           _blad('niepoprawna sekwencja \\u{...}', i, zamkniecie + 1);
         }
```

Warunek `kod < 0` nie jest teoretyczny: po pierwszej poprawce (tylko `> 0x10FFFF`) fuzzer od razu znalazł `\u{-1}` — `int.tryParse('-1', radix: 16)` to `-1`. To **trzeci** błąd. Zakres `D800–DFFF` (surogaty) nie rzuca wyjątku — `String.fromCharCode(0xD800)` tworzy samotny surogat — ale taki napis nie jest poprawnym Unicode i wywróci się dopiero przy `utf8.encode` gdzieś dalej (zamieni na `U+FFFD`), więc odrzucamy go od razu. (Akceptowany jest za to znak plus: `\u{+41}` to `A`, bo `int.tryParse` dopuszcza znak. Nieszkodliwe, ale jeśli specyfikacja tego nie przewiduje — sprawdzaj cyfry ręcznie.)

Poprawka zagnieżdżenia w `lib/scena/parser.dart` — licznik głębokości z limitem:

```diff
+  /// Limit zagnieżdżenia: głębsze wejście to błąd składni,
+  /// a nie `StackOverflowError`.
+  static const maksGlebokosc = 256;
+  int _glebokosc = 0;
+
+  Wyr zagniezdzone(Wyr Function() parsuj) {
+    if (_glebokosc >= maksGlebokosc) {
+      blad('zbyt głębokie zagnieżdżenie (limit: $maksGlebokosc)');
+    }
+    _glebokosc++;
+    try {
+      return parsuj();
+    } finally {
+      _glebokosc--;
+    }
+  }
+
   /// wyrazenie = suma
   Wyr wyrazenie() => suma();
 ...
   /// unarny = "-" unarny | potega
-  Wyr unarny() {
+  Wyr unarny() => zagniezdzone(() {
     if (czy(Rodzaj.minus)) {
 ...
     return potega();
-  }
+  });
```

i analogicznie w `lib/scena/pratt.dart`:

```diff
-  Wyr prefiks() {
+  Wyr prefiks() => zagniezdzone(() {
 ...
-  }
+  });
```

Gdzie wstawić licznik? W funkcję, przez którą przechodzi **każda** ścieżka rekurencji. W parserze rekurencyjnym to `unarny` (nawiasy: `pierwotny → wyrazenie → … → unarny`, negacja: `unarny → unarny`, potęga: `potega → unarny`), w Pratcie — `prefiks`. `try/finally` gwarantuje, że licznik zmaleje także wtedy, gdy parser odporny złapie błąd i wznowi pracę. Limit 256 to decyzja projektowa: w plikach pisanych ręcznie nie ma tylu poziomów nawiasów, a generator, który ich tyle wyprodukuje, dostanie czytelny błąd.

Ten limit chroni **parser**, a nie wszystko, co dzieje się z drzewem później. Suma `1+1+1+…` nie jest zagnieżdżona w źródle, więc parser czyta ją pętlą, ale buduje drzewo głębokie na tyle poziomów, ile jest operatorów. Rekurencyjny `Ewaluator` przepełnia na nim stos przy kilku tysiącach składników, a fuzzer z krótkim korpusem tego nie znajdzie. Ewaluator potrzebuje więc własnego limitu, w `lib/scena/ewaluator.dart`:

```diff
-  Wartosc ocen(Wyr w) => switch (w) {
+  /// Limit głębokości drzewa. `1+1+1+…` daje jeden poziom na operator.
+  static const maksGlebokosc = 500;
+  int _glebokosc = 0;
+
+  Wartosc ocen(Wyr w) {
+    if (_glebokosc >= maksGlebokosc) {
+      _blad(w, 'wyrażenie zbyt złożone (limit: $maksGlebokosc poziomów)');
+    }
+    _glebokosc++;
+    try {
+      return _ocen(w);
+    } finally {
+      _glebokosc--;
+    }
+  }
+
+  Wartosc _ocen(Wyr w) => switch (w) {
```

Funkcje `zwijaj` i `drukuj` z modułu 1.5 też są rekurencyjne. Jeśli użyjesz ich na drzewach z cudzych plików, oceń wyrażenie wcześniej albo dodaj im taki sam licznik.

```console
$ dart test test/fuzz_test.dart
+2: All tests passed!
$ dart test
+15: All tests passed!
```

> **Pułapka:** fuzzer znajduje tylko to, do czego mutacje potrafią dotrzeć, i tylko to, co sprawdza predykat. Ten wykrywa wyjątki, ale nie zauważy zawieszenia ani wejścia, które parsuje się minutę; do tego dodaj limit czasu na próbę. Nasza lista `ciekawe` zawiera `\u{110000}` — bez niej losowe mutacje znalazłyby ten błąd dużo później albo wcale. Fuzzery z prowadzeniem przez pokrycie (libFuzzer, AFL) same odkrywają takie wartości; w Darcie ich odpowiednika nie ma, więc lista „ciekawych” fragmentów musi pochodzić z twojej wiedzy o formacie. Podobnie z sumami kontrolnymi — zobacz ćwiczenie 4.

> **W aplikacji graficznej:** parser formatu sceny albo shaderów, który przyjmuje pliki od użytkowników (import, wtyczki, sieć), powinien mieć fuzz-test w CI. `StackOverflowError` czy `RangeError` przerywa wczytywanie w połowie: jeśli nikt go nie złapie, użytkownik nie dostaje ani sceny, ani komunikatu.

---

## 4. Pokrycie kodu

```console
$ dart test --coverage-path=coverage/lcov.info test/fuzz_test.dart test/golden_test.dart test/bledy_test.dart
+13: All tests passed!
```

Plik LCOV czytają edytory i narzędzia CI (opcje opisuje moduł [4.4 części 2](../../02-cli/04-jakosc-kodu/04-dart-test.md)). Podsumowanie wykonanych linii dla `lib/scena` (policzone z rekordów `DA:` w pliku LCOV):

| Plik | Pokrycie linii |
|------|----------------|
| `odporny.dart` | 106/106 (100%) |
| `pratt.dart` | 22/22 (100%) |
| `zrodlo.dart` | 21/21 (100%) |
| `drukarka.dart` | 41/41 (100%) |
| `format_bledu.dart` | 20/22 (91%) |
| `lekser.dart` | 112/124 (90%) |
| `parser.dart` | 82/141 (58%) |
| `ast.dart` | 14/40 (35%) |

Wyjaśnienia wymaga 58% dla `parser.dart`: `analizuj` używa parsera Pratta, więc metody `suma`, `iloczyn`, `unarny` parsera rekurencyjnego nie wykonują się w tych testach wcale — sprawdza je tylko test różnicowy z `wlasnosci_test.dart`, którego tu nie włączyliśmy. Pokrycie nie mówi, czy kod jest poprawny, ale dobrze pokazuje, **czego testy w ogóle nie dotykają**. Wysoki wynik też niewiele gwarantuje: pokrycie linii nie pokrywa wartości (`\u{110000}` przechodzi tę samą linię co `\u{41}`).

## Ściągawka

| Technika | Co sprawdza | Kiedy |
|----------|-------------|-------|
| testy tabelaryczne ([1.4](../01-reczne-parsery/04-bledy.md)) | konkretne wejście → konkretny wynik | regresje, przypadki z raportów błędów |
| pliki wzorcowe | pełny, długi wynik (drzewo, komunikaty) | zmiany formatowania błędów, AST, wyjścia CLI |
| testy właściwości | niezmienniki: `parse(print(t)) == t`, dwa parsery zgodne | drukarka, optymalizacje, alternatywne implementacje |
| fuzzing mutacyjny | „nigdy nie rzuca nieoczekiwanym wyjątkiem” | odporność na złośliwe i uszkodzone dane |
| pokrycie | które gałęzie w ogóle się wykonały | ocena, czego testy nie dotykają |

---

## Podsumowanie

1. Pliki wzorcowe dla długich wyników; aktualizacja tylko jawnie; różnice wzorców oglądaj w przeglądzie kodu.
2. Testy właściwości: `parse(print(t)) == t` i zgodność dwóch implementacji. Generator rekurencyjny z limitem głębokości i własnym `shrink`.
3. `glados` 1.1.7 ma błędy w generatorach liczb (`uint8` do 511, duże zakresy zawsze `min`, `int64` nie działa) i liniowe zmniejszanie liczb — sprawdzaj rozkład generatora.
4. Fuzzer mutacyjny + minimalizacja znalazł trzy błędy: `\u{110000}`, `\u{-1}`, `StackOverflowError` przy głębokim zagnieżdżeniu.
5. Limit zagnieżdżenia w funkcji, przez którą przechodzi każda ścieżka rekurencji, z `try/finally`.
6. Pokrycie pokazuje, czego testy nie dotykają; nie mówi, czy wartości brzegowe zostały sprawdzone.

---

## Ćwiczenia

### Ćwiczenie 1: Co zostanie? (Przewidź wynik)

```dart
import 'package:parsowanie/testowanie/fuzzer.dart';

void main() {
  print(minimalizuj('abcabc', (s) => s.contains('ca')));
  print(minimalizuj('aXbXc', (s) => 'X'.allMatches(s).length >= 2));
  var wywolan = 0;
  final w = minimalizuj('let a = (1 + "x") * 2;', (s) {
    wywolan++;
    return s.contains('"') && s.contains('*');
  });
  print('"$w" po $wywolan sprawdzeniach');
}
// Oczekiwane wyjście:
// ca
// XX
// ""*" po 14 sprawdzeniach
```

<details><summary>Odpowiedź</summary>

`minimalizuj` usuwa fragmenty, dopóki predykat jest prawdziwy, więc zostaje to, czego predykat potrzebuje — i nic więcej:

- `ca` — jedyne dwa znaki potrzebne do `contains('ca')`.
- `XX` — dwa znaki `X`, reszta usunięta (wynik nie musi być „sensownym” wejściem, tylko nadal wywoływać błąd).
- `"*` — z 22 znaków zostają dwa, po 14 wywołaniach predykatu. Liczba wywołań rośnie mniej więcej jak `n log n`; dla parsera, który przetwarza wejście w mikrosekundach, to bez znaczenia.

Pierwszy `"` zostaje, bo drugi (`x"`) leżał w usuniętym fragmencie — minimalizacja nie gwarantuje najkrótszego możliwego wyniku, tylko taki, z którego zwykle nie da się już usunąć pojedynczego znaku (pewność dałoby powtarzanie ostatniego przebiegu, aż nic nie ubędzie).

</details>

### Ćwiczenie 2: Właściwość, która nic nie sprawdza (Znajdź błąd)

Ktoś „uprościł” test w obie strony: porównuje napisy zamiast drzew. Drukarka ma poważny błąd — nigdy nie stawia nawiasów wokół operatorów binarnych. Dlaczego test tego nie wykrywa?

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';

/// Drukarka z błędem: operatory binarne nigdy nie dostają nawiasów.
String zBledem(Wyr w) => switch (w) {
  Binarny(:final op, :final lewy, :final prawy) =>
    '${zBledem(lewy)} ${op.symbol} ${zBledem(prawy)}',
  _ => drukuj(w),
};

void main() {
  const w = Binarny(
    OpBin.potega,
    Nazwa('x', 0, 0),
    Binarny(OpBin.minus, Liczba(0, 0, 0), Liczba(1, 0, 0), 0, 0),
    0,
    0,
  );
  final tekst = zBledem(w);
  final ponownie = zBledem(parsujWyrazenie(tekst));
  print('$tekst  →  $ponownie');
  print('napisy równe: ${tekst == ponownie}');
}
// Oczekiwane wyjście:
// x ^ 0 - 1  →  x ^ 0 - 1
// napisy równe: true
```

<details><summary>Odpowiedź</summary>

Właściwość `print(parse(print(t))) == print(t)` sprawdza tylko, że drukarka jest **stała punktowo** na własnym wyniku. Błędny wydruk `x ^ 0 - 1` (miało być `x ^ (0 - 1)`) parsuje się jako `(x ^ 0) - 1` — inne drzewo — ale to drzewo drukuje się... tak samo: `x ^ 0 - 1`. Napisy są równe, drzewa nie.

Porównuj drzewa (tu: S-wyrażenia bez pozycji):

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';

/// Drukarka z błędem: operatory binarne nigdy nie dostają nawiasów.
String zBledem(Wyr w) => switch (w) {
  Binarny(:final op, :final lewy, :final prawy) =>
    '${zBledem(lewy)} ${op.symbol} ${zBledem(prawy)}',
  _ => drukuj(w),
};

void main() {
  const w = Binarny(
    OpBin.potega,
    Nazwa('x', 0, 0),
    Binarny(OpBin.minus, Liczba(0, 0, 0), Liczba(1, 0, 0), 0, 0),
    0,
    0,
  );
  final ponownie = parsujWyrazenie(zBledem(w));
  print('$w  →  $ponownie');
  print('drzewa równe: ${'$w' == '$ponownie'}');
}
// Oczekiwane wyjście:
// (^ x (- 0 1))  →  (- (^ x 0) 1)
// drzewa równe: false
```

Ogólna zasada: właściwość musi porównywać rzeczy, które mogą się różnić, gdy kod jest błędny. Zepsuj raz kod celowo (jak w sekcji 2) i sprawdź, że test to wykrywa.

</details>

### Ćwiczenie 3: Losowa pętla (Przepisz idiomatycznie)

Test zigzag/LEB128 z modułów 3.1–3.2 napisany jako pętla. Przepisz go na `glados` z generatorem, który pokrywa zakres, jaki funkcja deklaruje (`|v| < 2^62`).

```dart
import 'dart:math';

import 'package:parsowanie/binarne/czytnik.dart';
import 'package:parsowanie/binarne/pisarz.dart';

void main() {
  final r = Random();
  for (var i = 0; i < 1000; i++) {
    final n = r.nextInt(1000) - 500;
    final p = PisarzBajtow()..leb128zz(n);
    if (CzytnikBajtow(p.wynik()).leb128zz() != n) print('BŁĄD dla $n');
  }
  print('koniec');
}
// Oczekiwane wyjście:
// koniec
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:glados/glados.dart';
import 'package:parsowanie/binarne/czytnik.dart';
import 'package:parsowanie/binarne/pisarz.dart';

/// Pełny zakres |v| < 2^62. Wbudowane `any.intInRange` nie nadaje się
/// (duże zakresy → zawsze min), a zmniejszanie przez połowienie zbiega szybko.
final dowolnyInt62 = any.simple<int>(
  generate: (r, size) =>
      ((r.nextInt(1 << 32) << 32) | r.nextInt(1 << 32)) >> 2,
  shrink: (n) sync* {
    if (n != 0) yield n ~/ 2;
    if (n < 0) yield -(n + 1);
  },
);

void main() {
  Glados(dowolnyInt62, ExploreConfig(numRuns: 1000)).test(
    'zigzag w obie strony',
    (n) {
      final p = PisarzBajtow()..leb128zz(n);
      expect(CzytnikBajtow(p.wynik()).leb128zz(), n);
    },
  );
}
// Oczekiwane wyjście:
// +1: All tests passed!
```

Co się zmieniło:

- Oryginał testował tylko `-500..499` — jedno- i dwubajtowe varinty. Kod wielobajtowy (do 9 bajtów) i znak przy dużych wartościach nie były sprawdzane.
- `Random()` bez ziarna: błąd znaleziony raz mógł nie powtórzyć się przy następnym uruchomieniu. `glados` domyślnie używa `Random(42)`.
- `print('BŁĄD')` nie zawala testu w CI; `expect` tak.
- Bez `>> 2` (pełny int64) ten test zawodzi: `glados` znalazł `6009336601577921105` i `leb128zz` rzuca `ArgumentError` (wynik zigzag nie mieści się w dodatnim `int`). To udokumentowane ograniczenie (`|v| < 2^62`) — właściwość wymusiła jego sprawdzenie, a generator ma odpowiadać kontraktowi funkcji.

Test `glados` uruchomiony przez `dart run` wypisuje wynik reportera `package:test`; w projekcie trzymaj go w `test/` i uruchamiaj `dart test`.

</details>

### Ćwiczenie 4: Fuzzer, który przechodzi przez sumy kontrolne (Zadanie)

Mini-fuzzer z modułu 3.1 psuł bajty GLB. Dla PNG ten sam pomysł prawie nic nie daje: prawie każda mutacja kończy się błędem CRC, więc dekoder dalej niż do sprawdzenia sum nie dociera. Napisz fuzzer dla `dekodujPng`, który psuje dane fragmentu `IHDR` albo `IDAT` i **przelicza CRC**, a wyniki grupuje według komunikatu błędu (z cyframi zamienionymi na `N`). Przeanalizuj grupy — czy któraś wygląda podejrzanie?

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/binarne/crc32.dart';
import 'package:parsowanie/binarne/png.dart';
import 'package:parsowanie/binarne/probki.dart';

void main() {
  final wzor = probkaPng(8, 6);
  final fragmenty = fragmentyPng(wzor).take(2).toList(); // IHDR, IDAT
  final r = Random(2);
  final grupy = <String, int>{};
  for (var i = 0; i < 20000; i++) {
    final k = Uint8List.fromList(wzor);
    final f = fragmenty[r.nextInt(2)];
    for (var m = r.nextInt(3); m >= 0; m--) {
      k[f.offset + 8 + r.nextInt(f.dane.length)] = r.nextInt(256);
    }
    // Długość | typ | dane | CRC(typ + dane) — przeliczamy CRC.
    final koniec = f.offset + 8 + f.dane.length;
    ByteData.sublistView(k).setUint32(koniec, crc32(Uint8List.sublistView(k, f.offset + 4, koniec)));
    String grupa;
    try {
      dekodujPng(k);
      grupa = 'poprawny';
    } on FormatException catch (e) {
      grupa = e.message.replaceAll(RegExp(r'\d+'), 'N').replaceAll('\n', ' ');
    } catch (e) {
      grupa = 'NIEOCZEKIWANY ${e.runtimeType}';
    }
    grupy.update(grupa, (n) => n + 1, ifAbsent: () => 1);
  }
  final posortowane = grupy.entries.toList()..sort((a, b) => b.value - a.value);
  for (final MapEntry(:key, :value) in posortowane) {
    print('${value.toString().padLeft(5)}  $key');
  }
}
// Oczekiwane wyjście:
//  9769  Filter error, bad data
//  5060  nieobsługiwany wariant PNG (głębia N, przeplot N)
//  2181  niedozwolone wymiary N×N
//  2053  IDAT: N B zamiast N B
//   905  nieobsługiwany typ koloru N
//    30  poprawny
//     2  IDAT: N B zamiast -N B
```

Nieoczekiwanych wyjątków brak (błędy zlib też są `FormatException`), ale jedna grupa jest podejrzana: **`IDAT: N B zamiast -N B`** — oczekiwany rozmiar danych jest **ujemny**. Skąd? Wymiary z `IHDR` to `u32` (do 2^32 − 1), a iloczyn `szer * wys` może przekroczyć 2^63 i przepełnić się do liczby ujemnej — wtedy przechodzi przez sprawdzenie `szer * wys > maksPikseli`, które miało chronić przed „bombą”. Tu ratuje nas późniejsze porównanie długości, ale gdyby kod alokował bufor po sprawdzeniu limitu, dostalibyśmy `RangeError` albo próbę gigantycznej alokacji. Poprawka w `lib/binarne/png.dart` — najpierw zakres (specyfikacja PNG ogranicza wymiary do 2^31 − 1), potem iloczyn:

```diff
-        if (szer == 0 || wys == 0 || szer * wys > maksPikseli) {
+        // Najpierw zakres (PNG: ≤ 2^31-1), dopiero potem iloczyn —
+        // inaczej szer * wys może się przepełnić i ominąć limit.
+        if (szer == 0 ||
+            wys == 0 ||
+            szer > 0x7FFFFFFF ||
+            wys > 0x7FFFFFFF ||
+            szer * wys > maksPikseli) {
```

Po poprawce grupa z ujemnym rozmiarem znika (te przypadki trafiają do „niedozwolone wymiary”). Dwa wnioski: fuzzer musi umieć przejść przez sumy kontrolne, żeby dotrzeć do ciekawego kodu; a nie każdy błąd objawia się wyjątkiem — czasem tylko dziwną liczbą w komunikacie.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [4.2 Parsowanie równoległe w isolate'ach](../04-strumienie/02-parsowanie-rownolegle.md) · **Następny moduł:** [6.1 Projekt końcowy: kompilator sceny](../06-projekt/01-projekt-koncowy.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
