---
id: "4.2"
title: "Parsowanie równoległe w isolate'ach"
difficulty: "advanced"
section: "04-strumienie"
prerequisites:
  - "Parsowanie strumieniowe dużych plików"
  - "Isolate'y"
---

# 4.2 Parsowanie równoległe w isolate'ach

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Isolate'y](../../01-jezyk/08-async/04-isolates.md), [4.1 Parsowanie strumieniowe](01-parsowanie-strumieniowe.md)
- **Cele nauki:**
  1. Podzielić plik tekstowy na zakresy bajtów wyrównane do granic linii, czytając tylko małe okna wokół punktów podziału.
  2. Parsować zakresy w osobnych isolate'ach i połączyć wyniki — także wtedy, gdy fragmenty odwołują się do siebie nawzajem (ujemne indeksy OBJ).
  3. Zwracać duże tablice z isolate'ów bez kopiowania (`Isolate.exit`) i wiedzieć, kiedy `TransferableTypedData` pomaga, a kiedy nie.
  4. Zmierzyć przyspieszenie i wyjaśnić, dlaczego jest dalekie od liczby rdzeni.

---

Moduł [8.4, część 1](../../01-jezyk/08-async/04-isolates.md) wyjaśnia, czym są isolate'y, `Isolate.run` i porty. Tu stosujemy je do konkretnego problemu: 241-megabajtowy OBJ, sześć rdzeni, jak najkrótszy czas do gotowej siatki.

Parser działający w jednym isolate'cie ma prostą granicę: jeden rdzeń robi całą pracę, a pozostałe czekają. Format liniowy zachęca do podziału, bo większość linii da się przeczytać osobno. Trudności siedzą w szczegółach. Cięcie w środku linii psuje dane, ściana może odwoływać się do wierzchołków, które czytał inny isolate, a odesłanie dużych tablic potrafi zjeść część zysku. W tym module rozwiążesz te trzy problemy po kolei, a potem zmierzysz, ile naprawdę dał podział pracy.

Wynik pomiaru (sekcja 4): **ok. 2× szybciej na 6 rdzeniach** — dużo mniej, niż sugeruje liczba rdzeni. Przyczyny są w sekcji 4.

---

Sama liczba rdzeni mówi przy tym mniej, niż się wydaje, bo nie wszystkie muszą być równie szybkie, a część pracy i tak zostaje w jednym wątku.

## 1. Podział pliku na zakresy

Każdy isolate dostaje zakres `[od, do)` bajtów, który zaczyna się na początku linii i kończy tuż po `\n`. Żeby znaleźć granice, nie czytamy całego pliku — skaczemy do punktu `długość · k / n` i czytamy małe okno aż do najbliższego `\n`:

```dart
import 'dart:io';

import 'package:parsowanie/strumienie/rownolegle.dart';

void main() {
  final katalog = Directory.systemTemp.createTempSync('podzial');
  final plik = File('${katalog.path}/maly.obj')
    ..writeAsStringSync('v 0 0 0\nv 1 0 0\nv 0 1 0\nf 1 2 3\n'
        'v 1 1 0\nf -4 -3/1 -2/1/1 -1\nv 2 2 2\nf -1 -2 -3\nf 1 2 5');
  final bajty = plik.readAsBytesSync();
  print('długość: ${bajty.length} B');
  for (final n in [1, 3, 8]) {
    final zakresy = podzielNaZakresy(plik.path, n);
    print('n=$n: $zakresy');
  }
  for (final (od, do_) in podzielNaZakresy(plik.path, 3)) {
    print('---\n${String.fromCharCodes(bajty, od, do_).trimRight()}');
  }
  katalog.deleteSync(recursive: true);
}
// Oczekiwane wyjście:
// długość: 86 B
// n=1: [(0, 86)]
// n=3: [(0, 32), (32, 60), (60, 86)]
// n=8: [(0, 16), (16, 24), (24, 40), (40, 60), (60, 68), (68, 79), (79, 86)]
// ---
// v 0 0 0
// v 1 0 0
// v 0 1 0
// f 1 2 3
// ---
// v 1 1 0
// f -4 -3/1 -2/1/1 -1
// ---
// v 2 2 2
// f -1 -2 -3
// f 1 2 5
```

Dla `n = 8` dostaliśmy mniej zakresów: dwa punkty podziału wypadły w tej samej linii, więc ich granice się pokryły. W dużym pliku to nie występuje, ale funkcja musi to obsłużyć — inaczej powstałby pusty zakres albo zakres „do tyłu”.

---

## 2. Fragmenty i łączenie

Parser fragmentu dostaje pełne linie (podział gwarantuje, że żadna nie jest ucięta), więc nie potrzebuje logiki „reszty” z modułu 4.1. Ma za to inny problem: **nie wie, ile wierzchołków było przed jego fragmentem**.

- Indeks dodatni (`f 7 8 9`) jest bezwzględny: `n − 1`. Można go zapisać od razu, ale **nie da się sprawdzić**, czy wierzchołek już istnieje — to wyjdzie dopiero przy łączeniu, gdy wiadomo, ile wierzchołków było wcześniej.
- Indeks ujemny (`f -1 -2 -3`) jest względny wobec wierzchołków wczytanych do tej pory. Fragment zna tylko własne, więc zapisuje indeks **lokalny** (może być ujemny, gdy sięga do poprzedniego fragmentu!) i pamięta jego pozycję w `wzgledne`. Przy łączeniu dodajemy do niego liczbę wierzchołków wszystkich wcześniejszych fragmentów.

Plik `lib/strumienie/rownolegle.dart` zawiera cały potok: `podzielNaZakresy` (podział z sekcji 1), `parsujFragment` z wynikiem `FragmentObj`, `zlacz` oraz `parsujRownolegle`, która uruchamia isolate'y:

```mermaid
flowchart LR
    P["plik OBJ"] --> Z["podzielNaZakresy<br/>granice na początkach linii"]
    Z --> I1["isolate 1<br/>_czytajZakres → parsujFragment"]
    Z --> I2["isolate 2<br/>_czytajZakres → parsujFragment"]
    Z --> I3["isolate n<br/>_czytajZakres → parsujFragment"]
    I1 -->|"FragmentObj"| L["zlacz<br/>przesunięcie indeksów względnych,<br/>sprawdzenie zakresu"]
    I2 -->|"FragmentObj"| L
    I3 -->|"FragmentObj"| L
    L --> S["SiatkaObj"]
```

Podział skacze do punktu `dl * k ~/ czesci` i czyta okna po 4096 bajtów, aż znajdzie `\n`; granica wypada tuż za nim. Punkt, który wypadł przed ostatnią granicą (albo w tej samej linii), jest pomijany — stąd mniej zakresów dla `n = 8` w sekcji 1:

```dart nocheck
    for (var k = 1; k < czesci; k++) {
      var poz = dl * k ~/ czesci;
      if (poz <= granice.last) continue;
      f.setPositionSync(poz);
      while (true) {
        final n = f.readIntoSync(okno);
        if (n == 0) {
          poz = dl;
          break;
        }
        final nl = Uint8List.sublistView(okno, 0, n).indexOf(0x0A);
        if (nl >= 0) {
          poz += nl + 1;
          break;
        }
        poz += n;
      }
      if (poz < dl && poz > granice.last) granice.add(poz);
    }
```

Wynik jednego fragmentu: tablice i rekord `siega`. Indeksy dodatnie są już globalne (`n − 1`), a ujemne zapisujemy lokalnie i pamiętamy ich pozycje w `wzgledne` do korekty. Indeksy są w `Int32List`, bo lokalny indeks może być ujemny. Rekord `siega` zastępuje listę indeksów do sprawdzenia: skoro do fragmentu mieści się indeks sięgający najdalej, mieszczą się też wszystkie pozostałe:

```dart nocheck
class FragmentObj {
  FragmentObj(this.pozycje, this.indeksy, this.wzgledne, this.siega);
  final Float32List pozycje;
  final Int32List indeksy;
  final Uint32List wzgledne; // pozycje w [indeksy] wymagające przesunięcia
  final Siega siega;
}

/// Indeks, który sięga najdalej poza fragment: ilu wierzchołków [brakuje]
/// w samym fragmencie, wartość z pliku i jej położenie.
typedef Siega = ({int brakuje, int indeks, int offset});
```

W `parsujFragment` indeks ujemny liczy się od wierzchołków wczytanych **w tym fragmencie**. Przy dzieleniu ściany wachlarzem na trójkąty lokalna funkcja `dodaj` zapisuje w `wzgledne` pozycję każdego indeksu, który pochodzi z ujemnego. Wierzchołek `n` (dodatni albo ujemny) wymaga, żeby przed fragmentem było co najmniej `n − lokalnych` wierzchołków:

```dart nocheck
        final lokalnych = pozycje.dlugosc ~/ 3;
        if (n - lokalnych > siega.brakuje) {
          siega = (
            brakuje: n - lokalnych,
            indeks: ujemny ? -n : n,
            offset: offset + p,
          );
        }
        sciana.add(ujemny ? lokalnych - n : n - 1);
        wzglSciana.add(ujemny);
      }
      if (sciana.length < 3) {
        throw FormatException(
          'ściana ma mniej niż 3 wierzchołki',
          null,
          offset + s,
        );
      }
      void dodaj(int w) {
        if (wzglSciana[w]) wzgledne.dodaj(indeksy.dlugosc);
        indeksy.dodaj(sciana[w]);
      }
```

`zlacz` alokuje wynik raz, w docelowym rozmiarze, i kopiuje fragmenty `setRange`. Do indeksów względnych dodaje liczbę wierzchołków wcześniejszych fragmentów (`przesuniecie`). Zakres sprawdza jednym porównaniem na fragment: `siega.brakuje` nie może być większe niż `przesuniecie`. Odrzuca to także indeks wierzchołka zdefiniowanego dopiero niżej w pliku, tak jak parser sekwencyjny:

```dart nocheck
  for (final f in fragmenty) {
    pozycje.setRange(p, p + f.pozycje.length, f.pozycje);
    final przesuniecie = p ~/ 3;
    final (:brakuje, :indeks, :offset) = f.siega;
    if (brakuje > przesuniecie) {
      final bylo = przesuniecie + indeks.abs() - brakuje;
      throw FormatException(
        'indeks $indeks poza zakresem (wierzchołków: $bylo)',
        null,
        offset,
      );
    }
    final ind = f.indeksy;
    indeksy.setRange(q, q + ind.length, ind);
    for (final w in f.wzgledne) {
      indeksy[q + w] = ind[w] + przesuniecie;
    }
    p += f.pozycje.length;
    q += ind.length;
  }
```

Na koniec `parsujRownolegle` uruchamia jeden `Isolate.run` na zakres i czeka na wszystkie wyniki:

- **Każdy isolate sam otwiera plik i czyta swój zakres** (`_czytajZakres`). Alternatywa — przeczytać plik w głównym isolate'cie i wysłać fragmenty — kopiowałaby każdy bajt dodatkowo i obciążała główny isolate.
- Zamknięcie przekazane do `Isolate.run` przechwytuje tylko `sciezka`, `od` i `do_` — małe wartości. Gdyby przypadkiem przechwyciło duży obiekt z otoczenia (np. `this`), zostałby skopiowany do nowego isolate'u (moduł [8.4, część 1](../../01-jezyk/08-async/04-isolates.md)).

```dart nocheck
FragmentObj _czytajZakres(String sciezka, int od, int do_) {
  final f = File(sciezka).openSync();
  try {
    f.setPositionSync(od);
    return parsujFragment(f.readSync(do_ - od), od);
  } finally {
    f.closeSync();
  }
}

/// Parsuje OBJ w [izolatow] isolate'ach naraz.
Future<SiatkaObj> parsujRownolegle(String sciezka, int izolatow) async {
  final zakresy = podzielNaZakresy(sciezka, izolatow);
  final fragmenty = await Future.wait([
    for (final (od, do_) in zakresy)
      Isolate.run(() => _czytajZakres(sciezka, od, do_)),
  ]);
  return zlacz(fragmenty);
}
```

<details><summary>Pełny plik: <code>lib/strumienie/rownolegle.dart</code> (208 linii)</summary>

```dart
// plik: lib/strumienie/rownolegle.dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'liczby.dart';
import 'obj.dart';

/// Dzieli plik na [czesci] zakresów bajtów, których granice wypadają tuż po '\n'.
List<(int, int)> podzielNaZakresy(String sciezka, int czesci) {
  final f = File(sciezka).openSync();
  try {
    final dl = f.lengthSync();
    final granice = [0];
    final okno = Uint8List(4096);
    for (var k = 1; k < czesci; k++) {
      var poz = dl * k ~/ czesci;
      if (poz <= granice.last) continue;
      f.setPositionSync(poz);
      while (true) {
        final n = f.readIntoSync(okno);
        if (n == 0) {
          poz = dl;
          break;
        }
        final nl = Uint8List.sublistView(okno, 0, n).indexOf(0x0A);
        if (nl >= 0) {
          poz += nl + 1;
          break;
        }
        poz += n;
      }
      if (poz < dl && poz > granice.last) granice.add(poz);
    }
    granice.add(dl);
    return [
      for (var i = 0; i + 1 < granice.length; i++) (granice[i], granice[i + 1]),
    ];
  } finally {
    f.closeSync();
  }
}

/// Wynik jednego fragmentu: indeksy dodatnie są już globalne (n − 1),
/// a ujemne zapisujemy lokalnie i pamiętamy ich pozycje do korekty.
class FragmentObj {
  FragmentObj(this.pozycje, this.indeksy, this.wzgledne, this.siega);
  final Float32List pozycje;
  final Int32List indeksy;
  final Uint32List wzgledne; // pozycje w [indeksy] wymagające przesunięcia
  final Siega siega;
}

/// Indeks, który sięga najdalej poza fragment: ilu wierzchołków [brakuje]
/// w samym fragmencie, wartość z pliku i jej położenie.
typedef Siega = ({int brakuje, int indeks, int offset});

class _RosnacaI32 {
  Int32List _d = Int32List(1024);
  int dlugosc = 0;
  void dodaj(int v) {
    if (dlugosc == _d.length) {
      _d = Int32List(dlugosc * 2)..setRange(0, dlugosc, _d);
    }
    _d[dlugosc++] = v;
  }

  Int32List get widok => Int32List.sublistView(_d, 0, dlugosc);
}

/// Parsuje kompletne linie z [b]; [offset] to położenie [b] w pliku (do błędów).
FragmentObj parsujFragment(Uint8List b, int offset) {
  final pozycje = RosnacaF32();
  final indeksy = _RosnacaI32();
  final wzgledne = RosnacaU32();
  final sciana = <int>[];
  final wzglSciana = <bool>[];
  Siega siega = (brakuje: 0, indeks: 0, offset: 0);
  var i = 0;
  int slowo(int koniec) {
    while (i < koniec && (b[i] == 0x20 || b[i] == 0x09 || b[i] == 0x0D)) {
      i++;
    }
    final s = i;
    while (i < koniec && b[i] != 0x20 && b[i] != 0x09 && b[i] != 0x0D) {
      i++;
    }
    return s;
  }

  while (i < b.length) {
    var koniec = b.indexOf(0x0A, i);
    if (koniec < 0) koniec = b.length;
    final s = slowo(koniec);
    if (i - s == 1 && b[s] == 0x76) {
      for (var k = 0; k < 3; k++) {
        final p = slowo(koniec);
        if (p == i) {
          throw FormatException('za mało współrzędnych', null, offset + p);
        }
        try {
          pozycje.dodaj(parsujLiczbe(b, p, i));
        } on FormatException catch (e) {
          throw FormatException(e.message, null, offset + p);
        }
      }
    } else if (i - s == 1 && b[s] == 0x66) {
      sciana.clear();
      wzglSciana.clear();
      while (true) {
        final p = slowo(koniec);
        if (p == i) break;
        var k = p, n = 0;
        final ujemny = b[k] == 0x2D;
        if (ujemny) k++;
        while (k < i && b[k] != 0x2F && n < 1 << 31) {
          final c = b[k++] - 0x30;
          if (c < 0 || c > 9) n = 1 << 31; // nie cyfra → błąd niżej
          n = n * 10 + c;
        }
        if (n >= 1 << 31) n = 0;
        if (n == 0) throw FormatException('zły indeks', null, offset + p);
        final lokalnych = pozycje.dlugosc ~/ 3;
        if (n - lokalnych > siega.brakuje) {
          siega = (
            brakuje: n - lokalnych,
            indeks: ujemny ? -n : n,
            offset: offset + p,
          );
        }
        sciana.add(ujemny ? lokalnych - n : n - 1);
        wzglSciana.add(ujemny);
      }
      if (sciana.length < 3) {
        throw FormatException(
          'ściana ma mniej niż 3 wierzchołki',
          null,
          offset + s,
        );
      }
      void dodaj(int w) {
        if (wzglSciana[w]) wzgledne.dodaj(indeksy.dlugosc);
        indeksy.dodaj(sciana[w]);
      }

      for (var t = 1; t + 1 < sciana.length; t++) {
        dodaj(0);
        dodaj(t);
        dodaj(t + 1);
      }
    }
    i = koniec + 1;
  }
  return FragmentObj(pozycje.widok, indeksy.widok, wzgledne.widok, siega);
}

/// Łączy fragmenty: przesuwa indeksy względne i sprawdza zakres wszystkich.
SiatkaObj zlacz(List<FragmentObj> fragmenty) {
  final wszystkichPoz = fragmenty.fold(0, (s, f) => s + f.pozycje.length);
  final wszystkichInd = fragmenty.fold(0, (s, f) => s + f.indeksy.length);
  if (wszystkichPoz == 0) {
    throw const FormatException('brak wierzchołków — to nie jest plik OBJ?');
  }
  final pozycje = Float32List(wszystkichPoz);
  final indeksy = Uint32List(wszystkichInd);
  var p = 0, q = 0;
  for (final f in fragmenty) {
    pozycje.setRange(p, p + f.pozycje.length, f.pozycje);
    final przesuniecie = p ~/ 3;
    final (:brakuje, :indeks, :offset) = f.siega;
    if (brakuje > przesuniecie) {
      final bylo = przesuniecie + indeks.abs() - brakuje;
      throw FormatException(
        'indeks $indeks poza zakresem (wierzchołków: $bylo)',
        null,
        offset,
      );
    }
    final ind = f.indeksy;
    indeksy.setRange(q, q + ind.length, ind);
    for (final w in f.wzgledne) {
      indeksy[q + w] = ind[w] + przesuniecie;
    }
    p += f.pozycje.length;
    q += ind.length;
  }
  return SiatkaObj(pozycje, indeksy);
}

FragmentObj _czytajZakres(String sciezka, int od, int do_) {
  final f = File(sciezka).openSync();
  try {
    f.setPositionSync(od);
    return parsujFragment(f.readSync(do_ - od), od);
  } finally {
    f.closeSync();
  }
}

/// Parsuje OBJ w [izolatow] isolate'ach naraz.
Future<SiatkaObj> parsujRownolegle(String sciezka, int izolatow) async {
  final zakresy = podzielNaZakresy(sciezka, izolatow);
  final fragmenty = await Future.wait([
    for (final (od, do_) in zakresy)
      Isolate.run(() => _czytajZakres(sciezka, od, do_)),
  ]);
  return zlacz(fragmenty);
}
```

</details>

Zapisz jako `lib/strumienie/rownolegle.dart`.

Test: wynik równoległy musi być identyczny z sekwencyjnym dla każdej liczby części — także gdy ujemne indeksy sięgają przez granicę fragmentów:

```dart
import 'dart:io';

import 'package:parsowanie/strumienie/obj.dart';
import 'package:parsowanie/strumienie/rownolegle.dart';

Future<void> main() async {
  final katalog = Directory.systemTemp.createTempSync('rownolegle');
  final plik = File('${katalog.path}/maly.obj')
    ..writeAsStringSync('v 0 0 0\nv 1 0 0\nv 0 1 0\nf 1 2 3\n'
        'v 1 1 0\nf -4 -3/1 -2/1/1 -1\nv 2 2 2\nf -1 -2 -3\nf 1 2 5');
  final wzor = const DekoderObj().convert(plik.readAsBytesSync());
  print('sekwencyjnie: ${wzor.indeksy}');
  for (final n in [1, 2, 3, 4, 6, 8]) {
    final s = await parsujRownolegle(plik.path, n);
    final zgodne = '${s.pozycje}${s.indeksy}' == '${wzor.pozycje}${wzor.indeksy}';
    print('części: $n, zakresy: ${podzielNaZakresy(plik.path, n).length}, zgodne: $zgodne');
  }

  for (final zly in ['f 1 2 4\nv 1 1 0', 'f 1 2 -4', 'f 1 2', 'v 1 x 0']) {
    plik.writeAsStringSync('v 0 0 0\nv 1 0 0\nv 0 1 0\n$zly\n');
    try {
      await parsujRownolegle(plik.path, 2);
    } on FormatException catch (e) {
      print('bajt ${e.offset}: ${e.message}');
    }
  }
  katalog.deleteSync(recursive: true);
}
// Oczekiwane wyjście:
// sekwencyjnie: [0, 1, 2, 0, 1, 2, 0, 2, 3, 4, 3, 2, 0, 1, 4]
// części: 1, zakresy: 1, zgodne: true
// części: 2, zakresy: 2, zgodne: true
// części: 3, zakresy: 3, zgodne: true
// części: 4, zakresy: 4, zgodne: true
// części: 6, zakresy: 5, zgodne: true
// części: 8, zakresy: 7, zgodne: true
// bajt 30: indeks 4 poza zakresem (wierzchołków: 3)
// bajt 30: indeks -4 poza zakresem (wierzchołków: 3)
// bajt 24: ściana ma mniej niż 3 wierzchołki
// bajt 28: to nie jest liczba: "x"
```

Oba parsery odrzucają te same pliki, ale mogą zgłosić inny błąd. Sekwencyjny zatrzymuje się na pierwszym, a równoległy zgłasza błąd tego fragmentu, który pierwszy go wykryje, i dopiero na końcu, w `zlacz`, zły indeks.

Błędy zgłaszane przez `parsujFragment` i `zlacz` niosą **offset bajtowy w pliku**, nie numer linii — numeru linii fragment nie zna (musiałby wiedzieć, ile linii było wcześniej). Jeśli potrzebujesz numeru linii w komunikacie, policz go dopiero przy błędzie: przeczytaj plik do offsetu i policz `\n` — to rzadki przypadek, może być wolny.

---

## 3. Jak wynik wraca z isolate'u

O zysku z równoległości decyduje także to, ile kosztuje oddanie wyniku. Przy tablicach liczonych w dziesiątkach megabajtów jedno zbędne kopiowanie widać w czasie i w szczycie pamięci.

Isolate'y nie współdzielą obiektów: wynik trzeba przekazać. Pomiar trzech sposobów dla 64 MB danych:

```dart
import 'dart:async';
import 'dart:isolate';
import 'dart:typed_data';

const n = 16 * 1024 * 1024; // 16 mln float32 = 64 MB

Future<int> zmierz(String nazwa, void Function(SendPort) praca) async {
  final port = ReceivePort();
  late int start;
  await Isolate.spawn((SendPort p) => praca(p), port.sendPort);
  final wiadomosci = StreamIterator<Object?>(port);
  await wiadomosci.moveNext(); // sygnał "gotowe do wysłania"
  start = wiadomosci.current as int;
  await wiadomosci.moveNext();
  final odebrane = switch (wiadomosci.current) {
    final Float32List l => l,
    final TransferableTypedData t => t.materialize().asFloat32List(),
    _ => throw StateError('?'),
  };
  final koniec = DateTime.now().microsecondsSinceEpoch;
  port.close();
  print(
    '${nazwa.padRight(28)} ${((koniec - start) / 1000).toStringAsFixed(1).padLeft(6)} ms '
    '(${odebrane.length >> 20} M liczb, ostatnia ${odebrane.last})',
  );
  return koniec - start;
}

Float32List dane() => Float32List(n)..[n - 1] = 42;

Future<void> main() async {
  for (var i = 0; i < 2; i++) {
    await zmierz('SendPort.send (kopia)', (p) {
      final d = dane();
      p.send(DateTime.now().microsecondsSinceEpoch);
      p.send(d);
    });
    await zmierz('TransferableTypedData', (p) {
      final d = dane();
      p.send(DateTime.now().microsecondsSinceEpoch);
      p.send(TransferableTypedData.fromList([d]));
    });
    await zmierz('Isolate.exit', (p) {
      final d = dane();
      p.send(DateTime.now().microsecondsSinceEpoch);
      Isolate.exit(p, d);
    });
  }
}
// Przykładowe wyjście (zależy od maszyny):
// SendPort.send (kopia)          12.7 ms (16 M liczb, ostatnia 42.0)
// TransferableTypedData          12.1 ms (16 M liczb, ostatnia 42.0)
// Isolate.exit                    0.1 ms (16 M liczb, ostatnia 42.0)
// SendPort.send (kopia)           8.6 ms (16 M liczb, ostatnia 42.0)
// TransferableTypedData           7.7 ms (16 M liczb, ostatnia 42.0)
// Isolate.exit                    0.0 ms (16 M liczb, ostatnia 42.0)
```

- **`SendPort.send`** z żywego isolate'u **kopiuje** dane (kilka–kilkanaście ms na 64 MB, plus podwójna pamięć na chwilę).
- **`TransferableTypedData.fromList`** też kopiuje — w momencie tworzenia, po stronie nadawcy. Za to odbiór (`materialize()`) jest natychmiastowy, bez kopiowania. Zysk jest więc nie w łącznym czasie, tylko w tym, **który isolate płaci**: przy długo żyjącym workerze wysyłającym dane do isolate'u UI kopię robi worker, a UI tylko odbiera.
- **`Isolate.exit`** przekazuje graf obiektów bez kopiowania, więc czas nie zależy od długości tablic — isolate kończy się i odbiorca przejmuje jego obiekty. **`Isolate.run` używa `Isolate.exit` wewnętrznie** (w źródłach SDK 3.14: `_RemoteRunner._run` kończy się `Isolate.exit(resultPort, ...)`), dlatego zwracanie dużych `Float32List` z `Isolate.run` jest tanie.

> **W aplikacji graficznej:** we Flutterze `compute()` to w praktyce `Isolate.run`. Ważniejsze od przyspieszenia jest to, że parsowanie w ogóle **nie dzieje się w isolate'cie UI** — nawet sekwencyjne parsowanie w jednym tle eliminuje zacinanie się interfejsu. Łączenie fragmentów (tu 13–40 ms) też przenieś do tła: uruchom cały `parsujRownolegle` wewnątrz `Isolate.run` — isolate'y mogą tworzyć kolejne isolate'y.

---

## 4. Pomiar przyspieszenia

```dart
// plik: bin/obj_rownolegle.dart
import 'dart:io';
import 'dart:isolate';

import 'package:parsowanie/strumienie/obj.dart';
import 'package:parsowanie/strumienie/rownolegle.dart';

Future<void> main(List<String> args) async {
  final sciezka = args[0];
  print('rdzeni: ${Platform.numberOfProcessors}, '
      'plik: ${File(sciezka).lengthSync() >> 20} MB');

  var sw = Stopwatch()..start();
  final wzor = await File(sciezka).openRead().transform(const DekoderObj()).single;
  final bazowy = sw.elapsedMilliseconds;
  print('sekwencyjnie (strumień): $bazowy ms');

  for (final n in [1, 2, 4, 6, 8]) {
    sw = Stopwatch()..start();
    final zakresy = podzielNaZakresy(sciezka, n);
    final tPodzial = sw.elapsedMilliseconds;
    final fragmenty = await Future.wait([
      for (final (od, do_) in zakresy)
        Isolate.run(() {
          final f = File(sciezka).openSync()..setPositionSync(od);
          final bajty = f.readSync(do_ - od);
          f.closeSync();
          return parsujFragment(bajty, od);
        }),
    ]);
    final tParsowanie = sw.elapsedMilliseconds;
    final s = zlacz(fragmenty);
    final razem = sw.elapsedMilliseconds;
    assert(s.indeksy.length == wzor.indeksy.length);
    print('isolate\'y: $n → $razem ms (podział $tPodzial, parsowanie '
        '${tParsowanie - tPodzial}, łączenie ${razem - tParsowanie}), '
        'przyspieszenie ${(bazowy / razem).toStringAsFixed(1)}×');
  }
}
```

Plik 241 MB (sfera 2000 × 2000 z generatora z modułu 4.1), program skompilowany AOT, laptop z procesorem Apple A18 Pro: 6 rdzeni, z czego **2 wydajne i 4 energooszczędne** (`sysctl hw.perflevel0.physicalcpu` / `hw.perflevel1.physicalcpu`). Trzy kolejne uruchomienia:

```console
$ dart run bin/obj_gen.dart sfera2k.obj 2000
sfera2k.obj: 241 MB
$ dart compile exe bin/obj_rownolegle.dart -o obj_rownolegle
$ ./obj_rownolegle sfera2k.obj
rdzeni: 6, plik: 241 MB
sekwencyjnie (strumień): 898 ms
isolate'y: 1 → 1102 ms (podział 0, parsowanie 1077, łączenie 25), przyspieszenie 0.8×
isolate'y: 2 → 793 ms (podział 0, parsowanie 770, łączenie 23), przyspieszenie 1.1×
isolate'y: 4 → 586 ms (podział 2, parsowanie 545, łączenie 39), przyspieszenie 1.5×
isolate'y: 6 → 508 ms (podział 0, parsowanie 482, łączenie 26), przyspieszenie 1.8×
isolate'y: 8 → 442 ms (podział 0, parsowanie 428, łączenie 14), przyspieszenie 2.0×
$ ./obj_rownolegle sfera2k.obj
rdzeni: 6, plik: 241 MB
sekwencyjnie (strumień): 933 ms
isolate'y: 1 → 1069 ms (podział 0, parsowanie 1056, łączenie 13), przyspieszenie 0.9×
isolate'y: 2 → 781 ms (podział 0, parsowanie 767, łączenie 14), przyspieszenie 1.2×
isolate'y: 4 → 540 ms (podział 0, parsowanie 524, łączenie 16), przyspieszenie 1.7×
isolate'y: 6 → 483 ms (podział 0, parsowanie 460, łączenie 23), przyspieszenie 1.9×
isolate'y: 8 → 453 ms (podział 0, parsowanie 429, łączenie 24), przyspieszenie 2.1×
$ ./obj_rownolegle sfera2k.obj
rdzeni: 6, plik: 241 MB
sekwencyjnie (strumień): 881 ms
isolate'y: 1 → 1073 ms (podział 0, parsowanie 1058, łączenie 15), przyspieszenie 0.8×
isolate'y: 2 → 746 ms (podział 0, parsowanie 733, łączenie 13), przyspieszenie 1.2×
isolate'y: 4 → 504 ms (podział 0, parsowanie 489, łączenie 15), przyspieszenie 1.7×
isolate'y: 6 → 444 ms (podział 0, parsowanie 416, łączenie 28), przyspieszenie 2.0×
isolate'y: 8 → 471 ms (podział 0, parsowanie 431, łączenie 40), przyspieszenie 1.9×
```

Mediany z trzech uruchomień to 898 ms sekwencyjnie i 483 ms przy sześciu isolate'ach, czyli **ok. 1,9×**; pojedyncze wyniki dla 6 i 8 isolate'ów mieszczą się w 1,8–2,1×. Na obciążonej maszynie rozrzut jest dużo większy. Dlaczego nie 6×?

1. **Rdzenie nie są równe.** Dwa wydajne rdzenie robią większość pracy; energooszczędne są wyraźnie wolniejsze. Zakresy są równe w bajtach, więc całość czeka na najwolniejszy fragment. Czas mierzony wewnątrz isolate'ów: jeden isolate parsuje cały plik w ~950 ms, a przy sześciu każdy z nich potrzebuje 300–400 ms na 1/6 pracy — ponad dwa razy dłużej, niż wynikałoby z proporcji.
2. **Wspólny GC.** Isolate'y uruchomione przez `Isolate.run` należą do tej samej grupy i dzielą stertę; część pracy GC wymaga zatrzymania wszystkich isolate'ów grupy w bezpiecznym punkcie, więc intensywnie alokujący isolate spowalnia pozostałe (to uproszczenie — szczegóły zależą od wersji VM). Parser, który mało alokuje (tablice typowane, zero napisów na linię), skaluje się lepiej, i to jest drugi powód, by pilnować alokacji w 4.1.
3. **Przepustowość pamięci.** Parsowanie to głównie czytanie bajtów i pisanie floatów; sześć rdzeni konkuruje o tę samą pamięć. Udziału tego czynnika tu nie zmierzyliśmy.
4. **Część sekwencyjna.** Łączenie (13–40 ms) i otwarcie isolate'ów nie zrównoleglają się. Według prawa Amdahla liczy się ich udział w czasie **jednego** isolate'u: ok. 20 z 1100 ms to 2%, więc granica wynosi ok. 50× i to nie ona ogranicza wynik. Udział rośnie jednak wraz z równoległością: przy sześciu isolate'ach łączenie to już ok. 5% całego czasu.
5. **Jeden isolate wolniejszy od strumienia.** Wariant „1 isolate” czyta cały plik jednym `readSync` (241 MB w pamięci naraz) i płaci za start isolate'u; strumień z 4.1 trzyma tylko 64 KB.

Wniosek praktyczny: na tym laptopie parsowanie równoległe dało ok. 2×, a w kontenerze poniżej najwyżej 1,3×. Na maszynie z wieloma równymi rdzeniami wynik może być lepszy, więc zmierz go u siebie. Zanim podzielisz parser na isolate'y, upewnij się, że wersja sekwencyjna jest już szybka (4.1: 2,5× tylko dzięki bajtom zamiast napisów) — i że parsowanie w ogóle jest wąskim gardłem. Głębszą analizę wydajności (profilowanie, alokacje, `--observe`) omawia część 4 o wydajności.

> **Na serwerze z Linuksem:** liczby isolate'ów nie wyznaczaj z `Platform.numberOfProcessors`, jeśli program działa w kontenerze z limitem CPU. Poniżej ten sam program, skompilowany skrośnie (`dart compile exe --target-os linux --target-arch arm64 bin/obj_rownolegle.dart -o obj_rownolegle`) i uruchomiony w kontenerze Linux arm64 (Podman, `debian:bookworm`, maszyna wirtualna z 3 procesorami) — najpierw bez limitu, potem z `--cpus=1`. Przykładowe wyjście (zależy od maszyny):
>
> ```console
> $ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z docker.io/library/debian:bookworm /w/obj_rownolegle /w/sfera2k.obj
> rdzeni: 3, plik: 241 MB
> sekwencyjnie (strumień): 1236 ms
> isolate'y: 1 → 1581 ms (podział 11, parsowanie 1436, łączenie 134), przyspieszenie 0.8×
> isolate'y: 2 → 1185 ms (podział 11, parsowanie 1110, łączenie 64), przyspieszenie 1.0×
> isolate'y: 4 → 1033 ms (podział 13, parsowanie 913, łączenie 107), przyspieszenie 1.2×
> isolate'y: 6 → 1087 ms (podział 14, parsowanie 974, łączenie 99), przyspieszenie 1.1×
> isolate'y: 8 → 945 ms (podział 27, parsowanie 848, łączenie 70), przyspieszenie 1.3×
> $ podman run --rm --platform linux/arm64 --cpus=1 -v "$PWD":/w:Z docker.io/library/debian:bookworm /w/obj_rownolegle /w/sfera2k.obj
> rdzeni: 3, plik: 241 MB
> sekwencyjnie (strumień): 1273 ms
> isolate'y: 1 → 1634 ms (podział 10, parsowanie 1464, łączenie 160), przyspieszenie 0.8×
> isolate'y: 2 → 1444 ms (podział 11, parsowanie 1349, łączenie 84), przyspieszenie 0.9×
> isolate'y: 4 → 1796 ms (podział 15, parsowanie 1717, łączenie 64), przyspieszenie 0.7×
> isolate'y: 6 → 2154 ms (podział 10, parsowanie 2088, łączenie 56), przyspieszenie 0.6×
> isolate'y: 8 → 2178 ms (podział 13, parsowanie 2091, łączenie 74), przyspieszenie 0.6×
> ```
>
> Przy limicie jednego procesora `Platform.numberOfProcessors` nadal zwraca 3 (tyle samo pokazuje `nproc`): limit `--cpus` to kwota czasu procesora w cgroups, a nie mniejsza liczba widocznych procesorów. Program, który dobiera liczbę isolate'ów do „rdzeni”, uruchomi ich za dużo i będzie wolniejszy niż wersja sekwencyjna. W kontenerze przekaż liczbę isolate'ów z konfiguracji (zmienna środowiskowa, argument) albo odczytaj limit z `/sys/fs/cgroup/cpu.max`.

> **Pułapka:** dzielenie na zakresy działa dla formatów **liniowych**, w których każda linia jest niezależna (OBJ, XYZ, CSV bez wieloliniowych pól, NDJSON). CSV z polami w cudzysłowach zawierającymi `\n` albo JSON w jednym kawałku nie da się tak podzielić — punkt podziału może wypaść w środku napisu, a z samego okna nie da się tego rozpoznać.

## Ściągawka

| Krok | Technika | Pułapka |
|------|----------|---------|
| podział | `RandomAccessFile.setPositionSync` + szukanie `\n` w oknie 4 KB | dzielenie w stałych punktach tnie linie i liczby |
| parsowanie | `Isolate.run` na zakres; każdy isolate sam czyta swoje bajty | przekazywanie bajtów pliku do isolate'u to zbędna kopia |
| zależności między fragmentami | indeksy względne + korekta przy łączeniu | ujemne indeksy OBJ zależą od liczby wcześniejszych wierzchołków |
| powrót wyników | `Isolate.run` kończy isolate przez `Isolate.exit` — bez kopii | `SendPort.send` z żywego isolate'u kopiuje |
| łączenie | jedna alokacja + `setRange` | łączenie jest sekwencyjne (prawo Amdahla) |

---

## Podsumowanie

1. Podział na zakresy: skok do punktu podziału i szukanie `\n` w małym oknie; obsłuż pokrywające się granice.
2. Każdy isolate sam czyta swój zakres z pliku — nie przesyłaj bajtów z głównego isolate'u.
3. Zależności między fragmentami (ujemne indeksy) zapisuj lokalnie i koryguj przy łączeniu; walidację zakresu rób po zliczeniu całości.
4. `Isolate.run` zwraca wynik przez `Isolate.exit` — bez kopiowania. `SendPort.send` kopiuje; `TransferableTypedData` przenosi koszt kopii na nadawcę.
5. Realne przyspieszenie na 6 rdzeniach (2 wydajne + 4 energooszczędne): ok. 2×. Ogranicza je heterogeniczność rdzeni, wspólny GC, przepustowość pamięci i sekwencyjne łączenie.
6. Najpierw zoptymalizuj wersję sekwencyjną; równoległość mnoży to, co już jest.

---

## Ćwiczenia

### Ćwiczenie 1: Ile zakresów? (Przewidź wynik)

```dart
import 'dart:io';

import 'package:parsowanie/strumienie/rownolegle.dart';

void main() {
  final katalog = Directory.systemTemp.createTempSync('zakresy');
  final plik = File('${katalog.path}/a.obj')
    ..writeAsStringSync('v 1 1 1\nv 2 2 2\nf 1 2 3\n'); // 3 × 8 bajtów
  print(podzielNaZakresy(plik.path, 3));
  print(podzielNaZakresy(plik.path, 2));
  print(podzielNaZakresy(plik.path, 10).length);
  katalog.deleteSync(recursive: true);
}
// Oczekiwane wyjście:
// [(0, 16), (16, 24)]
// [(0, 16), (16, 24)]
// 3
```

<details><summary>Odpowiedź</summary>

- `n = 3`: pierwszy punkt to `24 · 1 / 3 = 8` — początek drugiej linii, ale szukamy `\n` **od** tego miejsca, więc granica to koniec drugiej linii: 16. Drugi punkt `16` nie jest większy od ostatniej granicy — pomijamy. Wynik: `[(0, 16), (16, 24)]`, tylko dwa zakresy.
- `n = 2`: punkt `12` (środek drugiej linii) → granica 16: `[(0, 16), (16, 24)]`.
- `n = 10`: punkty 2, 4, 7 dają granicę 8; 9, 12, 14 → 16; 16, 19, 21 → 24 (koniec pliku, nie dodajemy jej jako granicy wewnętrznej). Wynik: 3 zakresy.

Punkt podziału leżący dokładnie na początku linii przesuwa granicę o całą linię — to nie błąd (zakresy nadal są poprawne), tylko drobna nierówność podziału. Można ją usunąć, sprawdzając bajt `poz − 1`.

</details>

### Ćwiczenie 2: Suma, która się nie zgadza (Znajdź błąd)

Równoległe sumowanie współrzędnych `x` daje inny wynik niż sekwencyjne — bez żadnego wyjątku, bo funkcja „tolerancyjnie” pomija niepoprawne liczby. Dlaczego wynik się różni?

```dart
import 'dart:convert';
import 'dart:isolate';
import 'dart:typed_data';

double sumaX(Uint8List b) {
  var suma = 0.0;
  for (final linia in utf8.decode(b).split('\n')) {
    final pola = linia.split(' ');
    if (pola.length >= 2 && pola[0] == 'v') suma += double.tryParse(pola[1]) ?? 0;
  }
  return suma;
}

Future<void> main() async {
  final dane = utf8.encode([for (var i = 0; i < 1000; i++) 'v $i 0 0\n'].join());
  print('sekwencyjnie: ${sumaX(dane)}');
  const czesci = 4;
  final wyniki = await Future.wait([
    for (var k = 0; k < czesci; k++)
      Isolate.run(() => sumaX(Uint8List.sublistView(
          dane, dane.length * k ~/ czesci, dane.length * (k + 1) ~/ czesci))),
  ]);
  print('równolegle: ${wyniki.reduce((a, b) => a + b)}');
}
// Oczekiwane wyjście:
// sekwencyjnie: 499500.0
// równolegle: 499242.0
```

<details><summary>Odpowiedź</summary>

Granice fragmentów leżą w stałych punktach bajtowych i przecinają linie. Jeśli cięcie wypada w środku liczby (`v 74` | `9 0 0`), pierwszy fragment widzi poprawnie wyglądającą linię `v 74` i dodaje 74 zamiast 749, a drugi widzi `9 0 0`, które nie zaczyna się od `v`, i je pomija. Jeśli cięcie wypada tuż za `v ` — `double.tryParse('')` daje `null`, a `?? 0` ukrywa problem. Bez „tolerancji” (`double.parse`) przynajmniej część podziałów skończyłaby się wyjątkiem; tolerancyjny parser zamienia błąd w cicho zły wynik. Gdyby cięcie wypadło w środku wielobajtowego znaku UTF-8, `utf8.decode` rzuciłby `FormatException`, a to lepsze niż cicho zły wynik.

Poprawka: granice wyrównane do `\n`, jak w `podzielNaZakresy`:

```dart
import 'dart:convert';
import 'dart:isolate';
import 'dart:typed_data';

double sumaX(Uint8List b) {
  var suma = 0.0;
  for (final linia in utf8.decode(b).split('\n')) {
    final pola = linia.split(' ');
    if (pola.length >= 2 && pola[0] == 'v') suma += double.parse(pola[1]);
  }
  return suma;
}

List<int> granice(Uint8List b, int czesci) {
  final g = [0];
  for (var k = 1; k < czesci; k++) {
    final nl = b.indexOf(0x0A, b.length * k ~/ czesci);
    final poz = nl < 0 ? b.length : nl + 1;
    if (poz > g.last && poz < b.length) g.add(poz);
  }
  return g..add(b.length);
}

Future<void> main() async {
  final dane = utf8.encode([for (var i = 0; i < 1000; i++) 'v $i 0 0\n'].join());
  print('sekwencyjnie: ${sumaX(dane)}');
  final g = granice(dane, 4);
  final wyniki = await Future.wait([
    for (var k = 0; k + 1 < g.length; k++)
      Isolate.run(() => sumaX(Uint8List.sublistView(dane, g[k], g[k + 1]))),
  ]);
  print('równolegle: ${wyniki.reduce((a, b) => a + b)}');
}
// Oczekiwane wyjście:
// sekwencyjnie: 499500.0
// równolegle: 499500.0
```

Przy okazji: zamknięcie przekazane do `Isolate.run` przechwytuje `dane`, więc **cały** bufor jest kopiowany do każdego isolate'u, a nie tylko fragment — `Uint8List.sublistView` tworzymy już po stronie workera. Dla bufora z kilkunastoma kilobajtami to bez znaczenia, dla 241 MB kopiowanego cztery razy już nie. Stąd w `parsujRownolegle` każdy isolate sam czyta swój zakres z pliku.

</details>

### Ćwiczenie 3: Ręczny worker (Przepisz idiomatycznie)

```dart
import 'dart:isolate';
import 'dart:typed_data';

void worker(List<Object> argumenty) {
  final port = argumenty[0] as SendPort;
  final n = argumenty[1] as int;
  final wynik = Float32List(n);
  for (var i = 0; i < n; i++) {
    wynik[i] = i * 0.5;
  }
  port.send(wynik);
}

Future<void> main() async {
  final odbior = ReceivePort();
  await Isolate.spawn(worker, [odbior.sendPort, 1000000]);
  final wynik = await odbior.first as Float32List;
  print('${wynik.length} ${wynik.last}');
}
// Oczekiwane wyjście:
// 1000000 499999.5
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:isolate';
import 'dart:typed_data';

Float32List generuj(int n) {
  final wynik = Float32List(n);
  for (var i = 0; i < n; i++) {
    wynik[i] = i * 0.5;
  }
  return wynik;
}

Future<void> main() async {
  final wynik = await Isolate.run(() => generuj(1000000));
  print('${wynik.length} ${wynik.last}');
}
// Oczekiwane wyjście:
// 1000000 499999.5
```

Krócej, z typem wyniku zamiast rzutowań, z propagacją wyjątków (w wersji ręcznej wyjątek w workerze oznacza wieczne czekanie na `odbior.first`) — i szybciej: `Isolate.run` oddaje wynik przez `Isolate.exit`, bez kopii 4 MB, a `port.send` kopiuje.

</details>

### Ćwiczenie 4: Równoległe statystyki XYZ (Zadanie)

Napisz `Future<({int punktow, List<double> min, List<double> max})> statystykiXyz(String sciezka, int izolatow)`, która dzieli plik XYZ (linie `x y z`) za pomocą `podzielNaZakresy`, w każdym isolate'cie liczy liczbę punktów i prostopadłościan otaczający, a potem łączy wyniki. Wynik każdego isolate'u ma być mały (kilka liczb), nie lista punktów. Sprawdź zgodność z wersją jednowątkową.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:io';
import 'dart:isolate';
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/strumienie/liczby.dart';
import 'package:parsowanie/strumienie/rownolegle.dart';

typedef Statystyki = ({int punktow, List<double> min, List<double> max});

Statystyki policz(Uint8List b) {
  final mn = [double.infinity, double.infinity, double.infinity];
  final mx = [-double.infinity, -double.infinity, -double.infinity];
  var punktow = 0, i = 0;
  while (i < b.length) {
    var koniec = b.indexOf(0x0A, i);
    if (koniec < 0) koniec = b.length;
    var k = 0;
    while (k < 3) {
      while (i < koniec && (b[i] == 0x20 || b[i] == 0x09 || b[i] == 0x0D)) {
        i++;
      }
      if (i == koniec) break;
      final s = i;
      while (i < koniec && b[i] != 0x20 && b[i] != 0x09 && b[i] != 0x0D) {
        i++;
      }
      final v = parsujLiczbe(b, s, i);
      mn[k] = min(mn[k], v);
      mx[k] = max(mx[k], v);
      k++;
    }
    if (k == 3) punktow++;
    i = koniec + 1;
  }
  return (punktow: punktow, min: mn, max: mx);
}

Statystyki polacz(Statystyki a, Statystyki b) => (
      punktow: a.punktow + b.punktow,
      min: [for (var k = 0; k < 3; k++) min(a.min[k], b.min[k])],
      max: [for (var k = 0; k < 3; k++) max(a.max[k], b.max[k])],
    );

Future<Statystyki> statystykiXyz(String sciezka, int izolatow) async {
  final czesci = await Future.wait([
    for (final (od, do_) in podzielNaZakresy(sciezka, izolatow))
      Isolate.run(() {
        final f = File(sciezka).openSync()..setPositionSync(od);
        try {
          return policz(f.readSync(do_ - od));
        } finally {
          f.closeSync();
        }
      }),
  ]);
  return czesci.reduce(polacz);
}

Future<void> main() async {
  final katalog = Directory.systemTemp.createTempSync('xyz');
  final r = Random(5);
  final plik = File('${katalog.path}/chmura.xyz')
    ..writeAsStringSync([
      for (var i = 0; i < 100000; i++)
        '${(r.nextDouble() * 10 - 5).toStringAsFixed(4)} '
            '${(r.nextDouble() * 2).toStringAsFixed(4)}\t${r.nextInt(100)}\r\n',
    ].join());
  final jeden = policz(plik.readAsBytesSync());
  print(jeden);
  for (final n in [2, 4, 6]) {
    print('$n: ${'${await statystykiXyz(plik.path, n)}' == '$jeden'}');
  }
  katalog.deleteSync(recursive: true);
}
// Oczekiwane wyjście:
// (max: [4.9999, 2.0, 99.0], min: [-4.9998, 0.0, 0.0], punktow: 100000)
// 2: true
// 4: true
// 6: true
```

`min`/`max` i liczenie są łączne i przemienne, więc kolejność łączenia nie ma znaczenia. Przy średniej liczonej przez sumy zmiennoprzecinkowe wynik równoległy mógłby się różnić od sekwencyjnego na ostatnich bitach — dodawanie liczb zmiennoprzecinkowych nie jest łączne.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [4.1 Parsowanie strumieniowe dużych plików](01-parsowanie-strumieniowe.md) · **Następny moduł:** [5.1 Testowanie parserów](../05-testowanie/01-testowanie-parserow.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
