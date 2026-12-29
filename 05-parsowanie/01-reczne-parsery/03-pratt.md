---
id: "1.3"
title: "Parsowanie Pratta"
difficulty: "advanced"
section: "01-reczne-parsery"
prerequisites:
  - "Parser rekurencyjny zstępujący"
  - "Domknięcia i funkcje wyższego rzędu"
---

# 1.3 Parsowanie Pratta

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.2 Parser rekurencyjny zstępujący](02-parser-rekurencyjny.md), [Domknięcia i funkcje wyższego rzędu](../../01-jezyk/03-functions/03-closures-hof.md)
- **Cele nauki:**
  1. Zrozumieć algorytm Pratta: moc wiązania (*binding power*), „nud” i „led”, jedną pętlę zamiast schodków gramatyki.
  2. Kodować łączność parą mocy (lewa, prawa) i obsługiwać operatory prefiksowe, infiksowe, postfiksowe oraz mieszane (`?:`).
  3. Zbudować tabelę operatorów, którą można rozszerzać w czasie działania programu.
  4. Podmienić parser wyrażeń w `ParserSceny` na wersję Pratta i sprawdzić równoważność obu parserów na tysiącach losowych wyrażeń.

---

W parserze zstępującym (moduł [1.2](02-parser-rekurencyjny.md)) każdy poziom priorytetu to osobna funkcja. Przy pięciu poziomach to znośne; przy piętnastu (jak w C czy Darcie) robi się z tego długa drabina, a dodanie operatora wymaga przebudowy gramatyki. **Parser Pratta** (Vaughan Pratt, 1973) zastępuje drabinę jedną pętlą i tabelą: każdy operator ma liczbową **moc wiązania**, a pętla po prostu porównuje liczby.

Koszt drabiny widać też w działaniu: żeby sparsować samo `x`, parser musi przejść przez funkcje wszystkich poziomów, bo dopiero na dole okazuje się, że żadnego operatora nie ma. Operatorów dodawanych przez użytkownika czy wtyczkę taka drabina nie obsłuży, bo jej poziomy są zapisane w kodzie. W tym module zobaczysz algorytm na małym kalkulatorze, przeniesiesz operatory do tabeli i zastąpisz nim parser wyrażeń z poprzedniego modułu, porównując wyniki obu wersji.

---

Algorytm jest krótki, ale warunek porównania mocy łatwo odwrócić albo pomylić o jeden, co zmienia łączność operatorów. Dlatego warto prześledzić wypisane wywołania na przykładzie, a nie tylko przeczytać kod.

## 1. Algorytm w trzydziestu liniach

Cała idea mieści się w jednej funkcji `wyrazenie(minBp)`:

1. Zjedz token i zinterpretuj go jako początek wyrażenia (nud) — to jest `lewy`.
2. Dopóki następny token jest operatorem, którego lewa moc jest **co najmniej** `minBp`: zjedz go, sparsuj prawy argument wywołaniem `wyrazenie(rbp)` i zbuduj nowy `lewy`.
3. Gdy operator jest słabszy niż `minBp` — zatrzymaj się i oddaj `lewy` wyżej; operator „zabierze” ktoś z niższą mocą minimalną.

Poniższy kalkulator od razu liczy wynik i wypisuje swoje wywołania:

```dart
import 'dart:math' as math;

typedef Infiks = ({int lbp, int rbp, num Function(num, num) f});

const infiksy = <String, Infiks>{
  '+': (lbp: 10, rbp: 11, f: _plus),
  '-': (lbp: 10, rbp: 11, f: _minus),
  '*': (lbp: 20, rbp: 21, f: _razy),
  '^': (lbp: 31, rbp: 30, f: math.pow),
};
num _plus(num a, num b) => a + b;
num _minus(num a, num b) => a - b;
num _razy(num a, num b) => a * b;

class Kalkulator {
  Kalkulator(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  var wciecie = '';

  String get biezacy => i < t.length ? t[i] : '<koniec>';

  num wyrazenie(int minBp) {
    print('${wciecie}wyrazenie($minBp) od "$biezacy"');
    wciecie += '  ';
    var lewy = num.parse(t[i++]); // nud: tu tylko liczby
    while (true) {
      final op = infiksy[biezacy];
      if (op == null || op.lbp < minBp) break;
      i++;
      final prawy = wyrazenie(op.rbp);
      lewy = op.f(lewy, prawy);
    }
    wciecie = wciecie.substring(2);
    print('$wciecie→ $lewy');
    return lewy;
  }
}

void main() {
  print(Kalkulator('1 + 2 * 3 - 4').wyrazenie(0));
  print('---');
  print(Kalkulator('2 ^ 3 ^ 2').wyrazenie(0));
}
// Oczekiwane wyjście:
// wyrazenie(0) od "1"
//   wyrazenie(11) od "2"
//     wyrazenie(21) od "3"
//     → 3
//   → 6
//   wyrazenie(11) od "4"
//   → 4
// → 3
// 3
// ---
// wyrazenie(0) od "2"
//   wyrazenie(30) od "3"
//     wyrazenie(30) od "2"
//     → 2
//   → 9
// → 512
// 512
```

Prześledź pierwszy wydruk. Po `1` widzimy `+` (lewa moc 10 ≥ 0), więc parsujemy prawy argument z `minBp = 11`. Tam po `2` jest `*` (20 ≥ 11) — zostaje wciągnięte głębiej, z `minBp = 21`. Po `3` jest `-` (10 < 21), więc wracamy z `3`, potem z `6` (10 < 11), i dopiero najwyższy poziom (10 ≥ 0) bierze `-`.

### Łączność to różnica o jeden

Dla `1 - 2 - 3` drugi minus ma lewą moc 10, a prawy argument pierwszego parsujemy z `minBp = 11`. 10 < 11, więc drugi minus **nie** wchodzi do prawego argumentu — wraca na górę i tworzy `(1 - 2) - 3`. To łączność lewostronna: `lbp < rbp`.

Dla `^` jest odwrotnie: lewa moc 31, prawa 30. Prawy argument parsujemy z `minBp = 30`, a następne `^` ma lewą moc 31 ≥ 30 — więc wchodzi do środka: `2 ^ (3 ^ 2)`. Łączność prawostronna: `lbp > rbp`. Drugi wydruk to pokazuje. Ponieważ pętla porównuje przez `>=`, równe moce też dają łączność prawostronną; z tego zapisu (30, 30) korzysta tabela w sekcji 2.

> **Pułapka:** konwencje porównania różnią się między opisami algorytmu (`<` czy `<=`, „lbp” czy „precedence”). Wybierz jedną i trzymaj się jej w całym parserze. Pomyłka o jeden w porównaniu po cichu zmienia łączność wszystkich operatorów — zobacz ćwiczenie 2.

---

## 2. Prefiks, postfiks i operatory mieszane

W ogólnej wersji algorytmu każdy token może mieć dwie akcje:

- **nud** — gdy token stoi na początku wyrażenia: liczba, nawias otwierający, prefiksowy minus;
- **led** — gdy token stoi po gotowym lewym argumencie: operator infiksowy, postfiksowy (`!`, `.x`), wywołanie `f(...)`, indeksowanie `a[i]`, operator trójargumentowy `?:`.

Ten sam symbol może mieć obie akcje: `-` jest prefiksowy w nud i infiksowy w led. Zamiast wpisywać operatory w kod, trzymajmy je w **tabeli** — mapach z symbolu na akcję. Wtedy nowy operator to nowy wpis, a nie zmiana parsera.

Program ma trzy części: klasę `Tabela` (mapy nud i led oraz metody do rejestrowania operatorów), klasę `Pratt` (pętla algorytmu i tokenizer) oraz funkcję `kalkulator()`, która wypełnia tabelę. Poniżej fragmenty w tej kolejności; pełny plik jest na końcu sekcji.

Tabela udostępnia trzy metody rejestracji. Prefiks dostaje tylko akcję nud z prawą mocą. Infiks wylicza prawą moc z łączności: dla lewostronnej `moc + 1`, dla prawostronnej `moc`. **Postfiks ma tylko lewą moc** — jego akcja led nie parsuje prawego argumentu, tylko od razu przekształca `lewy`:

```dart nocheck
  void prefiks(String op, int moc, num Function(num) f) =>
      nud[op] = (p, _) => f(p.wyrazenie(moc));

  void infiks(String op, int moc, Lacznosc l, num Function(num, num) f) {
    final prawaMoc = l == Lacznosc.lewa ? moc + 1 : moc;
    led[op] = (moc, (p, lewy, _) => f(lewy, p.wyrazenie(prawaMoc)));
  }

  void postfiks(String op, int moc, num Function(num) f) =>
      led[op] = (moc, (p, lewy, _) => f(lewy));
```

Pętla jest ta sama co w kalkulatorze z sekcji 1, tylko akcje pochodzą z tabeli. Pierwszy token trafia do nud (a jeśli nie ma akcji — jest liczbą), kolejne do led, dopóki lewa moc operatora wynosi co najmniej `minMoc`:

```dart nocheck
  num wyrazenie(int minMoc) {
    final tok = biezacy;
    _i++;
    final nud = tabela.nud[tok];
    var lewy = nud != null ? nud(this, tok) : num.parse(tok);
    while (true) {
      final led = tabela.led[biezacy];
      if (led == null || led.$1 < minMoc) return lewy;
      final op = biezacy;
      _i++;
      lewy = led.$2(this, lewy, op);
    }
  }
```

**Tokenizer sortuje symbole od najdłuższych.** Bez tego `2 ** 10` rozpadłoby się na `2`, `*`, `*`, `10` — reguła najdłuższego dopasowania (*maximal munch*) obowiązuje w każdym lekserze z operatorami wieloznakowymi. Lista symboli powstaje z kluczy tabeli, więc nowy operator automatycznie trafia też do tokenizera:

```dart nocheck
  /// Symbole do tokenizacji — najdłuższe pierwsze („najdłuższe dopasowanie”).
  List<String> get symbole =>
      ({...nud.keys, ...led.keys, ...separatory}.toList()
        ..sort((a, b) => b.length - a.length));
```

Konfiguracja kalkulatora to zwykła lista wpisów. **Prefiksowy minus ma moc 25**: mocniej niż `*` (20), słabiej niż `^` (30). Dlatego `-2 ^ 2 = -4`, a `(-2) ^ 2 = 4`. Z mocą 35 `-2 ^ 2` dałoby `4` — taki błąd łatwo przeoczyć, bo dla większości wyrażeń wynik się nie zmienia. Postfiks `!` z mocą 40 sprawia, że `3! ^ 2` to `(3!) ^ 2`, a `-3!` to `-(3!)`:

```dart nocheck
  final t = Tabela()
    ..infiks('<', 5, Lacznosc.lewa, (a, b) => a < b ? 1 : 0)
    ..infiks('+', 10, Lacznosc.lewa, (a, b) => a + b)
    ..infiks('-', 10, Lacznosc.lewa, (a, b) => a - b)
    ..infiks('*', 20, Lacznosc.lewa, (a, b) => a * b)
    ..infiks('/', 20, Lacznosc.lewa, (a, b) => a / b)
    ..prefiks('-', 25, (a) => -a)
    ..infiks('^', 30, Lacznosc.prawa, (a, b) => math.pow(a, b))
    ..postfiks('!', 40, silnia);
```

Dwie konstrukcje mają własną logikę, więc są wpisane do map bezpośrednio, a dwa symbole celowo nie mają żadnej:

- **Nawias to nud**, który parsuje wnętrze od mocy 0 i wymaga `)`.
- **`?:` to led z własną logiką**: parsuje gałąź „tak” od mocy 0 (wewnątrz może być wszystko), zjada `:`, a gałąź „nie” parsuje z mocą 3 — czyli tak samo jak lewa moc `?`, co daje łączność prawostronną: `a ? b : c ? d : e` to `a ? b : (c ? d : e)`. Ten kalkulator liczy od razu, więc wartości **obu** gałęzi są wyliczane zawsze, także tej niewybranej. Jeśli gałąź może zgłosić błąd albo jest droga, buduj drzewo i oceniaj dopiero wybraną część.
- **`)` i `:` nie mają akcji.** Są tylko na liście symboli dla tokenizera. Gdyby dostały wpis w `led` z mocą 0, pętla na najwyższym poziomie (`minBp = 0`) uznałaby je za operator i spróbowała zjeść.

```dart nocheck
  // Nawias: „nud”, który parsuje wnętrze od mocy 0 i zjada ')'.
  t.nud['('] = (p, _) {
    final w = p.wyrazenie(0);
    p.oczekuj(')');
    return w;
  };
  // Operator trójargumentowy (mixfix): warunek ? a : b, prawostronnie łączny.
  t.led['?'] = (
    3,
    (p, warunek, _) {
      final tak = p.wyrazenie(0);
      p.oczekuj(':');
      final nie = p.wyrazenie(3);
      return warunek != 0 ? tak : nie;
    },
  );
  t.separatory.addAll([')', ':']);
```

To samodzielny przykład, więc zgodnie z konwencją z README trafia do `bin/`. Zapisz całość jako `bin/pratt_tabela.dart` i uruchom `dart run --enable-asserts bin/pratt_tabela.dart`. Oczekiwane wyjście jest w komentarzu na końcu pliku.

<details><summary>Pełny plik: <code>bin/pratt_tabela.dart</code> (162 linie)</summary>

```dart
import 'dart:math' as math;

typedef Nud = num Function(Pratt p, String token);
typedef Led = num Function(Pratt p, num lewy, String token);

enum Lacznosc { lewa, prawa }

/// Tabela operatorów: dane, a nie kod parsera.
class Tabela {
  final nud = <String, Nud>{};
  final led = <String, (int, Led)>{}; // (lewa moc, akcja)
  final separatory = <String>{}; // symbole bez własnej akcji: ')', ':'

  void prefiks(String op, int moc, num Function(num) f) =>
      nud[op] = (p, _) => f(p.wyrazenie(moc));

  void infiks(String op, int moc, Lacznosc l, num Function(num, num) f) {
    final prawaMoc = l == Lacznosc.lewa ? moc + 1 : moc;
    led[op] = (moc, (p, lewy, _) => f(lewy, p.wyrazenie(prawaMoc)));
  }

  void postfiks(String op, int moc, num Function(num) f) =>
      led[op] = (moc, (p, lewy, _) => f(lewy));

  /// Symbole do tokenizacji — najdłuższe pierwsze („najdłuższe dopasowanie”).
  List<String> get symbole =>
      ({...nud.keys, ...led.keys, ...separatory}.toList()
        ..sort((a, b) => b.length - a.length));
}

class Pratt {
  Pratt(this.tabela, this.zrodlo);
  final Tabela tabela;
  final String zrodlo;
  late final List<String> _t = _tokenizuj();
  var _i = 0;

  String get biezacy => _i < _t.length ? _t[_i] : '';

  void oczekuj(String s) {
    if (biezacy != s) throw FormatException('oczekiwano "$s", jest "$biezacy"');
    _i++;
  }

  num parsuj() {
    final w = wyrazenie(0);
    if (_i < _t.length) throw FormatException('nadmiarowy token "$biezacy"');
    return w;
  }

  num wyrazenie(int minMoc) {
    final tok = biezacy;
    _i++;
    final nud = tabela.nud[tok];
    var lewy = nud != null ? nud(this, tok) : num.parse(tok);
    while (true) {
      final led = tabela.led[biezacy];
      if (led == null || led.$1 < minMoc) return lewy;
      final op = biezacy;
      _i++;
      lewy = led.$2(this, lewy, op);
    }
  }

  List<String> _tokenizuj() {
    final symbole = tabela.symbole;
    final wynik = <String>[];
    var i = 0;
    dalej:
    while (i < zrodlo.length) {
      final c = zrodlo.codeUnitAt(i);
      if (c == 0x20) {
        i++;
        continue;
      }
      if ((c >= 0x30 && c <= 0x39) || c == 0x2E) {
        final start = i;
        while (i < zrodlo.length &&
            ((zrodlo.codeUnitAt(i) >= 0x30 && zrodlo.codeUnitAt(i) <= 0x39) ||
                zrodlo.codeUnitAt(i) == 0x2E)) {
          i++;
        }
        wynik.add(zrodlo.substring(start, i));
        continue;
      }
      for (final s in symbole) {
        if (zrodlo.startsWith(s, i)) {
          wynik.add(s);
          i += s.length;
          continue dalej;
        }
      }
      throw FormatException('nieznany symbol', zrodlo, i);
    }
    return wynik;
  }
}

int silnia(num n) => n <= 1 ? 1 : n.toInt() * silnia(n - 1);

Tabela kalkulator() {
  final t = Tabela()
    ..infiks('<', 5, Lacznosc.lewa, (a, b) => a < b ? 1 : 0)
    ..infiks('+', 10, Lacznosc.lewa, (a, b) => a + b)
    ..infiks('-', 10, Lacznosc.lewa, (a, b) => a - b)
    ..infiks('*', 20, Lacznosc.lewa, (a, b) => a * b)
    ..infiks('/', 20, Lacznosc.lewa, (a, b) => a / b)
    ..prefiks('-', 25, (a) => -a)
    ..infiks('^', 30, Lacznosc.prawa, (a, b) => math.pow(a, b))
    ..postfiks('!', 40, silnia);
  // Nawias: „nud”, który parsuje wnętrze od mocy 0 i zjada ')'.
  t.nud['('] = (p, _) {
    final w = p.wyrazenie(0);
    p.oczekuj(')');
    return w;
  };
  // Operator trójargumentowy (mixfix): warunek ? a : b, prawostronnie łączny.
  t.led['?'] = (
    3,
    (p, warunek, _) {
      final tak = p.wyrazenie(0);
      p.oczekuj(':');
      final nie = p.wyrazenie(3);
      return warunek != 0 ? tak : nie;
    },
  );
  t.separatory.addAll([')', ':']);
  return t;
}

void main() {
  final tabela = kalkulator();
  for (final s in [
    '1 + 2 * 3 - 4',
    '2 ^ 3 ^ 2',
    '-2 ^ 2',
    '(-2) ^ 2',
    '3! ^ 2',
    '-3!',
    '1 < 2 ? 10 : 20',
    '0 ? 1 : 0 ? 2 : 3',
  ]) {
    print('${s.padRight(18)} = ${Pratt(tabela, s).parsuj()}');
  }

  // Rozszerzenie w czasie działania: nowy operator, bez zmiany parsera.
  tabela.infiks('**', 30, Lacznosc.prawa, (a, b) => math.pow(a, b));
  tabela.infiks('max', 15, Lacznosc.lewa, math.max);
  print(
    '2 ** 10 max 3 * 400  = ${Pratt(tabela, '2 ** 10 max 3 * 400').parsuj()}',
  );
}
// Oczekiwane wyjście:
// 1 + 2 * 3 - 4      = 3
// 2 ^ 3 ^ 2          = 512
// -2 ^ 2             = -4
// (-2) ^ 2           = 4
// 3! ^ 2             = 36
// -3!                = -6
// 1 < 2 ? 10 : 20    = 10
// 0 ? 1 : 0 ? 2 : 3  = 3
// 2 ** 10 max 3 * 400  = 1200
```

</details>

`main` na końcu pliku dopisuje do tabeli `**` i `max` już w czasie działania — parser się nie zmienia, a nowe operatory działają od razu.

> **W aplikacji graficznej:** tabela operatorów to naturalny sposób na wyrażenia definiowane przez użytkownika — np. węzły w edytorze materiałów, gdzie wtyczka może dodać operator `mix` albo `dot` z własnym priorytetem. Parser się nie zmienia, zmienia się tylko konfiguracja.

---

## 3. Pratt w parserze sceny

W parserze sceny zamiast pięciu metod `suma` → `iloczyn` → `unarny` → `potega` → `postfiks` napiszemy jedną `wyrazenieBp(minBp)`. Resztę — instrukcje, `pierwotny()` (liczby, nazwy, wywołania, nawiasy i wektory) i kursor — dziedziczymy z `ParserSceny`. Nadpisujemy tylko `wyrazenie()`, bo `pierwotny()` i `instrukcja()` wołają `wyrazenie()` wirtualnie: nawias czy wektor wewnątrz wyrażenia Pratta też zostanie sparsowany Prattem.

Tu tabela jest stała (`const`), bo zestaw tokenów języka jest zamknięty, a AST ma ustalone węzły:

```dart
// plik: lib/scena/pratt.dart
import 'ast.dart';
import 'lekser.dart';
import 'parser.dart';

/// Parser sceny, w którym wyrażenia parsuje algorytm Pratta.
/// Instrukcje, `pierwotny()` i kursor dziedziczy z [ParserSceny].
class ParserScenyPratt extends ParserSceny {
  ParserScenyPratt(super.zrodlo, [super.tokeny]);

  /// Operatory infiksowe: (lewa moc, prawa moc, operator).
  /// lewa < prawa → łączność lewostronna; lewa > prawa → prawostronna.
  static const infiksy = <Rodzaj, (int, int, OpBin)>{
    Rodzaj.plus: (10, 11, OpBin.plus),
    Rodzaj.minus: (10, 11, OpBin.minus),
    Rodzaj.gwiazdka: (20, 21, OpBin.razy),
    Rodzaj.ukosnik: (20, 21, OpBin.przez),
    Rodzaj.daszek: (31, 30, OpBin.potega),
  };

  /// Prawa moc prefiksowego minusa: słabsza niż `^`, mocniejsza niż `*`.
  static const mocNegacji = 25;

  /// Lewa moc postfiksowego `.x` — najmocniejszy operator.
  static const mocSkladowej = 40;

  @override
  Wyr wyrazenie() => wyrazenieBp(0);

  /// Parsuje wyrażenie, którego operatory mają lewą moc co najmniej [minBp].
  Wyr wyrazenieBp(int minBp) {
    var lewy = prefiks();
    while (true) {
      final rodzaj = biezacy.rodzaj;
      if (rodzaj == Rodzaj.kropka) {
        if (mocSkladowej < minBp) break;
        przesun();
        final t = oczekuj(Rodzaj.identyfikator);
        lewy = Skladowa(lewy, t.wartosc as String, lewy.start, t.koniec);
        continue;
      }
      final op = infiksy[rodzaj];
      if (op == null) break; // nie operator: koniec wyrażenia
      final (lbp, rbp, opBin) = op;
      if (lbp < minBp) break; // operator wiąże słabiej — oddaj go wyżej
      przesun();
      final prawy = wyrazenieBp(rbp);
      lewy = Binarny(opBin, lewy, prawy, lewy.start, prawy.koniec);
    }
    return lewy;
  }

  /// „nud” (*null denotation*): co może zacząć wyrażenie.
  Wyr prefiks() {
    if (czy(Rodzaj.minus)) {
      final start = przesun().start;
      final arg = wyrazenieBp(mocNegacji);
      return Negacja(arg, start, arg.koniec);
    }
    return pierwotny(); // liczby, napisy, nazwy, wywołania, nawiasy, wektory
  }
}
```

Zapisz jako `lib/scena/pratt.dart`. Moce dobrane są tak, żeby drzewa były identyczne z parserem zstępującym:

| Konstrukcja | Parser zstępujący | Pratt |
|-------------|-------------------|-------|
| `+ -` | `suma`: pętla | (10, 11) |
| `* /` | `iloczyn`: pętla | (20, 21) |
| `-x` | `unarny`: rekursja przed `potega` | prefiks, prawa moc 25 |
| `^` | `potega`: `postfiks [ "^" unarny ]` | (31, 30) |
| `.x` | `postfiks`: pętla | postfiks, lewa moc 40 |

### Czy oba parsery są równoważne?

„Moce dobrane tak, żeby drzewa były identyczne” to twierdzenie, które można sprawdzić: wygenerować kilka tysięcy losowych wyrażeń i porównać drzewa (w notacji S-wyrażeń z `toString()`):

```dart
import 'dart:math';

import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/parser.dart';
import 'package:parsowanie/scena/pratt.dart';

String losowe(Random r, int glebokosc) {
  if (glebokosc == 0 || r.nextInt(4) == 0) {
    return switch (r.nextInt(3)) {
      0 => '${r.nextInt(10)}',
      1 => 'x',
      _ => 'f(${r.nextInt(5)})',
    };
  }
  String pod() => losowe(r, glebokosc - 1);
  return switch (r.nextInt(6)) {
    0 => '-${pod()}',
    1 => '(${pod()})',
    2 => '(${pod()}, ${pod()}).x',
    _ => '${pod()} ${'+-*/^'[r.nextInt(5)]} ${pod()}',
  };
}

void main() {
  final r = Random(1);
  var zgodne = 0, rozne = 0;
  for (var i = 0; i < 5000; i++) {
    final s = losowe(r, 6);
    final zstepujacy = ParserSceny(s).wyrazenie().toString();
    final p = ParserScenyPratt(s);
    final pratt = p.wyrazenie().toString();
    p.oczekuj(Rodzaj.koniec);
    if (zstepujacy == pratt) {
      zgodne++;
    } else if (rozne++ < 3) {
      print('RÓŻNICA: $s\n  $zstepujacy\n  $pratt');
    }
  }
  print('zgodne: $zgodne, różne: $rozne');
}
// Oczekiwane wyjście:
// zgodne: 5000, różne: 0
```

To jest test różnicowy (*differential testing*): dwie niezależne implementacje tej samej specyfikacji sprawdzają się nawzajem. Test właściwości na tej podstawie powstaje w module [5.1](../05-testowanie/01-testowanie-parserow.md).

### Wydajność

Czy Pratt jest szybszy? Parser zstępujący przepuszcza każdy atom przez wszystkie poziomy drabiny (`suma` → `iloczyn` → ... → `pierwotny`), Pratt robi jedno wyszukanie w tabeli na token. Przy pięciu poziomach różnica ginie w szumie:

```dart
import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/parser.dart';
import 'package:parsowanie/scena/pratt.dart';

String wyrazenia(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b.writeln('let w$i = -a$i * (b + 2) ^ 2 / (c.x - d) + f(1, 2) - (1, 2, 3).y * 0.5;');
  }
  return b.toString();
}

void main() {
  final zrodlo = wyrazenia(50000);
  final tokeny = Lekser(zrodlo).wszystkie();
  var rd = 1 << 30, pr = 1 << 30; // minimum z 10 prób — najmniej zaszumione
  for (var proba = 0; proba < 10; proba++) {
    final z = Stopwatch()..start();
    ParserSceny(zrodlo, tokeny).scena();
    if (z.elapsedMilliseconds < rd) rd = z.elapsedMilliseconds;
    z.reset();
    ParserScenyPratt(zrodlo, tokeny).scena();
    if (z.elapsedMilliseconds < pr) pr = z.elapsedMilliseconds;
  }
  print('${tokeny.length} tokenów: zstępujący $rd ms, Pratt $pr ms');
}
// Przykładowe wyjście (zależy od maszyny):
// 2050001 tokenów: zstępujący 151 ms, Pratt 142 ms
```

Wynik jest w granicach szumu pomiarowego (kolejne uruchomienia zamieniają kolejność). Przy kilkunastu poziomach priorytetu Pratt ma mniej wywołań na atom (drabina schodzi przez wszystkie poziomy), ale tego tu nie zmierzyliśmy. Powodem, by go wybrać, jest **rozszerzalność**: nowy operator to wpis w tabeli, a nie nowa metoda. Pomiar z minimum z kilku prób to najprostsza ochrona przed szumem; rzetelną metodologię omawia część 4 o wydajności.

---

## 4. Kiedy Pratt, a kiedy drabina?

Oba podejścia dają to samo drzewo, więc wybór dotyczy tego, który kod będzie łatwiej czytać i zmieniać przy twojej gramatyce.

| Sytuacja | Wybór |
|----------|-------|
| 3–5 poziomów priorytetu, stała gramatyka | parser zstępujący — gramatykę widać w kodzie |
| wiele poziomów (C, Dart, shadery) | Pratt — jedna pętla, tabela z mocami |
| operatory definiowane przez użytkownika lub wtyczki | Pratt z tabelą w czasie działania |
| operatory postfiksowe, wywołania, indeksowanie, `?:` | Pratt — led obsługuje je jednolicie |
| instrukcje, deklaracje, bloki | parser zstępujący (Pratt jest do wyrażeń) |

W praktyce najczęściej spotkasz połączenie z tego modułu: zstępujący parser dla instrukcji i Pratt dla wyrażeń. Podobnie działa front-end samego Darta (`package:_fe_analyzer_shared`): instrukcje parsuje zstępująco, a wyrażenia pętlą po priorytetach (`parsePrecedenceExpression`) — bliskim krewnym Pratta, znanym jako *precedence climbing*.

## Ściągawka

| Pojęcie | Znaczenie | W kodzie |
|---------|-----------|----------|
| moc wiązania (*binding power*) | jak mocno operator „przyciąga” argumenty | liczba całkowita; większa = mocniej |
| lewa moc (`lbp`) | czy operator może przejąć wyrażenie stojące po lewej | porównywana z `minBp` w pętli |
| prawa moc (`rbp`) | z jaką mocą minimalną parsujemy prawy argument | argument rekurencyjnego wywołania |
| nud (*null denotation*) | co robi token na początku wyrażenia | liczba, nazwa, `(`, prefiksowy `-` |
| led (*left denotation*) | co robi token po lewym argumencie | `+`, `*`, postfiksowe `!`, `.x`, `?` |
| łączność lewostronna | `lbp < rbp` | `+`: (10, 11) |
| łączność prawostronna | `lbp > rbp` | `^`: (31, 30) |

---

## Podsumowanie

1. Pratt to jedna funkcja `wyrazenie(minBp)`: nud dla pierwszego tokenu, potem pętla po operatorach, których lewa moc ≥ `minBp`.
2. Łączność to relacja lewej i prawej mocy: `lbp < rbp` — lewostronna, `lbp > rbp` — prawostronna.
3. Prefiks ma tylko prawą moc, postfiks tylko lewą; operatory mieszane (`?:`, wywołania) to led z własną logiką.
4. Moc prefiksowego minusa względem `^` decyduje o wyniku `-2 ^ 2` — dobierz ją świadomie.
5. Tokeny zamykające (`)`, `:`) nie mogą mieć akcji led z mocą, która przejdzie porównanie z `minBp = 0`.
6. Operatory wieloznakowe wymagają tokenizacji z najdłuższym dopasowaniem.
7. Równoważność dwóch parserów sprawdzaj testem różnicowym na losowych danych.

---

## Ćwiczenia

### Ćwiczenie 1: Moce w praktyce (Przewidź wynik)

Korzystając z tabeli `kalkulator()` z sekcji 2 (moce: `<` 5, `+ -` 10, `* /` 20, prefiks `-` 25, `^` 30 prawostronny, `!` 40), przewidź wyniki:

```dart
import 'dart:math' as math;

// Minimalna wersja silnika z sekcji 2 (bez nawiasów i ?:).
typedef Led = (int, num Function(Silnik, num));

class Silnik {
  Silnik(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  String get biezacy => i < t.length ? t[i] : '';

  static final led = <String, Led>{
    '<': (5, (p, l) => l < p.wyrazenie(6) ? 1 : 0),
    '+': (10, (p, l) => l + p.wyrazenie(11)),
    '-': (10, (p, l) => l - p.wyrazenie(11)),
    '*': (20, (p, l) => l * p.wyrazenie(21)),
    '^': (30, (p, l) => math.pow(l, p.wyrazenie(30))),
    '!': (40, (p, l) => _silnia(l)),
  };

  static num _silnia(num n) => n <= 1 ? 1 : n * _silnia(n - 1);

  num wyrazenie(int minBp) {
    final tok = t[i++];
    var lewy = tok == '-' ? -wyrazenie(25) : num.parse(tok);
    while (true) {
      if (led[biezacy] case (final lbp, final akcja) when lbp >= minBp) {
        i++;
        lewy = akcja(this, lewy);
      } else {
        return lewy;
      }
    }
  }
}

void main() {
  for (final s in ['2 * 3 !', '- 2 !', '10 - 2 - 3', '2 ^ - 1 ^ 2', '1 + 1 < 3 * 1']) {
    print('$s = ${Silnik(s).wyrazenie(0)}');
  }
}
// Oczekiwane wyjście:
// 2 * 3 ! = 12
// - 2 ! = -2
// 10 - 2 - 3 = 5
// 2 ^ - 1 ^ 2 = 0.5
// 1 + 1 < 3 * 1 = 1
```

<details><summary>Odpowiedź</summary>

- `2 * 3 !`: `!` (40) wiąże mocniej niż `*` → `2 * (3!) = 12`.
- `- 2 !`: prefiks parsuje argument z mocą 25, `!` (40 ≥ 25) wchodzi do środka → `-(2!) = -2`.
- `10 - 2 - 3`: lewostronnie → `5`.
- `2 ^ - 1 ^ 2`: wykładnik zaczyna się prefiksem, który parsuje `1 ^ 2` (30 ≥ 25) → `2 ^ -(1) = 0.5`.
- `1 + 1 < 3 * 1`: `<` ma najniższą moc → `(1 + 1) < (3 * 1)` → `1`.

W pętli pracuje `if (mapa[klucz] case (final lbp, final akcja) when lbp >= minBp)` — jeden `if-case` łączy wyszukanie w mapie, test na `null`, destrukturyzację rekordu i warunek. Dart nie ma `while-case` (`while (x case ...)` to błąd kompilacji), więc w pętli używa się `while (true)` z `if-case` i `else return`.

</details>

### Ćwiczenie 2: Potęga od lewej (Znajdź błąd)

Ten silnik liczy `2 ^ 3 ^ 2` jako `64` zamiast `512`, choć `^` jest zadeklarowane jako prawostronnie łączne. Znajdź błąd.

```dart
import 'dart:math' as math;

enum Lacznosc { lewa, prawa }

class Silnik {
  Silnik(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  String get biezacy => i < t.length ? t[i] : '';

  static const moce = {'+': (10, Lacznosc.lewa), '^': (30, Lacznosc.prawa)};

  num wyrazenie(int minBp) {
    var lewy = num.parse(t[i++]);
    while (true) {
      final op = moce[biezacy];
      if (op == null) break;
      final (moc, lacznosc) = op;
      if (moc <= minBp) break;
      final symbol = t[i++];
      final prawy = wyrazenie(lacznosc == Lacznosc.lewa ? moc + 1 : moc);
      lewy = symbol == '+' ? lewy + prawy : math.pow(lewy, prawy);
    }
    return lewy;
  }
}

void main() {
  print(Silnik('2 ^ 3 ^ 2').wyrazenie(0));
  print(Silnik('1 + 2 + 3').wyrazenie(0));
}
// Oczekiwane wyjście:
// 64
// 6
```

<details><summary>Odpowiedź</summary>

Warunek wyjścia `moc <= minBp` jest o jeden za ostry. Prawy argument `^` parsujemy z `minBp = 30`, a następne `^` ma moc 30: `30 <= 30` → pętla się kończy i drugie `^` trafia na zewnątrz — łączność lewostronna. Dla `+` błąd się nie ujawnia, bo `moc + 1` i tak blokuje kolejny `+`. Poprawka: `if (moc < minBp) break;` (operator wchodzi, gdy moc ≥ `minBp`).

```dart
import 'dart:math' as math;

enum Lacznosc { lewa, prawa }

class Silnik {
  Silnik(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  String get biezacy => i < t.length ? t[i] : '';

  static const moce = {'+': (10, Lacznosc.lewa), '^': (30, Lacznosc.prawa)};

  num wyrazenie(int minBp) {
    var lewy = num.parse(t[i++]);
    while (true) {
      final op = moce[biezacy];
      if (op == null) break;
      final (moc, lacznosc) = op;
      if (moc < minBp) break;
      final symbol = t[i++];
      final prawy = wyrazenie(lacznosc == Lacznosc.lewa ? moc + 1 : moc);
      lewy = symbol == '+' ? lewy + prawy : math.pow(lewy, prawy);
    }
    return lewy;
  }
}

void main() {
  print(Silnik('2 ^ 3 ^ 2').wyrazenie(0));
  print(Silnik('1 + 2 + 3').wyrazenie(0));
}
// Oczekiwane wyjście:
// 512
// 6
```

</details>

### Ćwiczenie 3: Priorytety w `if`-ach (Przepisz idiomatycznie)

Przepisz dwie funkcje na jedną stałą tabelę rekordów `(lbp, rbp)` i jedną funkcję.

```dart
int lewaMoc(String op) {
  if (op == '+' || op == '-') return 10;
  if (op == '*' || op == '/') return 20;
  if (op == '^') return 31;
  return -1;
}

int prawaMoc(String op) {
  if (op == '^') return 30;
  return lewaMoc(op) + 1;
}

void main() {
  for (final op in ['+', '/', '^', '?']) {
    print('$op: ${lewaMoc(op)} ${prawaMoc(op)}');
  }
}
// Oczekiwane wyjście:
// +: 10 11
// /: 20 21
// ^: 31 30
// ?: -1 0
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
const moce = <String, (int lbp, int rbp)>{
  '+': (10, 11),
  '-': (10, 11),
  '*': (20, 21),
  '/': (20, 21),
  '^': (31, 30), // prawostronnie łączny: lbp > rbp
};

(int, int)? mocOperatora(String op) => moce[op];

void main() {
  for (final op in ['+', '/', '^', '?']) {
    print(switch (mocOperatora(op)) {
      (final l, final p) => '$op: $l $p',
      null => '$op: nie operator',
    });
  }
}
// Oczekiwane wyjście:
// +: 10 11
// /: 20 21
// ^: 31 30
// ?: nie operator
```

Łączność widać w tabeli (para liczb), a brak operatora to `null` zamiast umownego `-1`, które w pierwotnej wersji dawało dla `?` prawą moc `0` — czyli „poprawną” liczbę dla czegoś, co nie jest operatorem.

</details>

### Ćwiczenie 4: Operatory nie-łączne (Zadanie)

W wielu językach porównania są **nie-łączne**: `a < b < c` to błąd składni, a nie `(a < b) < c`. Napisz silnik Pratta dla liczb całkowitych z operatorami `+` (10, lewostronny), `*` (20, lewostronny) i porównaniami `<`, `>`, `==` (5, nie-łączne, wynik 1 albo 0). Ciąg dwóch porównań na tym samym poziomie ma rzucać `FormatException` z komunikatem `porównania nie są łączne`. Nawiasy nie są potrzebne; tokeny oddzielaj spacjami.

| Wejście | Wynik |
|---------|-------|
| `1 + 2 < 2 * 2` | `1` |
| `3 == 1 + 2` | `1` |
| `1 < 2 < 3` | `FormatException` |

Wskazówka: po sparsowaniu prawego argumentu porównania sprawdź, czy bieżący token też jest porównaniem.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
enum Lacznosc { lewa, prawa, brak }

class Silnik {
  Silnik(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  String get biezacy => i < t.length ? t[i] : '';

  static final ops = <String, (int, Lacznosc, int Function(int, int))>{
    '<': (5, Lacznosc.brak, (a, b) => a < b ? 1 : 0),
    '>': (5, Lacznosc.brak, (a, b) => a > b ? 1 : 0),
    '==': (5, Lacznosc.brak, (a, b) => a == b ? 1 : 0),
    '+': (10, Lacznosc.lewa, (a, b) => a + b),
    '*': (20, Lacznosc.lewa, (a, b) => a * b),
  };

  int wyrazenie(int minBp) {
    var lewy = int.parse(t[i++]);
    while (true) {
      final op = ops[biezacy];
      if (op == null || op.$1 < minBp) return lewy;
      final (moc, lacznosc, f) = op;
      i++;
      final prawy = wyrazenie(lacznosc == Lacznosc.prawa ? moc : moc + 1);
      lewy = f(lewy, prawy);
      if (lacznosc == Lacznosc.brak && ops[biezacy]?.$1 == moc) {
        throw FormatException('porównania nie są łączne: "$biezacy" na pozycji $i');
      }
    }
  }
}

void main() {
  for (final s in ['1 + 2 < 2 * 2', '3 == 1 + 2', '1 < 2 < 3', '2 > 1 == 1']) {
    try {
      print('$s → ${Silnik(s).wyrazenie(0)}');
    } on FormatException catch (e) {
      print('$s → ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// 1 + 2 < 2 * 2 → 1
// 3 == 1 + 2 → 1
// 1 < 2 < 3 → porównania nie są łączne: "<" na pozycji 3
// 2 > 1 == 1 → porównania nie są łączne: "==" na pozycji 3
```

Nie-łączny operator parsuje prawy argument jak lewostronny (`moc + 1`), więc kolejne porównanie nie wejdzie do środka. Wraca do pętli tego samego poziomu — i tam je wykrywamy.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [1.2 Parser rekurencyjny zstępujący](02-parser-rekurencyjny.md) · **Następny moduł:** [1.4 Błędy i ich raportowanie](04-bledy.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
