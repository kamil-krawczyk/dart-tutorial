---
id: "1.5"
title: "Przetwarzanie AST"
difficulty: "advanced"
section: "01-reczne-parsery"
prerequisites:
  - "Błędy i ich raportowanie"
  - "Rekordy i dopasowywanie wzorców"
---

# 1.5 Przetwarzanie AST

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.4 Błędy i ich raportowanie](04-bledy.md), [Rekordy i wzorce](../../01-jezyk/07-records-patterns/01-records-patterns.md), [Klasy zapieczętowane](../../01-jezyk/05-oop/05-class-modifiers.md)
- **Cele nauki:**
  1. Napisać ewaluator drzewa na wyczerpującym `switch` po klasach zapieczętowanych, z błędami semantycznymi wskazującymi zakres w źródle.
  2. Porównać wzorzec Wizytator z `switch` na `sealed` i wiedzieć, kiedy który wybrać.
  3. Napisać transformację drzewa (zwijanie stałych), która współdzieli niezmienione poddrzewa i nie łamie semantyki liczb zmiennoprzecinkowych.
  4. Napisać drukarkę (*pretty-printer*) z minimalną liczbą nawiasów i sprawdzić własność *round-trip*: `parse(print(x)) == x`.

---

Parser to dopiero połowa pracy — drzewo trzeba ocenić, sprawdzić, przekształcić i czasem wypisać z powrotem. W Darcie 3 służy do tego **wyrażenie `switch` ze wzorcami obiektów** na zapieczętowanej hierarchii: kompilator sprawdza, że obsłużony jest każdy rodzaj węzła, a wzorce destrukturyzują pola bez rzutowań.

Każda z tych operacji musi obsłużyć wszystkie rodzaje węzłów. Gdy za miesiąc dojdzie nowy, trzeba znaleźć każde miejsce, które go jeszcze nie zna. Przy łańcuchu warunków `if (w is Liczba) ... else ...` z gałęzią domyślną nic o tych miejscach nie przypomni i błąd wyjdzie dopiero na konkretnym pliku. W tym module napiszesz ewaluator, porównasz dwa sposoby organizowania operacji na drzewie, uprościsz stałe wyrażenia przed wielokrotnym liczeniem i zamienisz drzewo z powrotem na tekst, który parser przeczyta tak samo.

---

Drukarka daje przy okazji tani test całego parsera: tekst, który wypisze, po ponownym sparsowaniu musi dać to samo drzewo. Taki warunek można sprawdzać na tysiącach losowych wyrażeń bez wymyślania oczekiwanych wyników.

## 1. Ewaluator

Wartości w naszym języku to liczby, wektory 3D, napisy i odwołania do nazwanych obiektów (np. `material: czerwony`). Modelujemy je kolejną hierarchią zapieczętowaną. Ewaluator to jedna metoda `ocen` z wyrażeniem `switch` — po jednym przypadku na rodzaj węzła.

Plik `lib/scena/ewaluator.dart` ma dwie części: hierarchię wartości (`Wartosc` i jej cztery podklasy: `Skalar`, `Wek3`, `Tekst`, `Odwolanie`) oraz klasę `Ewaluator` z metodą `ocen` i pomocniczymi `_wektor`, `_binarny`, `_wywolaj` i `_typ`. Poniżej fragmenty w tej kolejności.

Wartości to zapieczętowana hierarchia, tak samo jak węzły AST. Dzięki temu każdy `switch` po wartości też jest sprawdzany przez kompilator pod kątem wyczerpania:

```dart nocheck
/// Wartość wyrażenia w czasie ewaluacji.
sealed class Wartosc {
  const Wartosc();
}

final class Skalar extends Wartosc {
  const Skalar(this.v);
  final double v;
  @override
  String toString() => '$v';
}
```

**Błędy semantyczne to też `BladSkladni`** z zakresem węzła (`w.start`–`w.koniec`). Dzięki temu `formatujBlad` z modułu [1.4](04-bledy.md) podkreśli całe błędne wyrażenie. Typ zwracany `Never` pozwala użyć `_blad` w dowolnej gałęzi `switch`:

```dart nocheck
  Never _blad(Wyr w, String komunikat) =>
      throw BladSkladni(komunikat, zrodlo, w.start, koniec: w.koniec);
```

**Wzorce obiektów z `:final pole`** (`Binarny(:final op, :final lewy, :final prawy)`) zastępują rzutowania i gettery. Gdy do `Wyr` dojdzie nowy węzeł, `switch` w `ocen` przestanie się kompilować — kompilator wskaże miejsce do uzupełnienia:

```dart nocheck
  Wartosc ocen(Wyr w) => switch (w) {
    Liczba(:final wartosc) => Skalar(wartosc),
    Napis(:final wartosc) => Tekst(wartosc),
    Nazwa(:final nazwa) =>
      zmienne[nazwa] ??
          (obiekty.contains(nazwa)
              ? Odwolanie(nazwa)
              : _blad(w, 'nieznana nazwa "$nazwa"')),
    Wektor(:final skladowe) => _wektor(w, skladowe),
    Negacja(:final arg) => switch (ocen(arg)) {
      Skalar(:final v) => Skalar(-v),
      Wek3 a => a.skaluj(-1),
      final x => _blad(w, 'nie można zanegować ${_typ(x)}'),
    },
    Binarny(:final op, :final lewy, :final prawy) => _binarny(
      w,
      op,
      ocen(lewy),
      ocen(prawy),
    ),
    Wywolanie(:final funkcja, :final argumenty) => _wywolaj(w, funkcja, [
      for (final a in argumenty) ocen(a),
    ]),
    Skladowa(:final obiekt, :final nazwa) => switch ((ocen(obiekt), nazwa)) {
      (Wek3 v, 'x') => Skalar(v.x),
      (Wek3 v, 'y') => Skalar(v.y),
      (Wek3 v, 'z') => Skalar(v.z),
      (final x, _) => _blad(w, 'brak składowej "$nazwa" w ${_typ(x)}'),
    },
  };
```

**Operacje na parach typów** to `switch` na rekordzie `(op, a, b)`. Zamiast drabiny `if (a is Skalar && b is Skalar)` masz tabelę przypadków, a ostatni przypadek `_` zbiera wszystkie niedozwolone kombinacje w jeden czytelny błąd:

```dart nocheck
    (OpBin.plus, Skalar a, Skalar b) => Skalar(a.v + b.v),
    (OpBin.minus, Skalar a, Skalar b) => Skalar(a.v - b.v),
    (OpBin.razy, Skalar a, Skalar b) => Skalar(a.v * b.v),
    (OpBin.przez, Skalar a, Skalar b) => Skalar(a.v / b.v),
    (OpBin.potega, Skalar a, Skalar b) => Skalar(math.pow(a.v, b.v).toDouble()),
    (OpBin.plus, Wek3 a, Wek3 b) => a + b,
    (OpBin.minus, Wek3 a, Wek3 b) => a - b,
    (OpBin.razy, Wek3 a, Skalar b) => a.skaluj(b.v),
    (OpBin.razy, Skalar a, Wek3 b) => b.skaluj(a.v),
    (OpBin.przez, Wek3 a, Skalar b) => a.skaluj(1 / b.v),
    _ => _blad(
      w,
      'operator "${op.symbol}" nie działa dla ${_typ(a)} i ${_typ(b)}',
    ),
  };
```

**Wywołania funkcji** dopasowujemy wzorcem listy: `('rgb', [Skalar r, Skalar g, Skalar b])` sprawdza jednocześnie nazwę, liczbę i typy argumentów:

```dart nocheck
  Wartosc _wywolaj(Wyr w, String f, List<Wartosc> arg) => switch ((f, arg)) {
    ('rgb', [Skalar r, Skalar g, Skalar b]) => Wek3(r.v, g.v, b.v),
    ('sqrt', [Skalar x]) => Skalar(math.sqrt(x.v)),
    ('sin', [Skalar x]) => Skalar(math.sin(x.v)),
    ('cos', [Skalar x]) => Skalar(math.cos(x.v)),
    ('len', [Wek3 v]) => Skalar(v.dlugosc),
    ('normalize', [Wek3 v]) => v.skaluj(1 / v.dlugosc),
    ('min', [Skalar a, Skalar b]) => Skalar(math.min(a.v, b.v)),
    ('max', [Skalar a, Skalar b]) => Skalar(math.max(a.v, b.v)),
    _ => _blad(
      w,
      'nieznana funkcja albo złe argumenty: '
      '$f(${arg.map(_typ).join(', ')})',
    ),
  };
```

<details><summary>Pełny plik: <code>lib/scena/ewaluator.dart</code> (143 linie)</summary>

```dart
// plik: lib/scena/ewaluator.dart
import 'dart:math' as math;

import 'ast.dart';
import 'zrodlo.dart';

/// Wartość wyrażenia w czasie ewaluacji.
sealed class Wartosc {
  const Wartosc();
}

final class Skalar extends Wartosc {
  const Skalar(this.v);
  final double v;
  @override
  String toString() => '$v';
}

final class Wek3 extends Wartosc {
  const Wek3(this.x, this.y, this.z);
  final double x, y, z;
  Wek3 operator +(Wek3 o) => Wek3(x + o.x, y + o.y, z + o.z);
  Wek3 operator -(Wek3 o) => Wek3(x - o.x, y - o.y, z - o.z);
  Wek3 skaluj(double s) => Wek3(x * s, y * s, z * s);
  double get dlugosc => math.sqrt(x * x + y * y + z * z);
  @override
  String toString() => '($x, $y, $z)';
}

final class Tekst extends Wartosc {
  const Tekst(this.v);
  final String v;
  @override
  String toString() => '"$v"';
}

/// Odwołanie do nazwanego obiektu sceny (np. materiału).
final class Odwolanie extends Wartosc {
  const Odwolanie(this.nazwa);
  final String nazwa;
  @override
  String toString() => '@$nazwa';
}

/// Ewaluator wyrażeń: `switch` na zapieczętowanej hierarchii węzłów.
class Ewaluator {
  Ewaluator(this.zrodlo, {Map<String, Wartosc>? zmienne, Set<String>? obiekty})
    : zmienne = zmienne ?? {},
      obiekty = obiekty ?? {};

  final String zrodlo;
  final Map<String, Wartosc> zmienne;
  final Set<String> obiekty;

  Never _blad(Wyr w, String komunikat) =>
      throw BladSkladni(komunikat, zrodlo, w.start, koniec: w.koniec);

  Wartosc ocen(Wyr w) => switch (w) {
    Liczba(:final wartosc) => Skalar(wartosc),
    Napis(:final wartosc) => Tekst(wartosc),
    Nazwa(:final nazwa) =>
      zmienne[nazwa] ??
          (obiekty.contains(nazwa)
              ? Odwolanie(nazwa)
              : _blad(w, 'nieznana nazwa "$nazwa"')),
    Wektor(:final skladowe) => _wektor(w, skladowe),
    Negacja(:final arg) => switch (ocen(arg)) {
      Skalar(:final v) => Skalar(-v),
      Wek3 a => a.skaluj(-1),
      final x => _blad(w, 'nie można zanegować ${_typ(x)}'),
    },
    Binarny(:final op, :final lewy, :final prawy) => _binarny(
      w,
      op,
      ocen(lewy),
      ocen(prawy),
    ),
    Wywolanie(:final funkcja, :final argumenty) => _wywolaj(w, funkcja, [
      for (final a in argumenty) ocen(a),
    ]),
    Skladowa(:final obiekt, :final nazwa) => switch ((ocen(obiekt), nazwa)) {
      (Wek3 v, 'x') => Skalar(v.x),
      (Wek3 v, 'y') => Skalar(v.y),
      (Wek3 v, 'z') => Skalar(v.z),
      (final x, _) => _blad(w, 'brak składowej "$nazwa" w ${_typ(x)}'),
    },
  };

  Wek3 _wektor(Wyr w, List<Wyr> skladowe) {
    if (skladowe.length != 3) {
      _blad(w, 'wektor musi mieć 3 składowe, ma ${skladowe.length}');
    }
    double skalar(Wyr s) => switch (ocen(s)) {
      Skalar(:final v) => v,
      final x => _blad(s, 'składowa wektora musi być liczbą, jest ${_typ(x)}'),
    };
    return Wek3(skalar(skladowe[0]), skalar(skladowe[1]), skalar(skladowe[2]));
  }

  Wartosc _binarny(Wyr w, OpBin op, Wartosc a, Wartosc b) => switch ((
    op,
    a,
    b,
  )) {
    (OpBin.plus, Skalar a, Skalar b) => Skalar(a.v + b.v),
    (OpBin.minus, Skalar a, Skalar b) => Skalar(a.v - b.v),
    (OpBin.razy, Skalar a, Skalar b) => Skalar(a.v * b.v),
    (OpBin.przez, Skalar a, Skalar b) => Skalar(a.v / b.v),
    (OpBin.potega, Skalar a, Skalar b) => Skalar(math.pow(a.v, b.v).toDouble()),
    (OpBin.plus, Wek3 a, Wek3 b) => a + b,
    (OpBin.minus, Wek3 a, Wek3 b) => a - b,
    (OpBin.razy, Wek3 a, Skalar b) => a.skaluj(b.v),
    (OpBin.razy, Skalar a, Wek3 b) => b.skaluj(a.v),
    (OpBin.przez, Wek3 a, Skalar b) => a.skaluj(1 / b.v),
    _ => _blad(
      w,
      'operator "${op.symbol}" nie działa dla ${_typ(a)} i ${_typ(b)}',
    ),
  };

  Wartosc _wywolaj(Wyr w, String f, List<Wartosc> arg) => switch ((f, arg)) {
    ('rgb', [Skalar r, Skalar g, Skalar b]) => Wek3(r.v, g.v, b.v),
    ('sqrt', [Skalar x]) => Skalar(math.sqrt(x.v)),
    ('sin', [Skalar x]) => Skalar(math.sin(x.v)),
    ('cos', [Skalar x]) => Skalar(math.cos(x.v)),
    ('len', [Wek3 v]) => Skalar(v.dlugosc),
    ('normalize', [Wek3 v]) => v.skaluj(1 / v.dlugosc),
    ('min', [Skalar a, Skalar b]) => Skalar(math.min(a.v, b.v)),
    ('max', [Skalar a, Skalar b]) => Skalar(math.max(a.v, b.v)),
    _ => _blad(
      w,
      'nieznana funkcja albo złe argumenty: '
      '$f(${arg.map(_typ).join(', ')})',
    ),
  };

  static String _typ(Wartosc w) => switch (w) {
    Skalar() => 'liczba',
    Wek3() => 'wektor',
    Tekst() => 'napis',
    Odwolanie() => 'obiekt',
  };
}
```

</details>

Zapisz jako `lib/scena/ewaluator.dart`.

Ocena całej sceny: instrukcje `let` dodają zmienne w kolejności, obiekty są widoczne jako odwołania.

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/ewaluator.dart';
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/parser.dart';
import 'package:parsowanie/scena/zrodlo.dart';

void main() {
  const zrodlo = '''
let r = 1.5;
let gora = (0, 1, 0);
material czerwony { kolor: rgb(1, 0.2, 0.2); }
sphere kula {
  srodek: (0, r * 2, -5) + gora * 2;
  promien: sqrt(r * r * 4);
  material: czerwony;
  wysokosc: ((0, r * 2 -5) + gora).y;
}
''';
  final scena = parsujScene(zrodlo);
  final e = Ewaluator(zrodlo, obiekty: {
    for (final i in scena.instrukcje)
      if (i case Obiekt(:final nazwa)) nazwa,
  });
  for (final i in scena.instrukcje) {
    try {
      switch (i) {
        case Let(:final nazwa, :final wartosc):
          e.zmienne[nazwa] = e.ocen(wartosc);
          print('$nazwa = ${e.zmienne[nazwa]}');
        case Obiekt(:final nazwa, :final wlasciwosci):
          for (final w in wlasciwosci) {
            print('$nazwa.${w.nazwa} = ${e.ocen(w.wartosc)}');
          }
      }
    } on BladSkladni catch (b) {
      print(formatujBlad(b, plik: 'scena.txt'));
    }
  }
}
// Oczekiwane wyjście:
// r = 1.5
// gora = (0.0, 1.0, 0.0)
// czerwony.kolor = (1.0, 0.2, 0.2)
// kula.srodek = (0.0, 5.0, -5.0)
// kula.promien = 3.0
// kula.material = @czerwony
// scena.txt:8:14: błąd: wektor musi mieć 3 składowe, ma 2
//   |
// 8 |   wysokosc: ((0, r * 2 -5) + gora).y;
//   |              ^^^^^^^^^^^^^
```

Ostatnia właściwość to brakujący przecinek z modułu [1.4](04-bledy.md): składniowo poprawne `(0, r * 2 - 5)`, semantycznie — wektor z dwiema składowymi. Ewaluator zgłasza to z podkreśleniem całego wyrażenia wektora.

---

## 2. Wizytator czy `switch`?

W Javie czy C++ drzewo przetwarza się zwykle wzorcem **Wizytator** (*Visitor*): każdy węzeł ma `accept(wizytator)`, a wizytator metodę `odwiedzX` dla każdego rodzaju węzła. Rozwiązuje to dwa problemy: brak dopasowania wzorców i brak sprawdzania, czy obsłużono wszystkie rodzaje. Dart 3 ma na oba środki w samym języku:

```dart
// Wersja z wizytatorem: dwie klasy i metoda accept w każdym węźle.
abstract interface class Wizytator<R> {
  R liczba(Lit w);
  R suma(Suma w);
}

sealed class W {
  R accept<R>(Wizytator<R> v);
}

final class Lit extends W {
  Lit(this.v);
  final int v;
  @override
  R accept<R>(Wizytator<R> w) => w.liczba(this);
}

final class Suma extends W {
  Suma(this.a, this.b);
  final W a, b;
  @override
  R accept<R>(Wizytator<R> w) => w.suma(this);
}

class Ewaluacja implements Wizytator<int> {
  @override
  int liczba(Lit w) => w.v;
  @override
  int suma(Suma w) => w.a.accept(this) + w.b.accept(this);
}

// Wersja z switch: jedna funkcja, wyczerpywalność sprawdza kompilator.
int ocen(W w) => switch (w) {
      Lit(:final v) => v,
      Suma(:final a, :final b) => ocen(a) + ocen(b),
    };

void main() {
  final drzewo = Suma(Lit(1), Suma(Lit(2), Lit(3)));
  print(drzewo.accept(Ewaluacja()));
  print(ocen(drzewo));
}
// Oczekiwane wyjście:
// 6
// 6
```

| Kryterium | Wizytator | `switch` na `sealed` |
|-----------|-----------|----------------------|
| ilość kodu | interfejs + `accept` w każdym węźle + klasa na operację | jedna funkcja na operację |
| nowy węzeł | błąd kompilacji w każdym wizytatorze | błąd kompilacji w każdym `switch` |
| operacje spoza biblioteki z AST | tak | tak (switch nie wymaga dostępu do klas) |
| podklasy węzłów **spoza** biblioteki | tak | nie — `sealed` je zabrania |
| wizytator „domyślny” (przejdź wszystko, nadpisz jeden przypadek) | wygodny (`RecursiveVisitor` w analizatorze Darta) | trzeba napisać funkcję przejścia |

W praktyce: dla własnego AST w Darcie 3 używaj `switch`. Wizytator ma sens, gdy hierarchia węzłów musi być otwarta na rozszerzanie przez użytkowników biblioteki albo gdy masz kilkadziesiąt rodzajów węzłów i potrzebujesz bazowego wizytatora „przejdź wszystko”.

---

## 3. Transformacje: zwijanie stałych

Transformacja to funkcja `Wyr → Wyr`. Najprostsza użyteczna to **zwijanie stałych** (*constant folding*): `2 * (3 + 4)` → `14`. Opłaca się, gdy to samo drzewo oceniasz wiele razy, np. w każdej klatce animacji: `czas * (2 * 3.14159 / 60)` ma wtedy jedno mnożenie zamiast trzech działań. Przy jednorazowej kompilacji sceny zysk jest pomijalny. Zwijanie dotyczy tylko stałych: `0.5 * skala_bazowa` zostanie bez zmian, bo wartość zmiennej nie jest znana.

Dwie zasady dobrej transformacji:

1. **Niezmienione poddrzewa zwracaj bez kopiowania** (`identical`). Drzewo po transformacji współdzieli wtedy węzły z oryginałem; brak zmian = zero alokacji.
2. **Nie zmieniaj znaczenia.** Dla liczb zmiennoprzecinkowych wiele „oczywistych” tożsamości algebraicznych jest fałszywych.

```dart
// plik: lib/scena/optymalizacja.dart
import 'dart:math' as math;

import 'ast.dart';

/// Zwijanie stałych (constant folding). Zwraca TEN SAM obiekt, jeśli
/// w poddrzewie nic się nie zmieniło — niezmienione gałęzie są współdzielone.
Wyr zwijaj(Wyr w) {
  switch (w) {
    case Liczba() || Napis() || Nazwa():
      return w;
    case Negacja(:final arg):
      final a = zwijaj(arg);
      if (a case Liczba(:final wartosc)) {
        return Liczba(-wartosc, w.start, w.koniec);
      }
      return identical(a, arg) ? w : Negacja(a, w.start, w.koniec);
    case Binarny(:final op, :final lewy, :final prawy):
      final l = zwijaj(lewy), p = zwijaj(prawy);
      if ((l, p) case (Liczba(wartosc: final a), Liczba(wartosc: final b))) {
        final wynik = switch (op) {
          OpBin.plus => a + b,
          OpBin.minus => a - b,
          OpBin.razy => a * b,
          OpBin.przez => a / b,
          OpBin.potega => math.pow(a, b).toDouble(),
        };
        // Nie zwijaj do NaN/∞: nie da się ich zapisać w źródle, a błąd
        // (np. dzielenie przez zero) lepiej zgłosić przy ewaluacji z pozycją.
        if (wynik.isFinite) return Liczba(wynik, w.start, w.koniec);
      }
      // Bezpieczne tożsamości dla liczb zmiennoprzecinkowych.
      if (p case Liczba(:final wartosc) when _napewnoLiczba(l)) {
        if (op == OpBin.razy && wartosc == 1) return l; // x * 1
        if (op == OpBin.przez && wartosc == 1) return l; // x / 1
        if (op == OpBin.minus && wartosc == 0 && !wartosc.isNegative) {
          return l; // x - 0  (x + 0 NIE jest bezpieczne: -0.0 + 0 == +0.0)
        }
      }
      return identical(l, lewy) && identical(p, prawy)
          ? w
          : Binarny(op, l, p, w.start, w.koniec);
    case Wektor(:final skladowe):
      final nowe = _zwijajListe(skladowe);
      return nowe == null ? w : Wektor(nowe, w.start, w.koniec);
    case Wywolanie(:final funkcja, :final argumenty):
      final nowe = _zwijajListe(argumenty);
      if ((funkcja, nowe ?? argumenty) case ('sqrt', [Liczba(:final wartosc)])
          when wartosc >= 0) {
        return Liczba(math.sqrt(wartosc), w.start, w.koniec);
      }
      return nowe == null ? w : Wywolanie(funkcja, nowe, w.start, w.koniec);
    case Skladowa(:final obiekt, :final nazwa):
      final o = zwijaj(obiekt);
      // (1, 2, 3).y → 2, jeśli składowa jest już stałą.
      if (o case Wektor(skladowe: [Liczba x, Liczba y, Liczba z])) {
        final s = switch (nazwa) {
          'x' => x,
          'y' => y,
          'z' => z,
          _ => null,
        };
        if (s != null) return s;
      }
      return identical(o, obiekt) ? w : Skladowa(o, nazwa, w.start, w.koniec);
  }
}

/// Czy poprawne [w] zawsze daje liczbę? Typ zmiennej nie jest tu znany.
bool _napewnoLiczba(Wyr w) => switch (w) {
  Liczba() || Skladowa() => true,
  Negacja(:final arg) => _napewnoLiczba(arg),
  Binarny(:final lewy, :final prawy) =>
    _napewnoLiczba(lewy) && _napewnoLiczba(prawy),
  Wywolanie(:final funkcja) => const {
    'sqrt',
    'sin',
    'cos',
    'len',
    'min',
    'max',
  }.contains(funkcja),
  Napis() || Nazwa() || Wektor() => false,
};

/// Zwija elementy listy; `null`, gdy żaden się nie zmienił.
List<Wyr>? _zwijajListe(List<Wyr> lista) {
  List<Wyr>? nowe;
  for (var i = 0; i < lista.length; i++) {
    final z = zwijaj(lista[i]);
    if (!identical(z, lista[i])) (nowe ??= List.of(lista))[i] = z;
  }
  return nowe;
}
```

Zapisz jako `lib/scena/optymalizacja.dart`. Przykład poniżej drukuje wyrażenia funkcją `drukuj` z sekcji 4, więc uruchom go po zapisaniu `drukarka.dart`.

```dart
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/optymalizacja.dart';
import 'package:parsowanie/scena/parser.dart';

void main() {
  for (final s in [
    '2 * (3 + 4) - -x',
    '(1 + 2) * 3 + (1, 2, 3).y',
    'sqrt(16) * p.x * 1 - 0',
    'x * 1',
    'x + 0',
    '1 / 0 + x',
  ]) {
    print('${s.padRight(26)} → ${drukuj(zwijaj(parsujWyrazenie(s)))}');
  }

  // Współdzielenie: nic do zwinięcia → ten sam obiekt.
  final w = parsujWyrazenie('a * (b + c) - f(d)');
  print('bez zmian, ten sam obiekt: ${identical(w, zwijaj(w))}');
}
// Oczekiwane wyjście:
// 2 * (3 + 4) - -x           → 14 - -x
// (1 + 2) * 3 + (1, 2, 3).y  → 11
// sqrt(16) * p.x * 1 - 0     → 4 * p.x
// x * 1                      → x * 1
// x + 0                      → x + 0
// 1 / 0 + x                  → 1 / 0 + x
// bez zmian, ten sam obiekt: true
```

`x * 1` zostało bez zmian, bo zmienna `x` może być napisem (pułapka niżej); `p.x` to zawsze liczba. Dlaczego jednak dla liczb upraszczamy `* 1` i `- 0`, a `+ 0` nie? Bo w IEEE 754:

```dart
void main() {
  const x = -0.0;
  print('x + 0 = ${x + 0}   (x = $x)'); // -0.0 + 0.0 daje +0.0
  print('x - 0 = ${x - 0}');
  print('x * 1 = ${x * 1}');
  const n = double.nan;
  print('NaN * 0 = ${n * 0},  inf * 0 = ${double.infinity * 0}');
  print('x * 0 dla x = -1: ${-1.0 * 0}');
}
// Oczekiwane wyjście:
// x + 0 = 0.0   (x = -0.0)
// x - 0 = -0.0
// x * 1 = -0.0
// NaN * 0 = NaN,  inf * 0 = NaN
// x * 0 dla x = -1: -0.0
```

> **Pułapka:** `x * 0 → 0`, `x + 0 → x` i `x - x → 0` są **błędne** dla liczb zmiennoprzecinkowych (NaN, nieskończoność, `-0.0`). Znak zera ma skutki także w grafice: `atan2(-0.0, -1)` to `-π`, a `atan2(0.0, -1)` to `π`; z kolei `1 / -0.0` daje `-∞`. Kompilatory C robią takie uproszczenia tylko z flagą `-ffast-math` — twój optymalizator też nie powinien domyślnie.

Drugi szczegół: nie zwijamy, gdy wynik byłby NaN albo nieskończonością (`1 / 0`). Takiej liczby nie da się zapisać w składni języka (drukarka by ją zepsuła), a niezwinięte wyrażenie zachowuje pozycję, którą można wskazać w komunikacie. Ewaluator z sekcji 1 sam tego nie zgłasza (`1 / 0` daje w nim `Infinity`, a `normalize((0, 0, 0))` trzy razy NaN); sprawdzenie, czy wartość jest skończona, dokłada kompilator w module [6.1](../06-projekt/01-projekt-koncowy.md).

> **Pułapka:** tożsamości, które są poprawne dla liczb, mogą ukryć błąd typu. `"a" * 1` bez zwijania zgłasza „operator "*" nie działa dla napis i liczba”, a po zwinięciu do `"a"` nie zgłasza nic; tak samo `(1, 2, 3) - 0`. Dlatego `zwijaj` stosuje je tylko wtedy, gdy `_napewnoLiczba` potwierdzi typ drugiej strony.

---

## 4. Drukarka i własność round-trip

Drukarka zamienia drzewo z powrotem na tekst. Przyda się do formatowania plików, zapisu sceny zmienionej w edytorze graficznym i do testowania parsera. Trudność sprawiają **nawiasy**: wypisanie każdego węzła w nawiasach jest poprawne, ale nieczytelne. Minimalne nawiasy wynikają z priorytetów i łączności — tych samych liczb, co w parserze Pratta:

- dziecko wymaga nawiasu, gdy jego priorytet jest **niższy** niż wymagany w danym miejscu;
- dla operatora lewostronnie łącznego prawe dziecko wymaga nawiasu już przy **równym** priorytecie: `a - (b - c)`; lewe nie: `a - b - c`;
- dla `^` (prawostronnie łączny) odwrotnie: `(2 ^ 3) ^ 2`, ale `2 ^ 3 ^ 2`.

```dart
// plik: lib/scena/drukarka.dart
import 'ast.dart';

/// Priorytet węzła — zgodny z mocami z parsera Pratta.
int _priorytet(Wyr w) => switch (w) {
  Binarny(op: OpBin.plus || OpBin.minus) => 10,
  Binarny(op: OpBin.razy || OpBin.przez) => 20,
  Negacja() => 25,
  Binarny(op: OpBin.potega) => 30,
  Liczba(:final wartosc) when wartosc < 0 =>
    25, // ujemny literał to jak negacja
  _ => 40, // atomy, wywołania, składowe, wektory
};

/// Wypisuje wyrażenie w składni języka, z minimalną liczbą nawiasów.
String drukuj(Wyr w) => switch (w) {
  Liczba(:final wartosc) => _liczba(wartosc),
  Napis(:final wartosc) => '"${_ucieczki(wartosc)}"',
  Nazwa(:final nazwa) => nazwa,
  Wektor(:final skladowe) => '(${skladowe.map(drukuj).join(', ')})',
  Wywolanie(:final funkcja, :final argumenty) =>
    '$funkcja(${argumenty.map(drukuj).join(', ')})',
  Skladowa(:final obiekt, :final nazwa) => '${_dziecko(obiekt, 40)}.$nazwa',
  Negacja(:final arg) => '-${_dziecko(arg, 25)}',
  Binarny(:final op, :final lewy, :final prawy) => switch (op) {
    // Prawostronnie łączny: nawias po lewej już przy równym priorytecie.
    OpBin.potega => '${_dziecko(lewy, 31)} ^ ${_dziecko(prawy, 25)}',
    _ =>
      '${_dziecko(lewy, _priorytet(w))} ${op.symbol} '
          '${_dziecko(prawy, _priorytet(w) + 1)}',
  },
};

/// Dziecko wymaga nawiasu, jeśli wiąże słabiej niż [minimum].
String _dziecko(Wyr w, int minimum) =>
    _priorytet(w) < minimum ? '(${drukuj(w)})' : drukuj(w);

String _liczba(double x) {
  final s = x == x.truncateToDouble() && x.abs() < 1e15 ? '${x.toInt()}' : '$x';
  return x == 0 && x.isNegative ? '-0' : s; // -0.0.toInt() traci znak
}

String _ucieczki(String s) => s
    .replaceAll('\\', r'\\')
    .replaceAll('"', r'\"')
    .replaceAll('\n', r'\n')
    .replaceAll('\t', r'\t');

/// Cała scena — jedna instrukcja na linię, właściwości wcięte.
String drukujScene(Scena s) {
  final b = StringBuffer();
  for (final i in s.instrukcje) {
    switch (i) {
      case Let(:final nazwa, :final wartosc):
        b.writeln('let $nazwa = ${drukuj(wartosc)};');
      case Obiekt(:final rodzaj, :final nazwa, :final wlasciwosci):
        b.writeln('${rodzaj.name} $nazwa {');
        for (final w in wlasciwosci) {
          b.writeln('  ${w.nazwa}: ${drukuj(w.wartosc)};');
        }
        b.writeln('}');
    }
  }
  return b.toString();
}
```

Zapisz jako `lib/scena/drukarka.dart`. Teraz własność, którą każdy parser z drukarką powinien spełniać: **`parse(print(t))` daje drzewo równe `t`** (bez pozycji). Sprawdza to generator losowych wyrażeń z modułu [1.3](03-pratt.md):

```dart
import 'dart:math';

import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';

String losowe(Random r, int glebokosc) {
  if (glebokosc == 0 || r.nextInt(4) == 0) {
    return switch (r.nextInt(4)) {
      0 => '${r.nextInt(10)}',
      1 => '${r.nextInt(1000) / 8}',
      2 => 'x',
      _ => 'f(${r.nextInt(5)}, "a\\"b")',
    };
  }
  String pod() => losowe(r, glebokosc - 1);
  return switch (r.nextInt(6)) {
    0 => '-${pod()}',
    1 => '(${pod()})',
    2 => '(${pod()}, ${pod()}, ${pod()}).y',
    _ => '${pod()} ${'+-*/^'[r.nextInt(5)]} ${pod()}',
  };
}

void main() {
  final r = Random(42);
  var ok = 0;
  for (var i = 0; i < 5000; i++) {
    final zrodlo = losowe(r, 6);
    final drzewo = parsujWyrazenie(zrodlo);
    final wydruk = drukuj(drzewo);
    final ponownie = parsujWyrazenie(wydruk);
    if (ponownie.toString() == drzewo.toString()) {
      ok++;
    } else {
      print('PORAŻKA:\n  $zrodlo\n  $wydruk');
    }
  }
  print('round-trip: $ok/5000');
  print(drukuj(parsujWyrazenie('((a - (b - c)) * ((2 ^ 3) ^ 2)) - -(x.y)')));
}
// Oczekiwane wyjście:
// round-trip: 5000/5000
// (a - (b - c)) * (2 ^ 3) ^ 2 - -x.y
```

Porównujemy S-wyrażenia (`toString()`), bo nie zawierają pozycji — po wydrukowaniu i ponownym sparsowaniu zakresy w źródle są inne. W module [5.1](../05-testowanie/01-testowanie-parserow.md) zamienimy ten skrypt w test właściwości z automatycznym zmniejszaniem kontrprzykładów.

> **Pułapka:** round-trip działa dla drzew wyprodukowanych przez parser. Drzewo po zwinięciu stałych może zawierać ujemny literał (`Liczba(-5)`), którego parser nigdy nie tworzy — z `-5` powstaje `Negacja(Liczba(5))`. Wydruk `-5` jest poprawny i ma tę samą wartość, ale ponownie sparsowany da inne drzewo. Jeśli potrzebujesz round-tripu po transformacjach, porównuj drzewa po normalizacji (np. ujemny literał ≡ negacja literału) albo wartości, nie kształt.

Drzewo nie przechowuje też komentarzy, pustych linii ani oryginalnego zapisu liczb, więc drukarka ich nie odtworzy. Do testów to nie przeszkadza, ale edytor, który tak zapisuje plik użytkownika, skasuje jego komentarze. Wtedy albo dołącz komentarze do węzłów w parserze, albo podmieniaj w źródle tylko zakresy (`start`, `koniec`) zmienionych węzłów.

## Ściągawka

| Zadanie | Technika w Darcie | Na co uważać |
|---------|-------------------|--------------|
| ewaluacja | `switch (w) { Liczba(:final wartosc) => ... }` | błąd semantyczny z zakresem węzła |
| operacje na typach wartości | `switch ((op, a, b))` na rekordzie | kolejność przypadków, przypadek domyślny z błędem |
| transformacja | funkcja `Wyr → Wyr`, `identical` dla niezmienionych | nie zwijaj do NaN/∞; `x + 0` ≠ `x` dla `-0.0` |
| drukowanie | priorytety + łączność decydują o nawiasach | ujemne literały, `-0.0`, ucieczki w napisach |
| round-trip | porównanie S-wyrażeń po `parse(print(x))` | działa dla drzew z parsera, nie z dowolnych transformacji |
| wizytator | `abstract class Wizytator<R>` + `accept` | w Darcie 3 rzadko potrzebny |

---

## Podsumowanie

1. `switch` na zapieczętowanej hierarchii + wzorce obiektów to w Darcie 3 domyślny sposób przetwarzania AST; kompilator pilnuje kompletności.
2. Kombinacje typów (`op`, lewy, prawy) wyrażaj `switch` na rekordzie; przypadek domyślny daje jeden czytelny błąd.
3. Błędy semantyczne zgłaszaj tym samym typem i formatem co składniowe — z zakresem węzła.
4. Wizytator ma sens dla hierarchii otwartych na rozszerzanie albo bardzo dużych; dla własnego AST prostszy jest `switch`.
5. Transformacje zwracają niezmienione poddrzewa bez kopiowania (`identical`).
6. Tożsamości algebraiczne nie przenoszą się na `double`: `x + 0`, `x * 0`, `x - x` zmieniają wynik dla `-0.0`, NaN i ∞. Nie zwijaj do wartości niezapisywalnych w źródle.
7. Drukarka z minimalnymi nawiasami używa priorytetów i łączności parsera; round-trip `parse(print(t)) == t` sprawdza jednocześnie parser i drukarkę.

---

## Ćwiczenia

### Ćwiczenie 1: Ile nawiasów? (Przewidź wynik)

Co wypisze drukarka dla drzew sparsowanych z tych wejść?

```dart
import 'package:parsowanie/scena/drukarka.dart';
import 'package:parsowanie/scena/parser.dart';

void main() {
  for (final s in ['((1 + 2) + 3)', '(1 + (2 + 3))', '(-(2)) ^ 2', '-(2 ^ 2)', '(a * b).x', '((a)) / (b / c)']) {
    print(drukuj(parsujWyrazenie(s)));
  }
}
// Oczekiwane wyjście:
// 1 + 2 + 3
// 1 + (2 + 3)
// (-2) ^ 2
// -2 ^ 2
// (a * b).x
// a / (b / c)
```

<details><summary>Odpowiedź</summary>

- `((1 + 2) + 3)` → `1 + 2 + 3` — lewe dziecko równego priorytetu nie potrzebuje nawiasu.
- `(1 + (2 + 3))` → `1 + (2 + 3)` — prawe dziecko równego priorytetu potrzebuje (drukarka nie zakłada łączności `+`, bo dla `double` dodawanie nie jest łączne).
- `(-(2)) ^ 2` → `(-2) ^ 2` — negacja (25) słabsza niż lewa strona `^` (31).
- `-(2 ^ 2)` → `-2 ^ 2` — potęga (30) mocniejsza niż wymagane 25.
- `(a * b).x` → `(a * b).x` — składowa wymaga atomu.
- `((a)) / (b / c)` → `a / (b / c)`.

</details>

### Ćwiczenie 2: Zgubione nawiasy (Znajdź błąd)

Ta drukarka dla `a - (b - c)` wypisuje `a - b - c`, czyli zmienia znaczenie. Znajdź błąd.

```dart
sealed class W {}

final class Lit extends W {
  Lit(this.n);
  final String n;
}

final class Op extends W {
  Op(this.op, this.a, this.b);
  final String op;
  final W a, b;
}

int priorytet(W w) => switch (w) {
      Op(op: '+' || '-') => 10,
      Op() => 20,
      Lit() => 40,
    };

String drukuj(W w) => switch (w) {
      Lit(:final n) => n,
      Op(:final op, :final a, :final b) =>
        '${dziecko(a, priorytet(w))} $op ${dziecko(b, priorytet(w))}',
    };

String dziecko(W w, int min) => priorytet(w) < min ? '(${drukuj(w)})' : drukuj(w);

void main() {
  print(drukuj(Op('-', Lit('a'), Op('-', Lit('b'), Lit('c')))));
  print(drukuj(Op('*', Op('+', Lit('a'), Lit('b')), Lit('c'))));
}
// Oczekiwane wyjście:
// a - b - c
// (a + b) * c
```

<details><summary>Odpowiedź</summary>

Obie strony używają tego samego progu. Dla operatora lewostronnie łącznego prawe dziecko o **równym** priorytecie musi dostać nawias — próg po prawej to `priorytet + 1`. Drugi wydruk jest poprawny, bo tam priorytety są różne; testy tylko na „mieszanych” operatorach tego błędu nie złapią.

```dart
sealed class W {}

final class Lit extends W {
  Lit(this.n);
  final String n;
}

final class Op extends W {
  Op(this.op, this.a, this.b);
  final String op;
  final W a, b;
}

int priorytet(W w) => switch (w) {
      Op(op: '+' || '-') => 10,
      Op() => 20,
      Lit() => 40,
    };

String drukuj(W w) => switch (w) {
      Lit(:final n) => n,
      Op(:final op, :final a, :final b) =>
        '${dziecko(a, priorytet(w))} $op ${dziecko(b, priorytet(w) + 1)}',
    };

String dziecko(W w, int min) => priorytet(w) < min ? '(${drukuj(w)})' : drukuj(w);

void main() {
  print(drukuj(Op('-', Lit('a'), Op('-', Lit('b'), Lit('c')))));
  print(drukuj(Op('*', Op('+', Lit('a'), Lit('b')), Lit('c'))));
}
// Oczekiwane wyjście:
// a - (b - c)
// (a + b) * c
```

</details>

### Ćwiczenie 3: Licznik węzłów (Przepisz idiomatycznie)

Przepisz klasę z łańcuchem `is` i rzutowań na jedną funkcję z wyrażeniem `switch` po węzłach `Wyr`.

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/parser.dart';

class LicznikWezlow {
  int ile = 0;

  void odwiedz(Wyr w) {
    ile++;
    if (w is Binarny) {
      odwiedz(w.lewy);
      odwiedz(w.prawy);
    } else if (w is Negacja) {
      odwiedz(w.arg);
    } else if (w is Wektor) {
      w.skladowe.forEach(odwiedz);
    } else if (w is Wywolanie) {
      w.argumenty.forEach(odwiedz);
    } else if (w is Skladowa) {
      odwiedz(w.obiekt);
    }
  }
}

void main() {
  final l = LicznikWezlow()..odwiedz(parsujWyrazenie('f(1, -x) + (1, 2, 3).y * 2'));
  print(l.ile);
}
// Oczekiwane wyjście:
// 12
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/parser.dart';

int liczWezly(Wyr w) => 1 +
    switch (w) {
      Liczba() || Napis() || Nazwa() => 0,
      Negacja(:final arg) || Skladowa(obiekt: final arg) => liczWezly(arg),
      Binarny(:final lewy, :final prawy) => liczWezly(lewy) + liczWezly(prawy),
      Wektor(skladowe: final lista) || Wywolanie(argumenty: final lista) =>
        lista.fold(0, (s, e) => s + liczWezly(e)),
    };

void main() {
  print(liczWezly(parsujWyrazenie('f(1, -x) + (1, 2, 3).y * 2')));
}
// Oczekiwane wyjście:
// 12
```

Wzorce logiczne `||` łączą węzły o tym samym kształcie — pod warunkiem, że obie gałęzie wiążą zmienne o tych samych nazwach i typach (`arg`, `lista`). Wersja z `if-is` po cichu pominęłaby nowy rodzaj węzła; `switch` przestanie się kompilować.

</details>

### Ćwiczenie 4: Użycie przed definicją (Zadanie)

Napisz `Set<String> wolneNazwy(Wyr w)` — nazwy (węzły `Nazwa`) użyte w wyrażeniu — i `List<String> sprawdzKolejnosc(Scena s)`, która dla każdej instrukcji `let` zgłasza nazwy użyte, zanim zostały zdefiniowane wcześniejszym `let`, w formacie `let b: "a" użyte przed definicją`. Nazwy funkcji (`rgb` w `rgb(1, 0, 0)`) nie są nazwami.

| Wejście | Wynik |
|---------|-------|
| `let a = 1; let b = a * 2;` | `[]` |
| `let b = a * 2; let a = 1;` | `[let b: "a" użyte przed definicją]` |
| `let c = rgb(c, x, 1).x;` | `[let c: "c" użyte przed definicją, let c: "x" użyte przed definicją]` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/parser.dart';

Set<String> wolneNazwy(Wyr w) => switch (w) {
      Nazwa(:final nazwa) => {nazwa},
      Liczba() || Napis() => {},
      Negacja(:final arg) || Skladowa(obiekt: final arg) => wolneNazwy(arg),
      Binarny(:final lewy, :final prawy) => {...wolneNazwy(lewy), ...wolneNazwy(prawy)},
      Wektor(skladowe: final lista) || Wywolanie(argumenty: final lista) => {
          for (final e in lista) ...wolneNazwy(e),
        },
    };

List<String> sprawdzKolejnosc(Scena s) {
  final zdefiniowane = <String>{};
  final bledy = <String>[];
  for (final i in s.instrukcje) {
    if (i case Let(:final nazwa, :final wartosc)) {
      for (final n in wolneNazwy(wartosc)) {
        if (!zdefiniowane.contains(n)) bledy.add('let $nazwa: "$n" użyte przed definicją');
      }
      zdefiniowane.add(nazwa); // dopiero po wyrażeniu: `let c = c` to błąd
    }
  }
  return bledy;
}

void main() {
  for (final s in [
    'let a = 1; let b = a * 2;',
    'let b = a * 2; let a = 1;',
    'let c = rgb(c, x, 1).x;',
  ]) {
    print(sprawdzKolejnosc(parsujScene(s)));
  }
}
// Oczekiwane wyjście:
// []
// [let b: "a" użyte przed definicją]
// [let c: "c" użyte przed definicją, let c: "x" użyte przed definicją]
```

Zbiory w Darcie (`{...}`) zachowują kolejność wstawiania, więc komunikaty pojawiają się w kolejności występowania nazw w źródle — to ważne dla powtarzalnych testów.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [1.4 Błędy i ich raportowanie](04-bledy.md) · **Następny moduł:** [2.1 Kombinatory parserów od zera](../02-kombinatory/01-kombinatory-od-zera.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
