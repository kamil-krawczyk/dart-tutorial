---
id: "2.1"
title: "Kombinatory parserów od zera"
difficulty: "advanced"
section: "02-kombinatory"
prerequisites:
  - "Parser rekurencyjny zstępujący"
  - "Domknięcia i funkcje wyższego rzędu"
  - "Klasy generyczne"
---

# 2.1 Kombinatory parserów od zera

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.2 Parser rekurencyjny zstępujący](../01-reczne-parsery/02-parser-rekurencyjny.md), [Domknięcia i funkcje wyższego rzędu](../../01-jezyk/03-functions/03-closures-hof.md), [Metody generyczne](../../01-jezyk/06-generics/02-methods-constraints.md)
- **Cele nauki:**
  1. Zrozumieć parser jako wartość: funkcję `(wejście, pozycja) → wynik`, którą można składać.
  2. Zbudować własny mały zestaw kombinatorów (`then`, `or`, `many`, `map`, `chainl1`, `leniwy`) z typowanymi wynikami na rekordach.
  3. Zrozumieć semantykę wyboru uporządkowanego (PEG), nawracanie i jego wykładniczy koszt.
  4. Raportować błędy metodą najdalszej porażki i zmierzyć cenę abstrakcji względem ręcznego parsera.

---

W sekcji 1 parser był klasą z kursorem, a gramatyka była zaszyta w metodach. **Kombinatory parserów** odwracają ten układ: parser jest **wartością** (obiektem lub funkcją), a gramatykę buduje się wyrażeniami złożonymi z małych parserów — `liczba.then(lit('+')).then(liczba)`. Nie ma osobnego leksera (parsowanie *bez skanera*, *scannerless*), a struktura kodu wiernie odwzorowuje gramatykę.

Za tę wygodę płaci się wydajnością (alokacja wyniku na każdy krok, domknięcia, nawracanie) i — bez dodatkowej pracy — gorszymi komunikatami błędów. W tym module powstaje własny, mały zestaw, na którym widać mechanikę; w module [2.2](02-petitparser.md) używamy gotowej biblioteki `petitparser`.

Takie podejście opłaca się, gdy format jest mały albo gramatyka jeszcze się zmienia, bo dopisanie alternatywy to jedna linijka zamiast nowej metody z obsługą kursora. Trzeba jednak rozumieć, co dzieje się pod spodem. Ta sama wygoda pozwala napisać gramatykę, której czas działania rośnie wykładniczo z głębokością zagnieżdżenia, albo taką, w której jedna alternatywa po cichu zasłania drugą. Zobaczysz tu oba przypadki i sposoby, żeby ich uniknąć.

---

## 1. Parser jako wartość

Najprostsza definicja: parser typu `T` to funkcja, która dostaje wejście i pozycję, i zwraca albo sukces (wartość typu `T` i nową pozycję), albo porażkę (pozycję i opis tego, czego oczekiwano). Wynik modelujemy znaną już parą klas zapieczętowanych, a funkcję opakowujemy w klasę `P<T>`, żeby dało się dopisać metody (`then`, `or`...). Całość to jeden plik, `lib/kombinatory.dart`, w trzech częściach: typy wyniku i klasa `P<T>`, kombinatory jako metody `P<T>` (`then`, `or`, `many`...), a na końcu prymitywy (`znak`, `lit`, `ciag`, `leniwy`) i rejestr najdalszej porażki. Poniżej fragmenty po kolei, pełny plik — na końcu sekcji.

Wynik to sukces z wartością i nową pozycją albo porażka z pozycją i opisem. Sam parser to funkcja `f` opakowana w klasę; `call` pozwala wywoływać obiekt `P` jak funkcję (poniżej początek klasy):

```dart nocheck
sealed class Wynik<T> {
  const Wynik();
}

final class Sukces<T> extends Wynik<T> {
  const Sukces(this.wartosc, this.poz);
  final T wartosc;
  final int poz;
}

final class Porazka<T> extends Wynik<T> {
  const Porazka(this.poz, this.oczekiwano);
  final int poz;
  final String oczekiwano;
}

class P<T> {
  P(this.f);
  final Wynik<T> Function(String s, int poz) f;

  Wynik<T> call(String s, int poz) => f(s, poz);
```

**`then` zwraca rekord.** `liczba.then(lit('+'))` ma typ `P<(double, String)>` — w pełni typowany, bez `dynamic` i rzutowań. Długie sekwencje dają zagnieżdżone rekordy `((a, b), c)`, dlatego są `skip` i `right`, które odrzucają nieistotną stronę (np. nawiasy i przecinki):

```dart nocheck
  /// Sekwencja: najpierw ten, potem [b]; wynik to rekord obu wartości.
  P<(T, U)> then<U>(P<U> b) => P((s, poz) {
    switch (f(s, poz)) {
      case Sukces(wartosc: final a, poz: final p1):
        return switch (b(s, p1)) {
          Sukces(wartosc: final w, poz: final p2) => Sukces((a, w), p2),
          Porazka(:final poz, :final oczekiwano) => Porazka(poz, oczekiwano),
        };
      case Porazka(:final poz, :final oczekiwano):
        return Porazka(poz, oczekiwano);
    }
  });

  /// Sekwencja, która zostawia wartość lewej strony.
  P<T> skip<U>(P<U> b) => then(b).map((r) => r.$1);

  /// Sekwencja, która zostawia wartość prawej strony.
  P<U> right<U>(P<U> b) => then(b).map((r) => r.$2);
```

**`or` to wybór uporządkowany.** Gdy pierwsza alternatywa zawiedzie, druga startuje od **tej samej** pozycji — to jest nawracanie (*backtracking*) i nie wymaga żadnego kodu, bo pozycja jest wartością, a nie stanem obiektu:

```dart nocheck
  P<T> or(P<T> b) => P(
    (s, poz) => switch (f(s, poz)) {
      final Sukces<T> ok => ok,
      Porazka() => b(s, poz),
    },
  );
```

**`many` sprawdza postęp** (`when p > poz`). Parser, który może odnieść sukces, nic nie zjadając (np. `x.opt()`), w pętli `many` kręciłby się bez końca:

```dart nocheck
  P<List<T>> many() => P((s, poz) {
    final wynik = <T>[];
    while (true) {
      switch (f(s, poz)) {
        case Sukces(:final wartosc, poz: final p) when p > poz:
          wynik.add(wartosc);
          poz = p;
        default:
          return Sukces(wynik, poz);
      }
    }
  });
```

**`ciag` zamiast `znak(...).many()`.** Lista jednoznakowych napisów sklejana potem w jeden kosztuje jedną alokację i jedno wywołanie domknięcia na znak. Prymityw „ciąg znaków spełniających predykat” zwraca od razu `substring`:

```dart nocheck
P<String> ciag(bool Function(int c) pred, String opis, {int min = 1}) =>
    P((s, poz) {
      var i = poz;
      while (i < s.length && pred(s.codeUnitAt(i))) {
        i++;
      }
      if (i - poz >= min) return Sukces(s.substring(poz, i), i);
      _najdalsza.zapisz(i, opis);
      return Porazka(i, opis);
    });
```

**Najdalsza porażka** (`_najdalsza`) to globalny (na czas jednego `parse`) rejestr: każdy prymityw, który zawodzi, zgłasza pozycję i opis — jak `_najdalsza.zapisz` w `ciag` wyżej. Rejestr trzyma tylko porażki z największej pozycji; bliższe są czyszczone. Na koniec `parse` buduje komunikat z porażki, która dotarła **najdalej** — to heurystyka: zwykle wskazuje miejsce błędu, ale nie ma na to gwarancji. Rejestr i metoda `P.parse`, która go zeruje i czyta:

```dart nocheck
class _Najdalsza {
  int poz = -1;
  final oczekiwano = <String>{};

  void zapisz(int p, String co) {
    if (p > poz) {
      poz = p;
      oczekiwano.clear();
    }
    if (p == poz) oczekiwano.add(co);
  }
}

  T parse(String s) {
    _najdalsza = _Najdalsza();
    final calosc = _biale.right(this).skip(koniec);
    switch (calosc(s, 0)) {
      case Sukces(:final wartosc):
        return wartosc;
      case Porazka():
        final n = _najdalsza;
        throw FormatException(
          'oczekiwano: ${(n.oczekiwano.toList()..sort()).join(' albo ')}',
          s,
          n.poz,
        );
    }
  }
```

<details><summary>Pełny plik: <code>lib/kombinatory.dart</code> (185 linii)</summary>

```dart
// plik: lib/kombinatory.dart
/// Minimalna biblioteka kombinatorów parserów (moduł 2.1).
library;

/// Wynik próby: sukces z wartością i nową pozycją albo porażka.
sealed class Wynik<T> {
  const Wynik();
}

final class Sukces<T> extends Wynik<T> {
  const Sukces(this.wartosc, this.poz);
  final T wartosc;
  final int poz;
}

final class Porazka<T> extends Wynik<T> {
  const Porazka(this.poz, this.oczekiwano);
  final int poz;
  final String oczekiwano;
}

/// Najdalsza porażka w bieżącym parsowaniu — źródło komunikatu o błędzie.
class _Najdalsza {
  int poz = -1;
  final oczekiwano = <String>{};

  void zapisz(int p, String co) {
    if (p > poz) {
      poz = p;
      oczekiwano.clear();
    }
    if (p == poz) oczekiwano.add(co);
  }
}

var _najdalsza = _Najdalsza();

/// Parser to funkcja (wejście, pozycja) → wynik, opakowana w klasę dla metod.
class P<T> {
  P(this.f);
  final Wynik<T> Function(String s, int poz) f;

  Wynik<T> call(String s, int poz) => f(s, poz);

  /// Przekształć wartość.
  P<R> map<R>(R Function(T) g) => P(
    (s, poz) => switch (f(s, poz)) {
      Sukces(:final wartosc, poz: final p) => Sukces(g(wartosc), p),
      Porazka(:final poz, :final oczekiwano) => Porazka(poz, oczekiwano),
    },
  );

  /// Sekwencja: najpierw ten, potem [b]; wynik to rekord obu wartości.
  P<(T, U)> then<U>(P<U> b) => P((s, poz) {
    switch (f(s, poz)) {
      case Sukces(wartosc: final a, poz: final p1):
        return switch (b(s, p1)) {
          Sukces(wartosc: final w, poz: final p2) => Sukces((a, w), p2),
          Porazka(:final poz, :final oczekiwano) => Porazka(poz, oczekiwano),
        };
      case Porazka(:final poz, :final oczekiwano):
        return Porazka(poz, oczekiwano);
    }
  });

  /// Sekwencja, która zostawia wartość lewej strony.
  P<T> skip<U>(P<U> b) => then(b).map((r) => r.$1);

  /// Sekwencja, która zostawia wartość prawej strony.
  P<U> right<U>(P<U> b) => then(b).map((r) => r.$2);

  /// Wybór uporządkowany (PEG): spróbuj tego, a jeśli zawiedzie — [b]
  /// od TEJ SAMEJ pozycji (nawracanie).
  P<T> or(P<T> b) => P(
    (s, poz) => switch (f(s, poz)) {
      final Sukces<T> ok => ok,
      Porazka() => b(s, poz),
    },
  );

  /// Zero lub więcej powtórzeń. Zatrzymuje się, gdy parser nie robi postępu.
  P<List<T>> many() => P((s, poz) {
    final wynik = <T>[];
    while (true) {
      switch (f(s, poz)) {
        case Sukces(:final wartosc, poz: final p) when p > poz:
          wynik.add(wartosc);
          poz = p;
        default:
          return Sukces(wynik, poz);
      }
    }
  });

  P<List<T>> many1() => then(many()).map((r) => [r.$1, ...r.$2]);

  P<T?> opt() => P(
    (s, poz) => switch (f(s, poz)) {
      Sukces(:final wartosc, poz: final p) => Sukces<T?>(wartosc, p),
      Porazka() => Sukces<T?>(null, poz),
    },
  );

  /// Elementy oddzielone separatorem (co najmniej jeden).
  P<List<T>> sepBy1<S>(P<S> sep) =>
      then(sep.right(this).many()).map((r) => [r.$1, ...r.$2]);

  /// Pomiń białe znaki po elemencie (konwencja „token zjada spacje za sobą”).
  P<T> get tok => skip(_biale);

  /// Lewostronnie łączny łańcuch: x (op x)*.
  P<T> chainl1(P<T Function(T, T)> op) => then(op.then(this).many()).map((r) {
    var acc = r.$1;
    for (final (f, x) in r.$2) {
      acc = f(acc, x);
    }
    return acc;
  });

  /// Parsuje całe wejście; błąd opisuje najdalszą porażkę.
  T parse(String s) {
    _najdalsza = _Najdalsza();
    final calosc = _biale.right(this).skip(koniec);
    switch (calosc(s, 0)) {
      case Sukces(:final wartosc):
        return wartosc;
      case Porazka():
        final n = _najdalsza;
        throw FormatException(
          'oczekiwano: ${(n.oczekiwano.toList()..sort()).join(' albo ')}',
          s,
          n.poz,
        );
    }
  }
}

/// Jeden znak spełniający predykat.
P<String> znak(bool Function(int c) pred, String opis) => P((s, poz) {
  if (poz < s.length && pred(s.codeUnitAt(poz))) {
    return Sukces(s[poz], poz + 1);
  }
  _najdalsza.zapisz(poz, opis);
  return Porazka(poz, opis);
});

/// Dokładny napis.
P<String> lit(String tekst) => P((s, poz) {
  if (s.startsWith(tekst, poz)) return Sukces(tekst, poz + tekst.length);
  _najdalsza.zapisz(poz, '"$tekst"');
  return Porazka(poz, '"$tekst"');
});

/// Ciąg znaków spełniających predykat (co najmniej [min]) jako jeden napis —
/// bez listy jednoznakowych napisów.
P<String> ciag(bool Function(int c) pred, String opis, {int min = 1}) =>
    P((s, poz) {
      var i = poz;
      while (i < s.length && pred(s.codeUnitAt(i))) {
        i++;
      }
      if (i - poz >= min) return Sukces(s.substring(poz, i), i);
      _najdalsza.zapisz(i, opis);
      return Porazka(i, opis);
    });

/// Odroczona konstrukcja — do gramatyk rekurencyjnych.
P<T> leniwy<T>(P<T> Function() budowa) {
  P<T>? p;
  return P((s, poz) => (p ??= budowa())(s, poz));
}

final _biale = ciag(
  (c) => c == 0x20 || c == 0x0A || c == 0x09 || c == 0x0D,
  'biały znak',
  min: 0,
);

final koniec = P<void>((s, poz) {
  if (poz == s.length) return Sukces(null, poz);
  _najdalsza.zapisz(poz, 'koniec wejścia');
  return Porazka(poz, 'koniec wejścia');
});

bool cyfra(int c) => c >= 0x30 && c <= 0x39;
```

</details>

Zapisz jako `lib/kombinatory.dart`.

> **Pułapka:** zmienna globalna `_najdalsza` sprawia, że parsery nie są wielobieżne (*reentrant*): `parse` wywołane w trakcie innego `parse` (np. z funkcji przekazanej do `map`, która parsuje fragment osobną gramatyką) wyzeruje rejestr zewnętrznego parsowania i zepsuje jego komunikat. Dwa wywołania po kolei są bezpieczne, bo parsowanie jest synchroniczne. W bibliotece do wielu zastosowań taki stan przekazuje się w obiekcie kontekstu.

> **Pułapka:** każdy poziom zagnieżdżenia wejścia to kilka wywołań na stosie (reguła, `then`, `map`, `leniwy`), więc stos kończy się szybciej niż w ręcznym parserze. Gramatyka `"(" x ")" | "x"` na tych kombinatorach zgłosiła `StackOverflowError` już przy 1000 nawiasów. Dla danych od użytkownika ogranicz głębokość, np. licząc nawiasy przed parsowaniem.

---

## 2. Kalkulator na kombinatorach

Gramatyka kalkulatora z modułu [1.2](../01-reczne-parsery/02-parser-rekurencyjny.md), przepisana na kombinatory. Reguły rekurencyjne wymagają `late final` i `leniwy`: `nawias` potrzebuje `suma`, która jeszcze nie istnieje w chwili budowania `nawias`.

```dart
import 'dart:math' as math;

import 'package:parsowanie/kombinatory.dart';

typedef Op = double Function(double, double);

P<double> kalkulator() {
  final liczba = ciag(cyfra, 'cyfra')
      .then(lit('.').right(ciag(cyfra, 'cyfra')).opt())
      .map((r) => double.parse(r.$2 == null ? r.$1 : '${r.$1}.${r.$2}'))
      .tok;

  late final P<double> suma; // definiowana niżej — stąd `leniwy`
  final nawias = lit('(').tok.right(leniwy(() => suma)).skip(lit(')').tok);
  final atom = liczba.or(nawias);

  late final P<double> potega; // prawostronnie łączna: rekursja w prawo
  potega = atom
      .then(lit('^').tok.right(leniwy(() => potega)).opt())
      .map(
        (r) => switch (r) {
          (final a, final b?) => math.pow(a, b).toDouble(),
          (final a, null) => a,
        },
      );

  final P<Op> mnozenie = lit('*').tok.map(
    (_) =>
        (a, b) => a * b,
  );
  final P<Op> dzielenie = lit('/').tok.map(
    (_) =>
        (a, b) => a / b,
  );
  final P<Op> dodawanie = lit('+').tok.map(
    (_) =>
        (a, b) => a + b,
  );
  final P<Op> odejmowanie = lit('-').tok.map(
    (_) =>
        (a, b) => a - b,
  );

  final iloczyn = potega.chainl1(mnozenie.or(dzielenie));
  suma = iloczyn.chainl1(dodawanie.or(odejmowanie));
  return suma;
}

void main() {
  final k = kalkulator();
  for (final s in [
    '1 + 2 * 3',
    '(1 + 2) * 3',
    '2 ^ 3 ^ 2',
    '10 - 4 - 3',
    ' 1.5 * (2 + 2) / 3 ',
  ]) {
    print('${s.padRight(22)} = ${k.parse(s)}');
  }
  for (final s in ['1 + * 2', '(1 + 2', '1 + 2)', '3.']) {
    try {
      k.parse(s);
    } on FormatException catch (e) {
      print('${s.padRight(22)} ✗ ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// 1 + 2 * 3              = 7.0
// (1 + 2) * 3            = 9.0
// 2 ^ 3 ^ 2              = 512.0
// 10 - 4 - 3             = 3.0
//  1.5 * (2 + 2) / 3     = 2.0
// 1 + * 2                ✗ oczekiwano: "(" albo cyfra (offset 4)
// (1 + 2                 ✗ oczekiwano: ")" albo "*" albo "+" albo "-" albo "." albo "/" albo "^" (offset 6)
// 1 + 2)                 ✗ oczekiwano: "*" albo "+" albo "-" albo "." albo "/" albo "^" albo koniec wejścia (offset 5)
// 3.                     ✗ oczekiwano: cyfra (offset 2)
```

Kilka obserwacji:

- `chainl1` to cała obsługa łączności lewostronnej, a operator jest parserem zwracającym **funkcję** `(a, b) => a * b`. Wartością parsera może być cokolwiek — także domknięcie.
- Opcjonalny wykładnik daje rekord z `double?`; rozbieramy go wzorcem `(final a, final b?)` — promocja typów nie działa na polach rekordu, a wzorzec null-check działa.
- Komunikaty błędów są użyteczne mimo małej ilości kodu: najdalsza porażka zebrała **wszystkie** alternatywy sprawdzone na tej pozycji. Widać też koszt: w `(1 + 2` lista zawiera `"."`, bo po cyfrze mogła stać część ułamkowa — prawda, ale mało pomocna. Ręczny parser z modułu [1.4](../01-reczne-parsery/04-bledy.md) grupuje takie rzeczy świadomie.

---

## 3. Nawracanie i jego koszt

Wybór uporządkowany z nawracaniem jest wygodny: piszesz alternatywy, a biblioteka próbuje je po kolei. Problem pojawia się, gdy alternatywy mają **wspólny, rekurencyjny prefiks**: każda porażka drugiej części powoduje ponowne sparsowanie całego prefiksu. Przy zagnieżdżeniu koszt rośnie wykładniczo:

```dart
import 'package:parsowanie/kombinatory.dart';

var wywolania = 0;

/// Licznik wywołań dowolnego parsera.
P<T> liczone<T>(P<T> p) => P((s, poz) {
      wywolania++;
      return p(s, poz);
    });

void main() {
  // zle = "(" zle ")" "!" | "(" zle ")" | "x"   — wspólny prefiks w dwóch alternatywach
  late final P<String> zle;
  final wnetrze = lit('(').right(leniwy(() => zle)).skip(lit(')'));
  zle = liczone(wnetrze.skip(lit('!')).or(wnetrze).or(lit('x')));

  // dobre = "(" dobre ")" [ "!" ] | "x"   — prefiks wyciągnięty przed nawias
  late final P<String> dobre;
  dobre = liczone(lit('(')
      .right(leniwy(() => dobre))
      .skip(lit(')'))
      .skip(lit('!').opt())
      .or(lit('x')));

  for (final n in [5, 10, 15, 20]) {
    final wejscie = '${'(' * n}x${')' * n}';
    wywolania = 0;
    zle.parse(wejscie);
    final ileZle = wywolania;
    wywolania = 0;
    dobre.parse(wejscie);
    print('n=$n: wywołania z nawracaniem: $ileZle, po faktoryzacji: $wywolania');
  }
}
// Oczekiwane wyjście:
// n=5: wywołania z nawracaniem: 63, po faktoryzacji: 6
// n=10: wywołania z nawracaniem: 2047, po faktoryzacji: 11
// n=15: wywołania z nawracaniem: 65535, po faktoryzacji: 16
// n=20: wywołania z nawracaniem: 2097151, po faktoryzacji: 21
```

Każdy poziom zagnieżdżenia podwaja pracę: `2^(n+1) - 1` wywołań. Dwadzieścia nawiasów to dwa miliony wywołań; trzydzieści — dwa miliardy. Jeśli parser działa na serwerze, kilkudziesięcioznakowe zapytanie może więc zająć procesor na długo. Są dwa rozwiązania:

1. **Faktoryzacja lewostronna** (*left factoring*): wyciągnij wspólny prefiks przed alternatywę (`"(" x ")" [ "!" ]`). Zacznij od tego: zmienia się tylko gramatyka, bez dodatkowej pamięci.
2. **Memoizacja** (parser *packrat*): zapamiętuj wynik `(parser, pozycja)` w tablicy; drugie wywołanie na tej samej pozycji kosztuje O(1). Gwarantuje czas liniowy kosztem pamięci proporcjonalnej do (liczba reguł × długość wejścia). W `petitparser` 7.3.0 nie ma gotowego kombinatora memoizacji (sprawdzone w źródłach pakietu), ale ma narzędzie `backtrack()`, które wskazuje miejsca ponownego parsowania (moduł [2.2](02-petitparser.md)). Zwykle da się je usunąć samą faktoryzacją.

> **Pułapka:** PEG nie zgłasza niejednoznaczności, tylko wybiera pierwszą pasującą alternatywę. `lit('<').or(lit('<='))` na wejściu `<=` dopasuje `<` i zostawi `=`, a błąd pojawi się później, w zupełnie innym miejscu. Dłuższe alternatywy stawiaj przed krótszymi (ćwiczenie 1).

---

## 4. Cena abstrakcji

Kalkulator na kombinatorach (bez potęgowania i dzielenia) porównujemy z tym samym językiem napisanym ręcznie w stylu z sekcji 1. Wersja ręczna jest tu uproszczona: nie sprawdza poprawności wejścia ani nie buduje komunikatów, więc pełny parser byłby trochę wolniejszy. Wejście: 200 000 działań, ok. 2,6 mln znaków.

```dart
import 'dart:math' as math;

import 'package:parsowanie/kombinatory.dart';

typedef Op = double Function(double, double);

P<double> kalkulator() {
  final liczba = ciag(cyfra, 'cyfra')
      .then(lit('.').right(ciag(cyfra, 'cyfra')).opt())
      .map((r) => double.parse(r.$2 == null ? r.$1 : '${r.$1}.${r.$2}'))
      .tok;
  late final P<double> suma;
  final atom = liczba.or(lit('(').tok.right(leniwy(() => suma)).skip(lit(')').tok));
  final P<Op> mnoz = lit('*').tok.map((_) => (a, b) => a * b);
  final P<Op> dod = lit('+').tok.map((_) => (a, b) => a + b);
  final P<Op> odej = lit('-').tok.map((_) => (a, b) => a - b);
  suma = atom.chainl1(mnoz).chainl1(dod.or(odej));
  return suma;
}

/// Ten sam język, ręcznie: rekurencyjnie zstępująco, po jednostkach kodu.
class Reczny {
  Reczny(this.s);
  final String s;
  var i = 0;

  void _biale() {
    while (i < s.length && s.codeUnitAt(i) == 0x20) {
      i++;
    }
  }

  double suma() {
    var w = iloczyn();
    while (i < s.length) {
      final c = s.codeUnitAt(i);
      if (c != 0x2B && c != 0x2D) break;
      i++;
      _biale();
      final p = iloczyn();
      w = c == 0x2B ? w + p : w - p;
    }
    return w;
  }

  double iloczyn() {
    var w = atom();
    while (i < s.length && s.codeUnitAt(i) == 0x2A) {
      i++;
      _biale();
      w *= atom();
    }
    return w;
  }

  double atom() {
    if (s.codeUnitAt(i) == 0x28) {
      i++;
      _biale();
      final w = suma();
      i++; // ')'
      _biale();
      return w;
    }
    final start = i;
    while (i < s.length && (cyfra(s.codeUnitAt(i)) || s.codeUnitAt(i) == 0x2E)) {
      i++;
    }
    final w = double.parse(s.substring(start, i));
    _biale();
    return w;
  }
}

void main() {
  final r = math.Random(1);
  final b = StringBuffer('0');
  for (var k = 0; k < 200000; k++) {
    b.write(' ${'+-*'[r.nextInt(3)]} (${r.nextInt(100)} + ${r.nextInt(10)}.5)');
  }
  final wejscie = b.toString();
  final k = kalkulator();
  var tK = 1 << 30, tR = 1 << 30;
  double? wK, wR;
  for (var proba = 0; proba < 5; proba++) {
    final z = Stopwatch()..start();
    wK = k.parse(wejscie);
    tK = math.min(tK, z.elapsedMilliseconds);
    z.reset();
    wR = Reczny(wejscie).suma();
    tR = math.min(tR, z.elapsedMilliseconds);
  }
  print('${(wejscie.length / 1e6).toStringAsFixed(1)} mln znaków, wyniki równe: ${wK == wR}');
  print('kombinatory: $tK ms, ręczny: $tR ms (${(tK / tR).toStringAsFixed(1)}×)');
}
// Przykładowe wyjście (zależy od maszyny):
// 2.6 mln znaków, wyniki równe: true
// kombinatory: 752 ms, ręczny: 20 ms (37.6×)
```

Kilkadziesiąt razy wolniej. Źródła kosztu w naszej implementacji: obiekt `Sukces` i rekord na każdy krok, wywołanie domknięcia na każdym poziomie, `substring` na każdy operator, lista w `many` i ponowne składanie wyniku w `chainl1`, rejestr najdalszej porażki aktualizowany przy każdej nieudanej alternatywie (a przy wyborze `+`/`-` co druga próba to porażka). `petitparser` jest szybszy niż nasz zestaw (pomiar w module [2.2](02-petitparser.md)), ale rząd wielkości różnicy względem ręcznego parsera zostaje.

Kiedy więc kombinatory? Gdy liczy się czas napisania i czytelność gramatyki, a dane są małe: pliki konfiguracyjne, polecenia w konsoli aplikacji, formuły w polach edytora, prototyp DSL-a przed napisaniem docelowego parsera. Dla formatów, przez które przechodzą megabajty (siatki, sceny z tysiącami obiektów), ręczny lekser i parser.

> **W aplikacji graficznej:** dobry podział pracy to kombinatory dla „małych języków” wpisywanych przez użytkownika (wyrażenia w polach właściwości, filtry w panelu sceny) i ręczny parser dla formatów plików. Te pierwsze parsujesz raz na wciśnięcie klawisza, więc różnica między 2 µs a 50 µs jest niezauważalna.

## Ściągawka

| Kombinator | Gramatyka | Wynik | Na co uważać |
|------------|-----------|-------|--------------|
| `a.then(b)` | `a b` | rekord `(A, B)` | zagnieżdżone rekordy przy długich sekwencjach |
| `a.or(b)` | `a / b` (PEG) | `A` | **pierwsza** pasująca alternatywa wygrywa, kolejność ma znaczenie |
| `a.many()` | `a*` | `List<A>` | bez sprawdzania postępu parser, który może nic nie zjeść, zapętli program |
| `a.opt()` | `a?` | `A?` | — |
| `a.map(f)` | akcja semantyczna | `R` | — |
| `a.chainl1(op)` | `a (op a)*`, łączność lewostronna | `A` | — |
| `leniwy(() => a)` | odwołanie rekurencyjne | `A` | bez niego: `late` bez inicjalizacji lub nieskończona rekursja przy budowie |

---

## Podsumowanie

1. Parser to funkcja `(wejście, pozycja) → Sukces | Porazka`; kombinatory składają takie funkcje w większe.
2. `then` z rekordami daje w pełni typowane wyniki; `skip`/`right` odrzucają nieistotne części sekwencji.
3. `or` to wybór uporządkowany (PEG) z nawracaniem: kolejność alternatyw ma znaczenie, niejednoznaczności nie są zgłaszane.
4. Wspólny rekurencyjny prefiks w alternatywach daje wykładniczy czas; lekarstwem jest faktoryzacja, ewentualnie memoizacja.
5. `many` musi wymagać postępu; rekursję w gramatyce buduj przez `leniwy`.
6. Najdalsza porażka to prosta heurystyka komunikatów: zwykle trafia, ale wymienia też mało pomocne alternatywy.
7. Abstrakcja kosztuje rząd wielkości wydajności względem ręcznego parsera — wybieraj kombinatory dla małych danych i szybkiego rozwoju.

---

## Ćwiczenia

### Ćwiczenie 1: Kolejność alternatyw (Przewidź wynik)

```dart
import 'package:parsowanie/kombinatory.dart';

void main() {
  final zly = lit('<').or(lit('<=')).or(lit('='));
  final dobry = lit('<=').or(lit('<')).or(lit('='));
  for (final s in ['<', '<=', '=']) {
    for (final (nazwa, p) in [('zły', zly), ('dobry', dobry)]) {
      try {
        print('$nazwa "$s": ${p.parse(s)}');
      } on FormatException catch (e) {
        print('$nazwa "$s": błąd — ${e.message} (offset ${e.offset})');
      }
    }
  }
}
// Oczekiwane wyjście:
// zły "<": <
// dobry "<": <
// zły "<=": błąd — oczekiwano: koniec wejścia (offset 1)
// dobry "<=": <=
// zły "=": =
// dobry "=": =
```

<details><summary>Odpowiedź</summary>

`zly` na `<=` dopasowuje `<` (pierwsza alternatywa się udała, więc `<=` nie jest w ogóle próbowane), a potem `parse` oczekuje końca wejścia i dostaje `=`. Najdalsza porażka jest na offsecie 1. Dla pozostałych wejść oba parsery działają identycznie — taki błąd łatwo przeoczyć w testach, które nie mają przypadku `<=`.

</details>

### Ćwiczenie 2: Pętla bez końca (Znajdź błąd)

Parser listy słów oddzielonych opcjonalnymi przecinkami po cichu akceptuje `x,,y` i zwraca pusty element. Co gorsza, gdyby `many` z sekcji 1 nie sprawdzało postępu, program zawiesiłby się na końcu **każdego** wejścia. Dlaczego i jak to naprawić bez polegania na bezpieczniku?

```dart
import 'package:parsowanie/kombinatory.dart';

bool litera(int c) => c >= 0x61 && c <= 0x7A;

void main() {
  final slowo = ciag(litera, 'litera', min: 0); // ← min: 0
  final przecinek = lit(',').opt();
  final lista = slowo.skip(przecinek).tok.many();
  for (final s in ['ala,ma kota', 'x,,y']) {
    try {
      print(lista.parse(s));
    } on FormatException catch (e) {
      print('błąd: ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// [ala, ma, kota]
// [x, , y]
```

<details><summary>Odpowiedź</summary>

`slowo` z `min: 0` i opcjonalny przecinek tworzą element, który może odnieść sukces **bez zjedzenia czegokolwiek**. Na końcu wejścia element pasuje „pusto” — w `many` bez kontroli postępu to nieskończona pętla, z naszą kontrolą pętla się kończy. W środku `x,,y` pusty element zjada drugi przecinek, więc jest postęp i pusty napis trafia do wyniku. Reguła: **element powtórzenia musi zawsze coś zjadać**. Tu: słowo co najmniej jedną literą.

```dart
import 'package:parsowanie/kombinatory.dart';

bool litera(int c) => c >= 0x61 && c <= 0x7A;

void main() {
  final slowo = ciag(litera, 'litera'); // min: 1
  final przecinek = lit(',').opt();
  final lista = slowo.skip(przecinek).tok.many();
  for (final s in ['ala,ma kota', 'x,,y']) {
    try {
      print(lista.parse(s));
    } on FormatException catch (e) {
      print('błąd: ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// [ala, ma, kota]
// błąd: oczekiwano: koniec wejścia albo litera (offset 2)
```

Teraz `x,,y` jest poprawnie odrzucane: po `x,` oczekiwano litery (albo końca), a jest drugi przecinek.

</details>

### Ćwiczenie 3: Rozbieranie zagnieżdżonych rekordów (Przepisz idiomatycznie)

Parser punktu `(x, y)` ma poprawny wynik, ale `map` czyta pola pozycyjne `$1.$1.$2...`. Przepisz go z użyciem `right`/`skip` i destrukturyzacji rekordu w parametrze funkcji.

```dart
import 'package:parsowanie/kombinatory.dart';

void main() {
  final liczba = ciag(cyfra, 'cyfra').map(int.parse).tok;
  final punkt = lit('(')
      .tok
      .then(liczba)
      .then(lit(',').tok)
      .then(liczba)
      .then(lit(')').tok)
      .map((r) => (x: r.$1.$1.$1.$2, y: r.$1.$2));
  print(punkt.parse('( 3 , 14 )'));
}
// Oczekiwane wyjście:
// (x: 3, y: 14)
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/kombinatory.dart';

void main() {
  final liczba = ciag(cyfra, 'cyfra').map(int.parse).tok;
  final punkt = lit('(')
      .tok
      .right(liczba)
      .skip(lit(',').tok)
      .then(liczba)
      .skip(lit(')').tok)
      .map((r) => switch (r) { (final x, final y) => (x: x, y: y) });
  print(punkt.parse('( 3 , 14 )'));
}
// Oczekiwane wyjście:
// (x: 3, y: 14)
```

Interpunkcja nie trafia do wyniku, więc rekord ma tylko dwa pola: `x` i `y`. W `petitparser` ten sam efekt dają `skip(before:, after:)` i `map2`/`map3` (moduł [2.2](02-petitparser.md)).

</details>

### Ćwiczenie 4: Lista wektorów do `Float32List` (Zadanie)

Korzystając z `lib/kombinatory.dart`, napisz parser listy wektorów w formacie `[(x, y, z), (x, y, z), ...]` (liczby z opcjonalnym minusem i częścią ułamkową, białe znaki dowolne, lista może być pusta), który zwraca **`Float32List`** z kolejnymi składowymi — gotowy bufor wierzchołków.

| Wejście | Wynik |
|---------|-------|
| `[(1, 2, 3), (-0.5, 0, 1.25)]` | `[1.0, 2.0, 3.0, -0.5, 0.0, 1.25]` |
| `[]` | `[]` |
| `[(1, 2)]` | błąd: oczekiwano `","` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

import 'package:parsowanie/kombinatory.dart';

P<Float32List> listaWektorow() {
  final liczba = lit('-')
      .opt()
      .then(ciag(cyfra, 'cyfra'))
      .then(lit('.').right(ciag(cyfra, 'cyfra')).opt())
      .map((r) => switch (r) {
            ((final minus, final cal), final ulam) =>
              double.parse('${minus ?? ''}$cal${ulam == null ? '' : '.$ulam'}'),
          })
      .tok;
  final przecinek = lit(',').tok;
  final wektor = lit('(')
      .tok
      .right(liczba)
      .skip(przecinek)
      .then(liczba)
      .skip(przecinek)
      .then(liczba)
      .skip(lit(')').tok)
      .map((r) => switch (r) { ((final x, final y), final z) => [x, y, z] });
  return lit('[')
      .tok
      .right(wektor.sepBy1(przecinek).opt())
      .skip(lit(']').tok)
      .map((lista) => Float32List.fromList([...?lista?.expand((v) => v)]));
}

void main() {
  final p = listaWektorow();
  for (final s in ['[(1, 2, 3), (-0.5, 0, 1.25)]', '[ ]', '[(1, 2)]']) {
    try {
      print(p.parse(s));
    } on FormatException catch (e) {
      print('błąd: ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// [1.0, 2.0, 3.0, -0.5, 0.0, 1.25]
// []
// błąd: oczekiwano: "," albo "." (offset 6)
```

`Float32List.fromList` zaokrągla do pojedynczej precyzji — dla `1.25` czy `-0.5` bez straty, dla `0.1` już nie. Dla bufora wierzchołków to zamierzone: GPU i tak pracuje na `float32`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [1.5 Przetwarzanie AST](../01-reczne-parsery/05-przetwarzanie-ast.md) · **Następny moduł:** [2.2 `petitparser` w praktyce](02-petitparser.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
