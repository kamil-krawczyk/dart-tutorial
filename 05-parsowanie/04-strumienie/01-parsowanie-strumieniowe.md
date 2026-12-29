---
id: "4.1"
title: "Parsowanie strumieniowe dużych plików"
difficulty: "advanced"
section: "04-strumienie"
prerequisites:
  - "Formaty binarne: czytanie"
  - "Strumienie"
---

# 4.1 Parsowanie strumieniowe dużych plików

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Strumienie](../../01-jezyk/08-async/02-streams.md), [dart:io — duże pliki strumieniowo](../../01-jezyk/10-standard-library/04-dart-io.md), [dart:convert — porcje i `Converter`](../../01-jezyk/10-standard-library/05-dart-convert.md), [3.1 Formaty binarne](../03-binaria/01-formaty-binarne.md)
- **Cele nauki:**
  1. Napisać parser tekstowego formatu (OBJ), który dostaje bajty kawałkami podzielonymi w dowolnych miejscach i pamięta tylko niedokończoną linię.
  2. Parsować liczby zmiennoprzecinkowe prosto z bajtów — szybko i **bit w bit** tak samo jak `double.parse`.
  3. Opakować parser w `Converter`, żeby działał i na całym pliku, i jako `stream.transform(...)`.
  4. Zmierzyć czas i szczyt pamięci (`ProcessInfo.maxRss`) trzech podejść na pliku 57 MB.

---

Moduł [10.4, część 1](../../01-jezyk/10-standard-library/04-dart-io.md) pokazuje `openRead()` + `utf8.decoder` + `LineSplitter`, a [10.5, część 1](../../01-jezyk/10-standard-library/05-dart-convert.md) — porcjowane dekodowanie i NDJSON. Tu idziemy poziom niżej: parsujemy **bajty**, bez tworzenia `String` dla każdej linii, bo przy plikach siatek liczonych w milionach linii te napisy to duża część czasu i pamięci.

Przy małych plikach zwykły sposób, czyli wczytać całość, podzielić na linie, a linie na pola, działa bez zarzutu. Kłopot rośnie razem z plikiem: w pamięci leżą jednocześnie cały tekst, lista linii i listy pól, zanim powstanie choć jeden element wyniku. Na telefonie system może taką aplikację po prostu zakończyć, a na komputerze użytkownik widzi zamrożone okno. Parser, który dostaje bajty porcjami i od razu zapisuje liczby do wyniku, potrzebuje pamięci głównie na sam wynik i bieżącą porcję.

Ile to daje, pokazują pomiary z sekcji 4 na pliku 57 MB. Punkt odniesienia dla pamięci: pusty program ma szczyt RSS (*resident set size*, czyli pamięci procesu trzymanej w RAM) równy 13 MB, a sam wynik — 1 mln wierzchołków i 2 mln trójkątów — zajmuje 36 MB plus zapas rosnących list.

Trzy zasady parsowania strumieniowego:

1. **Kawałek może się skończyć w dowolnym miejscu** — w środku linii, liczby, a w UTF-8 nawet w środku znaku.
2. **Pamiętaj tylko to, co niedokończone** — resztę ostatniej linii, nie cały plik.
3. **Na końcu strumienia opróżnij resztę** — ostatnia linia nie musi kończyć się `\n`.

---

## 1. Liczby prosto z bajtów

`double.parse` wymaga `String`. Dla każdej współrzędnej musielibyśmy najpierw zbudować napis z bajtów — trzy alokacje na wierzchołek. Własny parser mógłby zbierać cyfry i dzielić przez potęgi dziesięciu. Wynik zależy jednak od tego, **w jakiej kolejności** to robi:

```dart
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

/// Naiwnie: część ułamkową sumujemy cyfra po cyfrze.
double naiwnie(Uint8List b) {
  var i = 0, znak = 1.0, w = 0.0;
  if (b[0] == 0x2D) {
    znak = -1;
    i++;
  }
  while (i < b.length && b[i] != 0x2E) {
    w = w * 10 + (b[i++] - 0x30);
  }
  var skala = 0.1;
  for (i++; i < b.length; i++) {
    w += (b[i] - 0x30) * skala;
    skala /= 10;
  }
  return znak * w;
}

void main() {
  final r = Random(7);
  var rozne = 0, rozneF32 = 0;
  const n = 200000;
  final f32 = Float32List(2);
  for (var k = 0; k < n; k++) {
    final s = ((r.nextDouble() - 0.5) * 100).toStringAsFixed(6);
    final dokladnie = double.parse(s);
    final w = naiwnie(ascii.encode(s));
    if (w != dokladnie) rozne++;
    f32
      ..[0] = w
      ..[1] = dokladnie;
    if (f32[0] != f32[1]) rozneF32++;
  }
  print('różne od double.parse: $rozne z $n');
  print('różne po zaokrągleniu do float32: $rozneF32');
  print('0.3 naiwnie: ${naiwnie(ascii.encode('0.3'))}');
}
// Oczekiwane wyjście:
// różne od double.parse: 93638 z 200000
// różne po zaokrągleniu do float32: 0
// 0.3 naiwnie: 0.30000000000000004
```

Prawie połowa wyników (47%) różni się od `double.parse` na ostatnich bitach: `0.1` nie jest dokładnie reprezentowalne, `skala /= 10` kumuluje błąd, a każde dodawanie zaokrągla. Po zapisie do `Float32List` różnice tu znikają — float32 ma 24 bity mantysy, double 53, i błąd na ostatnich bitach doubla zwykle ginie przy zaokrągleniu. **Zwykle**: dla liczby leżącej blisko połowy między dwoma floatami nawet błąd o jeden bit doubla zmieni wynik (tzw. podwójne zaokrąglenie). A jeśli współrzędne trafiają do `Float64List` (geometria CAD, obliczenia), różnice zostają.

Poprawne podejście to **szybka ścieżka Clingera**: jeśli liczba ma najwyżej 15 cyfr znaczących, cała mantysa jest dokładną liczbą całkowitą w doublu, a 10^k dla k ≤ 22 też jest dokładne. Jedno dzielenie (lub mnożenie) dwóch dokładnych liczb jest zaokrąglane poprawnie — wynik jest identyczny z `double.parse`. Dla dłuższych liczb wracamy do `double.parse`.

Plik `lib/strumienie/liczby.dart` ma dwie części: rosnące tablice typowane na wyniki (`RosnacaF32`, `RosnacaU32`) i funkcję `parsujLiczbe`, która zbiera cyfry do mantysy, a potem wybiera szybką ścieżkę albo `double.parse`.

`RosnacaF32` i `RosnacaU32` trzymają wynik w tablicach typowanych: `List<double>` z milionami elementów to w natywnym Darcie lista wskaźników do opakowanych liczb (`double` w zwykłej liście jest obiektem na stercie), czyli kilka razy więcej pamięci i pracy dla GC. Gdy tablica się zapełni, powstaje nowa, dwa razy większa; `widok` zwraca wycinek bez kopiowania. `RosnacaU32` wygląda tak samo, tylko na `Uint32List`:

```dart nocheck
class RosnacaF32 {
  Float32List _d = Float32List(1024);
  int dlugosc = 0;

  void dodaj(double v) {
    if (dlugosc == _d.length) {
      _d = Float32List(_d.length * 2)..setRange(0, dlugosc, _d);
    }
    _d[dlugosc++] = v;
  }

  Float32List get widok => Float32List.sublistView(_d, 0, dlugosc);
}
```

`parsujLiczbe` czyta bajty ASCII z przedziału `b[start, koniec)`. Cyfry trafiają do całkowitej `mantysa`; zera wiodące nie liczą się do `cyfr`. Po 19 cyfrach znaczących kolejne cyfry części całkowitej tylko zwiększają `wykladnik`, a każda zapamiętana cyfra po kropce go zmniejsza:

```dart nocheck
  var mantysa = 0, cyfr = 0, wykladnik = 0, jakiekolwiek = false;
  while (i < koniec && b[i] >= 0x30 && b[i] <= 0x39) {
    if (cyfr < 19) {
      mantysa = mantysa * 10 + (b[i] - 0x30);
      if (mantysa != 0) cyfr++;
    } else {
      wykladnik++;
    }
    jakiekolwiek = true;
    i++;
  }
```

Skąd limit 19? Szybka ścieżka i tak przyjmuje tylko mantysy do 15 cyfr, a dłuższe liczby oddaje wolnej ścieżce, która parsuje cały napis od nowa. Wartość `mantysa` ma więc znaczenie tylko wtedy, gdy `cyfr <= 15`. Limit to bezpiecznik, który zatrzymuje mnożenie: 18 cyfr zawsze mieści się w 64-bitowym `int`. Dziewiętnasta cyfra może go przepełnić (np. `9999999999999999999` > 2⁶³ − 1), ale wtedy `cyfr` wynosi 19, więc zepsuta mantysa nigdy nie trafia do wyniku.

Po wczytaniu ewentualnego `e`/`E` z wykładnikiem następuje wybór ścieżki. Szybka ścieżka (Clinger): mantysa ≤ 15 cyfr i |wykładnik| ≤ 22 — wtedy mantysa i potęga dziesięciu (z tablicy `_potegi10`) są dokładnymi doublami, a jedno mnożenie lub dzielenie daje wynik poprawnie zaokrąglony, identyczny z `double.parse`. Jeśli liczba nie została przeczytana do końca wycinka albo nie ma w niej cyfr, decyzję zostawiamy wolnej ścieżce:

```dart nocheck
  if (!jakiekolwiek || i != koniec) {
    return _wolno(b, start, koniec);
  }
  if (cyfr <= 15 && wykladnik.abs() <= 22) {
    final m = mantysa.toDouble();
    final v = wykladnik >= 0
        ? m * _potegi10[wykladnik]
        : m / _potegi10[-wykladnik];
    return ujemna ? -v : v;
  }
  return _wolno(b, start, koniec);
```

Wolna ścieżka to `double.tryParse` na wycinku. To ona zgłasza błąd formatu, gdy tekst nie jest liczbą. `double.tryParse` rozumie też napisy `NaN` i `Infinity`, więc linia `v NaN Infinity 0` zostanie przyjęta; jeśli dane idą dalej do GPU, dodaj sprawdzenie `isFinite`:

```dart nocheck
double _wolno(Uint8List b, int start, int koniec) {
  final s = String.fromCharCodes(b, start, koniec);
  return double.tryParse(s) ??
      (throw FormatException('to nie jest liczba: "$s"', s));
}
```

<details><summary>Pełny plik: <code>lib/strumienie/liczby.dart</code> (107 linii)</summary>

```dart
// plik: lib/strumienie/liczby.dart
import 'dart:typed_data';

/// Rosnąca lista float32 bez opakowywania liczb (w przeciwieństwie do `List<double>`).
class RosnacaF32 {
  Float32List _d = Float32List(1024);
  int dlugosc = 0;

  void dodaj(double v) {
    if (dlugosc == _d.length) {
      _d = Float32List(_d.length * 2)..setRange(0, dlugosc, _d);
    }
    _d[dlugosc++] = v;
  }

  Float32List get widok => Float32List.sublistView(_d, 0, dlugosc);
}

class RosnacaU32 {
  Uint32List _d = Uint32List(1024);
  int dlugosc = 0;

  void dodaj(int v) {
    if (dlugosc == _d.length) {
      _d = Uint32List(_d.length * 2)..setRange(0, dlugosc, _d);
    }
    _d[dlugosc++] = v;
  }

  Uint32List get widok => Uint32List.sublistView(_d, 0, dlugosc);
}

const _potegi10 = [
  1e0, 1e1, 1e2, 1e3, 1e4, 1e5, 1e6, 1e7, 1e8, 1e9, 1e10, 1e11, //
  1e12, 1e13, 1e14, 1e15, 1e16, 1e17, 1e18, 1e19, 1e20, 1e21, 1e22,
];

/// Liczba dziesiętna z bajtów ASCII `b[start, koniec)`. Szybka ścieżka
/// (Clinger): mantysa ≤ 15 cyfr i |wykładnik| ≤ 22 — wtedy mantysa i potęga
/// dziesięciu są dokładnymi doublami, a jedno mnożenie/dzielenie daje wynik
/// poprawnie zaokrąglony, identyczny z `double.parse`. W pozostałych
/// przypadkach — `double.parse` na wycinku.
double parsujLiczbe(Uint8List b, int start, int koniec) {
  var i = start;
  var ujemna = false;
  if (i < koniec && (b[i] == 0x2D || b[i] == 0x2B)) {
    ujemna = b[i] == 0x2D;
    i++;
  }
  var mantysa = 0, cyfr = 0, wykladnik = 0, jakiekolwiek = false;
  while (i < koniec && b[i] >= 0x30 && b[i] <= 0x39) {
    if (cyfr < 19) {
      mantysa = mantysa * 10 + (b[i] - 0x30);
      if (mantysa != 0) cyfr++;
    } else {
      wykladnik++;
    }
    jakiekolwiek = true;
    i++;
  }
  if (i < koniec && b[i] == 0x2E) {
    i++;
    while (i < koniec && b[i] >= 0x30 && b[i] <= 0x39) {
      if (cyfr < 19) {
        mantysa = mantysa * 10 + (b[i] - 0x30);
        if (mantysa != 0) cyfr++;
        wykladnik--;
      }
      jakiekolwiek = true;
      i++;
    }
  }
  if (jakiekolwiek && i < koniec && (b[i] | 0x20) == 0x65) {
    // e / E
    var j = i + 1, ujemnyWyk = false, wyk = 0, cyfryWyk = false;
    if (j < koniec && (b[j] == 0x2D || b[j] == 0x2B)) {
      ujemnyWyk = b[j] == 0x2D;
      j++;
    }
    while (j < koniec && b[j] >= 0x30 && b[j] <= 0x39) {
      if (wyk < 100000) wyk = wyk * 10 + (b[j] - 0x30);
      cyfryWyk = true;
      j++;
    }
    if (cyfryWyk) {
      wykladnik += ujemnyWyk ? -wyk : wyk;
      i = j;
    }
  }
  if (!jakiekolwiek || i != koniec) {
    return _wolno(b, start, koniec);
  }
  if (cyfr <= 15 && wykladnik.abs() <= 22) {
    final m = mantysa.toDouble();
    final v = wykladnik >= 0
        ? m * _potegi10[wykladnik]
        : m / _potegi10[-wykladnik];
    return ujemna ? -v : v;
  }
  return _wolno(b, start, koniec);
}

double _wolno(Uint8List b, int start, int koniec) {
  final s = String.fromCharCodes(b, start, koniec);
  return double.tryParse(s) ??
      (throw FormatException('to nie jest liczba: "$s"', s));
}
```

</details>

Zapisz jako `lib/strumienie/liczby.dart`.

```dart
import 'dart:convert';
import 'dart:math';

import 'package:parsowanie/strumienie/liczby.dart';

void main() {
  final r = Random(7);
  var rozne = 0;
  const n = 200000;
  for (var k = 0; k < n; k++) {
    final x = (r.nextDouble() - 0.5) * pow(10, r.nextInt(8) - 3);
    final s = r.nextBool() ? x.toStringAsFixed(r.nextInt(9)) : x.toString();
    final b = ascii.encode(s);
    if (parsujLiczbe(b, 0, b.length) != double.parse(s)) rozne++;
  }
  print('różne od double.parse: $rozne z $n');
  for (final s in ['1e5', '-2.5E-3', '.5', '123456789012345678901234', '1e400', '1.2.3']) {
    final b = ascii.encode(s);
    try {
      print('$s → ${parsujLiczbe(b, 0, b.length)}');
    } on FormatException catch (e) {
      print('$s → ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// różne od double.parse: 0 z 200000
// 1e5 → 100000.0
// -2.5E-3 → -0.0025
// .5 → 0.5
// 123456789012345678901234 → 1.2345678901234569e+23
// 1e400 → Infinity
// 1.2.3 → to nie jest liczba: "1.2.3"
```

Liczby z `x.toString()` mają często 16–17 cyfr znaczących (`0.0012345678901234567`) — te idą wolną ścieżką. W plikach siatek liczby mają zwykle 6–9 cyfr i prawie wszystkie trafiają na szybką ścieżkę.

---

## 2. Parser OBJ karmiony kawałkami

Wavefront OBJ to tekst: `v x y z` dla wierzchołka, `f a b c …` dla ściany (indeksy od 1, ujemne liczą się od końca dotychczasowych wierzchołków, po `/` mogą być indeksy tekstur i normalnych). Obsłużymy podzbiór `v` + `f` (wielokąty dzielimy wachlarzem na trójkąty), resztę linii pomijamy.

Plik `lib/strumienie/obj.dart` składa się z klasy wyniku `SiatkaObj`, parsera `ParserObj` (metody `dodaj`, `zamknij` i `_parsujLinie`), pomocniczej funkcji `_indeks` i klasy `DekoderObj`, która podłącza parser do strumieni. Przepływ kawałków przez parser:

```mermaid
flowchart LR
    K["kawałek bajtów"] --> R{"jest _reszta?"}
    R -- tak --> D["doklej początek kawałka<br/>do reszty, sparsuj linię"]
    R -- nie --> L["pełne linie (do bajtu 0x0A)<br/>parsowane z bufora kawałka"]
    D --> L
    L --> O["ogon bez 0x0A<br/>kopiowany do _reszta"]
    O -.->|"następny kawałek"| K
    O -.->|"zamknij()"| Z["parsowanie ostatniej linii<br/>→ SiatkaObj"]
```

Kawałki łączy metoda `dodaj`:

- Szukamy `\n` w kawałku (`indexOf` na `Uint8List` jest szybkie) i parsujemy pełne linie **bezpośrednio z bufora kawałka**, przez indeksy — bez kopiowania.
- Ogon kawałka bez `\n` kopiujemy do `_reszta` (kopiujemy, bo strumień może ponownie użyć bufora). Następny kawałek zaczyna od doklejenia swojego początku do reszty.
- Reszta ma limit `maksLinia` (1 MB). Bez niego plik bez znaku `\n`, np. binarny wybrany przez pomyłkę, trafiłby do pamięci w całości, a każdy kawałek przepisywałby wszystko, co było przed nim.
- Dzielenie na bajcie `0x0A` jest bezpieczne w UTF-8: bajty wielobajtowych znaków zawsze mają ustawiony najstarszy bit, więc nigdy nie są równe `0x0A`. Dlatego parser bajtowy nie potrzebuje dekodera UTF-8 — w przeciwieństwie do kodu, który dekoduje każdy kawałek osobno (ćwiczenie 1).

```dart nocheck
  void dodaj(List<int> kawalek) {
    final b = kawalek is Uint8List ? kawalek : Uint8List.fromList(kawalek);
    var start = 0;
    if (_reszta case final reszta?) {
      final nl = b.indexOf(0x0A);
      if (nl < 0) {
        _zapamietaj(
          Uint8List(reszta.length + b.length)
            ..setAll(0, reszta)
            ..setAll(reszta.length, b),
        );
        return;
      }
      final linia = Uint8List(reszta.length + nl)
        ..setAll(0, reszta)
        ..setRange(reszta.length, reszta.length + nl, b);
      _reszta = null;
      _parsujLinie(linia, 0, linia.length);
      start = nl + 1;
    }
    while (true) {
      final nl = b.indexOf(0x0A, start);
      if (nl < 0) break;
      _parsujLinie(b, start, nl);
      start = nl + 1;
    }
    if (start < b.length) _zapamietaj(b.sublist(start));
  }

  void _zapamietaj(Uint8List ogon) {
    if (ogon.length > maksLinia) {
      _linia++;
      _blad('linia dłuższa niż $maksLinia B — to nie jest plik OBJ?');
    }
    _reszta = ogon;
  }
```

`zamknij()` parsuje resztę — ostatnią linię bez `\n` — i oddaje widoki rosnących tablic jako `SiatkaObj`. Nieznane linie pomijamy, więc plik, który w ogóle nie jest OBJ, dałby pustą siatkę; dlatego brak wierzchołków jest błędem:

```dart nocheck
  SiatkaObj zamknij() {
    if (_reszta case final r?) {
      _reszta = null;
      _parsujLinie(r, 0, r.length); // ostatnia linia bez '\n'
    }
    if (_pozycje.dlugosc == 0) {
      throw const FormatException('brak wierzchołków — to nie jest plik OBJ?');
    }
    return SiatkaObj(_pozycje.widok, _indeksy.widok);
  }
```

`_parsujLinie` dostaje jedną linię jako przedział bufora. Lokalna funkcja `slowo()` pomija spacje i tabulatory i zwraca początek kolejnego słowa (koniec jest w `i`). Pierwsze słowo musi mieć jeden znak — `vn`, `vt`, `#`, `o`, `g`, `usemtl` i inne są pomijane. Dla `v` czytamy trzy współrzędne przez `_liczba`, która woła `parsujLiczbe` i do błędu dokłada numer linii:

```dart nocheck
    final s = slowo();
    if (i - s != 1) return; // vn, vt, #, o, g, usemtl… — pomijamy
    switch (b[s]) {
      case 0x76: // v
        for (var k = 0; k < 3; k++) {
          final p = slowo();
          if (p == i) _blad('wierzchołek ma mniej niż 3 współrzędne');
          _pozycje.dodaj(_liczba(b, p, i));
        }
```

Dla `f` każdy indeks czyta `_indeks` (liczba do pierwszego `/`, 0 oznacza błąd). Ujemny indeks liczy się od końca wierzchołków wczytanych **do tej pory**. Wielokąt dzielimy wachlarzem: trójkąty `(0, t, t+1)`:

```dart nocheck
      case 0x66: // f
        _sciana.clear();
        final wierzcholkow = _pozycje.dlugosc ~/ 3;
        while (true) {
          final p = slowo();
          if (p == i) break;
          final n = _indeks(b, p, i);
          if (n == 0) _blad('zły indeks wierzchołka');
          final idx = n > 0 ? n - 1 : wierzcholkow + n; // ujemny = od końca
          if (idx < 0 || idx >= wierzcholkow) {
            _blad('indeks $n poza zakresem (wierzchołków: $wierzcholkow)');
          }
          _sciana.add(idx);
        }
        if (_sciana.length < 3) _blad('ściana ma mniej niż 3 wierzchołki');
        for (var t = 1; t + 1 < _sciana.length; t++) {
          _indeksy
            ..dodaj(_sciana[0])
            ..dodaj(_sciana[t])
            ..dodaj(_sciana[t + 1]);
        }
```

`DekoderObj` to `Converter`: `convert` działa na całych danych, a `startChunkedConversion` zwraca ujście, do którego strumień wrzuca kawałki. `Converter` jest `StreamTransformer`em, więc `File(p).openRead().transform(const DekoderObj())` działa od razu — to ten sam mechanizm, którym działają `utf8.decoder` i `LineSplitter`:

```dart nocheck
class DekoderObj extends Converter<List<int>, SiatkaObj> {
  const DekoderObj();

  @override
  SiatkaObj convert(List<int> input) => (ParserObj()..dodaj(input)).zamknij();

  @override
  Sink<List<int>> startChunkedConversion(Sink<SiatkaObj> sink) =>
      _SinkObj(sink);
}
```

<details><summary>Pełny plik: <code>lib/strumienie/obj.dart</code> (176 linii)</summary>

```dart
// plik: lib/strumienie/obj.dart
import 'dart:convert';
import 'dart:typed_data';

import 'liczby.dart';

class SiatkaObj {
  SiatkaObj(this.pozycje, this.indeksy);
  final Float32List pozycje; // x, y, z
  final Uint32List indeksy; // trójkąty, od 0
}

/// Parser podzbioru OBJ (`v`, `f`) karmiony kawałkami bajtów w dowolnych
/// miejscach podziału. Pamięta tylko niedokończoną ostatnią linię.
class ParserObj {
  /// Dłuższa linia oznacza raczej plik binarny niż OBJ.
  static const maksLinia = 1 << 20;

  final _pozycje = RosnacaF32();
  final _indeksy = RosnacaU32();
  Uint8List? _reszta;
  int _linia = 0;
  final _sciana = <int>[];

  void dodaj(List<int> kawalek) {
    final b = kawalek is Uint8List ? kawalek : Uint8List.fromList(kawalek);
    var start = 0;
    if (_reszta case final reszta?) {
      final nl = b.indexOf(0x0A);
      if (nl < 0) {
        _zapamietaj(
          Uint8List(reszta.length + b.length)
            ..setAll(0, reszta)
            ..setAll(reszta.length, b),
        );
        return;
      }
      final linia = Uint8List(reszta.length + nl)
        ..setAll(0, reszta)
        ..setRange(reszta.length, reszta.length + nl, b);
      _reszta = null;
      _parsujLinie(linia, 0, linia.length);
      start = nl + 1;
    }
    while (true) {
      final nl = b.indexOf(0x0A, start);
      if (nl < 0) break;
      _parsujLinie(b, start, nl);
      start = nl + 1;
    }
    if (start < b.length) _zapamietaj(b.sublist(start));
  }

  void _zapamietaj(Uint8List ogon) {
    if (ogon.length > maksLinia) {
      _linia++;
      _blad('linia dłuższa niż $maksLinia B — to nie jest plik OBJ?');
    }
    _reszta = ogon;
  }

  SiatkaObj zamknij() {
    if (_reszta case final r?) {
      _reszta = null;
      _parsujLinie(r, 0, r.length); // ostatnia linia bez '\n'
    }
    if (_pozycje.dlugosc == 0) {
      throw const FormatException('brak wierzchołków — to nie jest plik OBJ?');
    }
    return SiatkaObj(_pozycje.widok, _indeksy.widok);
  }

  Never _blad(String komunikat) =>
      throw FormatException('linia $_linia: $komunikat');

  double _liczba(Uint8List b, int start, int koniec) {
    try {
      return parsujLiczbe(b, start, koniec);
    } on FormatException catch (e) {
      _blad(e.message); // dokłada numer linii
    }
  }

  void _parsujLinie(Uint8List b, int start, int koniec) {
    _linia++;
    if (koniec > start && b[koniec - 1] == 0x0D) koniec--; // \r\n
    var i = start;
    int slowo() {
      while (i < koniec && (b[i] == 0x20 || b[i] == 0x09)) {
        i++;
      }
      final s = i;
      while (i < koniec && b[i] != 0x20 && b[i] != 0x09) {
        i++;
      }
      return s;
    }

    final s = slowo();
    if (i - s != 1) return; // vn, vt, #, o, g, usemtl… — pomijamy
    switch (b[s]) {
      case 0x76: // v
        for (var k = 0; k < 3; k++) {
          final p = slowo();
          if (p == i) _blad('wierzchołek ma mniej niż 3 współrzędne');
          _pozycje.dodaj(_liczba(b, p, i));
        }
      case 0x66: // f
        _sciana.clear();
        final wierzcholkow = _pozycje.dlugosc ~/ 3;
        while (true) {
          final p = slowo();
          if (p == i) break;
          final n = _indeks(b, p, i);
          if (n == 0) _blad('zły indeks wierzchołka');
          final idx = n > 0 ? n - 1 : wierzcholkow + n; // ujemny = od końca
          if (idx < 0 || idx >= wierzcholkow) {
            _blad('indeks $n poza zakresem (wierzchołków: $wierzcholkow)');
          }
          _sciana.add(idx);
        }
        if (_sciana.length < 3) _blad('ściana ma mniej niż 3 wierzchołki');
        for (var t = 1; t + 1 < _sciana.length; t++) {
          _indeksy
            ..dodaj(_sciana[0])
            ..dodaj(_sciana[t])
            ..dodaj(_sciana[t + 1]);
        }
    }
  }
}

/// Liczba całkowita ze znakiem do pierwszego '/' (`f 7/2/3` → 7); 0 = błąd.
int _indeks(Uint8List b, int start, int koniec) {
  var i = start, ujemny = false, n = 0;
  if (i < koniec && b[i] == 0x2D) {
    ujemny = true;
    i++;
  }
  final cyfry = i;
  while (i < koniec && b[i] >= 0x30 && b[i] <= 0x39 && i - cyfry < 10) {
    n = n * 10 + (b[i] - 0x30);
    i++;
  }
  if (i == cyfry || (i < koniec && b[i] != 0x2F)) return 0;
  return ujemny ? -n : n;
}

/// [Converter] — działa i na całych danych, i na strumieniu kawałków:
/// `File(p).openRead().transform(const DekoderObj()).single`.
class DekoderObj extends Converter<List<int>, SiatkaObj> {
  const DekoderObj();

  @override
  SiatkaObj convert(List<int> input) => (ParserObj()..dodaj(input)).zamknij();

  @override
  Sink<List<int>> startChunkedConversion(Sink<SiatkaObj> sink) =>
      _SinkObj(sink);
}

class _SinkObj implements ChunkedConversionSink<List<int>> {
  _SinkObj(this._wyjscie);
  final Sink<SiatkaObj> _wyjscie;
  final _parser = ParserObj();

  @override
  void add(List<int> chunk) => _parser.dodaj(chunk);

  @override
  void close() {
    _wyjscie
      ..add(_parser.zamknij())
      ..close();
  }
}
```

</details>

Zapisz jako `lib/strumienie/obj.dart`.

Podstawowy test parsera strumieniowego: **wynik nie zależy od podziału na kawałki**. Dane dzielimy losowo tysiące razy i porównujemy wyniki:

```dart
import 'dart:convert';
import 'dart:math';

import 'package:parsowanie/strumienie/obj.dart';

void main() {
  const tekst = 'v 0 0 0\r\nv 1 0 0\nv 0 1 0\n# komentarz\nv 1 1 0\n'
      'f 1 2 3\nf -4 -3/1 -2/1/1 -1\nf 1 2 4'; // ostatnia linia bez \n
  final bajty = utf8.encode(tekst);
  final wzor = const DekoderObj().convert(bajty);
  print('pozycje: ${wzor.pozycje}');
  print('indeksy: ${wzor.indeksy}');

  final r = Random(1);
  var zgodne = 0;
  for (var proba = 0; proba < 2000; proba++) {
    final p = ParserObj();
    for (var i = 0; i < bajty.length;) {
      final j = min(bajty.length, i + 1 + r.nextInt(12));
      p.dodaj(bajty.sublist(i, j));
      i = j;
    }
    final s = p.zamknij();
    if ('${s.pozycje}${s.indeksy}' == '${wzor.pozycje}${wzor.indeksy}') zgodne++;
  }
  print('zgodne podziały: $zgodne/2000');

  for (final zly in ['v 0 0 0\nv 1 1 1\nf 1 2 7\n', 'v 1 abc 2\n', 'PNG\n']) {
    try {
      const DekoderObj().convert(utf8.encode(zly));
    } on FormatException catch (e) {
      print(e.message);
    }
  }
}
// Oczekiwane wyjście:
// pozycje: [0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 1.0, 1.0, 0.0]
// indeksy: [0, 1, 2, 0, 1, 2, 0, 2, 3, 0, 1, 3]
// zgodne podziały: 2000/2000
// linia 3: indeks 7 poza zakresem (wierzchołków: 2)
// linia 1: to nie jest liczba: "abc"
// brak wierzchołków — to nie jest plik OBJ?
```

> **Pułapka:** ujemne indeksy OBJ (`f -4 -3 -2`) są względne wobec liczby wierzchołków **w momencie wczytania ściany**, a nie całego pliku. Parser, który najpierw wczytuje wszystkie `v`, a potem `f`, rozwiąże je źle. Ma to znaczenie także przy parsowaniu równoległym ([4.2](02-parsowanie-rownolegle.md)) — fragment pliku z ujemnymi indeksami nie da się rozwiązać bez wiedzy, ile wierzchołków było wcześniej.

---

## 3. Duży plik testowy

Generator sfery UV jako OBJ z `n × n` wierzchołkami:

```dart
// plik: bin/obj_gen.dart
import 'dart:io';
import 'dart:math';

/// Generuje sferę UV jako OBJ: [n]×[n] wierzchołków, ściany-czworokąty.
void main(List<String> args) {
  final n = int.parse(args[1]);
  final out = File(args[0]).openSync(mode: FileMode.write);
  final sb = StringBuffer('# sfera $n×$n\no sfera\n');
  void oproznij() {
    out.writeStringSync(sb.toString());
    sb.clear();
  }

  for (var i = 0; i < n; i++) {
    final teta = pi * i / (n - 1);
    for (var j = 0; j < n; j++) {
      final fi = 2 * pi * j / n;
      sb.writeln(
        'v ${(sin(teta) * cos(fi)).toStringAsFixed(6)} '
        '${cos(teta).toStringAsFixed(6)} ${(sin(teta) * sin(fi)).toStringAsFixed(6)}',
      );
    }
    if (sb.length > 1 << 20) oproznij();
  }
  for (var i = 0; i < n - 1; i++) {
    for (var j = 0; j < n; j++) {
      final a = i * n + j + 1, b = i * n + (j + 1) % n + 1;
      sb.writeln('f $a $b ${b + n} ${a + n}');
    }
    if (sb.length > 1 << 20) oproznij();
  }
  oproznij();
  out.closeSync();
  print('${args[0]}: ${File(args[0]).lengthSync() ~/ (1 << 20)} MB');
}
```

```console
$ dart run bin/obj_gen.dart sfera.obj 1000
sfera.obj: 57 MB
```

Generator też jest „strumieniowy”: zrzuca `StringBuffer` do pliku co ~1 MB, zamiast budować 57-megabajtowy napis.

---

## 4. Pomiar: czas i pamięć

Program porównujący trzy podejścia. Każde uruchamiamy w **osobnym procesie**, bo `ProcessInfo.maxRss` to szczyt pamięci całego procesu od startu — w jednym procesie drugi pomiar widziałby szczyt pierwszego.

```dart
// plik: bin/obj_bench.dart
import 'dart:convert';
import 'dart:io';

import 'package:parsowanie/strumienie/liczby.dart';
import 'package:parsowanie/strumienie/obj.dart';

/// Parsuje linie tekstowo: split + double.parse/int.parse.
class TekstowyObj {
  final pozycje = RosnacaF32(), indeksy = RosnacaU32();

  void linia(String l) {
    final p = l.split(' ');
    switch (p[0]) {
      case 'v':
        for (var k = 1; k <= 3; k++) {
          pozycje.dodaj(double.parse(p[k]));
        }
      case 'f':
        final w = [for (final s in p.skip(1)) int.parse(s.split('/')[0]) - 1];
        for (var t = 1; t + 1 < w.length; t++) {
          indeksy
            ..dodaj(w[0])
            ..dodaj(w[t])
            ..dodaj(w[t + 1]);
        }
    }
  }
}

Future<void> main(List<String> args) async {
  final [tryb, sciezka] = args;
  final sw = Stopwatch()..start();
  final (int poz, int ind) = switch (tryb) {
    'napis' => () {
      final t = TekstowyObj();
      File(sciezka).readAsStringSync().split('\n').forEach(t.linia);
      return (t.pozycje.dlugosc, t.indeksy.dlugosc);
    }(),
    'linie' => await () async {
      final t = TekstowyObj();
      await File(sciezka)
          .openRead()
          .transform(utf8.decoder)
          .transform(const LineSplitter())
          .forEach(t.linia);
      return (t.pozycje.dlugosc, t.indeksy.dlugosc);
    }(),
    'bajty' => await () async {
      final s = await File(sciezka)
          .openRead()
          .transform(const DekoderObj())
          .single;
      return (s.pozycje.length, s.indeksy.length);
    }(),
    'nic' => (0, 0),
    _ => throw ArgumentError('tryb: nic | napis | linie | bajty'),
  };
  print(
    '$tryb: ${sw.elapsedMilliseconds} ms, wierzchołki: ${poz ~/ 3}, '
    'trójkąty: ${ind ~/ 3}, szczyt RSS: ${ProcessInfo.maxRss >> 20} MB',
  );
}
```

Kompilujemy AOT, żeby czas kompilacji JIT i pamięć kompilatora nie zaburzały pomiaru:

```console
$ dart compile exe bin/obj_bench.dart -o obj_bench
$ ./obj_bench nic sfera.obj
nic: 0 ms, wierzchołki: 0, trójkąty: 0, szczyt RSS: 13 MB
$ ./obj_bench napis sfera.obj
napis: 551 ms, wierzchołki: 1000000, trójkąty: 1998000, szczyt RSS: 254 MB
$ ./obj_bench linie sfera.obj
linie: 535 ms, wierzchołki: 1000000, trójkąty: 1998000, szczyt RSS: 72 MB
$ ./obj_bench bajty sfera.obj
bajty: 219 ms, wierzchołki: 1000000, trójkąty: 1998000, szczyt RSS: 61 MB
```

(Drugie uruchomienie: 581 / 561 / 221 ms, RSS bez zmian ±3 MB. Pod `dart run` czasy były wyższe — 693 / 1042 / 501 ms — a RSS o ok. 150 MB wyższy przez kompilator JIT.)

Co z tego wynika:

- **Pamięć:** `readAsStringSync` trzyma cały plik jako `String` (57 MB, a dla znaków spoza Latin-1 — 114 MB), plus listę 2 mln napisów-linii z `split`. Strumieniowe podejścia trzymają tylko jeden kawałek (64 KB) i wynik.
- **Czas:** `LineSplitter` sam w sobie jest szybki, ale wciąż tworzymy `String` na linię, listę z `split(' ')` i napisy na każdą liczbę. Parser bajtowy nie alokuje nic na linię — stąd 2,5× szybciej.
- Wynik też kosztuje: 36 MB danych w rosnących listach, które przy podwajaniu chwilowo potrzebują 1,5× tyle. Jeśli format podaje liczniki z góry (jak nagłówek PLY), alokuj raz, ale dopiero po sprawdzeniu licznika względem rozmiaru pliku.

> **W aplikacji graficznej:** patrz na szczyt pamięci, nie na średnią: to on decyduje, czy system na tablecie zakończy aplikację. Mierz `ProcessInfo.maxRss` w osobnym procesie (albo w izolowanym teście), a `ProcessInfo.currentRss` do obserwowania przebiegu w czasie.

## Ściągawka

| Podejście | Czas (57 MB OBJ, AOT) | Szczyt RSS | Kiedy |
|-----------|-----------------------|------------|-------|
| `readAsStringSync()` + `split` | ~550–580 ms | ~255 MB | małe pliki, skrypty |
| `openRead` + `utf8.decoder` + `LineSplitter` + `split` | ~535–560 ms | ~72–75 MB | format tekstowy, umiarkowana skala |
| `openRead` + parser bajtowy | ~220 ms | ~61 MB | duże pliki, aplikacje |

---

## Podsumowanie

1. Strumień dzieli dane w dowolnych miejscach; parser pamięta tylko niedokończoną linię i opróżnia ją przy zamknięciu.
2. Dzielenie po bajcie `\n` jest bezpieczne w UTF-8; dekodowanie kawałków osobno — nie.
3. Parsowanie liczb z bajtów: szybka ścieżka Clingera (≤ 15 cyfr, |wykładnik| ≤ 22) daje wynik identyczny z `double.parse`; reszta — `double.parse`. Naiwne sumowanie cyfr myli się na ostatnich bitach.
4. Wyniki trzymaj w tablicach typowanych, nie w `List<double>`.
5. `Converter` z `startChunkedConversion` działa i na całych danych, i w `stream.transform`.
6. Testuj niezależność wyniku od podziału na kawałki — losowymi podziałami.
7. Mierz w osobnych procesach (AOT): czas `Stopwatch`, szczyt pamięci `ProcessInfo.maxRss`.

---

## Ćwiczenia

### Ćwiczenie 1: Znak na granicy (Przewidź wynik)

```dart
import 'dart:convert';

Future<void> main() async {
  final bajty = utf8.encode('v 1 2 3 # żółw\n');
  final pol = bajty.indexOf(0xC5) + 1; // w środku 'ż'
  final kawalki = [bajty.sublist(0, pol), bajty.sublist(pol)];

  print(kawalki.map((k) => utf8.decode(k, allowMalformed: true)).join());
  print(await Stream<List<int>>.fromIterable(kawalki).transform(utf8.decoder).join());
  try {
    print(kawalki.map(utf8.decode).join());
  } on FormatException catch (e) {
    print('FormatException: ${e.message}');
  }
}
// Oczekiwane wyjście:
// v 1 2 3 # ��ółw
//
// v 1 2 3 # żółw
//
// FormatException: Unfinished UTF-8 octet sequence
```

<details><summary>Odpowiedź</summary>

`ż` to w UTF-8 dwa bajty `C5 BC`; podział przechodzi między nimi.

1. Dekodowanie kawałków osobno z `allowMalformed: true` zamienia oba „pół-znaki” na `U+FFFD` (�) — **po cichu** psuje dane.
2. `utf8.decoder` w strumieniu pamięta niedokończoną sekwencję między kawałkami — wynik poprawny.
3. Bez `allowMalformed` pierwszy kawałek rzuca `FormatException`, więc błąd przynajmniej widać.

Przy okazji: `Stream<List<int>>` w przykładzie jest konieczne. `utf8.encode` zwraca `Uint8List`, więc `Stream.fromIterable(kawalki)` miałby typ `Stream<Uint8List>`, a `utf8.decoder` to `StreamTransformer<List<int>, String>` — transformatory nie są kowariantne i kompilator odrzuca takie wywołanie („The argument type 'Utf8Decoder' can't be assigned to the parameter type 'StreamTransformer<Uint8List, dynamic>'”). `File.openRead()` zwraca `Stream<List<int>>`, więc tam problemu nie ma.

Parser bajtowy z tego modułu w ogóle nie dekoduje UTF-8, więc ten problem go nie dotyczy (komentarze i nazwy pomija jako bajty).

</details>

### Ćwiczenie 2: Zgubiony trójkąt (Znajdź błąd)

Ta wersja parsera liczy linie z wierzchołkami. Na pliku z 3 wierzchołkami zwraca 2. Dlaczego?

```dart
import 'dart:convert';
import 'dart:typed_data';

class Licznik {
  Uint8List _reszta = Uint8List(0);
  int wierzcholki = 0;

  void dodaj(List<int> kawalek) {
    final b = Uint8List.fromList([..._reszta, ...kawalek]);
    var start = 0;
    for (var nl = b.indexOf(0x0A); nl >= 0; nl = b.indexOf(0x0A, start)) {
      if (b[start] == 0x76) wierzcholki++;
      start = nl + 1;
    }
    _reszta = Uint8List.sublistView(b, start);
  }

  int zamknij() => wierzcholki;
}

void main() {
  final l = Licznik()
    ..dodaj(utf8.encode('v 0 0 0\nv 1 0'))
    ..dodaj(utf8.encode(' 0\nv 0 1 0'));
  print(l.zamknij());
}
// Oczekiwane wyjście:
// 2
```

<details><summary>Odpowiedź</summary>

`zamknij()` nie przetwarza `_reszta` — ostatnia linia `v 0 1 0` nie kończy się `\n` i ginie. Pliki bez końcowego znaku nowej linii są częste (edytory, generatory). Poprawka:

```dart
import 'dart:convert';
import 'dart:typed_data';

class Licznik {
  Uint8List _reszta = Uint8List(0);
  int wierzcholki = 0;

  void dodaj(List<int> kawalek) {
    final b = Uint8List.fromList([..._reszta, ...kawalek]);
    var start = 0;
    for (var nl = b.indexOf(0x0A); nl >= 0; nl = b.indexOf(0x0A, start)) {
      _linia(b, start);
      start = nl + 1;
    }
    _reszta = Uint8List.sublistView(b, start);
  }

  void _linia(Uint8List b, int start) {
    if (start < b.length && b[start] == 0x76) wierzcholki++;
  }

  int zamknij() {
    if (_reszta.isNotEmpty) _linia(_reszta, 0);
    _reszta = Uint8List(0);
    return wierzcholki;
  }
}

void main() {
  final l = Licznik()
    ..dodaj(utf8.encode('v 0 0 0\nv 1 0'))
    ..dodaj(utf8.encode(' 0\nv 0 1 0'));
  print(l.zamknij());
}
// Oczekiwane wyjście:
// 3
```

Przy okazji: `[..._reszta, ...kawalek]` kopiuje **cały** kawałek w każdym wywołaniu (i przez `List<int>`, element po elemencie). `ParserObj` dokleja do reszty tylko początek kawałka do pierwszego `\n`, a resztę parsuje w miejscu.

</details>

### Ćwiczenie 3: Paczki wierzchołków (Przepisz idiomatycznie)

Funkcja wysyła wierzchołki do „GPU” w paczkach po `n`, ręcznie sterując `StreamController`em. Przepisz ją na generator `async*`.

```dart
import 'dart:async';
import 'dart:typed_data';

Stream<Float32List> paczki(Stream<double> liczby, int n) {
  final kontroler = StreamController<Float32List>();
  var bufor = <double>[];
  liczby.listen(
    (x) {
      bufor.add(x);
      if (bufor.length == n * 3) {
        kontroler.add(Float32List.fromList(bufor));
        bufor = <double>[];
      }
    },
    onError: kontroler.addError,
    onDone: () {
      if (bufor.isNotEmpty) kontroler.add(Float32List.fromList(bufor));
      kontroler.close();
    },
  );
  return kontroler.stream;
}

Future<void> main() async {
  final liczby = Stream.fromIterable([for (var i = 0; i < 21; i++) i.toDouble()]);
  await for (final p in paczki(liczby, 3)) {
    print('wierzchołki: ${p.length ~/ 3}, ${p.first}…${p.last}');
  }
}
// Oczekiwane wyjście:
// wierzchołki: 3, 0.0…8.0
// wierzchołki: 3, 9.0…17.0
// wierzchołki: 1, 18.0…20.0
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

Stream<Float32List> paczki(Stream<double> liczby, int n) async* {
  var bufor = Float32List(n * 3);
  var i = 0;
  await for (final x in liczby) {
    bufor[i++] = x;
    if (i == bufor.length) {
      yield bufor;
      bufor = Float32List(n * 3);
      i = 0;
    }
  }
  if (i > 0) yield Float32List.sublistView(bufor, 0, i);
}

Future<void> main() async {
  final liczby = Stream.fromIterable([for (var i = 0; i < 21; i++) i.toDouble()]);
  await for (final p in paczki(liczby, 3)) {
    print('wierzchołki: ${p.length ~/ 3}, ${p.first}…${p.last}');
  }
}
// Oczekiwane wyjście:
// wierzchołki: 3, 0.0…8.0
// wierzchołki: 3, 9.0…17.0
// wierzchołki: 1, 18.0…20.0
```

Generator `async*` sam obsługuje błędy (przechodzą przez `await for`), anulowanie subskrypcji (wersja z kontrolerem słuchała źródła dalej, nawet gdy nikt nie słuchał wyniku) i pauzę — `yield` czeka, aż odbiorca będzie gotowy (moduł [8.2, część 1](../../01-jezyk/08-async/02-streams.md)). Bufor jest od razu `Float32List`, bez pośredniej `List<double>`. Po `yield` tworzymy nowy bufor, bo odbiorca może trzymać poprzedni (np. kolejka wysyłki do GPU).

</details>

### Ćwiczenie 4: Chmura punktów w stałej pamięci (Zadanie)

Plik XYZ to linie `x y z` (spacje lub tabulatory, czasem `\r\n`). Napisz klasę `StatystykiXyz` z metodami `dodaj(List<int> kawalek)` i `({int punktow, List<double> min, List<double> max, List<double> srodek}) zamknij()`, która **nie przechowuje punktów** — tylko liczniki i sumy. Użyj `parsujLiczbe` na bajtach. Sprawdź, że wynik nie zależy od podziału na kawałki.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/strumienie/liczby.dart';

class StatystykiXyz {
  final _min = [double.infinity, double.infinity, double.infinity];
  final _max = [-double.infinity, -double.infinity, -double.infinity];
  final _suma = [0.0, 0.0, 0.0];
  var _punktow = 0;
  Uint8List? _reszta;

  void dodaj(List<int> kawalek) {
    var b = kawalek is Uint8List ? kawalek : Uint8List.fromList(kawalek);
    if (_reszta case final r?) {
      b = Uint8List(r.length + b.length)
        ..setAll(0, r)
        ..setAll(r.length, b); // dla prostoty: całe doklejenie
      _reszta = null;
    }
    var start = 0;
    for (var nl = b.indexOf(0x0A); nl >= 0; nl = b.indexOf(0x0A, start)) {
      _linia(b, start, nl);
      start = nl + 1;
    }
    if (start < b.length) _reszta = Uint8List.fromList(b.sublist(start));
  }

  void _linia(Uint8List b, int i, int koniec) {
    final xyz = <double>[];
    while (xyz.length < 3) {
      while (i < koniec && (b[i] == 0x20 || b[i] == 0x09 || b[i] == 0x0D)) {
        i++;
      }
      if (i == koniec) break;
      final s = i;
      while (i < koniec && b[i] != 0x20 && b[i] != 0x09 && b[i] != 0x0D) {
        i++;
      }
      xyz.add(parsujLiczbe(b, s, i));
    }
    if (xyz.isEmpty) return; // pusta linia
    if (xyz.length < 3) throw FormatException('punkt ma mniej niż 3 współrzędne');
    _punktow++;
    for (var k = 0; k < 3; k++) {
      _min[k] = min(_min[k], xyz[k]);
      _max[k] = max(_max[k], xyz[k]);
      _suma[k] += xyz[k];
    }
  }

  ({int punktow, List<double> min, List<double> max, List<double> srodek}) zamknij() {
    if (_reszta case final r?) _linia(r, 0, r.length);
    _reszta = null;
    return (
      punktow: _punktow,
      min: _min,
      max: _max,
      srodek: [for (final s in _suma) s / _punktow],
    );
  }
}

void main() {
  const tekst = '1 2 3\r\n-1\t0.5 4\n\n2.5 -3 1e1\n0 0 0';
  final bajty = utf8.encode(tekst);
  final wzor = (StatystykiXyz()..dodaj(bajty)).zamknij();
  print(wzor);
  final r = Random(3);
  var zgodne = 0;
  for (var proba = 0; proba < 1000; proba++) {
    final s = StatystykiXyz();
    for (var i = 0; i < bajty.length;) {
      final j = min(bajty.length, i + 1 + r.nextInt(6));
      s.dodaj(bajty.sublist(i, j));
      i = j;
    }
    if ('${s.zamknij()}' == '$wzor') zgodne++;
  }
  print('zgodne podziały: $zgodne/1000');
}
// Oczekiwane wyjście:
// (max: [2.5, 2.0, 10.0], min: [-1.0, -3.0, 0.0], punktow: 4, srodek: [0.625, -0.125, 4.25])
// zgodne podziały: 1000/1000
```

Pamięć jest stała niezależnie od rozmiaru pliku — poza resztą, która ma długość najdłuższej linii. Tu reszta jest doklejana do **całego** kawałka (prościej, ale to kopia 64 KB na kawałek); `ParserObj` pokazuje wersję bez tej kopii. Dla pliku bez punktów `srodek` to trzy razy NaN, a `min`/`max` są nieskończone, więc wywołujący musi najpierw sprawdzić `punktow`. Uwaga na sumę: przy setkach milionów punktów zwykłe sumowanie traci precyzję — wtedy sumuj kompensacyjnie (Kahan) albo licz średnią przyrostowo.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [3.2 Zapis binarny i serializacja](../03-binaria/02-zapis-binarny.md) · **Następny moduł:** [4.2 Parsowanie równoległe w isolate'ach](02-parsowanie-rownolegle.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
