---
id: "2.2"
title: "petitparser w praktyce"
difficulty: "advanced"
section: "02-kombinatory"
prerequisites:
  - "Kombinatory parserów od zera"
---

# 2.2 `petitparser` w praktyce

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [2.1 Kombinatory parserów od zera](01-kombinatory-od-zera.md), [1.3 Parsowanie Pratta](../01-reczne-parsery/03-pratt.md), [Pakiety i pubspec](../../01-jezyk/09-libraries/01-libraries-packages.md)
- **Cele nauki:**
  1. Pisać gramatyki w `petitparser` 7.3: prymitywy, sekwencje z typowanymi rekordami, `map2`/`map3`, `skip`, `starSeparated`, `token()`.
  2. Organizować większe gramatyki w `GrammarDefinition` z `ref0` i budować parser od wybranej reguły.
  3. Budować wyrażenia z priorytetami przez `ExpressionBuilder` — z tym samym AST co ręczny parser z sekcji 1.
  4. Debugować i profilować gramatyki narzędziami `trace`, `profile`, `progress`, `backtrack`, `diagnose` i `linter`, i zmierzyć wydajność wobec `jsonDecode` i ręcznego parsera.

---

`petitparser` to biblioteka kombinatorów parserów dla Darta. Idee są te same co w module [2.1](01-kombinatory-od-zera.md) — parser jest obiektem, gramatyka to wyrażenie, wybór jest uporządkowany (PEG) — ale dostajesz bogaty zestaw prymitywów, typowane sekwencje na rekordach, pozycje tokenów, budowniczego wyrażeń i komplet narzędzi diagnostycznych.

Własny zestaw z poprzedniego modułu pokazuje mechanikę, ale do prawdziwego formatu brakuje mu wielu rzeczy: zakresów znaków, powtórzeń z separatorem, pozycji w wejściu i narzędzi do podglądania, co parser próbował dopasować. Pisanie ich samemu to praca niezwiązana z twoim formatem. Poznasz więc bibliotekę na przykładach, które są przydatne same w sobie: CSV z cudzysłowami, JSON i wyrażenia z priorytetami. Osobno zobaczysz, jak znaleźć w gramatyce regułę, która psuje wynik albo zabiera czas, i ile ta wygoda kosztuje w porównaniu z parserem wbudowanym w Darta.

Instalacja: `dart pub add petitparser` (przykłady zweryfikowane z `petitparser: ^7.3.0`).

---

## 1. Podstawy na przykładzie CSV

Do prostego CSV `split(',')` wydaje się wystarczać, dopóki nie pojawią się pola w cudzysłowach z przecinkami, podwojonymi cudzysłowami i znakami nowej linii w środku. Gramatyka (RFC 4180 w uproszczeniu):

```dart
import 'package:petitparser/petitparser.dart';

Parser<List<List<String>>> csv() {
  // Pole w cudzysłowie: "" oznacza jeden cudzysłów, wolno też \n i ,
  final cytowane = seq3(
    char('"'),
    [string('""').map((_) => '"'), pattern('^"').plusString()]
        .toChoiceParser()
        .star()
        .map((czesci) => czesci.join()),
    char('"'),
  ).map3((_, tresc, _) => tresc);
  final zwykle = pattern('^,"\r\n').starString();
  final pole = [cytowane, zwykle].toChoiceParser(); // Parser<String>
  final Parser<List<String>> wiersz =
      pole.plusSeparated(char(',')).map((l) => l.elements);
  final nowaLinia = string('\r\n').or(char('\n'));
  return wiersz
      .plusSeparated(nowaLinia)
      .map<List<List<String>>>((l) => l.elements)
      // "\n" na końcu pliku daje pusty ostatni wiersz [''] — odrzuć go.
      .map((w) => switch (w) {
            [...final reszta, ['']] when reszta.isNotEmpty => reszta,
            _ => w,
          })
      .end();
}

void main() {
  const dane = 'nazwa,x,y\n'
      'kula,1.5,"2,5"\n'
      '"Napis ""w cudzysłowie""",0,0\r\n'
      '"dwie\nlinie",,\n';
  for (final wiersz in csv().parse(dane).value) {
    print(wiersz.map((p) => '[$p]').join(' '));
  }
}
// Oczekiwane wyjście:
// [nazwa] [x] [y]
// [kula] [1.5] [2,5]
// [Napis "w cudzysłowie"] [0] [0]
// [dwie
// linie] [] []
```

Co się tu dzieje:

- `seq3(...)` zwraca parser rekordu `(String, String, String)`, a `map3` rozbiera go na trzy argumenty. Nieistotne wartości dostają nazwę `_` (od Darta 3.7 może się ona powtarzać na liście parametrów).
- `pattern('^,"\r\n')` — klasa znaków z negacją: wszystko oprócz przecinka, cudzysłowu i końców linii. `starString()`/`plusString()` zwracają od razu `String`, bez listy znaków (to odpowiednik naszego `ciag` z modułu 2.1).
- `plusSeparated` zwraca `SeparatedList` z elementami **i** separatorami; `.elements` daje same elementy.
- `[a, b].toChoiceParser()` zachowuje typ `Parser<String>`, a `a.or(b)` w 7.3 zwraca `Parser<dynamic>` — wtedy typ wyniku „rozmywa się” w dalszej części gramatyki i analizator zgłasza błąd dopiero przy `return`.
- `.end()` wymusza dopasowanie całego wejścia.
  Bez niego parser zwróci sukces po dopasowaniu samego początku i po cichu zignoruje resztę pliku.
- Ostatni `map` usuwa pusty wiersz z końca. Po ostatnim `\n` parser widzi separator wierszy i pusty wiersz (pole `zwykle` może być puste), a RFC 4180 dopuszcza końcowy znak nowej linii.
- `.value` na nieudanym wyniku rzuca wyjątek. Gdy dane pochodzą od użytkownika, sprawdź `Success`/`Failure`, jak w sekcji 2.

---

## 2. Większe gramatyki: `GrammarDefinition`

Gdy reguł jest kilkanaście, a część z nich jest wzajemnie rekurencyjna, wygodniej zapisać je jako metody klasy `GrammarDefinition`. Odwołania między regułami robi się przez `ref0(metoda)` — biblioteka rozwiązuje cykle przy `build()`. Poniżej JSON z dwoma uproszczeniami: gramatyka nie zna ucieczek `\uXXXX` (odrzuca poprawny napis `"\u0041"`), a za to przyjmuje liczby z zerami na początku (`007`), których JSON zabrania:

```dart
import 'package:petitparser/petitparser.dart';

/// JSON jako GrammarDefinition: jedna metoda na regułę, `ref0` do odwołań.
class Json extends GrammarDefinition<Object?> {
  @override
  Parser<Object?> start() => ref0(wartosc).trim().end();

  Parser<Object?> wartosc() => [
        ref0(obiekt),
        ref0(tablica),
        ref0(napis),
        ref0(liczba),
        string('true').map((_) => true),
        string('false').map((_) => false),
        string('null').map((_) => null),
      ].toChoiceParser(failureJoiner: selectFarthestJoined).trim();

  Parser<Map<String, Object?>> obiekt() => ref0(para)
      .starSeparated(char(',').trim())
      .skip(before: char('{').trim(), after: char('}').trim())
      .map((lista) => Map.fromEntries(lista.elements));

  Parser<MapEntry<String, Object?>> para() =>
      seq3(ref0(napis).trim(), char(':').trim(), ref0(wartosc))
          .map3((k, _, v) => MapEntry(k, v));

  Parser<List<Object?>> tablica() => ref0(wartosc)
      .starSeparated(char(',').trim())
      .skip(before: char('[').trim(), after: char(']').trim())
      .map((lista) => lista.elements);

  Parser<String> napis() => seq3(
        char('"'),
        [
          pattern('^"\\\\').plusString(),
          seq2(char('\\'), pattern('"\\\\/bfnrt')).map2((_, c) => switch (c) {
                'n' => '\n',
                't' => '\t',
                'b' => '\b',
                'f' => '\f',
                'r' => '\r',
                _ => c,
              }),
        ].toChoiceParser().star().map((czesci) => czesci.join()),
        char('"'),
      ).map3((_, s, _) => s);

  Parser<num> liczba() => seq4(
        char('-').optional(),
        digit().plus(),
        seq2(char('.'), digit().plus()).optional(),
        seq3(pattern('eE'), pattern('+-').optional(), digit().plus()).optional(),
      ).flatten(message: 'liczba').map(num.parse);
}

void main() {
  final json = Json().build();
  print(json.parse('{"kula": {"r": 1.5, "srodek": [0, -2e1, 3]}, "ok": true, "n": null}').value);
  print(json.parse(r'["a\"b\n", []]').value);
  for (final zle in ['{"a": 1,}', '[1 2]', '{"a" 1}']) {
    final wynik = json.parse(zle);
    if (wynik case Failure(:final message, :final position)) {
      final (:line, :column) = zle.locationAt(position);
      print('$zle → $line:$column $message');
    }
  }
  // Pojedyncza reguła jako osobny parser:
  final def = Json();
  print(def.buildFrom(def.liczba()).parse('-12.5e2').value);
}
// Oczekiwane wyjście:
// {kula: {r: 1.5, srodek: [0, -20.0, 3]}, ok: true, n: null}
// [a"b
// , []]
// {"a": 1,} → 1:8 "}" expected
// [1 2] → 1:4 "]" expected
// {"a" 1} → 1:2 "}" expected
// -1250.0
```

- `toChoiceParser(failureJoiner: selectFarthestJoined)` — gdy wszystkie alternatywy zawiodą, komunikat bierze porażki, które dotarły najdalej (ta sama heurystyka co w module 2.1), zamiast domyślnie ostatniej.
- `buildFrom(def.liczba())` buduje parser od dowolnej reguły — wygodne w testach jednostkowych pojedynczych reguł.
- `String.locationAt(pozycja)` (nowość w 7.3) zamienia offset porażki na rekord `(line:, column:)`.

Ostatni komunikat jest słaby: dla `{"a" 1}` biblioteka mówi `"}" expected` w kolumnie 2, a brakuje `:` w kolumnie 6. Przyczyna: `starSeparated` akceptuje **zero** elementów, więc nieudana para nie jest błędem — obiekt jest pusty, a porażka pojawia się dopiero na `}`. Informacja o tym, że para dotarła do kolumny 6, ginie. Jak to zobaczyć — w sekcji 4.

---

## 3. Wyrażenia: `ExpressionBuilder`

Wyrażenia to ta część gramatyki, w której reguły pisane ręcznie dla każdego poziomu priorytetu są najbardziej do siebie podobne.

`ExpressionBuilder` to wbudowany parser wyrażeń z priorytetami — koncepcyjnie odpowiednik tabeli Pratta z modułu [1.3](../01-reczne-parsery/03-pratt.md). Definiujesz prymitywy (atomy) i **grupy operatorów od najmocniej wiążącej do najsłabszej**; w każdej grupie operatory prefiksowe, postfiksowe, lewo- i prawostronnie łączne. Poniżej wyrażenia naszego języka sceny, budujące **to samo AST** (`package:parsowanie/scena/ast.dart`) co ręczny parser — z pozycjami z `token()`:

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/pratt.dart';
import 'package:petitparser/petitparser.dart';

/// Wyrażenia języka sceny na ExpressionBuilder — z tym samym AST co w sekcji 1.
Parser<Wyr> wyrazeniaSceny() {
  final builder = ExpressionBuilder<Wyr>();
  final liczba = seq3(
    digit().plus(),
    seq2(char('.'), digit().plus()).optional(),
    seq3(pattern('eE'), pattern('+-').optional(), digit().plus()).optional(),
  ).flatten(message: 'liczba').token().trim();
  final nazwa = seq2(pattern('a-zA-Z_'), pattern('a-zA-Z0-9_').star())
      .flatten(message: 'identyfikator')
      .token()
      .trim();
  final przecinek = char(',').trim();

  builder
    ..primitive(liczba.map((t) => Liczba(double.parse(t.value), t.start, t.stop)))
    ..primitive(seq4(
      nazwa,
      char('(').trim(),
      builder.loopback.starSeparated(przecinek),
      char(')').token().trim(),
    ).map4((n, _, args, z) => Wywolanie(n.value, args.elements, n.start, z.stop)))
    ..primitive(nazwa.map((t) => Nazwa(t.value, t.start, t.stop)))
    // Nawias albo wektor — wspólny prefiks, decyzja po liczbie elementów.
    ..primitive(seq3(
      char('(').token().trim(),
      builder.loopback.plusSeparated(przecinek),
      char(')').token().trim(),
    ).map3((o, lista, z) => lista.elements.length == 1
        ? lista.elements.single
        : Wektor(lista.elements, o.start, z.stop)));

  // Grupy od NAJMOCNIEJ wiążącej do najsłabszej.
  builder.group().postfix(
        seq2(char('.').trim(), nazwa),
        (w, op) => Skladowa(w, op.$2.value, w.start, op.$2.stop),
      );
  builder.group().right(char('^').trim(),
      (a, _, b) => Binarny(OpBin.potega, a, b, a.start, b.koniec));
  builder.group().prefix(char('-').token().trim(),
      (op, w) => Negacja(w, op.start, w.koniec));
  builder.group()
    ..left(char('*').trim(), (a, _, b) => Binarny(OpBin.razy, a, b, a.start, b.koniec))
    ..left(char('/').trim(), (a, _, b) => Binarny(OpBin.przez, a, b, a.start, b.koniec));
  builder.group()
    ..left(char('+').trim(), (a, _, b) => Binarny(OpBin.plus, a, b, a.start, b.koniec))
    ..left(char('-').trim(), (a, _, b) => Binarny(OpBin.minus, a, b, a.start, b.koniec));
  return builder.build().end();
}

void main() {
  final p = wyrazeniaSceny();
  for (final s in ['1 - 2 - 3', '2 ^ 3 ^ 2', '-2 ^ 2', '2 ^ -1', '(1, 2, 3).x * 2', 'f(1, g(2), h())', '2 * -3 ^ 2']) {
    final pp = p.parse(s).value.toString();
    final reczny = ParserScenyPratt(s).wyrazenie().toString();
    print('${s.padRight(16)} ${pp.padRight(28)} ${pp == reczny ? 'zgodne' : 'RÓŻNE: $reczny'}');
  }
}
// Oczekiwane wyjście:
// 1 - 2 - 3        (- (- 1 2) 3)                zgodne
// 2 ^ 3 ^ 2        (^ 2 (^ 3 2))                zgodne
// -2 ^ 2           (neg (^ 2 2))                zgodne
// 2 ^ -1           (^ 2 (neg 1))                zgodne
// (1, 2, 3).x * 2  (* (. (vec 1 2 3) x) 2)      zgodne
// f(1, g(2), h())  (call f 1 (call g 2) (call h)) zgodne
// 2 * -3 ^ 2       (* 2 (neg (^ 3 2)))          zgodne
```

Na 5000 losowych wyrażeń z generatora z modułu 1.3 oba parsery dają identyczne drzewa (ten sam test różnicowy). Uwagi:

- `builder.loopback` to odwołanie do całego budowanego wyrażenia — do argumentów funkcji i wnętrza nawiasów.
- `2 ^ -1` działa dopiero od wersji 7.3.0 (CHANGELOG: „Support lower-precedence prefix operators on the right-hand side of infix operators”). W starszych wersjach prefiks o niższym priorytecie po prawej stronie `^` był błędem składni — jeśli trafisz na stary kod z obejściem, to jest powód.
- Kolejność prymitywów ma znaczenie (PEG): wywołanie `nazwa(` musi być przed samą nazwą.
- `token()` daje `Token` z `start`/`stop` — to nasze `start`/`koniec` w węzłach AST.

---

## 4. Debugowanie i profilowanie gramatyki

`package:petitparser/debug.dart` zawiera pięć narzędzi, które **opakowują** istniejący parser (nie trzeba zmieniać gramatyki). Wszystkie przyjmują opcjonalny `output` (domyślnie `print`) i `predicate`, który filtruje instrumentowane parsery.

### `trace` — drzewo aktywacji

```dart
import 'package:petitparser/debug.dart';
import 'package:petitparser/petitparser.dart';

void main() {
  trace(seq2(letter(), digit().star())).parse('a12');
}
// Oczekiwane wyjście:
// SequenceParser2<String, List<String>>
//   SingleCharacterParser[letter expected]
//   Success<String>[1:2]: a
//   PossessiveRepeatingParser<String>[0..*]
//     SingleCharacterParser[digit expected]
//     Success<String>[1:3]: 1
//     SingleCharacterParser[digit expected]
//     Success<String>[1:4]: 2
//     SingleCharacterParser[digit expected]
//     Failure[1:4]: digit expected
//   Success<List<String>>[1:4]: [1, 2]
// Success<(String, List<String>)>[1:4]: (a, [1, 2])
```

Wcięcie to wejście do parsera, powrót o poziom — wynik. `[1:2]` to linia i kolumna **po** dopasowaniu. Na większej gramatyce wydruk ma tysiące linii; ogranicz go przez `predicate`, np. `predicate: (p) => p is ChoiceParser`.

### `diagnose` — najdalsza porażka ze stosem reguł

Wracamy do słabego komunikatu z sekcji 2. `diagnose` zapisuje porażki na **najdalszej** pozycji razem ze stosem aktywnych parserów i wypisuje je, gdy całe parsowanie zawiedzie:

```dart
import 'package:petitparser/debug.dart';
import 'package:petitparser/petitparser.dart';

void main() {
  final napis = seq3(char('"'), pattern('^"').starString(), char('"'))
      .map3((_, s, _) => s);
  final para = seq3(napis.trim(), char(':').trim(), digit().plusString().trim());
  final obiekt = para
      .starSeparated(char(','))
      .skip(before: char('{').trim(), after: char('}').trim())
      .end();

  print(obiekt.parse('{"a" 1}')); // komunikat domyślny
  diagnose(obiekt, predicate: (p) => p is CharacterParser).parse('{"a" 1}');
}
// Oczekiwane wyjście:
// Failure[1:2]: "}" expected
// 1:6: whitespace expected (SingleCharacterParser[whitespace expected])
// 1:6: whitespace expected (SingleCharacterParser[whitespace expected])
// 1:6: ":" expected (SingleCharacterParser[":" expected])
```

Domyślny komunikat wskazuje kolumnę 2, `diagnose` — kolumnę 6 i brakujący `:`. Filtr `predicate: (p) => p is CharacterParser` ogranicza stos do prymitywów, bo pełny stos to kilkanaście opakowań (`TrimmingParser`, `MapParser`…). W kodzie produkcyjnym tę samą informację możesz zebrać własnym `output` i zamienić na komunikat dla użytkownika.

### `profile` — gdzie idzie czas

```dart
import 'package:petitparser/debug.dart';
import 'package:petitparser/petitparser.dart';

void main() {
  final parser = seq2(letter(), word().star());
  profile(parser).parse('f1234567890');
}
// Przykładowe wyjście (zależy od maszyny):
// 1	1	0	625	SequenceParser2<String, List<String>>
// 1	1	0	266	SingleCharacterParser[letter expected]
// 1	1	0	240	PossessiveRepeatingParser<String>[0..*]
// 11	10	1	103	SingleCharacterParser[letter or digit expected]
```

Kolumny: liczba aktywacji, sukcesów, porażek i mikrosekundy (łącznie z dziećmi). Parser z dużą liczbą porażek względem sukcesów to kandydat do przestawienia alternatyw; parser z zerem aktywacji — martwa reguła.

### `backtrack` i `progress` — nawracanie

`backtrack` liczy, ile razy **ten sam** obiekt parsera uruchomiono na **tej samej** pozycji — czyli zjawisko z sekcji 3 modułu 2.1. `progress` rysuje ruch kursora: skok wstecz to nawracanie.

```dart
import 'package:petitparser/debug.dart';
import 'package:petitparser/petitparser.dart';

void main() {
  // Wspólny prefiks (te same obiekty!) w dwóch alternatywach.
  final otw = char('(');
  final liczba = digit().plusString();
  final zle = [
    seq3(otw, liczba, char('!')),
    seq3(otw, liczba, char(')')),
  ].toChoiceParser();

  print('--- backtrack');
  backtrack(zle).parse('(123)');
  print('--- progress');
  progress(zle).parse('(12)');
}
// Oczekiwane wyjście:
// --- backtrack
// 2	1	1	2@0	SingleCharacterParser["(" expected]
// 2	1	1	2@1	RepeatingCharacterParser[digit expected, 1..*]
// --- progress
// * ChoiceParser<(String, String, String)>
// * SequenceParser3<String, String, String>
// * SingleCharacterParser["(" expected]
// ** RepeatingCharacterParser[digit expected, 1..*]
// **** SingleCharacterParser["!" expected]
// * SequenceParser3<String, String, String>
// * SingleCharacterParser["(" expected]
// ** RepeatingCharacterParser[digit expected, 1..*]
// **** SingleCharacterParser[")" expected]
```

> **Pułapka:** `backtrack` liczy aktywacje per **obiekt** parsera. Gdyby w obu alternatywach stały osobne `char('(')` i `digit().plusString()`, narzędzie nie zgłosiłoby niczego, choć praca jest powtarzana tak samo. W gramatykach z `GrammarDefinition` reguły z `ref0` są współdzielone, więc ten problem dotyczy głównie gramatyk pisanych „inline”.

### `linter` i `optimize` — analiza statyczna

`package:petitparser/reflection.dart` analizuje graf parserów bez uruchamiania go:

```dart
import 'package:petitparser/petitparser.dart';
import 'package:petitparser/reflection.dart';

void main() {
  // 'a' przesłania 'ab': druga alternatywa nigdy nie zostanie wybrana.
  final p = [char('a'), string('ab'), char('c')].toChoiceParser().star().end();
  for (final problem in linter(p)) {
    print('${problem.type.name}: ${problem.title}');
    print('  ${problem.description}');
  }
  print(p.parse('abc'));
  print('parserów w grafie: ${allParser(p).length} → '
      '${allParser(optimize(p)).length} po optimize()');
}
// Oczekiwane wyjście:
// warning: Shadowed choice
//   The choice at index 0 (SingleCharacterParser["a" expected]) shadows index 1 (StringParser), so the later choice can never match. Reorder the more specific choice first.
// Failure[1:2]: end of input expected
// parserów w grafie: 8 → 8 po optimize()
```

`linter` dobrze wstawić do testów gramatyki (`expect(linter(parser), isEmpty)`). `optimize` przepisuje graf (scala wybory znaków, usuwa zbędne opakowania); na naszej gramatyce JSON zmniejszył graf z 76 do 59 parserów, ale czas parsowania się nie zmienił — zysk zależy od gramatyki, zawsze mierz.

---

## 5. Wydajność

Pomiar porównuje gramatykę JSON z sekcji 2 z `jsonDecode` (natywny parser w VM) oraz kalkulator na `ExpressionBuilder` z wynikami z modułu [2.1](01-kombinatory-od-zera.md) (wejście tej samej postaci: 200 000 działań, ok. 2,6 mln znaków). Program zakłada, że klasa `Json` z sekcji 2 jest w pliku `bin/json_pp.dart` obok niego.

```dart
import 'dart:convert';
import 'dart:math' as math;

import 'package:petitparser/petitparser.dart';

import 'json_pp.dart' show Json; // gramatyka z sekcji 2

int najlepszy(void Function() f, {int proby = 5}) {
  var min = 1 << 30;
  for (var i = 0; i < proby; i++) {
    final z = Stopwatch()..start();
    f();
    min = math.min(min, z.elapsedMilliseconds);
  }
  return min;
}

void main() {
  final r = math.Random(1);
  final dane = jsonEncode([
    for (var i = 0; i < 40000; i++)
      {
        'nazwa': 'kula$i',
        'srodek': [r.nextDouble(), r.nextDouble() * 10, -r.nextDouble()],
        'promien': r.nextInt(100) / 4,
        'widoczna': i.isEven,
      },
  ]);
  final json = Json().build();
  print('JSON ${(dane.length / 1e6).toStringAsFixed(1)} MB, wyniki równe: '
      '${jsonEncode(json.parse(dane).value) == jsonEncode(jsonDecode(dane))}');
  final tPetit = najlepszy(() => json.parse(dane));
  final tDecode = najlepszy(() => jsonDecode(dane));
  print('petitparser: $tPetit ms, jsonDecode: $tDecode ms '
      '(${(tPetit / tDecode).toStringAsFixed(1)}×)');

  // Kalkulator: to samo wejście co w module 2.1 (200 000 działań).
  final b = StringBuffer('0');
  for (var k = 0; k < 200000; k++) {
    b.write(' ${'+-*'[r.nextInt(3)]} (${r.nextInt(100)} + ${r.nextInt(10)}.5)');
  }
  final wejscie = b.toString();
  final builder = ExpressionBuilder<double>()
    ..primitive(seq2(digit().plus(), seq2(char('.'), digit().plus()).optional())
        .flatten()
        .trim()
        .map(double.parse));
  builder.wrapper(char('(').trim(), char(')').trim(), (_, w, _) => w);
  builder.group().left(char('*').trim(), (a, _, b) => a * b);
  builder.group()
    ..left(char('+').trim(), (a, _, b) => a + b)
    ..left(char('-').trim(), (a, _, b) => a - b);
  final kalk = builder.build().end();
  print('kalkulator petitparser: ${najlepszy(() => kalk.parse(wejscie))} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// JSON 4.9 MB, wyniki równe: true
// petitparser: 167 ms, jsonDecode: 34 ms (4.9×)
// kalkulator petitparser: 177 ms
```

| Parser (ok. 2,6 mln znaków wyrażeń) | Czas (JIT, ta sama maszyna) |
|-------------------------------------|-----------------------------|
| własne kombinatory z modułu 2.1 | ok. 750–950 ms |
| `petitparser` `ExpressionBuilder` | ok. 180–210 ms |
| ręczny parser zstępujący (moduł 2.1) | ok. 20 ms |

`petitparser` jest kilka razy szybszy od kombinatorów z modułu 2.1, ale wciąż o rząd wielkości wolniejszy od ręcznego parsera, a gramatyka JSON — ok. 4–5 razy wolniejsza od `jsonDecode`. Dla DSL-i, konfiguracji i prototypów to zwykle wystarcza. Głębokie zagnieżdżenie przepełnia stos także tutaj: gramatyka `"(" x ")" | "x"` przeszła 1000 nawiasów, a przy 5000 zgłosiła `StackOverflowError`. Dla formatów, przez które przechodzą setki megabajtów, wróć do sekcji 1 i 4.

> **W aplikacji graficznej:** `petitparser` nadaje się na pierwszą wersję parsera formatu sceny: gramatykę łatwo zmieniać, a `linter` i `diagnose` pomagają ją dopracować. Gdy format się ustabilizuje i profil pokaże parsowanie na ścieżce krytycznej, gramatyka z `GrammarDefinition` jest gotową specyfikacją dla ręcznego parsera — a obie implementacje możesz porównywać testem różnicowym.

### Strumienie (nowość w 7.2)

`package:petitparser/stream.dart` pozwala parsować ciąg dopasowań z `Stream<String>` dzielonego na kawałki w dowolnych miejscach:

```dart
import 'package:petitparser/petitparser.dart';
import 'package:petitparser/stream.dart';

Future<void> main() async {
  final tag = seq3(char('<'), word().plus(), char('>')).flatten();
  final kawalki = Stream.fromIterable(['<al', 'pha><be', 'ta>']);
  print(await kawalki.parseWith(tag).toList());
}
// Oczekiwane wyjście:
// [<alpha>, <beta>]
```

Dokumentacja ostrzega: token przecięty granicą kawałka musi mieć wyraźny **znacznik końca** (tu `>`), bo zachłanny parser na końcu kawałka zwraca sukces od razu. Do tego problemu — granic tokenów na styku kawałków — wrócimy przy własnym parserze strumieniowym w module [4.1](../04-strumienie/01-parsowanie-strumieniowe.md).

## Ściągawka

| Potrzeba | W `petitparser` 7.3 | Na co uważać |
|----------|---------------------|--------------|
| znak / napis | `char('a')`, `string('let')`, `pattern('a-z_')`, `digit()`, `letter()` | `pattern` używa składni klas znaków (`^` neguje) |
| sekwencja | `seq2`…`seq9`, `a.then(b)` → rekord | `map2`…`map9` rozbierają rekord na argumenty |
| alternatywa | `[a, b].toChoiceParser()`, `a.or(b)` | kolejność, `failureJoiner` decyduje o komunikacie |
| powtórzenia | `star()`, `plus()`, `starSeparated(sep)` → `SeparatedList` | `.elements` daje same elementy |
| tekst dopasowania | `flatten()`, `plusString()` | `flatten` zamiast `join()` na liście znaków |
| białe znaki | `trim()` | po obu stronach; w gramatyce zwykle wystarczy jedna |
| pozycje | `token()` → `Token` z `start`, `stop`, `value` | `startLocation` liczy linię i kolumnę |
| rekursja | `undefined()` + `set`, albo `GrammarDefinition` + `ref0` | `ref()` bez numeru jest przestarzałe w 7.3 |
| wyrażenia | `ExpressionBuilder` | grupy od najmocniej wiążącej |
| diagnostyka | `package:petitparser/debug.dart`, `reflection.dart` | instrumentacja spowalnia — tylko w czasie rozwoju |

---

## Podsumowanie

1. `petitparser` 7.3 daje typowane sekwencje (`seqN` + `mapN`), `skip(before:, after:)`, `starSeparated` i `token()` z pozycjami.
2. `.end()` jest obowiązkowe przy parsowaniu całego wejścia.
3. Duże gramatyki: `GrammarDefinition` + `ref0`; `buildFrom` do testów pojedynczych reguł.
4. `ExpressionBuilder` = tabela priorytetów w stylu Pratta; grupy od najmocniej wiążącej. Prefiks po prawej stronie `^` działa od 7.3.0.
5. Komunikat o błędzie bywa mylący przy powtórzeniach dopuszczających zero elementów; `diagnose` pokazuje najdalszą porażkę ze stosem reguł.
6. `trace`, `profile`, `progress`, `backtrack` do pracy nad gramatyką; `linter` do testów; `optimize` — nie zawsze przyspiesza, więc zmierz.
7. Wydajność: kilka razy lepsza od naiwnych kombinatorów, rząd wielkości gorsza od ręcznego parsera.

---

## Ćwiczenia

### Ćwiczenie 1: Co zwróci parser? (Przewidź wynik)

```dart
import 'package:petitparser/petitparser.dart';

void main() {
  final liczba = digit().plusString().map(int.parse);
  final lista = liczba.plusSeparated(char(','));
  print(lista.parse('1,2,3').value.elements);
  print(lista.parse('1,2,x').value.elements);
  print(lista.end().parse('1,2,x'));
  print(lista.parse('1,2,3').value.separators);
}
// Oczekiwane wyjście:
// [1, 2, 3]
// [1, 2]
// Failure[1:4]: end of input expected
// [,, ,]
```

<details><summary>Odpowiedź</summary>

Bez `.end()` parser zatrzymuje się na ostatnim pasującym elemencie i zgłasza **sukces** — `1,2,x` daje `[1, 2]`, bo `plusSeparated` nie zjada separatora, za którym nie ma elementu. Z `.end()` jest porażka na pozycji 3 (`x`). `separators` zawiera dopasowane przecinki.

</details>

### Ćwiczenie 2: Pusty token (Znajdź błąd)

Parser identyfikatorów oddzielonych spacjami uruchomiony przez `dart run --enable-asserts` kończy się błędem asercji, a **bez** asercji — zawiesza się na zawsze. Linter wskazuje problem, zanim cokolwiek uruchomisz. Znajdź i popraw.

```dart
import 'package:petitparser/petitparser.dart';
import 'package:petitparser/reflection.dart';

void main() {
  final id = pattern('a-z').starString(); // ← ?
  final lista = id.trim().star().end();
  for (final problem in linter(lista)) {
    print('${problem.type.name}: ${problem.title}');
  }
  try {
    print(lista.parse('ala ma kota'));
  } on AssertionError catch (e) {
    print('AssertionError: ${e.message}');
  }
}
// Oczekiwane wyjście:
// error: Nullable repeater
// AssertionError: TrimmingParser<String> must always consume
```

<details><summary>Odpowiedź</summary>

`starString()` akceptuje pusty napis, więc `id.trim()` może odnieść sukces bez zjedzenia czegokolwiek. Powtórzenie takiego parsera to problem z modułu 2.1 (`many` bez postępu). W przeciwieństwie do naszego `many`, `petitparser` **nie** przerywa takiej pętli w trybie produkcyjnym: z włączonymi asercjami zgłasza `TrimmingParser must always consume`, a bez nich (np. po `dart compile exe`) pętla jest nieskończona. Dlatego `linter` powinien być w testach gramatyki. Poprawka: `plusString()`.

```dart
import 'package:petitparser/petitparser.dart';
import 'package:petitparser/reflection.dart';

void main() {
  final id = pattern('a-z').plusString();
  final lista = id.trim().star().end();
  print(lista.parse('ala ma kota '));
  print('problemów: ${linter(lista).length}');
}
// Oczekiwane wyjście:
// Success<List<String>>[1:13]: [ala, ma, kota]
// problemów: 0
```

</details>

### Ćwiczenie 3: `undefined` zamiast `GrammarDefinition` (Przepisz idiomatycznie)

Gramatyka zagnieżdżonych list liczb zbudowana na `undefined()` działa, ale przy rozbudowie stanie się nieczytelna. Przepisz ją na `GrammarDefinition` z `ref0`.

```dart
import 'package:petitparser/petitparser.dart';

void main() {
  final wartosc = undefined<Object>();
  final liczba = digit().plusString().map(int.parse).trim();
  final lista = wartosc
      .starSeparated(char(',').trim())
      .skip(before: char('[').trim(), after: char(']').trim())
      .map((l) => l.elements);
  wartosc.set([liczba, lista].toChoiceParser());
  print(wartosc.end().parse('[1, [2, [3]], []]').value);
}
// Oczekiwane wyjście:
// [1, [2, [3]], []]
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:petitparser/petitparser.dart';

class Listy extends GrammarDefinition<Object> {
  @override
  Parser<Object> start() => ref0(wartosc).end();

  Parser<Object> wartosc() => [ref0(liczba), ref0(lista)].toChoiceParser();

  Parser<int> liczba() => digit().plusString().map(int.parse).trim();

  Parser<List<Object>> lista() => ref0(wartosc)
      .starSeparated(char(',').trim())
      .skip(before: char('[').trim(), after: char(']').trim())
      .map((l) => l.elements);
}

void main() {
  final def = Listy();
  print(def.build().parse('[1, [2, [3]], []]').value);
  print(def.buildFrom(def.liczba()).parse(' 42 ').value); // pojedyncza reguła
}
// Oczekiwane wyjście:
// [1, [2, [3]], []]
// 42
```

Każda reguła ma nazwę i typ, kolejność definicji nie ma znaczenia, a `buildFrom` pozwala testować reguły osobno.

</details>

### Ćwiczenie 4: Kolory w formacie sceny (Zadanie)

Napisz w `petitparser` parser koloru, który przyjmuje trzy formy i zwraca rekord `({double r, double g, double b})` ze składowymi 0–1:

- `#RRGGBB` (szesnastkowo, wielkość liter dowolna),
- `rgb(r, g, b)` z liczbami 0–255 (całkowitymi),
- nazwy `red`, `green`, `blue`, `white`, `black`.

Liczba spoza zakresu 0–255 ma dawać porażkę z komunikatem `składowa 0-255`. Użyj `where` (filtr z komunikatem).

| Wejście | Wynik |
|---------|-------|
| `#FF8000` | `(b: 0.0, g: 0.50…, r: 1.0)` |
| `rgb(0, 255, 51)` | `(b: 0.2, g: 1.0, r: 0.0)` |
| `rgb(0, 256, 0)` | porażka: `składowa 0-255` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:petitparser/petitparser.dart';

typedef Kolor = ({double r, double g, double b});

Parser<Kolor> kolor() {
  final hex2 = pattern('0-9a-fA-F')
      .times(2)
      .flatten()
      .map((s) => int.parse(s, radix: 16) / 255);
  final szesnastkowy = seq4(char('#'), hex2, hex2, hex2)
      .map4((_, r, g, b) => (r: r, g: g, b: b));

  final skladowa = digit()
      .plusString()
      .map(int.parse)
      .where((v) => v <= 255, factory: (ctx, _) => ctx.failure('składowa 0-255'))
      .map((v) => v / 255)
      .trim();
  final przecinek = char(',').trim();
  final funkcja = seq3(
    skladowa.skip(after: przecinek),
    skladowa.skip(after: przecinek),
    skladowa,
  )
      .skip(before: string('rgb('), after: char(')'))
      .map3((r, g, b) => (r: r, g: g, b: b));

  const nazwy = <String, Kolor>{
    'red': (r: 1, g: 0, b: 0),
    'green': (r: 0, g: 1, b: 0),
    'blue': (r: 0, g: 0, b: 1),
    'white': (r: 1, g: 1, b: 1),
    'black': (r: 0, g: 0, b: 0),
  };
  final nazwany = [for (final n in nazwy.keys) string(n)]
      .toChoiceParser()
      .map((n) => nazwy[n]!);

  return [szesnastkowy, funkcja, nazwany]
      .toChoiceParser(failureJoiner: selectFarthestJoined)
      .trim()
      .end();
}

void main() {
  final p = kolor();
  for (final s in ['#FF8000', 'rgb(0, 255, 51)', 'white', 'rgb(0, 256, 0)', '#12345']) {
    print('$s → ${switch (p.parse(s)) {
      Success(:final value) => value,
      Failure(:final message, :final position) => 'porażka: $message @$position',
    }}');
  }
}
// Oczekiwane wyjście:
// #FF8000 → (b: 0.0, g: 0.5019607843137255, r: 1.0)
// rgb(0, 255, 51) → (b: 0.2, g: 1.0, r: 0.0)
// white → (b: 1.0, g: 1.0, r: 1.0)
// rgb(0, 256, 0) → porażka: składowa 0-255 @7
// #12345 → porażka: [0-9a-fA-F] expected @6
```

`where` z `factory` pozwala odrzucić dopasowanie, które jest składniowo poprawne, ale semantycznie nie — z własnym komunikatem. `const` mapa rekordów z liczbami całkowitymi (`r: 1`) przechowuje `double` — literał całkowity jest tu konwertowany, bo typ pola to `double`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [2.1 Kombinatory parserów od zera](01-kombinatory-od-zera.md) · **Następny moduł:** [3.1 Formaty binarne: czytanie](../03-binaria/01-formaty-binarne.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
