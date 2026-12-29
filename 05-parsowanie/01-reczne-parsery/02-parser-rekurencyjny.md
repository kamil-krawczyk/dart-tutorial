---
id: "1.2"
title: "Parser rekurencyjny zstępujący"
difficulty: "advanced"
section: "01-reczne-parsery"
prerequisites:
  - "Lekser pisany ręcznie"
  - "Modyfikatory klas i klasy zapieczętowane"
---

# 1.2 Parser rekurencyjny zstępujący

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.1 Lekser pisany ręcznie](01-lekser.md), [Klasy zapieczętowane](../../01-jezyk/05-oop/05-class-modifiers.md), [Rekordy i wzorce](../../01-jezyk/07-records-patterns/01-records-patterns.md)
- **Cele nauki:**
  1. Zapisać gramatykę w EBNF i przełożyć ją regułę po regule na funkcje parsera.
  2. Zamodelować drzewo składni (AST) na klasach zapieczętowanych, z zakresami w źródle.
  3. Zakodować priorytety i łączność operatorów: pętla dla lewostronnej, rekursja dla prawostronnej.
  4. Rozstrzygać niejednoznaczności podglądem (*lookahead*) i wspólnym prefiksem; rozpoznawać i usuwać lewostronną rekursję.

---

Lekser daje płaską listę tokenów, a program potrzebuje struktury. W wyrażeniu `1 + 2 * 3` czytanie od lewej do prawej daje 9, choć poprawny wynik to 7, więc coś musi wiedzieć, że mnożenie wiąże mocniej. Do tego dochodzą nawiasy zagnieżdżone na dowolną głębokość, bloki z właściwościami i sytuacje, w których dwa różne zapisy zaczynają się tak samo. Kod pisany „od przypadku do przypadku”, z flagami w jednej wielkiej pętli, przestaje być czytelny przy trzecim z tych wymagań. Pomaga spisanie reguł języka w postaci gramatyki i przełożenie ich na kod w sposób mechaniczny. Zrobisz to tutaj dla języka opisu sceny i dostaniesz drzewo, na którym pracują następne moduły.

Parser rekurencyjny zstępujący (*recursive descent*) to zestaw wzajemnie rekurencyjnych funkcji — **jedna funkcja na regułę gramatyki**. Funkcja patrzy na bieżący token, decyduje, którą alternatywę wybrać, zjada tokeny i zwraca węzeł drzewa. Nie ma generatora ani wygenerowanego kodu: gramatykę widać w metodach, a debuger pokazuje stos wywołań, który odpowiada ścieżce w drzewie.

---

## 1. Gramatyka

Zanim napiszesz linijkę parsera, zapisz gramatykę. EBNF (*Extended Backus–Naur Form*) jest tu potrzebna w najprostszej postaci: `{ x }` to zero lub więcej powtórzeń, `[ x ]` — opcja, `|` — alternatywa, napisy w cudzysłowie to tokeny, WIELKIE LITERY to tokeny z wartością.

```text
scena       = { instrukcja } KONIEC ;
instrukcja  = "let" IDENT "=" wyrazenie ";"
            | rodzaj IDENT "{" { IDENT ":" wyrazenie ";" } "}" ;
rodzaj      = "material" | "sphere" | "box" | "plane" ;

wyrazenie   = suma ;
suma        = iloczyn { ( "+" | "-" ) iloczyn } ;
iloczyn     = unarny { ( "*" | "/" ) unarny } ;
unarny      = "-" unarny | potega ;
potega      = postfiks [ "^" unarny ] ;
postfiks    = pierwotny { "." IDENT } ;
pierwotny   = LICZBA | NAPIS
            | IDENT [ "(" [ wyrazenie { "," wyrazenie } ] ")" ]
            | "(" wyrazenie { "," wyrazenie } ")" ;
```

Gramatyka wyrażeń jest „schodkowa”: każdy poziom priorytetu to osobna reguła, która odwołuje się do poziomu o wyższym priorytecie. Im głębiej w gramatyce, tym mocniej wiąże operator:

| Poziom | Operatory | Łączność | Przykład | Drzewo |
|--------|-----------|----------|----------|--------|
| suma | `+ -` | lewostronna | `1 - 2 - 3` | `(1 - 2) - 3` |
| iloczyn | `* /` | lewostronna | `8 / 4 / 2` | `(8 / 4) / 2` |
| unarny | `-` (prefiks) | — | `--x` | `-(-x)` |
| potega | `^` | prawostronna | `2 ^ 3 ^ 2` | `2 ^ (3 ^ 2)` |
| postfiks | `.x` | lewostronna | `a.b.c` | `(a.b).c` |

Dwie decyzje w tej gramatyce:

- **`-2 ^ 2` to `-(2 ^ 2) = -4`**, jak w matematyce i w Pythonie. Dlatego `unarny` stoi **nad** `potega`: minus obejmuje całe potęgowanie.
- **`2 ^ -1` jest poprawne**, bo wykładnik to `unarny`, a nie `postfiks`. To także daje prawostronną łączność: `potega` → `unarny` → `potega` → ...

---

## 2. Drzewo składni na klasach zapieczętowanych

AST to hierarchia klas zapieczętowanych (moduł [5.5, część 1](../../01-jezyk/05-oop/05-class-modifiers.md)): `sealed class Wyr` z wariantami `final class`. Dzięki `sealed` każdy `switch` po węźle jest sprawdzany pod kątem wyczerpywalności — dodanie nowego rodzaju węzła wskaże kompilator we wszystkich miejscach, które trzeba uzupełnić (wykorzystamy to w module [1.5](05-przetwarzanie-ast.md)).

Każdy węzeł pamięta zakres `[start, koniec)` w źródle — to podstawa dobrych komunikatów na późniejszych etapach (walidacja, ewaluacja), kiedy tokenów już nie ma. `toString()` wypisuje drzewo w notacji S-wyrażeń (`(+ 1 (* 2 3))`), co jest wygodne w testach: struktura jest jednoznaczna, a pozycje się nie liczą.

Plik ma dwie części: wyrażenia (`Wyr` i jego warianty, enum `OpBin`) oraz instrukcje (`Instr`, `Let`, `Obiekt`, `Wlasciwosc`, `Scena`). Najpierw kilka fragmentów z decyzjami projektowymi, potem pełny plik.

**Wspólna baza.** `sealed class Wyr` trzyma tylko zakres; każdy wariant dodaje swoje pola i `toString()`.

```dart nocheck
/// Wyrażenie. Każdy węzeł pamięta swój zakres w źródle: [start, koniec).
sealed class Wyr {
  const Wyr(this.start, this.koniec);
  final int start, koniec;
}
```

**Operator jako `enum`**, nie `String`. `switch` po `OpBin` jest wyczerpujący, a literówka `'+ '` nie jest możliwa. Jedna klasa `Binarny` obsługuje wszystkie pięć operatorów dwuargumentowych.

```dart nocheck
enum OpBin {
  plus('+'),
  minus('-'),
  razy('*'),
  przez('/'),
  potega('^');

  const OpBin(this.symbol);
  final String symbol;
}

final class Binarny extends Wyr {
  const Binarny(this.op, this.lewy, this.prawy, super.start, super.koniec);
  final OpBin op;
  final Wyr lewy, prawy;
  @override
  String toString() => '(${op.symbol} $lewy $prawy)';
}
```

**Negacja to osobny węzeł**, a nie `Binarny(minus, 0, x)`. `0 - x` i `-x` różnią się dla `x = 0.0` (wynik `0.0` vs `-0.0`), a znak zera zmienia wynik niektórych działań: `atan2` zwraca `π` albo `-π`, a `1 / x` plus albo minus nieskończoność.

```dart nocheck
/// `-x`
final class Negacja extends Wyr {
  const Negacja(this.arg, super.start, super.koniec);
  final Wyr arg;
  @override
  String toString() => '(neg $arg)';
}
```

**Nawiasy nie mają węzła.** `(1 + 2)` to `Binarny`; drzewo już koduje grupowanie. `Wektor` powstaje dopiero przy co najmniej dwóch składowych. Jeśli potrzebujesz odtworzyć źródło co do znaku (formatter, refaktoryzacja), dodaj węzeł `Nawias` albo trzymaj tokeny — tu nie jest to potrzebne.

```dart nocheck
/// `(x, y, z)` — co najmniej dwie składowe.
final class Wektor extends Wyr {
  const Wektor(this.skladowe, super.start, super.koniec);
  final List<Wyr> skladowe;
  @override
  String toString() => '(vec ${skladowe.join(' ')})';
}
```

**Listy w węzłach (`List<Wyr>`) nie są niemodyfikowalne.** Parser tworzy je raz i nikt ich nie zmienia; kopiowanie do `List.unmodifiable` kosztowałoby alokację na każdy węzeł. W bibliotece publicznej warto to rozważyć.

```dart nocheck
/// `f(a, b)`
final class Wywolanie extends Wyr {
  const Wywolanie(this.funkcja, this.argumenty, super.start, super.koniec);
  final String funkcja;
  final List<Wyr> argumenty;
  @override
  String toString() => '(call $funkcja${argumenty.map((a) => ' $a').join()})';
}
```

<details><summary>Pełny plik: <code>lib/scena/ast.dart</code> (136 linii)</summary>

```dart
// plik: lib/scena/ast.dart

/// Wyrażenie. Każdy węzeł pamięta swój zakres w źródle: [start, koniec).
sealed class Wyr {
  const Wyr(this.start, this.koniec);
  final int start, koniec;
}

final class Liczba extends Wyr {
  const Liczba(this.wartosc, super.start, super.koniec);
  final double wartosc;
  @override
  String toString() => _liczba(wartosc);
}

final class Napis extends Wyr {
  const Napis(this.wartosc, super.start, super.koniec);
  final String wartosc;
  @override
  String toString() => '"$wartosc"';
}

final class Nazwa extends Wyr {
  const Nazwa(this.nazwa, super.start, super.koniec);
  final String nazwa;
  @override
  String toString() => nazwa;
}

/// `(x, y, z)` — co najmniej dwie składowe.
final class Wektor extends Wyr {
  const Wektor(this.skladowe, super.start, super.koniec);
  final List<Wyr> skladowe;
  @override
  String toString() => '(vec ${skladowe.join(' ')})';
}

/// `-x`
final class Negacja extends Wyr {
  const Negacja(this.arg, super.start, super.koniec);
  final Wyr arg;
  @override
  String toString() => '(neg $arg)';
}

enum OpBin {
  plus('+'),
  minus('-'),
  razy('*'),
  przez('/'),
  potega('^');

  const OpBin(this.symbol);
  final String symbol;
}

final class Binarny extends Wyr {
  const Binarny(this.op, this.lewy, this.prawy, super.start, super.koniec);
  final OpBin op;
  final Wyr lewy, prawy;
  @override
  String toString() => '(${op.symbol} $lewy $prawy)';
}

/// `f(a, b)`
final class Wywolanie extends Wyr {
  const Wywolanie(this.funkcja, this.argumenty, super.start, super.koniec);
  final String funkcja;
  final List<Wyr> argumenty;
  @override
  String toString() => '(call $funkcja${argumenty.map((a) => ' $a').join()})';
}

/// `v.x`
final class Skladowa extends Wyr {
  const Skladowa(this.obiekt, this.nazwa, super.start, super.koniec);
  final Wyr obiekt;
  final String nazwa;
  @override
  String toString() => '(. $obiekt $nazwa)';
}

String _liczba(double x) =>
    x == x.truncateToDouble() && x.abs() < 1e15 ? x.toInt().toString() : '$x';

// ---------------------------------------------------------------- instrukcje

sealed class Instr {
  const Instr(this.start, this.koniec);
  final int start, koniec;
}

/// `let nazwa = wyrażenie;`
final class Let extends Instr {
  const Let(this.nazwa, this.wartosc, super.start, super.koniec);
  final String nazwa;
  final Wyr wartosc;
  @override
  String toString() => '(let $nazwa $wartosc)';
}

enum RodzajObiektu { material, sphere, box, plane }

/// `nazwa: wyrażenie;` wewnątrz bloku obiektu.
final class Wlasciwosc {
  const Wlasciwosc(this.nazwa, this.wartosc, this.start);
  final String nazwa;
  final Wyr wartosc;
  final int start; // początek nazwy — do komunikatów
  @override
  String toString() => '($nazwa $wartosc)';
}

/// `sphere kula { ... }` i pozostałe rodzaje obiektów.
final class Obiekt extends Instr {
  const Obiekt(
    this.rodzaj,
    this.nazwa,
    this.wlasciwosci,
    super.start,
    super.koniec,
  );
  final RodzajObiektu rodzaj;
  final String nazwa;
  final List<Wlasciwosc> wlasciwosci;
  @override
  String toString() =>
      '(${rodzaj.name} $nazwa${wlasciwosci.map((w) => ' $w').join()})';
}

final class Scena {
  const Scena(this.instrukcje);
  final List<Instr> instrukcje;
  @override
  String toString() => instrukcje.join('\n');
}
```

</details>

Zapisz jako `lib/scena/ast.dart`.

---

## 3. Parser

Parser trzyma listę tokenów z leksera i indeks bieżącego tokenu. Reszta klasy korzysta tylko z tych metod kursora:

| Metoda | Działanie |
|--------|-----------|
| `biezacy`, `podglad(n)` | bieżący token / token o `n` dalej (za końcem zawsze `koniec`) |
| `czy(r)` | czy bieżący token jest rodzaju `r` |
| `przesun()` | zwróć bieżący i przejdź dalej (nigdy za `koniec`) |
| `dopasuj(r)` | jeśli bieżący jest `r` — zjedz go i zwróć `true` |
| `oczekuj(r)` | jak `dopasuj`, ale brak tokenu to błąd „oczekiwano: …; jest: …” |

Reszta to reguły gramatyki przepisane jedna w jedną. Porównaj komentarze nad metodami z gramatyką z sekcji 1. Plik ma trzy części: kursor, instrukcje i wyrażenia, a na końcu dwie funkcje-skróty. Wyrażenia tworzą „schody” z sekcji 1 — każda metoda woła metodę poziomu o wyższym priorytecie:

```mermaid
flowchart LR
    W["wyrazenie()"] --> S["suma()<br/>+ -"]
    S --> I["iloczyn()<br/>* /"]
    I --> U["unarny()<br/>- prefiksowy"]
    U --> P["potega()<br/>^"]
    P --> F["postfiks()<br/>.x"]
    F --> R["pierwotny()<br/>liczba, napis, nazwa,<br/>wywołanie, nawias, wektor"]
    P -. "wykładnik" .-> U
    U -. "-x" .-> U
    R -. "argumenty, nawiasy,<br/>wektory" .-> W
```

Poniżej fragmenty, które wymagają objaśnienia, a pełny plik pod nimi.

**Kursor.** `przesun()` nigdy nie wychodzi za token `koniec`, więc parser może bezpiecznie pytać o bieżący token nawet po końcu wejścia. `oczekuj` buduje komunikat „oczekiwano: …; jest: …” z pola `opis` rodzaju tokenu. Metody parsera są publiczne (bez `_`), bo w modułach 1.3 i 1.4 będziemy je nadpisywać w podklasach z innych plików — a prywatność w Darcie jest na poziomie biblioteki (pliku).

```dart nocheck
  Token przesun() {
    final t = biezacy;
    if (t.rodzaj != Rodzaj.koniec) indeks++;
    return t;
  }

  bool dopasuj(Rodzaj r) {
    if (!czy(r)) return false;
    indeks++;
    return true;
  }

  Token oczekuj(Rodzaj r) => czy(r)
      ? przesun()
      : blad('oczekiwano: ${r.opis}; jest: ${opisz(biezacy)}');
```

**Słowa kluczowe kontekstowe.** Gdyby parser wymagał w miejscu nazwy właściwości tokenu `identyfikator`, odrzuciłby `material: czerwony;`, bo `material` jest słowem kluczowym. Ten problem ma każdy język z zarezerwowanymi słowami. Rozwiązania są dwa: zabronić takich nazw (jak `class` w Javie) albo dopuścić **słowa kluczowe kontekstowe** — w miejscu, gdzie gramatyka oczekuje nazwy właściwości, słowo kluczowe nie może znaczyć nic innego, więc traktujemy je jak nazwę. Tak robi `nazwaWlasciwosci()`; tak samo Dart traktuje np. `show`, `hide` czy `on`.

```dart nocheck
  /// Nazwa właściwości: identyfikator albo słowo kluczowe użyte kontekstowo
  /// (`material: czerwony;` — tu `material` nie może znaczyć nic innego).
  Token nazwaWlasciwosci() {
    if (czy(Rodzaj.identyfikator) ||
        slowaKluczowe.containsValue(biezacy.rodzaj)) {
      return przesun();
    }
    blad('oczekiwano: nazwa właściwości; jest: ${opisz(biezacy)}');
  }
```

**Łączność lewostronna = pętla.** Powtórzenie `{ ... }` z gramatyki to pętla `while`. Każdy nowy węzeł `Binarny` staje się lewym argumentem następnego, a zakres węzła rozciąga się od początku lewego do końca prawego argumentu. `iloczyn()` wygląda tak samo, tylko z `*` i `/`.

```dart nocheck
  /// suma = iloczyn { ("+" | "-") iloczyn }
  Wyr suma() {
    var lewy = iloczyn();
    while (true) {
      final op = switch (biezacy.rodzaj) {
        Rodzaj.plus => OpBin.plus,
        Rodzaj.minus => OpBin.minus,
        _ => null,
      };
      if (op == null) return lewy;
      przesun();
      final prawy = iloczyn();
      lewy = Binarny(op, lewy, prawy, lewy.start, prawy.koniec);
    }
  }
```

**Łączność prawostronna = rekursja w prawo.** `unarny` woła sam siebie po zjedzeniu minusa, a `potega` parsuje wykładnik przez `unarny`. Dlatego `2 ^ -1` jest poprawne, a `2^3^2` to `2^(3^2)`.

```dart nocheck
  /// unarny = "-" unarny | potega
  Wyr unarny() {
    if (czy(Rodzaj.minus)) {
      final start = przesun().start;
      final arg = unarny();
      return Negacja(arg, start, arg.koniec);
    }
    return potega();
  }

  /// potega = postfiks [ "^" unarny ]   — prawostronnie łączna
  Wyr potega() {
    final podstawa = postfiks();
    if (!dopasuj(Rodzaj.daszek)) return podstawa;
    final wykladnik = unarny(); // rekurencja w prawo: 2^3^2 = 2^(3^2)
```

**Nawias czy wektor?** Obie alternatywy zaczynają się od `(`, więc parser najpierw zbiera listę wyrażeń, a decyduje dopiero po `)`: jeden element to zwykły nawias (bez własnego węzła), więcej — `Wektor`. Szerzej o tym w sekcji 4.

```dart nocheck
      case Rodzaj.lNawias:
        przesun();
        final elementy = listaWyrazen();
        oczekuj(Rodzaj.pNawias);
        // Wspólny prefiks: dopiero po pierwszym wyrażeniu wiemy, czy to wektor.
        return elementy.length == 1
            ? elementy.single
            : Wektor(elementy, t.start, poprzedni.koniec);
```

**Skrót dla testów.** `parsujWyrazenie` wymaga, żeby wyrażenie zajęło całe źródło: po nim musi stać token `koniec`, inaczej `1 2` przeszłoby jako `1`.

```dart nocheck
/// Skrót: jedno wyrażenie, które musi zająć całe źródło.
Wyr parsujWyrazenie(String zrodlo) {
  final p = ParserSceny(zrodlo);
  final w = p.wyrazenie();
  p.oczekuj(Rodzaj.koniec);
  return w;
}
```

<details><summary>Pełny plik: <code>lib/scena/parser.dart</code> (246 linii)</summary>

```dart
// plik: lib/scena/parser.dart
import 'ast.dart';
import 'lekser.dart';
import 'zrodlo.dart';

/// Parser rekurencyjny zstępujący języka sceny.
///
/// Metody kursora (`biezacy`, `przesun`, `oczekuj`...) są publiczne, żeby
/// podklasy z innych plików (moduły 1.3 i 1.4) mogły z nich korzystać.
class ParserSceny {
  ParserSceny(this.zrodlo, [List<Token>? tokeny])
    : tokeny = tokeny ?? Lekser(zrodlo).wszystkie();

  final String zrodlo;
  final List<Token> tokeny;
  int indeks = 0;

  // ------------------------------------------------------------- kursor

  Token get biezacy => tokeny[indeks];
  Token get poprzedni => tokeny[indeks - 1];

  /// Podgląd o [n] tokenów naprzód; za końcem zawsze token `koniec`.
  Token podglad(int n) =>
      tokeny[indeks + n < tokeny.length ? indeks + n : tokeny.length - 1];

  bool czy(Rodzaj r) => biezacy.rodzaj == r;

  Token przesun() {
    final t = biezacy;
    if (t.rodzaj != Rodzaj.koniec) indeks++;
    return t;
  }

  bool dopasuj(Rodzaj r) {
    if (!czy(r)) return false;
    indeks++;
    return true;
  }

  Token oczekuj(Rodzaj r) => czy(r)
      ? przesun()
      : blad('oczekiwano: ${r.opis}; jest: ${opisz(biezacy)}');

  String opisz(Token t) => switch (t.rodzaj) {
    Rodzaj.koniec => 'koniec pliku',
    Rodzaj.identyfikator ||
    Rodzaj.liczba ||
    Rodzaj.napis => '${t.rodzaj.opis} "${zrodlo.substring(t.start, t.koniec)}"',
    _ => t.rodzaj.opis,
  };

  Never blad(String komunikat, [Token? t]) {
    t ??= biezacy;
    throw BladSkladni(
      komunikat,
      zrodlo,
      t.start,
      koniec: t.koniec > t.start ? t.koniec : t.start + 1,
    );
  }

  // ---------------------------------------------------------- instrukcje

  /// scena = { instrukcja } EOF
  Scena scena() {
    final instrukcje = <Instr>[];
    while (!czy(Rodzaj.koniec)) {
      instrukcje.add(instrukcja());
    }
    return Scena(instrukcje);
  }

  /// instrukcja = "let" IDENT "=" wyrazenie ";" | rodzaj IDENT blok
  Instr instrukcja() {
    final start = biezacy.start;
    final rodzajObiektu = switch (biezacy.rodzaj) {
      Rodzaj.kwMaterial => RodzajObiektu.material,
      Rodzaj.kwSphere => RodzajObiektu.sphere,
      Rodzaj.kwBox => RodzajObiektu.box,
      Rodzaj.kwPlane => RodzajObiektu.plane,
      Rodzaj.kwLet => null,
      _ => blad(
        'oczekiwano: "let" albo deklaracja obiektu; jest: ${opisz(biezacy)}',
      ),
    };
    przesun();
    final nazwa = oczekuj(Rodzaj.identyfikator).wartosc as String;
    if (rodzajObiektu == null) {
      oczekuj(Rodzaj.rowna);
      final w = wyrazenie();
      oczekuj(Rodzaj.srednik);
      return Let(nazwa, w, start, poprzedni.koniec);
    }
    oczekuj(Rodzaj.lKlamra);
    final wlasciwosci = <Wlasciwosc>[];
    while (!dopasuj(Rodzaj.pKlamra)) {
      final t = nazwaWlasciwosci();
      oczekuj(Rodzaj.dwukropek);
      final w = wyrazenie();
      oczekuj(Rodzaj.srednik);
      wlasciwosci.add(
        Wlasciwosc(zrodlo.substring(t.start, t.koniec), w, t.start),
      );
    }
    return Obiekt(rodzajObiektu, nazwa, wlasciwosci, start, poprzedni.koniec);
  }

  /// Nazwa właściwości: identyfikator albo słowo kluczowe użyte kontekstowo
  /// (`material: czerwony;` — tu `material` nie może znaczyć nic innego).
  Token nazwaWlasciwosci() {
    if (czy(Rodzaj.identyfikator) ||
        slowaKluczowe.containsValue(biezacy.rodzaj)) {
      return przesun();
    }
    blad('oczekiwano: nazwa właściwości; jest: ${opisz(biezacy)}');
  }

  // ---------------------------------------------------------- wyrażenia

  /// wyrazenie = suma
  Wyr wyrazenie() => suma();

  /// suma = iloczyn { ("+" | "-") iloczyn }
  Wyr suma() {
    var lewy = iloczyn();
    while (true) {
      final op = switch (biezacy.rodzaj) {
        Rodzaj.plus => OpBin.plus,
        Rodzaj.minus => OpBin.minus,
        _ => null,
      };
      if (op == null) return lewy;
      przesun();
      final prawy = iloczyn();
      lewy = Binarny(op, lewy, prawy, lewy.start, prawy.koniec);
    }
  }

  /// iloczyn = unarny { ("*" | "/") unarny }
  Wyr iloczyn() {
    var lewy = unarny();
    while (true) {
      final op = switch (biezacy.rodzaj) {
        Rodzaj.gwiazdka => OpBin.razy,
        Rodzaj.ukosnik => OpBin.przez,
        _ => null,
      };
      if (op == null) return lewy;
      przesun();
      final prawy = unarny();
      lewy = Binarny(op, lewy, prawy, lewy.start, prawy.koniec);
    }
  }

  /// unarny = "-" unarny | potega
  Wyr unarny() {
    if (czy(Rodzaj.minus)) {
      final start = przesun().start;
      final arg = unarny();
      return Negacja(arg, start, arg.koniec);
    }
    return potega();
  }

  /// potega = postfiks [ "^" unarny ]   — prawostronnie łączna
  Wyr potega() {
    final podstawa = postfiks();
    if (!dopasuj(Rodzaj.daszek)) return podstawa;
    final wykladnik = unarny(); // rekurencja w prawo: 2^3^2 = 2^(3^2)
    return Binarny(
      OpBin.potega,
      podstawa,
      wykladnik,
      podstawa.start,
      wykladnik.koniec,
    );
  }

  /// postfiks = pierwotny { "." IDENT }
  Wyr postfiks() {
    var w = pierwotny();
    while (dopasuj(Rodzaj.kropka)) {
      final t = oczekuj(Rodzaj.identyfikator);
      w = Skladowa(w, t.wartosc as String, w.start, t.koniec);
    }
    return w;
  }

  /// pierwotny = LICZBA | NAPIS | IDENT [ "(" argumenty ")" ]
  ///           | "(" wyrazenie { "," wyrazenie } ")"
  Wyr pierwotny() {
    final t = biezacy;
    switch (t.rodzaj) {
      case Rodzaj.liczba:
        przesun();
        return Liczba(t.wartosc as double, t.start, t.koniec);
      case Rodzaj.napis:
        przesun();
        return Napis(t.wartosc as String, t.start, t.koniec);
      case Rodzaj.identyfikator:
        przesun();
        if (!dopasuj(Rodzaj.lNawias)) {
          return Nazwa(t.wartosc as String, t.start, t.koniec);
        }
        final argumenty = czy(Rodzaj.pNawias) ? <Wyr>[] : listaWyrazen();
        oczekuj(Rodzaj.pNawias);
        return Wywolanie(
          t.wartosc as String,
          argumenty,
          t.start,
          poprzedni.koniec,
        );
      case Rodzaj.lNawias:
        przesun();
        final elementy = listaWyrazen();
        oczekuj(Rodzaj.pNawias);
        // Wspólny prefiks: dopiero po pierwszym wyrażeniu wiemy, czy to wektor.
        return elementy.length == 1
            ? elementy.single
            : Wektor(elementy, t.start, poprzedni.koniec);
      default:
        blad('oczekiwano: wyrażenie; jest: ${opisz(t)}');
    }
  }

  /// wyrazenie { "," wyrazenie }
  List<Wyr> listaWyrazen() {
    final wynik = [wyrazenie()];
    while (dopasuj(Rodzaj.przecinek)) {
      wynik.add(wyrazenie());
    }
    return wynik;
  }
}

/// Skrót: całe źródło → scena.
Scena parsujScene(String zrodlo) => ParserSceny(zrodlo).scena();

/// Skrót: jedno wyrażenie, które musi zająć całe źródło.
Wyr parsujWyrazenie(String zrodlo) {
  final p = ParserSceny(zrodlo);
  final w = p.wyrazenie();
  p.oczekuj(Rodzaj.koniec);
  return w;
}
```

</details>

Zapisz jako `lib/scena/parser.dart`.

### Parsowanie sceny

```dart
import 'package:parsowanie/scena/parser.dart';

void main() {
  const zrodlo = '''
let r = 1.5;
let gora = (0, 1, 0);
material czerwony { kolor: rgb(1, 0.2, 0.2); polysk: 0.8; }
sphere kula {
  srodek: (0, r * 2, -5) + gora;
  promien: r ^ 2 / 2;
  material: czerwony;
  etykieta: "kula";
}
''';
  final scena = parsujScene(zrodlo);
  print(scena);
  print('instrukcji: ${scena.instrukcje.length}');
}
// Oczekiwane wyjście:
// (let r 1.5)
// (let gora (vec 0 1 0))
// (material czerwony (kolor (call rgb 1 0.2 0.2)) (polysk 0.8))
// (sphere kula (srodek (+ (vec 0 (* r 2) (neg 5)) gora)) (promien (/ (^ r 2) 2)) (material czerwony) (etykieta "kula"))
// instrukcji: 4
```

### Priorytety i łączność w praktyce

```dart
import 'package:parsowanie/scena/parser.dart';

void main() {
  for (final s in [
    '1 - 2 - 3',
    '1 + 2 * 3 - 4 / 5',
    '(1 + 2) * 3',
    '2 ^ 3 ^ 2',
    '-2 ^ 2',
    '2 ^ -1',
    '(1, 2, 3).x * 2',
    'a.b.c',
    'f(1, g(2), h())',
  ]) {
    print('${s.padRight(18)} → ${parsujWyrazenie(s)}');
  }
}
// Oczekiwane wyjście:
// 1 - 2 - 3          → (- (- 1 2) 3)
// 1 + 2 * 3 - 4 / 5  → (- (+ 1 (* 2 3)) (/ 4 5))
// (1 + 2) * 3        → (* (+ 1 2) 3)
// 2 ^ 3 ^ 2          → (^ 2 (^ 3 2))
// -2 ^ 2             → (neg (^ 2 2))
// 2 ^ -1             → (^ 2 (neg 1))
// (1, 2, 3).x * 2    → (* (. (vec 1 2 3) x) 2)
// a.b.c              → (. (. a b) c)
// f(1, g(2), h())    → (call f 1 (call g 2) (call h))
```

Pętla w `suma` buduje drzewo **w lewo**: po `1 - 2` mamy węzeł `(- 1 2)`, który staje się lewym argumentem kolejnego odejmowania. Rekursja w `potega` buduje drzewo **w prawo**: `2 ^ ...` czeka, aż cała reszta (`3 ^ 2`) zostanie sparsowana.

---

## 4. Podgląd i wspólny prefiks

Parser jest **LL(1)**, jeśli wybór alternatywy zawsze rozstrzyga jeden bieżący token. Nasza gramatyka prawie taka jest — z dwoma miejscami, które wymagają chwili uwagi:

1. **`IDENT` vs `IDENT "("`** — nazwa czy wywołanie funkcji? Zjadamy identyfikator i dopiero patrzymy, czy następny jest `(`. Zamiast podglądu o dwa tokeny wystarczy kolejność: najpierw wspólna część, potem decyzja.
2. **`"(" wyrazenie ")"` vs `"(" wyrazenie "," ... ")"`** — nawias czy wektor? Obie alternatywy zaczynają się tak samo i mogą mieć dowolnie długi wspólny prefiks (`((((1 + 2)...`). Podgląd o stałą liczbę tokenów tu nie pomoże. Rozwiązanie to **wspólny prefiks**: parsujemy listę wyrażeń i dopiero po `)` decydujemy — jeden element to nawias, więcej to wektor.

Gdy podgląd jest potrzebny, `podglad(n)` daje token o `n` pozycji dalej. Przykład: gdybyśmy chcieli dopuścić skrócony zapis właściwości bez dwukropka dla flag (`cien;` zamiast `cien: 1;`), decyzja „to flaga” wymaga spojrzenia na token **po** identyfikatorze:

```dart
import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/parser.dart';

void main() {
  final p = ParserSceny('cien; promien: 2;');
  while (!p.czy(Rodzaj.koniec)) {
    // LL(2): identyfikator, a za nim ';' → flaga bez wartości.
    if (p.czy(Rodzaj.identyfikator) && p.podglad(1).rodzaj == Rodzaj.srednik) {
      print('flaga: ${p.przesun().wartosc}');
      p.przesun();
    } else {
      final nazwa = p.oczekuj(Rodzaj.identyfikator).wartosc;
      p.oczekuj(Rodzaj.dwukropek);
      final w = p.wyrazenie();
      p.oczekuj(Rodzaj.srednik);
      print('właściwość: $nazwa = $w');
    }
  }
}
// Oczekiwane wyjście:
// flaga: cien
// właściwość: promien = 2
```

Podgląd o stałą liczbę tokenów jest tani, bo lekser wyprodukował już całą listę. Parser z **nawracaniem** (*backtracking*) — „spróbuj alternatywy A, a jak się nie uda, cofnij indeks i spróbuj B” — też jest łatwy do napisania (`final zapis = indeks; ... indeks = zapis;`), ale może mieć wykładniczy czas działania i psuje komunikaty błędów (który błąd pokazać: z A czy z B?). W ręcznym parserze traktuj nawracanie jako ostateczność. Wrócimy do tego przy kombinatorach w module [2.1](../02-kombinatory/01-kombinatory-od-zera.md).

---

## 5. Lewostronna rekursja

Gramatyka „z podręcznika” często zapisuje łączność lewostronną tak:

```text
suma = suma "+" iloczyn | iloczyn ;
```

Przepisana dosłownie na funkcję, wywołuje samą siebie, zanim zje jakikolwiek token — i nigdy się nie zatrzyma:

```dart
// Gramatyka: suma = suma "+" liczba | liczba  — dosłownie, z lewostronną rekursją.
class ZlyParser {
  ZlyParser(this.tokeny);
  final List<String> tokeny;
  var i = 0;
  var glebokosc = 0;

  Object suma() {
    glebokosc++;
    final lewy = suma(); // ← wywołanie bez zjedzenia tokenu
    if (tokeny[i] == '+') {
      i++;
      return ['+', lewy, tokeny[i++]];
    }
    return lewy;
  }
}

void main() {
  final p = ZlyParser(['1', '+', '2']);
  try {
    p.suma();
  } on StackOverflowError {
    print('StackOverflowError po ${p.glebokosc} wywołaniach, i = ${p.i}');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// StackOverflowError po 11585 wywołaniach, i = 0
```

Indeks `i` się nie ruszył, a stos się skończył. Reguła ogólna: **każda ścieżka od reguły z powrotem do niej samej musi po drodze zjeść co najmniej jeden token.** Lewostronną rekursję zamienia się na powtórzenie: `suma = iloczyn { "+" iloczyn }`, tak jak w naszej gramatyce.

> **Pułapka:** prawostronna rekursja nie zapętla się, ale **zmienia łączność**. `suma = iloczyn [ "-" suma ]` parsuje `1 - 2 - 3` jako `1 - (2 - 3) = 2`. Dla `+` i `*` wynik jest ten sam (poza zaokrągleniami zmiennoprzecinkowymi!), dla `-` i `/` — nie. Zobacz ćwiczenie 2.

`StackOverflowError` grozi też poprawnemu parserowi przy bardzo głęboko zagnieżdżonym wejściu, np. kilku tysiącach nawiasów. Parser, który przyjmuje pliki od użytkowników, potrzebuje więc limitu zagnieżdżenia; dodamy go w module [5.1](../05-testowanie/01-testowanie-parserow.md).

---

## 6. Błędy

Na tym etapie parser zatrzymuje się na pierwszym błędzie i rzuca `BladSkladni` z pozycją tokenu. Komunikat mówi, czego oczekiwano i co znaleziono:

```dart
import 'package:parsowanie/scena/parser.dart';

void main() {
  for (final zrodlo in [
    'let a = 1',
    'let = 2;',
    'sphere s { promien 2; }',
    'let b = (1, 2;',
    'let c = 2 * ;',
    'cube k {}',
  ]) {
    try {
      parsujScene(zrodlo);
    } on FormatException catch (e) {
      print(e.message);
    }
  }
}
// Oczekiwane wyjście:
// oczekiwano: ";"; jest: koniec pliku
// oczekiwano: identyfikator; jest: "="
// oczekiwano: ":"; jest: liczba "2"
// oczekiwano: ")"; jest: ";"
// oczekiwano: wyrażenie; jest: ";"
// oczekiwano: "let" albo deklaracja obiektu; jest: identyfikator "cube"
```

Pierwszy komunikat pokazuje typowy kłopot: brakujący średnik zgłaszamy na pozycji **końca pliku** (albo następnej linii), choć człowiek szukałby go na końcu poprzedniej. W module [1.4](04-bledy.md) poprawimy to, raportując brak w miejscu tuż za poprzednim tokenem, i nauczymy parser zgłaszać wiele błędów naraz.

---

## 7. Wydajność

Parser rekurencyjny jest szybki: każdy token oglądamy kilka razy (raz na każdy poziom gramatyki, przez który „przechodzi” wyrażenie), ale bez nawracania. Pomiar osobno leksera i parsera na scenie z modułu [1.1](01-lekser.md):

```dart
import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/parser.dart';

String scena(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b.writeln('let r$i = ${i * 0.5} * 2.0e-1; // promień');
    b.writeln('sphere kula$i { srodek: (r$i, ${i % 7}, -5.25); etykieta: "kula $i"; }');
  }
  return b.toString();
}

void main() {
  final zrodlo = scena(40000);
  for (var proba = 0; proba < 3; proba++) {
    final z = Stopwatch()..start();
    final tokeny = Lekser(zrodlo).wszystkie();
    final tLekser = z.elapsedMilliseconds;
    final s = ParserSceny(zrodlo, tokeny).scena();
    final tParser = z.elapsedMilliseconds - tLekser;
    if (proba == 2) {
      print('${tokeny.length} tokenów, ${s.instrukcje.length} instrukcji');
      print('lekser: $tLekser ms, parser: $tParser ms');
    }
  }
}
// Przykładowe wyjście (zależy od maszyny):
// 1040001 tokenów, 80000 instrukcji
// lekser: 194 ms, parser: 44 ms
```

Parser jest tu kilka razy szybszy od leksera. Lekser ogląda każdą jednostkę kodu (jest ich ok. 4 razy więcej niż tokenów), alokuje napisy identyfikatorów i parsuje liczby; parser tylko przegląda gotowe tokeny i alokuje węzły. Gdzie dokładnie idzie czas, pokazuje profiler (część 4 o wydajności). Przyspieszanie wczytywania zacznij więc od leksera, a nie od parsera.

> **W aplikacji graficznej:** parsowanie sceny często odbywa się przy każdej zmianie pliku (podgląd na żywo, *hot reload* zasobów). Zakresy `[start, koniec)` w AST pozwalają wtedy powiązać obiekt na ekranie z fragmentem źródła — kliknięcie w kulę może zaznaczyć jej deklarację w edytorze.

## Ściągawka

| Element gramatyki | W kodzie parsera | Na co uważać |
|-------------------|------------------|--------------|
| reguła `a = ...` | metoda `Wyr a()` | jedna metoda na poziom priorytetu |
| sekwencja `x y z` | kolejne wywołania / `oczekuj` | `oczekuj` rzuca błąd z pozycją |
| alternatywa `x \| y` | `switch` na `biezacy.rodzaj` | alternatywy muszą różnić się pierwszym tokenem (LL(1)) |
| powtórzenie `{ x }` | pętla `while` | warunek wyjścia: token, który nie zaczyna `x` |
| opcja `[ x ]` | `if (dopasuj(...))` | — |
| operator lewostronnie łączny | pętla, która „przykleja” w lewo | **nie** rekursja w lewo — nieskończona pętla |
| operator prawostronnie łączny | rekursja w prawo | `2^3^2 = 2^(3^2)` |
| węzeł AST | `final class ... extends Wyr` (sealed) | zakres `[start, koniec)` w każdym węźle |

---

## Podsumowanie

1. Najpierw gramatyka (EBNF), potem jedna metoda na regułę. Regułę wpisz w komentarzu nad metodą, wtedy widać, czy kod za nią nadąża.
2. AST na `sealed class` + `final class` daje wyczerpujące `switch` i jasny model danych; każdy węzeł ma zakres w źródle.
3. Priorytety = poziomy gramatyki. Łączność lewostronna = pętla, prawostronna = rekursja w prawo.
4. Lewostronna rekursja zapętla parser zstępujący; zamień ją na powtórzenie.
5. Niejednoznaczny początek rozstrzygaj kolejnością (wspólny prefiks) albo podglądem o stałą liczbę tokenów; nawracanie traktuj jako ostateczność.
6. `oczekuj` z komunikatem „oczekiwano: X; jest: Y” to minimum, które pozwala poprawić plik bez zaglądania do kodu parsera.
7. Słowa kluczowe w miejscu, gdzie nie mogą nic znaczyć (nazwy właściwości), traktuj kontekstowo jak identyfikatory.

---

## Ćwiczenia

### Ćwiczenie 1: Drzewa wyrażeń (Przewidź wynik)

Jakie drzewa (w notacji S-wyrażeń) wypisze program?

```dart
import 'package:parsowanie/scena/parser.dart';

void main() {
  print(parsujWyrazenie('2 * -3 ^ 2'));
  print(parsujWyrazenie('1 - -1'));
  print(parsujWyrazenie('-(1, 2).y'));
  print(parsujWyrazenie('8 / 4 / 2 * 3'));
}
// Oczekiwane wyjście:
// (* 2 (neg (^ 3 2)))
// (- 1 (neg 1))
// (neg (. (vec 1 2) y))
// (* (/ (/ 8 4) 2) 3)
```

<details><summary>Odpowiedź</summary>

- `2 * -3 ^ 2`: po `*` parser woła `unarny`, który widzi minus i obejmuje nim całe `3 ^ 2` → `(* 2 (neg (^ 3 2)))`.
- `1 - -1`: drugi minus to negacja w `unarny` → `(- 1 (neg 1))`.
- `-(1, 2).y`: postfiks wiąże mocniej niż minus → `(neg (. (vec 1 2) y))`.
- `8 / 4 / 2 * 3`: jeden poziom, lewostronnie → `(* (/ (/ 8 4) 2) 3)`.

</details>

### Ćwiczenie 2: Odejmowanie od tyłu (Znajdź błąd)

Ktoś „usunął lewostronną rekursję” w ten sposób. Parser się nie zapętla, ale wyniki są złe. Dlaczego i jak to naprawić?

```dart
class Kalkulator {
  Kalkulator(this.tokeny);
  final List<String> tokeny;
  var i = 0;

  // suma = liczba [ ("+" | "-") suma ]
  double suma() {
    final lewy = double.parse(tokeny[i++]);
    if (i < tokeny.length && (tokeny[i] == '+' || tokeny[i] == '-')) {
      final op = tokeny[i++];
      final prawy = suma();
      return op == '+' ? lewy + prawy : lewy - prawy;
    }
    return lewy;
  }
}

void main() {
  print(Kalkulator('10 - 4 - 3'.split(' ')).suma());
  print(Kalkulator('1 + 2 + 3'.split(' ')).suma());
}
// Oczekiwane wyjście:
// 9.0
// 6.0
```

<details><summary>Odpowiedź</summary>

Reguła `suma = liczba [ op suma ]` jest prawostronnie rekurencyjna, więc buduje drzewo `10 - (4 - 3) = 9` zamiast `(10 - 4) - 3 = 3`. Dodawanie „działa” tylko dlatego, że jest łączne. Poprawka: pętla, która akumuluje wynik w lewo.

```dart
class Kalkulator {
  Kalkulator(this.tokeny);
  final List<String> tokeny;
  var i = 0;

  // suma = liczba { ("+" | "-") liczba }
  double suma() {
    var wynik = double.parse(tokeny[i++]);
    while (i < tokeny.length && (tokeny[i] == '+' || tokeny[i] == '-')) {
      final op = tokeny[i++];
      final prawy = double.parse(tokeny[i++]);
      wynik = op == '+' ? wynik + prawy : wynik - prawy;
    }
    return wynik;
  }
}

void main() {
  print(Kalkulator('10 - 4 - 3'.split(' ')).suma());
  print(Kalkulator('1 + 2 + 3'.split(' ')).suma());
}
// Oczekiwane wyjście:
// 3.0
// 6.0
```

</details>

### Ćwiczenie 3: Łańcuch `if` (Przepisz idiomatycznie)

Poniższa funkcja wybiera operator na poziomie iloczynu. Przepisz ją na wyrażenie `switch` ze wzorcem rekordu, który dopasowuje jednocześnie rodzaj tokenu i to, czy „następny token zaczyna wyrażenie”.

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/lekser.dart';

OpBin? operatorIloczynu(Token t, Token nastepny) {
  if (t.rodzaj == Rodzaj.gwiazdka) {
    if (nastepny.rodzaj != Rodzaj.koniec && nastepny.rodzaj != Rodzaj.srednik) {
      return OpBin.razy;
    }
    return null;
  } else if (t.rodzaj == Rodzaj.ukosnik) {
    if (nastepny.rodzaj != Rodzaj.koniec && nastepny.rodzaj != Rodzaj.srednik) {
      return OpBin.przez;
    }
    return null;
  }
  return null;
}

void main() {
  final t = Lekser('* 2 / ; *').wszystkie();
  print(operatorIloczynu(t[0], t[1]));
  print(operatorIloczynu(t[2], t[3]));
  print(operatorIloczynu(t[4], t[5]));
  print(operatorIloczynu(t[1], t[2]));
}
// Oczekiwane wyjście:
// OpBin.razy
// null
// null
// null
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/lekser.dart';

OpBin? operatorIloczynu(Token t, Token nastepny) =>
    switch ((t.rodzaj, nastepny.rodzaj)) {
      (_, Rodzaj.koniec || Rodzaj.srednik) => null,
      (Rodzaj.gwiazdka, _) => OpBin.razy,
      (Rodzaj.ukosnik, _) => OpBin.przez,
      _ => null,
    };

void main() {
  final t = Lekser('* 2 / ; *').wszystkie();
  print(operatorIloczynu(t[0], t[1]));
  print(operatorIloczynu(t[2], t[3]));
  print(operatorIloczynu(t[4], t[5]));
  print(operatorIloczynu(t[1], t[2]));
}
// Oczekiwane wyjście:
// OpBin.razy
// null
// null
// null
```

Kolejność przypadków ma znaczenie: warunek „następny kończy wyrażenie” jest sprawdzany pierwszy i obejmuje oba operatory naraz. Wzorzec logiczny `||` wewnątrz wzorca rekordu oszczędza powtórzeń.

</details>

### Ćwiczenie 4: Mini-format danych (Zadanie)

Korzystając z gotowego `Lekser`, napisz parser rekurencyjny zstępujący formatu danych (podobnego do JSON, ale z identyfikatorami jako kluczami i nawiasami okrągłymi dla list):

```text
wartosc = LICZBA | NAPIS | IDENT | obiekt | lista ;
obiekt  = "{" [ IDENT ":" wartosc { "," IDENT ":" wartosc } ] "}" ;
lista   = "(" [ wartosc { "," wartosc } ] ")" ;
```

Wynik: `Map<String, Object?>`, `List<Object?>`, `double`, `String` (identyfikator też jako `String`). Całe wejście musi być jedną wartością. Błędy zgłaszaj jako `FormatException` z offsetem tokenu.

| Wejście | Wynik |
|---------|-------|
| `{ a: 1, b: ("x", (2, 3)), c: {} }` | `{a: 1.0, b: [x, [2.0, 3.0]], c: {}}` |
| `()` | `[]` |
| `{ a 1 }` | błąd: oczekiwano `":"` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/lekser.dart';

class ParserDanych {
  ParserDanych(this.zrodlo) : _t = Lekser(zrodlo).wszystkie();
  final String zrodlo;
  final List<Token> _t;
  var _i = 0;

  Token get _biezacy => _t[_i];

  Token _oczekuj(Rodzaj r) {
    final t = _biezacy;
    if (t.rodzaj != r) {
      throw FormatException('oczekiwano: ${r.opis}; jest: ${t.rodzaj.opis}', zrodlo, t.start);
    }
    if (r != Rodzaj.koniec) _i++;
    return t;
  }

  bool _dopasuj(Rodzaj r) {
    if (_biezacy.rodzaj != r) return false;
    _i++;
    return true;
  }

  Object? calosc() {
    final w = wartosc();
    _oczekuj(Rodzaj.koniec);
    return w;
  }

  Object? wartosc() {
    final t = _biezacy;
    switch (t.rodzaj) {
      case Rodzaj.liczba || Rodzaj.napis || Rodzaj.identyfikator:
        _i++;
        return t.wartosc;
      case Rodzaj.lKlamra:
        _i++;
        final mapa = <String, Object?>{};
        if (_dopasuj(Rodzaj.pKlamra)) return mapa;
        do {
          final klucz = _oczekuj(Rodzaj.identyfikator).wartosc as String;
          _oczekuj(Rodzaj.dwukropek);
          mapa[klucz] = wartosc();
        } while (_dopasuj(Rodzaj.przecinek));
        _oczekuj(Rodzaj.pKlamra);
        return mapa;
      case Rodzaj.lNawias:
        _i++;
        final lista = <Object?>[];
        if (_dopasuj(Rodzaj.pNawias)) return lista;
        do {
          lista.add(wartosc());
        } while (_dopasuj(Rodzaj.przecinek));
        _oczekuj(Rodzaj.pNawias);
        return lista;
      default:
        throw FormatException('oczekiwano: wartość; jest: ${t.rodzaj.opis}', zrodlo, t.start);
    }
  }
}

void main() {
  for (final s in ['{ a: 1, b: ("x", (2, 3)), c: {} }', '()', '{ a 1 }', '(1, 2,)']) {
    try {
      print(ParserDanych(s).calosc());
    } on FormatException catch (e) {
      print('błąd: ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// {a: 1.0, b: [x, [2.0, 3.0]], c: {}}
// []
// błąd: oczekiwano: ":"; jest: liczba (offset 4)
// błąd: oczekiwano: wartość; jest: ")" (offset 6)
```

Wzorzec `do { element } while (dopasuj(","))` to najprostszy sposób na listę z separatorem bez przecinka końcowego. Ostatni przypadek pokazuje, że `(1, 2,)` jest odrzucane — jeśli chcesz dopuścić przecinek końcowy (jak Dart), sprawdź zamykający nawias na początku każdej iteracji.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [1.1 Lekser pisany ręcznie](01-lekser.md) · **Następny moduł:** [1.3 Parsowanie Pratta](03-pratt.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
