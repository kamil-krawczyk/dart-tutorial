---
id: "1.1"
title: "Lekser pisany ręcznie"
difficulty: "advanced"
section: "01-reczne-parsery"
prerequisites:
  - "Parsowanie w Darcie w pigułce"
  - "Typy wyliczeniowe (enum)"
  - "Switch i dopasowywanie wzorców"
---

# 1.1 Lekser pisany ręcznie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [0.1 Parsowanie w Darcie w pigułce](../00-start/01-w-pigulce.md), [Typy wyliczeniowe](../../01-jezyk/05-oop/04-enums.md), [Switch i wzorce](../../01-jezyk/02-control-flow/02-switch-patterns.md), [Rozszerzenia i extension types](../../01-jezyk/09-libraries/02-extensions.md)
- **Cele nauki:**
  1. Napisać lekser, który skanuje źródło po jednostkach kodu i produkuje tokeny z zakresem `[start, koniec)`.
  2. Poprawnie rozpoznawać liczby (z częścią ułamkową i wykładnikiem), napisy z sekwencjami ucieczki, identyfikatory, słowa kluczowe i komentarze.
  3. Zgłaszać błędy leksykalne z pozycją, korzystając z `FormatException`.
  4. Wybrać reprezentację tokenu (klasa, rekord, extension type) i zmierzyć, ile kosztuje lekser naiwny w porównaniu z ręcznym.

---

Napis `material "Kula główna" { r: 2.5; }` wygląda na łatwy do podzielenia po spacjach. Spacja wewnątrz cudzysłowu rozcina jednak nazwę na dwie części, `r:2.5` bez spacji zostaje jednym kawałkiem, a komentarz trafia do danych. Każdy z tych przypadków da się załatać osobnym warunkiem, ale po kilku łatkach nie wiadomo już, co program uważa za poprawne wejście. Dlatego zamianę znaków na **tokeny**, czyli najmniejsze elementy mające znaczenie (słowo, liczba, napis, nawias), wydziela się w osobny etap z jasnymi regułami. Parser dostaje potem gotowe tokeny i nie musi myśleć o spacjach ani o cudzysłowach. W tym module napiszesz taki etap, nauczysz go zgłaszać błędy z pozycją i zmierzysz, ile kosztują popularne skróty.

Lekser to pętla, która patrzy na bieżący znak (czasem na jeden lub dwa kolejne) i decyduje, jaki token się zaczyna. W Darcie najszybciej robi się to na liczbach `int` zwracanych przez `codeUnitAt`, instrukcją `switch` po kodach znaków. Każdy token niesie rodzaj, zakres w źródle i ewentualnie wartość (liczbę, treść napisu).

---

## 1. Język, który będziemy parsować

W całej sekcji 1 pracujemy z małym językiem opisu sceny. Jest na tyle prosty, żeby zmieścić się w module, i na tyle bogaty, żeby pokazać wszystkie typowe problemy: wyrażenia z priorytetami, wektory, wywołania funkcji, napisy z ucieczkami, komentarze, bloki.

```text
// Scena testowa
let r = 1.5;
let gora = (0, 1, 0);

material czerwony {
  kolor: rgb(1, 0.2, 0.2);
  polysk: 0.8;
}

sphere kula {
  srodek: (0, r * 2, -5) + gora;
  promien: r ^ 2 / 2;
  material: czerwony;
  etykieta: "Kula \"główna\" \u{1F535}";
}

/* Podłoga */
plane podloga { normalna: gora; odleglosc: 0; }
```

Tokeny tego języka:

| Kategoria | Przykłady | Wartość tokenu |
|-----------|-----------|----------------|
| identyfikator | `r`, `kula`, `srodek`, `rgb` | `String` |
| liczba | `1.5`, `0`, `2.0e-3` | `double` |
| napis | `"Kula \"główna\""` | `String` po rozwinięciu ucieczek |
| słowo kluczowe | `let`, `material`, `sphere`, `box`, `plane` | — |
| interpunkcja i operatory | `( ) { } , ; : = + - * / ^ .` | — |
| koniec pliku | — | — |

Minus **nie** jest częścią liczby: `-5` to dwa tokeny, `minus` i `liczba(5)`. Inaczej `a-5` rozpadłoby się na `a` i `-5`, a decyzję „czy to odejmowanie” musiałby podejmować lekser, który nie zna kontekstu. Znak liczby obsłuży parser jako operator jednoargumentowy (moduł [1.2](02-parser-rekurencyjny.md)).

---

## 2. Źródło i błąd składni

Najpierw mały plik pomocniczy: wyjątek `BladSkladni` i znana z modułu [0.1](../00-start/01-w-pigulce.md) `MapaLinii`. `BladSkladni` dziedziczy po `FormatException` z dwóch powodów: kod wywołujący może łapać ogólne `on FormatException` (tak samo jak przy `int.parse` czy `jsonDecode`), a odziedziczone `toString()` rysuje linię z daszkiem. Dodajemy pole `koniec` — w module [1.4](04-bledy.md) narysujemy nim podkreślenie `^^^` całego tokenu, nie tylko jednego znaku.

```dart
// plik: lib/scena/zrodlo.dart
import 'dart:typed_data';

/// Błąd składni z pozycją. Dziedziczy po [FormatException], więc kod,
/// który łapie `FormatException`, złapie też nasze błędy.
class BladSkladni extends FormatException {
  BladSkladni(
    super.message,
    String super.source,
    int super.offset, {
    int? koniec,
  }) : koniec = koniec ?? offset + 1;

  /// Koniec podświetlanego fragmentu (wyłącznie), do rysowania `^^^`.
  final int koniec;

  @override
  String get source => super.source as String;

  @override
  int get offset => super.offset!;
}

/// Tablica początków linii: offset → (linia, kolumna), obie od 1.
class MapaLinii {
  MapaLinii(String tekst) : _poczatki = _zbuduj(tekst);

  final Uint32List _poczatki;

  static Uint32List _zbuduj(String tekst) {
    final poczatki = <int>[0];
    for (var i = 0; i < tekst.length; i++) {
      if (tekst.codeUnitAt(i) == 0x0A) poczatki.add(i + 1);
    }
    return Uint32List.fromList(poczatki);
  }

  int get liczbaLinii => _poczatki.length;

  /// Offset początku linii o numerze [linia] (od 1).
  int poczatekLinii(int linia) => _poczatki[linia - 1];

  (int linia, int kolumna) pozycja(int offset) {
    var lo = 0, hi = _poczatki.length - 1;
    while (lo < hi) {
      final srodek = (lo + hi + 1) >> 1;
      if (_poczatki[srodek] <= offset) {
        lo = srodek;
      } else {
        hi = srodek - 1;
      }
    }
    return (lo + 1, offset - _poczatki[lo] + 1);
  }
}
```

Zapisz ten plik jako `lib/scena/zrodlo.dart` w projekcie `parsowanie` (moduł [0.1](../00-start/01-w-pigulce.md), sekcja 5).

---

## 3. Token: klasa, rekord czy extension type?

Token potrzebuje rodzaju, zakresu i wartości. Są trzy sensowne reprezentacje:

| Reprezentacja | Zalety | Wady |
|---------------|--------|------|
| `final class Token` | czytelna, `toString`, można dodać metody | jedna alokacja na token (~32–48 B) |
| rekord `(Rodzaj, int, int, Object?)` | bez definiowania klasy, równość strukturalna wbudowana | pola bez nazw albo długi typ do powtarzania, brak metod |
| extension type nad `int` (rodzaj + start + długość w 64 bitach) | brak alokacji, mieści się w `Int64List` | nie ma miejsca na wartość, trzeba ją wyliczać z tekstu |

Dla parsera DSL-a, w którym plik ma kilkaset kilobajtów, klasa jest najlepszym wyborem: czytelność wygrywa, a koszt alokacji jest pomijalny wobec reszty pracy. Spakowane tokeny mają sens w lekserach, które przechowują **miliony** tokenów naraz (np. indeksowanie całego projektu w edytorze). Pokażemy je dla porządku w sekcji 7.

Wartość liczby liczymy już w lekserze (`double.parse` raz na token). Parser i tak jej potrzebuje, a lekser ma pod ręką dokładny zakres.

---

## 4. Lekser

Cały lekser to jedna klasa z polem `pozycja` i metodą `nastepny()`. Plik zaczyna się od definicji danych: `enum Rodzaj`, mapy `slowaKluczowe`, klasy `Token` i stałych z kodami znaków. Potem idzie klasa `Lekser`. Najpierw omawiamy jej najważniejsze fragmenty po kolei: podgląd znaku, rozdział w `nastepny()`, komentarze, identyfikatory, liczby i napisy. Pełny plik znajdziesz pod fragmentami.

```mermaid
flowchart TD
    A["nastepny()"] --> B["_pominBialeIKomentarze()"]
    B --> C{"koniec źródła?"}
    C -- tak --> K["Token koniec"]
    C -- nie --> D{"pierwszy znak"}
    D -- litera --> E["_identyfikator()<br/>lub słowo kluczowe"]
    D -- cyfra --> F["_liczba()"]
    D -- cudzysłów --> G["_napis()"]
    D -- "inny znany znak" --> H["token interpunkcji<br/>lub operatora"]
    D -- "nieznany znak" --> X["BladSkladni"]
```

**Podgląd znaku.** `_znak(i)` zwraca `-1` za końcem źródła. Dzięki temu podgląd `_znak(i + 1)` nie wymaga osobnego sprawdzania długości w każdym miejscu, a pętle typu `while (_cyfra(_znak(i)))` same się kończą na końcu pliku. To zamiennik „wartownika” (*sentinel*) — znaku `\0` dopisywanego na końcu bufora w lekserach C. Obok mieszka `_blad`, który rzuca `BladSkladni` z zakresem; typ `Never` mówi kompilatorowi, że po jego wywołaniu kod nie idzie dalej.

```dart nocheck
  int _znak(int i) => i < zrodlo.length ? zrodlo.codeUnitAt(i) : -1;

  Never _blad(String komunikat, int start, [int? koniec]) =>
      throw BladSkladni(komunikat, zrodlo, start, koniec: koniec);
```

**Rozdział w `nastepny()`.** Po pominięciu białych znaków i komentarzy pierwszy znak decyduje o rodzaju tokenu: litera, cyfra, cudzysłów, a wszystko inne trafia do `switch`. `switch` na stałych `int` kompilator może zamienić na tablicę skoków albo drzewo porównań. `Map<int, Rodzaj>` dla pojedynczych znaków dokłada haszowanie przy każdym tokenie i niczego nie upraszcza. Znak spoza `switch` kończy się błędem `nieoczekiwany znak`.

```dart nocheck
  Token nastepny() {
    _pominBialeIKomentarze();
    final start = pozycja;
    if (start >= zrodlo.length) return Token(Rodzaj.koniec, start, start);
    final c = zrodlo.codeUnitAt(start);

    if (_litera(c)) return _identyfikator(start);
    if (_cyfra(c)) return _liczba(start);
    if (c == _cudzyslow) return _napis(start);

    final rodzaj = switch (c) {
      0x28 => Rodzaj.lNawias,
      0x29 => Rodzaj.pNawias,
      0x7B => Rodzaj.lKlamra,
      0x7D => Rodzaj.pKlamra,
      0x2C => Rodzaj.przecinek,
      0x3B => Rodzaj.srednik,
      0x3A => Rodzaj.dwukropek,
      0x3D => Rodzaj.rowna,
      _plus => Rodzaj.plus,
      _minus => Rodzaj.minus,
      _gwiazdka => Rodzaj.gwiazdka,
      _ukosnik => Rodzaj.ukosnik,
      0x5E => Rodzaj.daszek,
      _kropka => Rodzaj.kropka,
      _ => null,
    };
```

**Komentarz blokowy** szukamy przez `indexOf('*/')` — metodę z biblioteki standardowej, więc nie trzeba pisać własnej pętli. Ten lekser nie obsługuje zagnieżdżonych komentarzy (`/* /* */ */`); to częsty wybór (C, Java), ale Dart je zagnieżdża — jeśli tego chcesz, potrzebny jest licznik głębokości.

```dart nocheck
      } else if (c == _ukosnik && _znak(pozycja + 1) == _gwiazdka) {
        final start = pozycja;
        final koniec = zrodlo.indexOf('*/', pozycja + 2);
        if (koniec < 0) _blad('niezakończony komentarz', start, start + 2);
        pozycja = koniec + 2;
```

**Słowa kluczowe** rozpoznajemy po zeskanowaniu całego identyfikatora: `letter` nie zaczyna się słowem `let`, tylko jest identyfikatorem. Na token przypada jedno `substring`, a słowo kluczowe nie potrzebuje wartości.

```dart nocheck
    pozycja = i;
    final tekst = zrodlo.substring(start, i); // jeden substring na token
    final kw = slowaKluczowe[tekst];
    return kw != null
        ? Token(kw, start, i)
        : Token(Rodzaj.identyfikator, start, i, tekst);
```

**Liczby.** Część ułamkową bierzemy tylko wtedy, gdy po kropce stoi cyfra. To podgląd o dwa znaki naprzód (*lookahead 2*). Bez niego zapis `(1, 2, 3).x` nadal by działał (przed kropką stoi `)`), ale `1.x` zgłosiłby błąd albo zjadł kropkę. Z kolei `12abc` to błąd, a nie liczba `12` i identyfikator `abc`. Sklejony ciąg to zwykle literówka, a błąd w tym miejscu jest czytelniejszy niż późniejszy komunikat parsera. Osobna sprawa to zakres: `1e999` jest poprawne składniowo, a `double.parse` zwraca dla niego `Infinity` bez żadnego błędu. Ten lekser to przepuszcza; nieskończoności wyłapuje dopiero walidacja w module [6.1](../06-projekt/01-projekt-koncowy.md).

```dart nocheck
    // Część ułamkowa tylko, gdy po kropce jest cyfra: `1.x` to 1, kropka, x.
    if (_znak(i) == _kropka && _cyfra(_znak(i + 1))) {
      i += 2;
      while (_cyfra(_znak(i))) {
        i++;
      }
    }
    final e = _znak(i);
    if (e == _maleE || e == _wielkieE) {
      var j = i + 1;
      if (_znak(j) == _plus || _znak(j) == _minus) j++;
      if (!_cyfra(_znak(j))) _blad('brak cyfr wykładnika', start, j);
      while (_cyfra(_znak(j))) {
        j++;
      }
      i = j;
    }
    if (_litera(_znak(i))) {
      _blad('niepoprawna liczba', start, i + 1); // np. `12abc`
    }
```

**Napisy bez ucieczek** (zdecydowana większość) to jedno `substring`. `StringBuffer` powstaje dopiero przy pierwszym `\`; `kawalek` pamięta początek fragmentu bez ucieczek, który trzeba dopisać do bufora.

```dart nocheck
    final String wartosc;
    if (bufor == null) {
      wartosc = zrodlo.substring(start + 1, i); // szybka ścieżka
    } else {
      bufor.write(zrodlo.substring(kawalek, i));
      wartosc = bufor.toString();
    }
```

<details><summary>Pełny plik: <code>lib/scena/lekser.dart</code> (262 linie)</summary>

```dart
// plik: lib/scena/lekser.dart
import 'zrodlo.dart';

enum Rodzaj {
  identyfikator('identyfikator'),
  liczba('liczba'),
  napis('napis'),
  kwLet('"let"'),
  kwMaterial('"material"'),
  kwSphere('"sphere"'),
  kwBox('"box"'),
  kwPlane('"plane"'),
  lNawias('"("'),
  pNawias('")"'),
  lKlamra('"{"'),
  pKlamra('"}"'),
  przecinek('","'),
  srednik('";"'),
  dwukropek('":"'),
  rowna('"="'),
  plus('"+"'),
  minus('"-"'),
  gwiazdka('"*"'),
  ukosnik('"/"'),
  daszek('"^"'),
  kropka('"."'),
  koniec('koniec pliku');

  const Rodzaj(this.opis);

  /// Opis do komunikatów błędów, np. `oczekiwano ";"`.
  final String opis;
}

const slowaKluczowe = {
  'let': Rodzaj.kwLet,
  'material': Rodzaj.kwMaterial,
  'sphere': Rodzaj.kwSphere,
  'box': Rodzaj.kwBox,
  'plane': Rodzaj.kwPlane,
};

final class Token {
  const Token(this.rodzaj, this.start, this.koniec, [this.wartosc]);

  final Rodzaj rodzaj;

  /// Zakres w źródle: [start, koniec), w jednostkach kodu UTF-16.
  final int start, koniec;

  /// `double` dla liczby, `String` dla napisu i identyfikatora, inaczej `null`.
  final Object? wartosc;

  @override
  String toString() => switch (wartosc) {
    null => '${rodzaj.name}@$start',
    final w => '${rodzaj.name}($w)@$start',
  };
}

// Kody znaków ASCII używane przez lekser.
const _tab = 0x09, _lf = 0x0A, _cr = 0x0D, _spacja = 0x20;
const _cudzyslow = 0x22, _gwiazdka = 0x2A, _plus = 0x2B, _minus = 0x2D;
const _kropka = 0x2E, _ukosnik = 0x2F, _zero = 0x30, _dziewiec = 0x39;
const _wielkieE = 0x45, _maleE = 0x65, _podkreslnik = 0x5F;
const _backslash = 0x5C;

bool _cyfra(int c) => c >= _zero && c <= _dziewiec;
bool _litera(int c) =>
    (c >= 0x61 && c <= 0x7A) || (c >= 0x41 && c <= 0x5A) || c == _podkreslnik;

class Lekser {
  Lekser(this.zrodlo);

  final String zrodlo;

  /// Bieżąca pozycja; publiczna, żeby po błędzie dało się wznowić skanowanie.
  int pozycja = 0;

  /// Zwraca cały ciąg tokenów zakończony tokenem [Rodzaj.koniec].
  List<Token> wszystkie() {
    final wynik = <Token>[];
    while (true) {
      final t = nastepny();
      wynik.add(t);
      if (t.rodzaj == Rodzaj.koniec) return wynik;
    }
  }

  int _znak(int i) => i < zrodlo.length ? zrodlo.codeUnitAt(i) : -1;

  Never _blad(String komunikat, int start, [int? koniec]) =>
      throw BladSkladni(komunikat, zrodlo, start, koniec: koniec);

  Token nastepny() {
    _pominBialeIKomentarze();
    final start = pozycja;
    if (start >= zrodlo.length) return Token(Rodzaj.koniec, start, start);
    final c = zrodlo.codeUnitAt(start);

    if (_litera(c)) return _identyfikator(start);
    if (_cyfra(c)) return _liczba(start);
    if (c == _cudzyslow) return _napis(start);

    final rodzaj = switch (c) {
      0x28 => Rodzaj.lNawias,
      0x29 => Rodzaj.pNawias,
      0x7B => Rodzaj.lKlamra,
      0x7D => Rodzaj.pKlamra,
      0x2C => Rodzaj.przecinek,
      0x3B => Rodzaj.srednik,
      0x3A => Rodzaj.dwukropek,
      0x3D => Rodzaj.rowna,
      _plus => Rodzaj.plus,
      _minus => Rodzaj.minus,
      _gwiazdka => Rodzaj.gwiazdka,
      _ukosnik => Rodzaj.ukosnik,
      0x5E => Rodzaj.daszek,
      _kropka => Rodzaj.kropka,
      _ => null,
    };
    if (rodzaj == null) {
      // Do komunikatu cały znak — emoji to dwie jednostki kodu.
      final dl = (c >= 0xD800 && c <= 0xDBFF && start + 1 < zrodlo.length)
          ? 2
          : 1;
      _blad(
        'nieoczekiwany znak "${zrodlo.substring(start, start + dl)}"',
        start,
        start + dl,
      );
    }
    pozycja++;
    return Token(rodzaj, start, pozycja);
  }

  void _pominBialeIKomentarze() {
    while (pozycja < zrodlo.length) {
      final c = zrodlo.codeUnitAt(pozycja);
      if (c == _spacja || c == _lf || c == _tab || c == _cr) {
        pozycja++;
      } else if (c == _ukosnik && _znak(pozycja + 1) == _ukosnik) {
        while (pozycja < zrodlo.length && zrodlo.codeUnitAt(pozycja) != _lf) {
          pozycja++;
        }
      } else if (c == _ukosnik && _znak(pozycja + 1) == _gwiazdka) {
        final start = pozycja;
        final koniec = zrodlo.indexOf('*/', pozycja + 2);
        if (koniec < 0) _blad('niezakończony komentarz', start, start + 2);
        pozycja = koniec + 2;
      } else {
        return;
      }
    }
  }

  Token _identyfikator(int start) {
    var i = start + 1;
    while (i < zrodlo.length) {
      final c = zrodlo.codeUnitAt(i);
      if (!_litera(c) && !_cyfra(c)) break;
      i++;
    }
    pozycja = i;
    final tekst = zrodlo.substring(start, i); // jeden substring na token
    final kw = slowaKluczowe[tekst];
    return kw != null
        ? Token(kw, start, i)
        : Token(Rodzaj.identyfikator, start, i, tekst);
  }

  Token _liczba(int start) {
    var i = start;
    while (_cyfra(_znak(i))) {
      i++;
    }
    // Część ułamkowa tylko, gdy po kropce jest cyfra: `1.x` to 1, kropka, x.
    if (_znak(i) == _kropka && _cyfra(_znak(i + 1))) {
      i += 2;
      while (_cyfra(_znak(i))) {
        i++;
      }
    }
    final e = _znak(i);
    if (e == _maleE || e == _wielkieE) {
      var j = i + 1;
      if (_znak(j) == _plus || _znak(j) == _minus) j++;
      if (!_cyfra(_znak(j))) _blad('brak cyfr wykładnika', start, j);
      while (_cyfra(_znak(j))) {
        j++;
      }
      i = j;
    }
    if (_litera(_znak(i))) {
      _blad('niepoprawna liczba', start, i + 1); // np. `12abc`
    }
    pozycja = i;
    return Token(
      Rodzaj.liczba,
      start,
      i,
      double.parse(zrodlo.substring(start, i)),
    );
  }

  Token _napis(int start) {
    var i = start + 1;
    StringBuffer? bufor; // tworzony dopiero przy pierwszej sekwencji ucieczki
    var kawalek = i; // początek fragmentu bez ucieczek
    while (true) {
      final c = _znak(i);
      if (c == -1 || c == _lf) _blad('niezakończony napis', start, i);
      if (c == _cudzyslow) break;
      if (c != _backslash) {
        i++;
        continue;
      }
      bufor ??= StringBuffer();
      bufor.write(zrodlo.substring(kawalek, i));
      final (tekst, dlugosc) = _ucieczka(i);
      bufor.write(tekst);
      i += dlugosc;
      kawalek = i;
    }
    final String wartosc;
    if (bufor == null) {
      wartosc = zrodlo.substring(start + 1, i); // szybka ścieżka
    } else {
      bufor.write(zrodlo.substring(kawalek, i));
      wartosc = bufor.toString();
    }
    pozycja = i + 1;
    return Token(Rodzaj.napis, start, pozycja, wartosc);
  }

  /// Sekwencja ucieczki zaczynająca się od `\` pod [i]: (tekst, liczba jednostek kodu).
  (String, int) _ucieczka(int i) {
    switch (_znak(i + 1)) {
      case 0x6E: // n
        return ('\n', 2);
      case 0x74: // t
        return ('\t', 2);
      case _cudzyslow:
        return ('"', 2);
      case _backslash:
        return ('\\', 2);
      case 0x75 when _znak(i + 2) == 0x7B: // u{
        final zamkniecie = zrodlo.indexOf('}', i + 3);
        if (zamkniecie < 0 || zamkniecie > i + 9) {
          _blad('niepoprawna sekwencja \\u{...}', i, i + 3);
        }
        final hex = zrodlo.substring(i + 3, zamkniecie);
        final kod = int.tryParse(hex, radix: 16);
        if (kod == null || hex.isEmpty) {
          _blad('niepoprawna sekwencja \\u{...}', i, zamkniecie + 1);
        }
        return (String.fromCharCode(kod), zamkniecie + 1 - i);
      default:
        _blad('nieznana sekwencja ucieczki', i, i + 2);
    }
  }
}
```

</details>

Zapisz go jako `lib/scena/lekser.dart`.

> **Pułapka:** sekwencja `\u{...}` dopuszcza do sześciu cyfr szesnastkowych, czyli więcej niż maksymalny punkt kodowy U+10FFFF. Ten lekser sprawdza tylko, czy to poprawna liczba szesnastkowa. To za mało: w module [5.1](../05-testowanie/01-testowanie-parserow.md) fuzzer pokaże, dla jakich wartości ten kod rzuca `RangeError`, i tam go poprawimy.

---

## 5. Lekser w działaniu

Tokeny wypisujemy razem z pozycją `linia:kolumna`, liczoną z `MapaLinii` dopiero przy wypisywaniu.

```dart
import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/zrodlo.dart';

void main() {
  const zrodlo = r'''
// komentarz
let r = 1.5e0;
sphere kula { srodek: (0, r * 2, -5); etykieta: "A\"B\" \u{1F535}"; }
v.x 1.x
''';
  final mapa = MapaLinii(zrodlo);
  for (final t in Lekser(zrodlo).wszystkie()) {
    final (linia, kolumna) = mapa.pozycja(t.start);
    final tekst = zrodlo.substring(t.start, t.koniec);
    print('$linia:$kolumna'.padRight(6) +
        t.rodzaj.name.padRight(14) +
        (t.wartosc == null ? '' : '${t.wartosc}'.padRight(10)) +
        (t.wartosc is String && t.wartosc != tekst ? '  (w źródle: $tekst)' : ''));
  }
}
// Oczekiwane wyjście:
// 2:1   kwLet
// 2:5   identyfikator r
// 2:7   rowna
// 2:9   liczba        1.5
// 2:14  srednik
// 3:1   kwSphere
// 3:8   identyfikator kula
// 3:13  lKlamra
// 3:15  identyfikator srodek
// 3:21  dwukropek
// 3:23  lNawias
// 3:24  liczba        0.0
// 3:25  przecinek
// 3:27  identyfikator r
// 3:29  gwiazdka
// 3:31  liczba        2.0
// 3:32  przecinek
// 3:34  minus
// 3:35  liczba        5.0
// 3:36  pNawias
// 3:37  srednik
// 3:39  identyfikator etykieta
// 3:47  dwukropek
// 3:49  napis         A"B" 🔵     (w źródle: "A\"B\" \u{1F535}")
// 3:67  srednik
// 3:69  pKlamra
// 4:1   identyfikator v
// 4:2   kropka
// 4:3   identyfikator x
// 4:5   liczba        1.0
// 4:6   kropka
// 4:7   identyfikator x
// 5:1   koniec
```

W linii 4 źródła `v.x` daje identyfikator, kropkę i identyfikator, a `1.x` — liczbę, kropkę i identyfikator. Napis w tokenie ma już rozwinięte ucieczki (`\"` i `\u{1F535}`), a jego zakres w źródle obejmuje cudzysłowy.

### Błędy leksykalne

Każdy błąd ma offset w źródle i zakres. Dzięki dziedziczeniu po `FormatException` samo `print(e)` pokazuje linię z daszkiem:

```dart
import 'package:parsowanie/scena/lekser.dart';

void main() {
  for (final zrodlo in [
    'let a = 12abc;',
    'let b = 1e+;',
    'let c = "bez końca\nlet d = 1;',
    'let e = "zła \\q ucieczka";',
    'let f = 2 # 3;',
    '/* niezamknięty',
  ]) {
    try {
      Lekser(zrodlo).wszystkie();
    } on FormatException catch (e) {
      print(e);
    }
  }
}
// Oczekiwane wyjście:
// FormatException: niepoprawna liczba (at character 9)
// let a = 12abc;
//         ^
//
// FormatException: brak cyfr wykładnika (at character 9)
// let b = 1e+;
//         ^
//
// FormatException: niezakończony napis (at character 9)
// let c = "bez końca
//         ^
//
// FormatException: nieznana sekwencja ucieczki (at character 14)
// let e = "zła \q ucieczka";
//              ^
//
// FormatException: nieoczekiwany znak "#" (at character 11)
// let f = 2 # 3;
//           ^
//
// FormatException: niezakończony komentarz (at character 1)
// /* niezamknięty
// ^
```

Komunikat `FormatException` mówi `character`, a liczy jednostki kodu od 1 — tak jak nasza `MapaLinii`. Własny format (z podkreśleniem całego tokenu, numerem linii na marginesie i po polsku) zbudujemy w module [1.4](04-bledy.md).

---

## 6. Ile kosztuje lekser naiwny

Porównanie leksera z dwoma popularnymi skrótami:

- **naiwny**: `s[i]` (jednoznakowy `String` na każdy znak), `RegExp.hasMatch` na każdym znaku, sklejanie tokenu przez `+=`;
- **jeden RegExp**: duże wyrażenie z alternatywami dopasowywane od bieżącej pozycji przez `matchAsPrefix` — rozsądny kompromis, często spotykany w prototypach.

Wejście to wygenerowana scena: 40 000 par linii `let` i `sphere`, ok. 4,5 mln jednostek kodu. Zapisz program jako `bin/lekser_pomiar.dart`.

```dart
import 'package:parsowanie/scena/lekser.dart';

String scena(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b.writeln('let r$i = ${i * 0.5} * 2.0e-1; // promień');
    b.writeln('sphere kula$i { srodek: (r$i, ${i % 7}, -5.25); etykieta: "kula $i"; }');
  }
  return b.toString();
}

/// Naiwnie: znak po znaku jako String, RegExp na każdy znak, sklejanie `+=`.
List<String> naiwny(String s) {
  final cyfra = RegExp(r'[0-9.]');
  final litera = RegExp(r'[A-Za-z_0-9]');
  final tokeny = <String>[];
  var i = 0;
  while (i < s.length) {
    final ch = s[i];
    if (ch == ' ' || ch == '\n') {
      i++;
    } else if (ch == '/' && s[i + 1] == '/') {
      while (s[i] != '\n') {
        i++;
      }
    } else {
      var tekst = '';
      if (cyfra.hasMatch(ch)) {
        while (cyfra.hasMatch(s[i])) {
          tekst += s[i++];
        }
      } else if (litera.hasMatch(ch)) {
        while (litera.hasMatch(s[i])) {
          tekst += s[i++];
        }
      } else if (ch == '"') {
        i++;
        while (s[i] != '"') {
          tekst += s[i++];
        }
        i++;
      } else {
        tekst = ch;
        i++;
      }
      tokeny.add(tekst);
    }
  }
  return tokeny;
}

/// Jeden RegExp z alternatywami, dopasowywany od bieżącej pozycji.
final _wzorzec = RegExp(
  r'\s+|//[^\n]*|([A-Za-z_]\w*)|(\d+(?:\.\d+)?(?:[eE][+-]?\d+)?)'
  r'|("[^"\n]*")|([(){},;:=+\-*/^.])',
);

List<String> regexowy(String s) {
  final tokeny = <String>[];
  var i = 0;
  while (i < s.length) {
    final m = _wzorzec.matchAsPrefix(s, i);
    if (m == null) throw FormatException('nieoczekiwany znak', s, i);
    if (m[1] ?? m[2] ?? m[3] ?? m[4] case final t?) tokeny.add(t);
    i = m.end;
  }
  return tokeny;
}

void main() {
  final zrodlo = scena(40000);
  print('źródło: ${(zrodlo.length / 1e6).toStringAsFixed(1)} mln jednostek kodu');
  for (final (nazwa, f) in [
    ('naiwny', () => naiwny(zrodlo).length),
    ('RegExp', () => regexowy(zrodlo).length),
    ('Lekser', () => Lekser(zrodlo).wszystkie().length - 1),
  ]) {
    f(); // rozgrzewka
    final zegar = Stopwatch()..start();
    final n = f();
    final ms = zegar.elapsedMilliseconds;
    print('$nazwa: $n tokenów, $ms ms');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// źródło: 4.5 mln jednostek kodu
// naiwny: 1160000 tokenów, 1456 ms
// RegExp: 1040000 tokenów, 2306 ms
// Lekser: 1040000 tokenów, 288 ms
```

Naiwny wariant nawet nie rozpoznaje wykładnika (`2.0e-1` to dla niego cztery tokeny, stąd inna liczba tokenów), a i tak jest wyraźnie wolniejszy. Po kompilacji AOT proporcje są inne: przewaga nad wariantem naiwnym rośnie, a nad wariantem z `RegExp` maleje. Dlatego mierz w takim trybie, w jakim program będzie działał:

```console
$ dart compile exe bin/lekser_pomiar.dart -o lekser_pomiar
Generated: /sciezka/parsowanie/lekser_pomiar
$ ./lekser_pomiar
źródło: 4.5 mln jednostek kodu
naiwny: 1160000 tokenów, 2099 ms
RegExp: 1040000 tokenów, 1761 ms
Lekser: 1040000 tokenów, 296 ms
```

Wariant z jednym `RegExp` zachowuje się różnie w zależności od trybu. W JIT (`dart run`) jest wolniejszy nawet od naiwnego leksera (2306 ms wobec 1456 ms), a wyprzedza go dopiero po kompilacji AOT (1761 ms wobec 2099 ms). Jego zaletą jest więc zwięzłość kodu, a nie szybkość. Ręczny lekser jest najszybszy w obu trybach.

Gdzie idzie czas w naszym lekserze? Głównie w alokacjach: obiekt `Token`, `substring` identyfikatora, `double.parse` z `substring`. Jak to zmierzyć profilerem zamiast zgadywać — pokazuje część 4 o wydajności. Reguły, które z tego wynikają:

- **Nie alokuj per znak.** Żadnych `s[i]`, `split('')`, `+=` w pętli po znakach.
- **Nie uruchamiaj `RegExp` per znak.** Jeden `RegExp` na token (`matchAsPrefix`) jest akceptowalny w prototypie, ale wciąż kilka razy wolniejszy od ręcznej pętli.
- **Alokuj raz na token, i to tylko to, co potrzebne.** Interpunkcja nie potrzebuje `substring`, jej treść wynika z rodzaju tokenu.

---

## 7. Tokeny bez alokacji: extension type

Gdy tokenów są miliony, a większość nigdy nie będzie oglądana z bliska (np. kolorowanie składni), można je spakować w jedną liczbę i trzymać w `Int64List`. Extension type (moduł [9.2, część 1](../../01-jezyk/09-libraries/02-extensions.md)) daje nad taką liczbą nazwane pola i metody bez dodatkowego obiektu:

```dart
import 'dart:typed_data';

import 'package:parsowanie/scena/lekser.dart';

/// Token spakowany w 64 bitach: 8 bitów rodzaju, 32 bity startu, 24 bity długości.
extension type const TokenP._(int _bity) {
  TokenP(Rodzaj r, int start, int dlugosc)
      : assert(dlugosc < 1 << 24),
        _bity = r.index | start << 8 | dlugosc << 40;

  Rodzaj get rodzaj => Rodzaj.values[_bity & 0xFF];
  int get start => (_bity >> 8) & 0xFFFFFFFF;
  int get koniec => start + (_bity >> 40);
  int get bity => _bity;
}

void main() {
  const zrodlo = 'sphere kula { promien: 2.5; }';
  final tokeny = Lekser(zrodlo).wszystkie();

  // 8 bajtów na token w jednym ciągłym buforze, bez obiektów.
  final spakowane = Int64List(tokeny.length);
  for (final (i, t) in tokeny.indexed) {
    spakowane[i] = TokenP(t.rodzaj, t.start, t.koniec - t.start).bity;
  }

  for (final bity in spakowane) {
    final t = TokenP._(bity);
    print('${t.rodzaj.name.padRight(14)}"${zrodlo.substring(t.start, t.koniec)}"');
  }
  print('bajty: ${spakowane.lengthInBytes}, tokeny: ${spakowane.length}');
}
// Oczekiwane wyjście:
// kwSphere      "sphere"
// identyfikator "kula"
// lKlamra       "{"
// identyfikator "promien"
// dwukropek     ":"
// liczba        "2.5"
// srednik       ";"
// pKlamra       "}"
// koniec        ""
// bajty: 72, tokeny: 9
```

Wartość liczby czy treść napisu odtwarzasz wtedy z zakresu dopiero na żądanie. W tej części zostajemy przy klasie `Token` — ale to dobry wzorzec, gdy lekser ma działać jako indeks dla edytora.

> **Pułapka:** extension type istnieje tylko w czasie kompilacji. `TokenP` w czasie działania to zwykły `int`, więc `List<TokenP>` to w rzeczywistości zwykła `List<int>` — lista referencji, w której wartości spoza zakresu małych liczb całkowitych (*Smi*) są opakowywane (*boxed*) na stercie. Zwarty bufor 8 bajtów na token daje dopiero `Int64List`.

> **W aplikacji graficznej:** lekser to dobre miejsce na wczesną decyzję „czy to w ogóle nasz plik”. Sprawdzenie pierwszych tokenów (np. czy plik zaczyna się od `let`/`material`/komentarza) zanim uruchomisz cały potok pozwala szybko odrzucić przypadkowo wybrany plik binarny z czytelnym komunikatem zamiast tysięcy błędów.

## Ściągawka

| Element | W Darcie | Na co uważać |
|---------|--------|--------------|
| bieżący znak | `zrodlo.codeUnitAt(i)` → `int` | `zrodlo[i]` alokuje jednoznakowy `String` |
| podgląd (*lookahead*) | `_znak(i + 1)` zwracające `-1` za końcem | bez strażnika — `RangeError` na końcu pliku |
| rodzaj tokenu | `enum` z polem `opis` | opis przyda się w komunikatach „oczekiwano …” |
| token | `final class` z `start`/`koniec` | linia i kolumna liczone leniwie, nie w tokenie |
| słowa kluczowe | `const` mapa `String → Rodzaj` | jedno `substring` na identyfikator |
| liczby | skanuj zakres, potem `double.parse` raz | `1.x` to liczba, kropka, identyfikator |
| napisy | szybka ścieżka bez `StringBuffer` | `StringBuffer` dopiero przy pierwszym `\` |
| błąd | `throw FormatException(msg, zrodlo, offset)` | `toString()` sam narysuje linię i daszek |

---

## Podsumowanie

1. Lekser skanuje `codeUnitAt` i decyduje po bieżącym znaku, czasem z podglądem o jeden–dwa znaki (`_znak(i + 1)` z `-1` za końcem).
2. Token to rodzaj, zakres `[start, koniec)` i opcjonalna wartość. Linię i kolumnę liczysz leniwie.
3. Minus nie należy do liczby; `1.x` to liczba, kropka i identyfikator; `12abc` to błąd.
4. Słowa kluczowe rozpoznawaj po całym identyfikatorze, przez stałą mapę.
5. Napisy: szybka ścieżka `substring`, `StringBuffer` dopiero przy pierwszej ucieczce.
6. `BladSkladni extends FormatException` pozwala łapać błąd tak jak każdy inny błąd formatu i dziedziczy formatowanie pozycji.
7. Naiwny lekser (jednoznakowe `String`, `RegExp` per znak, `+=`) jest kilkukrotnie wolniejszy; jeden `RegExp` z `matchAsPrefix` daje zwięzły kod do prototypów, ale nie szybkość: w JIT bywa wolniejszy nawet od naiwnego wariantu.
8. Spakowane tokeny w `Int64List` + extension type — gdy tokenów są miliony.

---

## Ćwiczenia

### Ćwiczenie 1: Kropki i liczby (Przewidź wynik)

Jakie tokeny (rodzaj i wartość) wyprodukuje lekser dla poniższego wejścia?

```dart
import 'package:parsowanie/scena/lekser.dart';

void main() {
  for (final t in Lekser('a.b 2.5.x 3e2 letx-1').wszystkie()) {
    print(t);
  }
}
// Oczekiwane wyjście:
// identyfikator(a)@0
// kropka@1
// identyfikator(b)@2
// liczba(2.5)@4
// kropka@7
// identyfikator(x)@8
// liczba(300.0)@10
// identyfikator(letx)@14
// minus@18
// liczba(1.0)@19
// koniec@20
```

<details><summary>Odpowiedź</summary>

`a.b` to identyfikator, kropka, identyfikator. `2.5.x`: liczba `2.5` (po pierwszej kropce jest cyfra), potem kropka (po drugiej kropce jest `x`) i identyfikator. `3e2` to `300.0`. `letx` nie jest słowem kluczowym `let`, tylko identyfikatorem, a `-1` to minus i liczba `1`. Liczby w `toString()` tokenu mają postać `double`.

</details>

### Ćwiczenie 2: Zjedzony separator (Znajdź błąd)

Ten fragment leksera ma zwracać zakres liczby całkowitej zaczynającej się od `start`. Dla `12,34` zwraca `(0, 3)` zamiast `(0, 2)`. Dlaczego?

```dart
bool cyfra(int c) => c >= 0x30 && c <= 0x39;

(int, int) liczba(String s, int start) {
  var i = start;
  while (i < s.length && cyfra(s.codeUnitAt(i++))) {}
  return (start, i);
}

void main() {
  print(liczba('12,34', 0));
  print(liczba('7', 0));
}
// Oczekiwane wyjście:
// (0, 3)
// (0, 1)
```

<details><summary>Odpowiedź</summary>

`i++` w warunku zwiększa `i` także wtedy, gdy znak **nie** jest cyfrą — pętla kończy się, ale przecinek jest już „zjedzony”. Na końcu napisu (`'7'`) błąd się nie ujawnia, bo pętlę przerywa warunek długości. To błąd o jeden (*off-by-one*): sprawdzaj znak, a przesuwaj się dopiero po udanym sprawdzeniu.

```dart
bool cyfra(int c) => c >= 0x30 && c <= 0x39;

(int, int) liczba(String s, int start) {
  var i = start;
  while (i < s.length && cyfra(s.codeUnitAt(i))) {
    i++;
  }
  return (start, i);
}

void main() {
  print(liczba('12,34', 0));
  print(liczba('7', 0));
}
// Oczekiwane wyjście:
// (0, 2)
// (0, 1)
```

</details>

### Ćwiczenie 3: Słowa z napisu (Przepisz idiomatycznie)

Funkcja wyciąga identyfikatory z tekstu. Przepisz ją bez `s[i]`, bez `RegExp` per znak i bez `+=`.

```dart
List<String> identyfikatory(String s) {
  final litera = RegExp(r'[A-Za-z_]');
  final wynik = <String>[];
  var biezacy = '';
  for (var i = 0; i < s.length; i++) {
    if (litera.hasMatch(s[i])) {
      biezacy += s[i];
    } else if (biezacy.isNotEmpty) {
      wynik.add(biezacy);
      biezacy = '';
    }
  }
  if (biezacy.isNotEmpty) wynik.add(biezacy);
  return wynik;
}

void main() {
  print(identyfikatory('kolor: rgb(1, 0, 0); polysk_max'));
}
// Oczekiwane wyjście:
// [kolor, rgb, polysk_max]
```

<details><summary>Rozwiązanie referencyjne</summary>

Zapamiętujemy początek identyfikatora i robimy jedno `substring` na jego końcu.

```dart
bool litera(int c) =>
    (c >= 0x61 && c <= 0x7A) || (c >= 0x41 && c <= 0x5A) || c == 0x5F;

List<String> identyfikatory(String s) {
  final wynik = <String>[];
  var start = -1; // -1: nie jesteśmy w identyfikatorze
  for (var i = 0; i <= s.length; i++) {
    final jest = i < s.length && litera(s.codeUnitAt(i));
    if (jest && start < 0) {
      start = i;
    } else if (!jest && start >= 0) {
      wynik.add(s.substring(start, i));
      start = -1;
    }
  }
  return wynik;
}

void main() {
  print(identyfikatory('kolor: rgb(1, 0, 0); polysk_max'));
}
// Oczekiwane wyjście:
// [kolor, rgb, polysk_max]
```

Pętla do `i <= s.length` obsługuje identyfikator kończący się na końcu napisu bez osobnego kodu po pętli.

</details>

### Ćwiczenie 4: Liczby szesnastkowe i separatory (Zadanie)

Napisz funkcję `(double, int) skanujLiczbe(String s, int start)` — rozszerzony skaner liczb, który zwraca wartość i offset końca. Ma obsługiwać:

- liczby szesnastkowe `0x1F` (tylko całkowite, cyfry `0-9a-fA-F`, co najmniej jedna),
- separator `_` między cyframi: `1_000_000`, `0xFF_FF` (nie na początku, nie na końcu, nie podwójny),
- dotychczasowe liczby dziesiętne z częścią ułamkową i wykładnikiem.

Błędy zgłaszaj jako `FormatException(komunikat, s, offset)`.

| Wejście | Wynik |
|---------|-------|
| `0x1F` | `(31.0, 4)` |
| `1_000.5` | `(1000.5, 7)` |
| `0xFF_FF;` | `(65535.0, 7)` |
| `1__0` | błąd |
| `0x` | błąd |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
bool cyfra(int c) => c >= 0x30 && c <= 0x39;
bool hex(int c) =>
    cyfra(c) || (c >= 0x61 && c <= 0x66) || (c >= 0x41 && c <= 0x46);

(double, int) skanujLiczbe(String s, int start) {
  int znak(int i) => i < s.length ? s.codeUnitAt(i) : -1;

  /// Ciąg cyfr z pojedynczymi `_` pomiędzy; zwraca koniec.
  int cyfry(int i, bool Function(int) czyCyfra) {
    if (!czyCyfra(znak(i))) throw FormatException('oczekiwano cyfry', s, i);
    while (true) {
      while (czyCyfra(znak(i))) {
        i++;
      }
      if (znak(i) != 0x5F) return i; // nie '_'
      if (!czyCyfra(znak(i + 1))) {
        throw FormatException('"_" musi stać między cyframi', s, i);
      }
      i++;
    }
  }

  String bezPodkreslen(int a, int b) => s.substring(a, b).replaceAll('_', '');

  if (znak(start) == 0x30 && (znak(start + 1) | 0x20) == 0x78) {
    // 0x / 0X
    final koniec = cyfry(start + 2, hex);
    final wartosc = int.parse(bezPodkreslen(start + 2, koniec), radix: 16);
    return (wartosc.toDouble(), koniec);
  }
  var i = cyfry(start, cyfra);
  if (znak(i) == 0x2E && cyfra(znak(i + 1))) i = cyfry(i + 1, cyfra);
  if ((znak(i) | 0x20) == 0x65) {
    // e / E
    var j = i + 1;
    if (znak(j) == 0x2B || znak(j) == 0x2D) j++;
    i = cyfry(j, cyfra);
  }
  return (double.parse(bezPodkreslen(start, i)), i);
}

void main() {
  for (final s in ['0x1F', '1_000.5', '0xFF_FF;', '2.5e-1', '1__0', '0x', '7_']) {
    try {
      print('$s → ${skanujLiczbe(s, 0)}');
    } on FormatException catch (e) {
      print('$s → błąd: ${e.message} (offset ${e.offset})');
    }
  }
}
// Oczekiwane wyjście:
// 0x1F → (31.0, 4)
// 1_000.5 → (1000.5, 7)
// 0xFF_FF; → (65535.0, 7)
// 2.5e-1 → (0.25, 6)
// 1__0 → błąd: "_" musi stać między cyframi (offset 1)
// 0x → błąd: oczekiwano cyfry (offset 2)
// 7_ → błąd: "_" musi stać między cyframi (offset 1)
```

Operacja `| 0x20` zamienia wielką literę ASCII na małą (`X` → `x`, `E` → `e`), dzięki czemu jedno porównanie obsługuje obie wielkości. `replaceAll('_', '')` alokuje tylko wtedy, gdy podkreślenia faktycznie są — w zwykłym przypadku Dart zwraca ten sam napis. Bardzo długi literał szesnastkowy (powyżej 64 bitów) kończy się `FormatException` z samego `int.parse`, bez pozycji w źródle; w docelowym lekserze zamień to na własny błąd z zakresem tokenu.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [0.1 Parsowanie w Darcie w pigułce](../00-start/01-w-pigulce.md) · **Następny moduł:** [1.2 Parser rekurencyjny zstępujący](02-parser-rekurencyjny.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
