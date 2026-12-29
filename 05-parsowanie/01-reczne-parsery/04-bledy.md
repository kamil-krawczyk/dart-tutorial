---
id: "1.4"
title: "Błędy i ich raportowanie"
difficulty: "advanced"
section: "01-reczne-parsery"
prerequisites:
  - "Parsowanie Pratta"
  - "Wyjątki i obsługa błędów"
  - "Testowanie z package:test"
---

# 1.4 Błędy i ich raportowanie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [1.3 Parsowanie Pratta](03-pratt.md), [Wyjątki i obsługa błędów](../../01-jezyk/04-errors/01-exceptions.md), [Testowanie z package:test](../../01-jezyk/11-testing/01-testing.md)
- **Cele nauki:**
  1. Formatować błąd w stylu kompilatora: plik, linia, kolumna, fragment źródła i podkreślenie `^^^` całego tokenu — z poprawną obsługą tabulatorów i `\r\n`.
  2. Zgłaszać błąd w miejscu, w którym człowiek go szuka (brakujący `;` na końcu poprzedniej linii), i z listą oczekiwanych tokenów.
  3. Zbierać wiele błędów w jednym przebiegu: odporny lekser, tryb paniki, punkty synchronizacji, tłumienie kaskad, gwarancja postępu.
  4. Testować komunikaty błędów tak samo starannie jak poprawne ścieżki.

---

Parser, który odrzuca poprawne dane, zauważysz od razu. Parser, który na błędne dane odpowiada „FormatException at offset 1834”, zostawia użytkownika bez wskazówki, co poprawić. Dobry komunikat mówi **gdzie** (plik:linia:kolumna i podkreślenie), **co** (czego oczekiwano, co jest) i — jeśli się da — **dlaczego**. Dobry parser zgłasza **wszystkie** niezależne błędy naraz, ale nie zalewa użytkownika kaskadą pozornych błędów wywołanych jednym prawdziwym.

Typowy przykład to brakujący średnik. Parser zauważa go dopiero na następnym słowie, czyli często linię dalej, i tam wskazuje błąd. Użytkownik patrzy na poprawną linię i nie rozumie, o co chodzi. Poprawisz pierwszy błąd, uruchomisz ponownie i zobaczysz drugi, potem trzeci, a każda taka runda kosztuje czas. W odwrotną stronę też można przesadzić: jeden zgubiony nawias i ekran zapełnia się dziesiątkami komunikatów, z których prawdziwy jest tylko pierwszy.

---

Komunikaty to przy tym kod jak każdy inny. Bez testów przesunięcie pozycji o jeden token przy następnej przeróbce parsera przejdzie niezauważone, dlatego ostatnia sekcja pokazuje, jak je sprawdzać.

## 1. Anatomia komunikatu

Kompilatory (Dart, Rust, clang) doszły do bardzo podobnego formatu:

```text
scena.txt:9:11: błąd: oczekiwano: ";" albo operator; jest: liczba "2"
  |
9 | let x = 1 2;
  |           ^
```

| Część | Po co |
|-------|-------|
| `scena.txt:9:11:` | edytory i terminale rozpoznają ten wzorzec i robią z niego link |
| `błąd:` | waga (błąd, ostrzeżenie, uwaga) — łatwo filtrować |
| `oczekiwano: …; jest: …` | co parser chciał zobaczyć i co zobaczył |
| linia źródła z numerem | kontekst bez otwierania pliku |
| `^` pod tokenem | miejsce w linii; przy dłuższym tokenie `^^^` pod całym |

`FormatException.toString()` (moduł [1.1](01-lekser.md)) robi część tej pracy, ale podkreśla zawsze jeden znak, nie zna nazwy pliku i mówi po angielsku. Dlatego piszemy własny formatter.

---

## 2. Formatowanie z podkreśleniem

Sam numer znaku w pliku nie wystarcza. Trzeba znaleźć linię, wyciąć ją ze źródła i ustawić daszki dokładnie pod błędnym fragmentem. To kilkadziesiąt linii kodu, z czego większość obsługuje przypadki brzegowe.

```dart
// plik: lib/scena/format_bledu.dart
import 'dart:math' as math;

import 'zrodlo.dart';

/// Formatuje błąd w stylu kompilatora:
///
///     scena.txt:2:12: błąd: brakuje ";"
///        |
///      2 | let r = 1.5
///        |            ^
String formatujBlad(BladSkladni b, {String plik = 'wejście', MapaLinii? mapa}) {
  final zrodlo = b.source;
  mapa ??= MapaLinii(zrodlo);
  final (linia, kolumna) = mapa.pozycja(b.offset);
  final poczatek = mapa.poczatekLinii(linia);
  var koniecLinii = linia < mapa.liczbaLinii
      ? mapa.poczatekLinii(linia + 1) -
            1 // bez '\n'
      : zrodlo.length;
  if (koniecLinii > poczatek && zrodlo.codeUnitAt(koniecLinii - 1) == 0x0D) {
    koniecLinii--; // '\r' z końców linii CRLF
  }
  final tekst = zrodlo.substring(poczatek, koniecLinii);

  // Zakres podkreślenia przycięty do bieżącej linii, co najmniej 1 znak.
  final od = b.offset - poczatek;
  final doKonca = math.min(b.koniec, koniecLinii) - poczatek;
  String rozwin(String s) => s.replaceAll('\t', '    ');
  final wciecie = rozwin(tekst.substring(0, math.min(od, tekst.length))).length;
  final szerokosc = od >= tekst.length
      ? 1 // błąd na końcu linii albo pliku
      : math.max(1, rozwin(tekst.substring(od, math.max(od, doKonca))).length);

  final numer = '$linia';
  final margines = ' ' * numer.length;
  return '$plik:$linia:$kolumna: błąd: ${b.message}\n'
      '$margines |\n'
      '$numer | ${rozwin(tekst)}\n'
      '$margines | ${' ' * wciecie}${'^' * szerokosc}';
}
```

Zapisz jako `lib/scena/format_bledu.dart`. Trzy szczegóły, o których naiwna wersja zwykle zapomina:

- **Tabulatory.** Terminal rozwija tabulator do kilku kolumn, więc daszki liczone w znakach „uciekają” w lewo. Rozwijamy tabulatory na stałe 4 spacje — **i w linii, i w odstępie przed daszkami** — wtedy wyrównanie jest poprawne niezależnie od ustawień terminala.
- **`\r\n`.** W pliku z końcami linii CRLF (częstymi w danych eksportowanych przez narzędzia z Windows, ale też w protokołach tekstowych) linia kończy się na `\r`. Wypisany `\r` cofa kursor na początek linii i zamazuje wydruk; trzeba go odciąć.
- **Błąd na końcu linii lub pliku** (brakujący średnik) — zakres jest pusty albo wychodzi poza linię. Rysujemy wtedy jeden daszek tuż za ostatnim znakiem.

```dart
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/zrodlo.dart';

void main() {
  // Tabulator przed błędem: daszki muszą uwzględnić rozwinięcie.
  print(formatujBlad(
    BladSkladni('nieznana właściwość', 'sphere s {\n\tpromyk: 2;\n}', 12, koniec: 18),
  ));
  // Koniec linii CRLF (\r\n) i błąd na końcu linii.
  print(formatujBlad(BladSkladni('brakuje ";"', 'let a = 1\r\nlet b = 2;', 9)));
  // Błąd na samym końcu pliku.
  print(formatujBlad(BladSkladni('niezakończony blok', 'box b {', 7)));
  // Zakres przekraczający linię: podkreślamy do końca linii.
  print(formatujBlad(
    BladSkladni('niezakończony napis', 'let s = "abc\ndef";', 8, koniec: 16),
  ));
}
// Oczekiwane wyjście:
// wejście:2:2: błąd: nieznana właściwość
//   |
// 2 |     promyk: 2;
//   |     ^^^^^^
// wejście:1:10: błąd: brakuje ";"
//   |
// 1 | let a = 1
//   |          ^
// wejście:1:8: błąd: niezakończony blok
//   |
// 1 | box b {
//   |        ^
// wejście:1:9: błąd: niezakończony napis
//   |
// 1 | let s = "abc
//   |         ^^^^
```

> **Pułapka:** kolumna w jednostkach kodu UTF-16 nie zawsze odpowiada kolumnie na ekranie. Polskie litery są w porządku (1 jednostka = 1 kolumna), większość emoji też (2 jednostki i zwykle 2 kolumny), ale znaki CJK zajmują 1 jednostkę i 2 kolumny, a znaki łączące (np. `e` + U+0301) — 1 jednostkę i 0 kolumn. Pełne wyrównanie wymaga tablic szerokości Unicode (East Asian Width) i podziału na grafemy (`package:characters`). Dla DSL-a z identyfikatorami ASCII zwykle nie warto — ale wiedz, skąd się bierze przesunięty daszek w komentarzu z japońskim tekstem.

---

## 3. Odporny lekser, odporny parser

Parser z modułów 1.2–1.3 zatrzymuje się na pierwszym błędzie. W edytorze czy narzędziu wsadowym chcesz zobaczyć **wszystkie** błędy naraz. Potrzebne są trzy mechanizmy:

1. **Odporny lekser**: błąd leksykalny zapisz, przeskocz zły fragment (`lekser.pozycja = e.koniec`) i skanuj dalej.
2. **Tryb paniki** (*panic mode*): gdy parser trafi na błąd, zapisz go i pomijaj tokeny aż do **punktu synchronizacji** — miejsca, od którego parsowanie może ruszyć od nowa. U nas: za średnikiem albo przed słowem kluczowym rozpoczynającym instrukcję.
3. **Tłumienie kaskad**: jeden prawdziwy błąd często powoduje kolejne „pozorne” błędy. Zgłaszamy tylko pierwszy błąd w danej instrukcji i pomijamy błędy parsera w instrukcji, w której lekser już coś zgłosił.

Do tego dwie poprawki jakości komunikatów:

- **Brakujący terminator** (`;`, `)`, `}`) zgłaszamy tuż za poprzednim tokenem, jeśli bieżący token jest już w innej linii. Parser zauważa brak średnika dopiero na początku następnej instrukcji, ale człowiek szuka go na końcu poprzedniej linii.
- **Zbiór oczekiwanych tokenów**: każde `czy(r)` notuje, że na tej pozycji mógł stać `r`. Gdy `oczekuj` zawodzi, komunikat wymienia wszystkie sprawdzone możliwości. Operatory grupujemy w jedno słowo „operator”, żeby lista nie była dłuższa od linii.

Plik `lib/scena/odporny.dart` składa się z trzech części: funkcji `tokenizujOdpornie` (odporny lekser), klasy `ParserOdporny`, która dziedziczy z `ParserScenyPratt` i nadpisuje `czy`, `oczekuj`, `scena` oraz `instrukcja`, i funkcji `analizuj`, która spina całość. Poniżej fragmenty w kolejności z pliku.

Odporny lekser łapie `BladSkladni`, zapisuje go i przestawia pozycję za zły fragment. `math.max(..., e.offset + 1)` pilnuje, żeby lekser przesunął się co najmniej o jeden znak:

```dart nocheck
    try {
      final t = lekser.nastepny();
      tokeny.add(t);
      if (t.rodzaj == Rodzaj.koniec) return tokeny;
    } on BladSkladni catch (e) {
      bledy.add(e);
      lekser.pozycja = math.max(
        e.koniec,
        e.offset + 1,
      ); // przeskocz zły fragment
    }
```

Zbiór oczekiwanych tokenów zbierają dwa nadpisania. `czy` notuje każdy sprawdzany rodzaj. `wyrazenieBp` notuje wszystkie operatory, bo pętla Pratta zakończyła się na bieżącym tokenie — mógł tu stać operator. `_notuj` czyści zbiór, gdy parser przejdzie do innego tokenu:

```dart nocheck
  @override
  bool czy(Rodzaj r) {
    _notuj([r]);
    return super.czy(r);
  }

  @override
  Wyr wyrazenieBp(int minBp) {
    final w = super.wyrazenieBp(minBp);
    // Pętla Pratta zakończyła się na tym tokenie: mógł tu stać operator.
    _notuj([Rodzaj.kropka, ...ParserScenyPratt.infiksy.keys]);
    return w;
  }
```

`oczekuj` buduje komunikat ze zbioru oczekiwanych. Dla `;`, `)` i `}` sprawdza, czy bieżący token stoi w innej linii niż koniec poprzedniego — wtedy błąd trafia tuż za poprzedni token:

```dart nocheck
  @override
  Token oczekuj(Rodzaj r) {
    if (super.czy(r)) return przesun();
    final oczekiwane = _opisOczekiwanych(r);
    // Brakujący terminator zgłaszamy tuż za poprzednim tokenem, jeśli
    // bieżący stoi już w innej linii — tam człowiek go szuka.
    if (indeks > 0 &&
        (r == Rodzaj.srednik || r == Rodzaj.pNawias || r == Rodzaj.pKlamra) &&
        mapa.pozycja(biezacy.start).$1 != mapa.pozycja(poprzedni.koniec).$1) {
      throw BladSkladni('brakuje ${r.opis}', zrodlo, poprzedni.koniec);
    }
    blad('oczekiwano: $oczekiwane; jest: ${opisz(biezacy)}');
  }
```

`_zapisz` tłumi kaskady: jeśli lekser zgłosił już błąd w tym samym fragmencie, błąd parsera jest zwykle jego skutkiem i nie trafia na listę. **Limit błędów** (domyślnie 20) chroni przed zalewem — plik binarny wczytany przez pomyłkę dałby tysiące błędów. W tej wersji limit działa jednak tylko dla błędów **parsera**: `tokenizujOdpornie` dopisuje błędy leksykalne bez ograniczeń, więc plik pełen nieznanych znaków i tak zwróci długą listę. W programie dla użytkowników dodaj taki sam limit w lekserze. Kod po stronie parsera:

```dart nocheck
  void _zapisz(BladSkladni e, int odTokenu) {
    final od = tokeny[odTokenu].start;
    // Błąd leksera w tym fragmencie prawie na pewno jest przyczyną — nie dubluj.
    if (bledy.any((b) => b.offset >= od && b.offset <= e.offset)) return;
    if (bledy.length < limit) bledy.add(e);
  }
```

Tryb paniki na poziomie instrukcji. Dwa szczegóły:

- **LL(2) przy synchronizacji.** `material` może zaczynać instrukcję (`material czerwony {`) albo być nazwą właściwości (`material: czerwony;`). Rozstrzyga token po słowie kluczowym — bez tego brakujący `:` w jednej właściwości zamieniał się w trzy błędy, a obiekt znikał z drzewa.
- **Gwarancja postępu.** Jeśli błąd wystąpił na pierwszym tokenie instrukcji (`indeks == start`), synchronizacja mogłaby wrócić w to samo miejsce — i parser kręciłby się w nieskończoność. Dlatego wtedy przesuwamy się o jeden token bezwarunkowo. Każda pętla odzyskiwania musi mieć taki bezpiecznik; zobacz ćwiczenie 2.

```dart nocheck
  /// Czy tu zaczyna się instrukcja? Słowo kluczowe może być też nazwą
  /// właściwości (`material: x;`), więc patrzymy o token dalej (LL(2)).
  bool get _poczatekInstrukcji =>
      _poczatkiInstrukcji.contains(biezacy.rodzaj) &&
      podglad(1).rodzaj == Rodzaj.identyfikator;

  /// Tryb paniki: pomijaj tokeny do `;` albo do początku instrukcji.
  void _synchronizujInstrukcje() {
    while (!super.czy(Rodzaj.koniec)) {
      if (_poczatekInstrukcji) return;
      if (przesun().rodzaj == Rodzaj.srednik) return;
    }
  }

  @override
  Scena scena() {
    final instrukcje = <Instr>[];
    while (!super.czy(Rodzaj.koniec) && bledy.length < limit) {
      final start = indeks;
      try {
        instrukcje.add(instrukcja());
      } on BladSkladni catch (e) {
        _zapisz(e, start);
        if (indeks == start) przesun(); // gwarancja postępu
        _synchronizujInstrukcje();
      }
    }
    return Scena(instrukcje);
  }
```

Wewnątrz obiektu `instrukcja` odzyskuje się drugi raz, na poziomie właściwości:

- **Odzyskiwanie na dwóch poziomach.** Błąd we właściwości nie unieważnia całego obiektu: synchronizujemy się do `;` wewnątrz bloku. Błąd w nagłówku instrukcji — do końca instrukcji.
- **Brak `}` nie wyrzuca obiektu.** Zgłaszamy błąd i zwracamy obiekt z właściwościami sparsowanymi do tej pory. Częściowe drzewo przydaje się dalej: edytor może podpowiadać nazwy, a walidacja zgłosić kolejne, niezależne problemy.

```dart nocheck
    while (!dopasuj(Rodzaj.pKlamra)) {
      if (super.czy(Rodzaj.koniec) || _poczatekInstrukcji) {
        // Zgłoś i zwróć to, co mamy — obiekt nie przepada w całości.
        final p = poprzedni;
        _zapisz(
          BladSkladni(
            'brakuje "}" zamykającego obiekt "$nazwa"',
            zrodlo,
            p.koniec,
          ),
          indeks,
        );
        return Obiekt(rodzaj, nazwa, wlasciwosci, start, p.koniec);
      }
      final poczatek = indeks;
      try {
        final t = nazwaWlasciwosci();
        oczekuj(Rodzaj.dwukropek);
        final w = wyrazenie();
        oczekuj(Rodzaj.srednik);
        wlasciwosci.add(
          Wlasciwosc(zrodlo.substring(t.start, t.koniec), w, t.start),
        );
      } on BladSkladni catch (e) {
        _zapisz(e, poczatek);
        if (indeks == poczatek) przesun();
        // Do końca właściwości albo bloku.
        while (!super.czy(Rodzaj.koniec) &&
            !super.czy(Rodzaj.pKlamra) &&
            !_poczatekInstrukcji) {
          if (przesun().rodzaj == Rodzaj.srednik) break;
        }
      }
    }
```

Na końcu `analizuj` zwraca drzewo (być może niepełne) i błędy posortowane według pozycji.

<details><summary>Pełny plik: <code>lib/scena/odporny.dart</code> (209 linii)</summary>

```dart
// plik: lib/scena/odporny.dart
import 'dart:math' as math;

import 'ast.dart';
import 'lekser.dart';
import 'pratt.dart';
import 'zrodlo.dart';

// ------------------------------------------------------- lekser odporny

/// Tokenizuje całe źródło; błędy leksykalne zbiera zamiast przerywać.
List<Token> tokenizujOdpornie(String zrodlo, List<BladSkladni> bledy) {
  final lekser = Lekser(zrodlo);
  final tokeny = <Token>[];
  while (true) {
    try {
      final t = lekser.nastepny();
      tokeny.add(t);
      if (t.rodzaj == Rodzaj.koniec) return tokeny;
    } on BladSkladni catch (e) {
      bledy.add(e);
      lekser.pozycja = math.max(
        e.koniec,
        e.offset + 1,
      ); // przeskocz zły fragment
    }
  }
}

// ------------------------------------------------------- parser odporny

/// Parser, który zgłasza wiele błędów: po błędzie synchronizuje się
/// do granicy instrukcji albo właściwości i parsuje dalej.
class ParserOdporny extends ParserScenyPratt {
  ParserOdporny(String zrodlo, {int limit = 20})
    : this._(zrodlo, <BladSkladni>[], limit);

  // Prywatny konstruktor: lista błędów musi istnieć, zanim powstaną tokeny.
  ParserOdporny._(String zrodlo, this.bledy, this.limit)
    : mapa = MapaLinii(zrodlo),
      super(zrodlo, tokenizujOdpornie(zrodlo, bledy));

  final List<BladSkladni> bledy;
  final int limit;
  final MapaLinii mapa;

  // ---- zbiór oczekiwanych tokenów na bieżącej pozycji

  final _oczekiwane = <Rodzaj>{};
  var _indeksOczekiwanych = -1;

  void _notuj(Iterable<Rodzaj> rodzaje) {
    if (indeks != _indeksOczekiwanych) {
      _oczekiwane.clear();
      _indeksOczekiwanych = indeks;
    }
    _oczekiwane.addAll(rodzaje);
  }

  @override
  bool czy(Rodzaj r) {
    _notuj([r]);
    return super.czy(r);
  }

  @override
  Wyr wyrazenieBp(int minBp) {
    final w = super.wyrazenieBp(minBp);
    // Pętla Pratta zakończyła się na tym tokenie: mógł tu stać operator.
    _notuj([Rodzaj.kropka, ...ParserScenyPratt.infiksy.keys]);
    return w;
  }

  String _opisOczekiwanych(Rodzaj r) {
    _notuj([r]);
    final operatory = {Rodzaj.kropka, ...ParserScenyPratt.infiksy.keys};
    final opisy = [
      for (final o in _oczekiwane)
        if (!operatory.contains(o)) o.opis,
      if (_oczekiwane.containsAll(operatory)) 'operator',
    ];
    return opisy.length == 1
        ? opisy.single
        : '${opisy.sublist(0, opisy.length - 1).join(', ')} albo ${opisy.last}';
  }

  @override
  Token oczekuj(Rodzaj r) {
    if (super.czy(r)) return przesun();
    final oczekiwane = _opisOczekiwanych(r);
    // Brakujący terminator zgłaszamy tuż za poprzednim tokenem, jeśli
    // bieżący stoi już w innej linii — tam człowiek go szuka.
    if (indeks > 0 &&
        (r == Rodzaj.srednik || r == Rodzaj.pNawias || r == Rodzaj.pKlamra) &&
        mapa.pozycja(biezacy.start).$1 != mapa.pozycja(poprzedni.koniec).$1) {
      throw BladSkladni('brakuje ${r.opis}', zrodlo, poprzedni.koniec);
    }
    blad('oczekiwano: $oczekiwane; jest: ${opisz(biezacy)}');
  }

  // ---- odzyskiwanie

  /// Zapisuje błąd parsera, tłumiąc kaskady. [odTokenu] to indeks tokenu,
  /// od którego zaczęła się bieżąca instrukcja albo właściwość.
  void _zapisz(BladSkladni e, int odTokenu) {
    final od = tokeny[odTokenu].start;
    // Błąd leksera w tym fragmencie prawie na pewno jest przyczyną — nie dubluj.
    if (bledy.any((b) => b.offset >= od && b.offset <= e.offset)) return;
    if (bledy.length < limit) bledy.add(e);
  }

  static const _poczatkiInstrukcji = {
    Rodzaj.kwLet,
    Rodzaj.kwMaterial,
    Rodzaj.kwSphere,
    Rodzaj.kwBox,
    Rodzaj.kwPlane,
  };

  /// Czy tu zaczyna się instrukcja? Słowo kluczowe może być też nazwą
  /// właściwości (`material: x;`), więc patrzymy o token dalej (LL(2)).
  bool get _poczatekInstrukcji =>
      _poczatkiInstrukcji.contains(biezacy.rodzaj) &&
      podglad(1).rodzaj == Rodzaj.identyfikator;

  /// Tryb paniki: pomijaj tokeny do `;` albo do początku instrukcji.
  void _synchronizujInstrukcje() {
    while (!super.czy(Rodzaj.koniec)) {
      if (_poczatekInstrukcji) return;
      if (przesun().rodzaj == Rodzaj.srednik) return;
    }
  }

  @override
  Scena scena() {
    final instrukcje = <Instr>[];
    while (!super.czy(Rodzaj.koniec) && bledy.length < limit) {
      final start = indeks;
      try {
        instrukcje.add(instrukcja());
      } on BladSkladni catch (e) {
        _zapisz(e, start);
        if (indeks == start) przesun(); // gwarancja postępu
        _synchronizujInstrukcje();
      }
    }
    return Scena(instrukcje);
  }

  /// Jak w [ParserSceny], ale z odzyskiwaniem na poziomie właściwości:
  /// jedna zła właściwość nie unieważnia całego obiektu.
  @override
  Instr instrukcja() {
    final rodzaj = switch (biezacy.rodzaj) {
      Rodzaj.kwMaterial => RodzajObiektu.material,
      Rodzaj.kwSphere => RodzajObiektu.sphere,
      Rodzaj.kwBox => RodzajObiektu.box,
      Rodzaj.kwPlane => RodzajObiektu.plane,
      _ => null,
    };
    if (rodzaj == null) return super.instrukcja(); // `let` i błędy
    final start = przesun().start;
    final nazwa = oczekuj(Rodzaj.identyfikator).wartosc as String;
    oczekuj(Rodzaj.lKlamra);
    final wlasciwosci = <Wlasciwosc>[];
    while (!dopasuj(Rodzaj.pKlamra)) {
      if (super.czy(Rodzaj.koniec) || _poczatekInstrukcji) {
        // Zgłoś i zwróć to, co mamy — obiekt nie przepada w całości.
        final p = poprzedni;
        _zapisz(
          BladSkladni(
            'brakuje "}" zamykającego obiekt "$nazwa"',
            zrodlo,
            p.koniec,
          ),
          indeks,
        );
        return Obiekt(rodzaj, nazwa, wlasciwosci, start, p.koniec);
      }
      final poczatek = indeks;
      try {
        final t = nazwaWlasciwosci();
        oczekuj(Rodzaj.dwukropek);
        final w = wyrazenie();
        oczekuj(Rodzaj.srednik);
        wlasciwosci.add(
          Wlasciwosc(zrodlo.substring(t.start, t.koniec), w, t.start),
        );
      } on BladSkladni catch (e) {
        _zapisz(e, poczatek);
        if (indeks == poczatek) przesun();
        // Do końca właściwości albo bloku.
        while (!super.czy(Rodzaj.koniec) &&
            !super.czy(Rodzaj.pKlamra) &&
            !_poczatekInstrukcji) {
          if (przesun().rodzaj == Rodzaj.srednik) break;
        }
      }
    }
    return Obiekt(rodzaj, nazwa, wlasciwosci, start, poprzedni.koniec);
  }
}

/// Parsuje całą scenę i zwraca drzewo (być może niepełne) oraz listę błędów.
(Scena, List<BladSkladni>) analizuj(String zrodlo, {int limit = 20}) {
  final p = ParserOdporny(zrodlo, limit: limit);
  final scena = p.scena();
  return (scena, p.bledy..sort((a, b) => a.offset - b.offset));
}
```

</details>

Zapisz jako `lib/scena/odporny.dart`.

### Wszystko razem

```dart
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/odporny.dart';

void main() {
  const zrodlo = '''
let r = 1.5
let k = 2 # 3;
sphere kula {
\tsrodek: (0, r * 2 -5);
  promien r;
  material: czerwony;
}
box b { min: (1, 2, 3) max: 2; }
let x = 1 2;
plane p { normalna: (0, 1, 0);
let y = ;
''';
  final (scena, bledy) = analizuj(zrodlo);
  for (final b in bledy) {
    print(formatujBlad(b, plik: 'scena.txt'));
    print('');
  }
  print('Częściowe drzewo:');
  print(scena);
}
// Oczekiwane wyjście:
// scena.txt:1:12: błąd: brakuje ";"
//   |
// 1 | let r = 1.5
//   |            ^
//
// scena.txt:2:11: błąd: nieoczekiwany znak "#"
//   |
// 2 | let k = 2 # 3;
//   |           ^
//
// scena.txt:5:11: błąd: oczekiwano: ":"; jest: identyfikator "r"
//   |
// 5 |   promien r;
//   |           ^
//
// scena.txt:8:24: błąd: oczekiwano: ";" albo operator; jest: identyfikator "max"
//   |
// 8 | box b { min: (1, 2, 3) max: 2; }
//   |                        ^^^
//
// scena.txt:9:11: błąd: oczekiwano: ";" albo operator; jest: liczba "2"
//   |
// 9 | let x = 1 2;
//   |           ^
//
// scena.txt:10:31: błąd: brakuje "}" zamykającego obiekt "p"
//    |
// 10 | plane p { normalna: (0, 1, 0);
//    |                               ^
//
// scena.txt:11:9: błąd: oczekiwano: wyrażenie; jest: ";"
//    |
// 11 | let y = ;
//    |         ^
//
// Częściowe drzewo:
// (sphere kula (srodek (vec 0 (- (* r 2) 5))) (material czerwony))
// (box b)
// (plane p (normalna (vec 0 1 0)))
```

Wynik z punktu widzenia użytkownika:

- `let k = 2 # 3;` dało **jeden** błąd (leksera), choć parser widzi potem `2 3` i też by zaprotestował — to tłumienie kaskady.
- `promien r;` — jeden błąd, a `material: czerwony;` w następnej linii jest poprawnie sparsowane.
- `srodek: (0, r * 2 -5);` **nie** dało błędu: to poprawne `2 - 5`, a wektor ma dwie składowe. Brakujący przecinek wykryje dopiero walidacja semantyczna („`srodek` musi mieć 3 składowe”) — składniowo ten zapis jest poprawny, więc parser nie ma czego zgłosić. Dlatego zakresy w AST są tak ważne: walidacja (moduł [6.1](../06-projekt/01-projekt-koncowy.md)) zgłosi błąd we właściwym miejscu.
- `plane p` bez `}` zachował swoją właściwość, a `let y = ;` po nim też został przeanalizowany.

> **W aplikacji graficznej:** przy podglądzie na żywo częściowe drzewo jest przydatniejsze niż wyjątek. Scena może się renderować z obiektami, które się sparsowały, a błędne fragmenty są podświetlone w edytorze. Użytkownik nie traci obrazu przy każdej literówce.

---

## 4. Testowanie komunikatów

Komunikaty błędów to część interfejsu — zmieniają się przy refaktoryzacji parsera i łatwo je niechcący zepsuć (np. przesunąć pozycję o jeden token). Testuj je tabelą „wejście → pierwszy błąd”:

```dart
// plik: test/bledy_test.dart
import 'package:parsowanie/scena/odporny.dart';
import 'package:test/test.dart';

/// Pierwszy błąd w postaci „linia:kolumna komunikat”.
String pierwszy(String zrodlo) {
  final (_, bledy) = analizuj(zrodlo);
  if (bledy.isEmpty) return 'brak błędów';
  final b = bledy.first;
  final przed = zrodlo.substring(0, b.offset);
  final linia = '\n'.allMatches(przed).length + 1;
  final kolumna = b.offset - przed.lastIndexOf('\n');
  return '$linia:$kolumna ${b.message}';
}

void main() {
  const przypadki = {
    'let a = 1;': 'brak błędów',
    'let a = 1\nlet b = 2;': '1:10 brakuje ";"',
    'let a = 1 2;': '1:11 oczekiwano: ";" albo operator; jest: liczba "2"',
    'let = 1;': '1:5 oczekiwano: identyfikator; jest: "="',
    'sphere s { r 1; }': '1:14 oczekiwano: ":"; jest: liczba "1"',
    'box b { min: (1, 2; }': '1:19 oczekiwano: ",", ")" albo operator; jest: ";"',
    'let c = 2 @ 3;': '1:11 nieoczekiwany znak "@"',
  };
  for (final MapEntry(key: zrodlo, value: oczekiwany) in przypadki.entries) {
    test(zrodlo.replaceAll('\n', r'\n'), () {
      expect(pierwszy(zrodlo), oczekiwany);
    });
  }

  test('wiele błędów naraz, bez kaskad', () {
    final (scena, bledy) = analizuj('let a = ;\nlet b = 2;\nsphere s { promien: ; kolor: 1; }\n');
    expect(bledy, hasLength(2));
    expect(scena.instrukcje, hasLength(2)); // `let b` i `sphere s`
  });
}
```

```console
$ dart test test/bledy_test.dart -r expanded
00:00 +0: loading test/bledy_test.dart
00:00 +0: let a = 1;
00:00 +1: let a = 1\nlet b = 2;
00:00 +2: let a = 1 2;
00:00 +3: let = 1;
00:00 +4: sphere s { r 1; }
00:00 +5: box b { min: (1, 2; }
00:00 +6: let c = 2 @ 3;
00:00 +7: wiele błędów naraz, bez kaskad
00:00 +8: All tests passed!
```

Testy tabelaryczne z czytelnymi nazwami (samo wejście) pokazują przy porażce, który przypadek się zepsuł. Dla wielu pełnych, sformatowanych komunikatów wygodniejsze są pliki wzorcowe (*golden files*) — pokażemy je w module [5.1](../05-testowanie/01-testowanie-parserow.md).

## Ściągawka

| Problem | Technika | Na co uważać |
|---------|----------|--------------|
| gdzie jest błąd | offset → linia:kolumna z `MapaLinii` | kolumna w jednostkach kodu, nie w kolumnach terminala |
| jak go pokazać | linia źródła + `^^^` pod tokenem | tabulatory, `\r\n`, błąd na końcu pliku |
| brakujący terminator | raportuj tuż za poprzednim tokenem | tylko gdy następny token jest w innej linii |
| co było oczekiwane | zbiór rodzajów sprawdzonych na tej pozycji | grupuj długie listy („operator”) |
| wiele błędów | tryb paniki + punkty synchronizacji | gwarancja postępu, limit błędów |
| kaskady | tłumienie błędów po błędzie leksera w tej samej instrukcji | nie tłum błędów z kolejnych instrukcji |

---

## Podsumowanie

1. Komunikat = `plik:linia:kolumna: błąd: co` + linia źródła + `^^^` pod całym tokenem.
2. Formatowanie musi radzić sobie z tabulatorami, `\r\n` i błędem na końcu linii/pliku. Kolumna w jednostkach kodu ≠ kolumna na ekranie dla CJK i znaków łączących.
3. Brakujący terminator zgłaszaj za poprzednim tokenem, gdy następny jest w innej linii.
4. Lista oczekiwanych tokenów powstaje przy okazji, jeśli kursor notuje każde `czy(r)` na bieżącej pozycji.
5. Wiele błędów: odporny lekser, tryb paniki z punktami synchronizacji, odzyskiwanie na poziomie instrukcji i właściwości.
6. Każda pętla odzyskiwania potrzebuje gwarancji postępu i limitu błędów.
7. Tłum kaskady (jeden błąd na instrukcję, nic po błędzie leksera), ale zwracaj częściowe drzewo.
8. Testuj komunikaty tabelami „wejście → komunikat”.

---

## Ćwiczenia

### Ćwiczenie 1: Ile błędów? (Przewidź wynik)

Ile błędów i z jakimi komunikatami zwróci `analizuj` dla tego wejścia? Ile instrukcji będzie w drzewie?

```dart
import 'package:parsowanie/scena/odporny.dart';

void main() {
  final (scena, bledy) = analizuj('''
let a = (1, 2;
let b = 2 ^ ^ 3;
sphere s { promien: 1; kolor: rgb(1, 0, 0) }
let c = 3;
''');
  for (final b in bledy) {
    print('${b.offset}: ${b.message}');
  }
  print('instrukcji: ${scena.instrukcje.length}');
}
// Oczekiwane wyjście:
// 13: oczekiwano: ",", ")" albo operator; jest: ";"
// 27: oczekiwano: wyrażenie; jest: "^"
// 75: oczekiwano: ";" albo operator; jest: "}"
// instrukcji: 2
```

<details><summary>Odpowiedź</summary>

- `let a = (1, 2;` — po `2` parser oczekuje kolejnego `,` albo `)` (albo operatora), a jest `;`. Brakujący `)` jest w tej samej linii co `;`, więc błąd jest raportowany na `;`.
- `let b = 2 ^ ^ 3;` — po `^` oczekiwano wyrażenia, jest `^`.
- `kolor: rgb(1, 0, 0) }` — brakuje `;` przed `}`; ponieważ `}` jest w tej samej linii, błąd dotyczy `}`. Synchronizacja właściwości zatrzymuje się na `}`, więc obiekt `s` zostaje zamknięty poprawnie — z jedną właściwością.

W drzewie są `sphere s` i `let c` — dwie instrukcje. `let a` i `let b` przepadły w całości, bo błąd w `let` synchronizuje do końca instrukcji.

</details>

### Ćwiczenie 2: Parser, który się zawiesza (Znajdź błąd)

Poniższy uproszczony parser listy instrukcji `nazwa = liczba ;` ma zbierać błędy. Dla jednego z wejść wpada w nieskończoną pętlę (tu przerwaną bezpiecznikiem). Dlaczego?

```dart
class Parser {
  Parser(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  final bledy = <String>[];

  bool get koniec => i >= t.length;

  void instrukcja() {
    if (!RegExp(r'^[a-z]+$').hasMatch(t[i])) throw FormatException('nazwa', null, i);
    i++;
    if (koniec || t[i] != '=') throw FormatException('=', null, i);
    i++;
    if (koniec || int.tryParse(t[i]) == null) throw FormatException('liczba', null, i);
    i++;
    if (koniec || t[i] != ';') throw FormatException(';', null, i);
    i++;
  }

  void synchronizuj() {
    while (!koniec && t[i] != ';') {
      i++;
    }
    // ...i stajemy NA średniku, żeby następna instrukcja zaczęła się czysto
  }

  void wszystko() {
    var obroty = 0;
    while (!koniec) {
      if (++obroty > 5) {
        bledy.add('ZAPĘTLENIE na tokenie $i: "${t[i]}"');
        return;
      }
      try {
        instrukcja();
      } on FormatException catch (e) {
        bledy.add('oczekiwano ${e.message} na tokenie ${e.offset}');
        synchronizuj();
      }
    }
  }
}

void main() {
  for (final s in ['a = 1 ; b = 2 ;', 'a = 1 ; 7 = 2 ; c = 3 ;', 'a = x ; b = 2 ;']) {
    final p = Parser(s)..wszystko();
    print('$s → ${p.bledy}');
  }
}
// Oczekiwane wyjście:
// a = 1 ; b = 2 ; → []
// a = 1 ; 7 = 2 ; c = 3 ; → [oczekiwano nazwa na tokenie 4, oczekiwano nazwa na tokenie 7, oczekiwano nazwa na tokenie 7, oczekiwano nazwa na tokenie 7, ZAPĘTLENIE na tokenie 7: ";"]
// a = x ; b = 2 ; → [oczekiwano liczba na tokenie 2, oczekiwano nazwa na tokenie 3, oczekiwano nazwa na tokenie 3, oczekiwano nazwa na tokenie 3, oczekiwano nazwa na tokenie 3, ZAPĘTLENIE na tokenie 3: ";"]
```

<details><summary>Odpowiedź</summary>

`synchronizuj` zatrzymuje się **na** średniku, a nie za nim. Następna instrukcja zaczyna się od `;`, który nie jest nazwą — błąd w tym samym miejscu, synchronizacja nie przesuwa się (już stoi na `;`), i tak w kółko. Potrzebne są obie poprawki: synchronizacja ma **zjeść** punkt synchronizacji, a pętla odzyskiwania ma wymusić postęp, jeśli błąd wystąpił na pierwszym tokenie.

```dart
class Parser {
  Parser(String s) : t = s.split(' ');
  final List<String> t;
  var i = 0;
  final bledy = <String>[];

  bool get koniec => i >= t.length;

  void instrukcja() {
    if (!RegExp(r'^[a-z]+$').hasMatch(t[i])) throw FormatException('nazwa', null, i);
    i++;
    if (koniec || t[i] != '=') throw FormatException('=', null, i);
    i++;
    if (koniec || int.tryParse(t[i]) == null) throw FormatException('liczba', null, i);
    i++;
    if (koniec || t[i] != ';') throw FormatException(';', null, i);
    i++;
  }

  void synchronizuj() {
    while (!koniec && t[i++] != ';') {} // zjada także średnik
  }

  void wszystko() {
    while (!koniec) {
      final start = i;
      try {
        instrukcja();
      } on FormatException catch (e) {
        bledy.add('oczekiwano ${e.message} na tokenie ${e.offset}');
        if (i == start) i++; // gwarancja postępu
        synchronizuj();
      }
    }
  }
}

void main() {
  for (final s in ['a = 1 ; b = 2 ;', 'a = 1 ; 7 = 2 ; c = 3 ;', 'a = x ; b = 2 ;']) {
    final p = Parser(s)..wszystko();
    print('$s → ${p.bledy}');
  }
}
// Oczekiwane wyjście:
// a = 1 ; b = 2 ; → []
// a = 1 ; 7 = 2 ; c = 3 ; → [oczekiwano nazwa na tokenie 4]
// a = x ; b = 2 ; → [oczekiwano liczba na tokenie 2]
```

</details>

### Ćwiczenie 3: Pozycja przez `split` (Przepisz idiomatycznie)

Funkcja liczy linię i kolumnę dla każdego błędu, kopiując i dzieląc źródło od nowa. Przy tysiącu błędów w dużym pliku to kwadratowa liczba operacji. Przepisz ją z użyciem `MapaLinii` i `formatujBlad`.

```dart
String opisz(String zrodlo, int offset, String komunikat) {
  final linie = zrodlo.substring(0, offset).split('\n');
  final linia = linie.length;
  final kolumna = linie.last.length + 1;
  final tekst = zrodlo.split('\n')[linia - 1];
  return 'wejście:$linia:$kolumna: błąd: $komunikat\n$tekst\n${' ' * (kolumna - 1)}^';
}

void main() {
  const zrodlo = 'let a = 1;\nlet b = 2 3;';
  print(opisz(zrodlo, 21, 'brakuje operatora'));
}
// Oczekiwane wyjście:
// wejście:2:11: błąd: brakuje operatora
// let b = 2 3;
//           ^
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/zrodlo.dart';

void main() {
  const zrodlo = 'let a = 1;\nlet b = 2 3;';
  final mapa = MapaLinii(zrodlo); // raz na plik, nie raz na błąd
  final bledy = [BladSkladni('brakuje operatora', zrodlo, 21)];
  for (final b in bledy) {
    print(formatujBlad(b, mapa: mapa));
  }
}
// Oczekiwane wyjście:
// wejście:2:11: błąd: brakuje operatora
//   |
// 2 | let b = 2 3;
//   |           ^
```

`MapaLinii` buduje się raz w O(n), a każde zapytanie to wyszukiwanie binarne. Przy okazji dostajemy obsługę tabulatorów, `\r\n` i końca pliku, której wersja z `split` nie miała.

</details>

### Ćwiczenie 4: „Czy chodziło o…?” (Zadanie)

Dodaj podpowiedzi do błędów: jeśli parser zgłasza błąd na identyfikatorze, który jest bliski (odległość Levenshteina ≤ 2) słowu kluczowemu, dopisz do komunikatu `— czy chodziło o "sphere"?`. Napisz:

- `int odleglosc(String a, String b)` — odległość edycyjna (wstawienie, usunięcie, zamiana),
- `String? podpowiedz(String slowo, Iterable<String> kandydaci)` — najbliższy kandydat w odległości ≤ 2 (albo `null`),
- funkcję `List<String> bledyZPodpowiedziami(String zrodlo)`, która korzysta z `analizuj` i `slowaKluczowe` z `lekser.dart`.

| Wejście | Komunikat |
|---------|-----------|
| `sphree kula { }` | `oczekiwano: "let" albo deklaracja obiektu; jest: identyfikator "sphree" — czy chodziło o "sphere"?` |
| `lett a = 1;` | `… "lett" — czy chodziło o "let"?` |
| `kula s { }` | bez podpowiedzi |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:math' as math;

import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/odporny.dart';

int odleglosc(String a, String b) {
  // Dwa wiersze tablicy dynamicznej zamiast całej macierzy.
  var poprzedni = List<int>.generate(b.length + 1, (j) => j);
  for (var i = 1; i <= a.length; i++) {
    final biezacy = List<int>.filled(b.length + 1, 0)..[0] = i;
    for (var j = 1; j <= b.length; j++) {
      final koszt = a.codeUnitAt(i - 1) == b.codeUnitAt(j - 1) ? 0 : 1;
      biezacy[j] = math.min(
        math.min(poprzedni[j] + 1, biezacy[j - 1] + 1),
        poprzedni[j - 1] + koszt,
      );
    }
    poprzedni = biezacy;
  }
  return poprzedni[b.length];
}

String? podpowiedz(String slowo, Iterable<String> kandydaci) {
  String? najlepszy;
  var min = 3; // akceptujemy odległość ≤ 2
  for (final k in kandydaci) {
    final d = odleglosc(slowo, k);
    if (d < min) {
      min = d;
      najlepszy = k;
    }
  }
  return najlepszy;
}

List<String> bledyZPodpowiedziami(String zrodlo) {
  final (_, bledy) = analizuj(zrodlo);
  return [
    for (final b in bledy)
      switch (Lekser(zrodlo)..pozycja = b.offset) {
        final l => switch (l.nastepny()) {
          Token(rodzaj: Rodzaj.identyfikator, wartosc: final String s)
              when podpowiedz(s, slowaKluczowe.keys) != null =>
            '${b.message} — czy chodziło o "${podpowiedz(s, slowaKluczowe.keys)}"?',
          _ => b.message,
        },
      },
  ];
}

void main() {
  print(odleglosc('sphree', 'sphere'));
  for (final s in ['sphree kula { }', 'lett a = 1;', 'kula s { }']) {
    print(bledyZPodpowiedziami(s));
  }
}
// Oczekiwane wyjście:
// 2
// [oczekiwano: "let" albo deklaracja obiektu; jest: identyfikator "sphree" — czy chodziło o "sphere"?]
// [oczekiwano: "let" albo deklaracja obiektu; jest: identyfikator "lett" — czy chodziło o "let"?]
// [oczekiwano: "let" albo deklaracja obiektu; jest: identyfikator "kula"]
```

Token w miejscu błędu odtwarzamy, uruchamiając lekser od offsetu błędu (`pozycja` jest publiczna właśnie po to). Zamiana `sphree` → `sphere` to odległość 2 (dwie zamiany), bo zwykła odległość Levenshteina nie zna transpozycji; wariant Damerau–Levenshtein liczyłby to jako 1.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [1.3 Parsowanie Pratta](03-pratt.md) · **Następny moduł:** [1.5 Przetwarzanie AST](05-przetwarzanie-ast.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
