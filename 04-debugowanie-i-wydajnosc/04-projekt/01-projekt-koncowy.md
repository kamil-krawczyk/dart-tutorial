---
id: "4.1"
title: "Projekt końcowy: od wolnego programu do szybkiego"
difficulty: "advanced"
section: "04-projekt"
prerequisites:
  - "Rzetelny pomiar wydajności"
  - "Profiler CPU"
  - "Jak VM wykonuje kod"
  - "Struktury danych pod wydajność"
  - "Wydajność współbieżności"
---

# 4.1 Projekt końcowy: od wolnego programu do szybkiego

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Rzetelny pomiar wydajności](../02-profilowanie/01-rzetelny-pomiar.md), [Profiler CPU](../02-profilowanie/02-profiler-cpu.md), [Jak VM wykonuje kod](../03-wydajnosc/01-jak-vm-wykonuje-kod.md), [Pragmy i inspekcja kodu maszynowego](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md), [Struktury danych pod wydajność](../03-wydajnosc/03-struktury-danych.md), [Wydajność współbieżności](../03-wydajnosc/05-wspolbieznosc.md)
- **Cele nauki:**
  1. Przejść pełny cykl optymalizacji: pomiar → profil → hipoteza → zmiana → ponowny pomiar, z kontrolą poprawności na każdym kroku.
  2. Odróżniać hipotezy potwierdzone od nietrafionych i nie zostawiać w kodzie „optymalizacji”, które nic nie dają.
  3. Porównać ten sam kod w JIT i AOT i wyciągnąć z tego wnioski.
  4. Zabezpieczyć wynik testem poprawności i strażnikiem regresji wydajności.

---

Poprzednie moduły pokazywały narzędzia i techniki pojedynczo, na programach napisanych tak, by dany efekt był dobrze widoczny. W prawdziwym zadaniu nikt nie mówi, którą z nich zastosować: jest wolny program i wiele pomysłów, z których część nic nie da, a któryś po cichu zmieni wynik. Ten projekt przechodzi taką drogę w całości, razem z pomysłem, który rozczarował, i z zabezpieczeniem wyniku przed późniejszym pogorszeniem.

Program-cel to **rasteryzator trójkątów**: wczytuje tekstowy plik sceny (100 000 półprzezroczystych trójkątów) i rysuje go do bufora RGBA 1024×768 z mieszaniem kolorów (*alpha blending*). Ma obie cechy typowego backendu aplikacji graficznej: parsowanie tekstu i pętlę po pikselach. Zaczynamy od wersji napisanej „po obiektowemu” i w sześciu krokach dochodzimy do wersji 14 razy szybszej w AOT (33 razy w JIT). Obraz pozostaje identyczny, co sprawdzamy sumą kontrolną po każdym kroku.

| Krok | Zmiana | Skąd pomysł | AOT | JIT |
|------|--------|-------------|-----|-----|
| v0 | wersja naiwna: obiekty `Punkt`, `Kolor`, `List<Kolor>` | — | 447 ms | 1283 ms |
| v1 | pętla po pikselach bez alokacji, obraz w `Uint32List` | profil v0 | 129 ms | 169 ms |
| v2 | parser na bajtach, scena w typowanych listach (SoA) | profil v1 | 98 ms | 117 ms |
| v3 | funkcje krawędziowe na liczbach całkowitych, liczone przyrostowo | analiza pętli | 65 ms | 79 ms |
| v4 | mieszanie bez dzielenia przez 255, pętla indeksowa w parserze | IL i profil v3 | 62 ms | 77 ms |
| v5 | 6 isolate'ów, wiersze z przeplotem | moduł 3.5 | 35 ms | 46 ms |
| v6 | 6 isolate'ów, ciągłe pasy | pomiar faz v5 | 32 ms | 39 ms |

Mediany z 5 przebiegów po rozgrzewce, Apple A18 Pro (2P+4E), Dart 3.14.2. Dwa uruchomienia AOT dały wyniki różniące się o najwyżej 2 ms. Największe zyski dały zmiany **struktury danych** (v1, v2). Drobna zmiana arytmetyki (v4) dała 2–5%, a równoległość na tym procesorze niecałe 2×.

Każdy wiersz tabeli to jeden obieg tego samego cyklu:

```mermaid
flowchart LR
    P["pomiar<br/>(mediana, AOT i JIT)"] --> PR["profil<br/>gdzie idzie czas?"] --> H["hipoteza<br/>co pomoże?"] --> Z["zmiana w kodzie"] --> T["test poprawności<br/>ta sama suma kontrolna?"] --> M["pomiar porównawczy"]
    M -->|"zysk"| P
    M -.->|"brak zysku: cofnij zmianę"| H
```

---

## 1. Projekt

Każdy krok optymalizacji dostaje osobny plik w `lib/`, zamiast nadpisywać poprzedni. Dzięki temu wszystkie wersje można w każdej chwili zmierzyć obok siebie i porównać ich obrazy, a cofnięcie nieudanego pomysłu nie wymaga odtwarzania kodu z historii.

```console
$ dart create -t console raster && cd raster
$ dart pub add vm_service && dart pub add dev:test dev:lints
```

Pakiet używa `vm_service ^15.4.0` (profilowanie z kodu), `test ^1.34.0` i `lints ^6.1.0`. Pliki:

```text
raster/
  lib/wspolne.dart          rozmiar obrazu, suma kontrolna, mieszanie kanału
  lib/scena.dart            deterministyczny generator sceny
  lib/v0_naiwny.dart … lib/v6_pasy.dart   kolejne wersje
  bin/generuj.dart          zapisuje scena.txt
  bin/pomiar.dart           mediana czasu i suma kontrolna dla wybranych wersji
  bin/profil.dart           profil CPU wybranej wersji (self i inclusive)
  bin/fazy.dart             czas parsowania i rysowania osobno
  test/raster_test.dart     poprawność: wersja szybka == naiwna
  benchmark/regresja.dart   strażnik wydajności z bazą w JSON
```

Wspólne definicje. Mieszanie kanału to standardowe „źródło nad tłem” w liczbach całkowitych z zaokrągleniem. Suma kontrolna FNV-1a pozwala porównać obrazy jednym napisem:

```dart
// Plik: lib/wspolne.dart
import 'dart:typed_data';

const szer = 1024, wys = 768;

/// Suma kontrolna obrazu (FNV-1a po pikselach), do porównywania wersji.
String sumaKontrolna(Uint32List piksele) {
  var h = 0x811c9dc5;
  for (final p in piksele) {
    h = ((h ^ p) * 0x01000193) & 0xffffffff;
  }
  return h.toRadixString(16).padLeft(8, '0');
}

/// Mieszanie kanału: źródło [s] z alfą [a] nałożone na tło [d].
int mieszaj(int s, int d, int a) => (s * a + d * (255 - a) + 127) ~/ 255;
```

Generator sceny ma własny generator liczb pseudolosowych, żeby plik był identyczny na każdej maszynie i w każdej wersji SDK. Współrzędne są zapisane w **1/16 piksela** (liczby całkowite). To zwykła praktyka w rasteryzatorach i będzie miało znaczenie w kroku v3.

```dart
// Plik: lib/scena.dart
/// Generator sceny testowej: [n] trójkątów w obrazie [szer]×[wys].
///
/// Format linii: `t x0 y0 x1 y1 x2 y2 RRGGBBAA`, współrzędne w 1/16 piksela.
/// Własny generator liczb (LCG), żeby scena była identyczna wszędzie.
String generujScene(int n, int szer, int wys, {int ziarno = 42}) {
  var s = ziarno;
  int los(int zakres) {
    s = (s * 1103515245 + 12345) & 0x7fffffff;
    return s % zakres;
  }

  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    final cx = los(szer * 16), cy = los(wys * 16);
    final r = 16 + los(24 * 16); // promień od 1 do 25 px
    b.write('t');
    for (var k = 0; k < 3; k++) {
      b
        ..write(' ')
        ..write(cx + los(2 * r) - r)
        ..write(' ')
        ..write(cy + los(2 * r) - r);
    }
    final kolor = (los(1 << 24) << 8) | (64 + los(160)); // alfa 64..223
    b
      ..write(' ')
      ..writeln(kolor.toRadixString(16).padLeft(8, '0'));
  }
  return b.toString();
}
```

```dart
// Plik: bin/generuj.dart
import 'dart:io';

import 'package:raster/scena.dart';
import 'package:raster/wspolne.dart';

void main(List<String> args) {
  final n = args.isEmpty ? 100000 : int.parse(args.first);
  final tekst = generujScene(n, szer, wys);
  File('scena.txt').writeAsStringSync(tekst);
  print('scena.txt: $n trójkątów, ${tekst.length ~/ 1024} KB');
}
```

```console
$ dart run bin/generuj.dart
scena.txt: 100000 trójkątów, 4128 KB
$ head -3 scena.txt
t 3618 11178 3614 11194 3584 11206 81f9d0a9
t 11583 10157 11429 10243 11563 10201 9985e754
t 14516 2046 14250 2198 14264 2152 badb8a7b
```

---

## 2. Wersja naiwna i pomiar

Tak wygląda kod, który łatwo napisać, gdy myśli się obiektami: punkt to obiekt, kolor to obiekt, obraz to lista kolorów, a nałożenie koloru zwraca nowy kolor.

```dart
// Plik: lib/v0_naiwny.dart
import 'dart:convert';
import 'dart:typed_data';

import 'wspolne.dart';

class Punkt {
  final double x, y;
  Punkt(this.x, this.y);
}

class Kolor {
  final int r, g, b, a;
  const Kolor(this.r, this.g, this.b, this.a);

  factory Kolor.zHex(String hex) {
    final v = int.parse(hex, radix: 16);
    return Kolor(v >> 24 & 0xff, v >> 16 & 0xff, v >> 8 & 0xff, v & 0xff);
  }

  /// Ten kolor (z jego alfą) nałożony na [tlo].
  Kolor nalozNa(Kolor tlo) => Kolor(
    mieszaj(r, tlo.r, a),
    mieszaj(g, tlo.g, a),
    mieszaj(b, tlo.b, a),
    255,
  );

  int get rgba => r << 24 | g << 16 | b << 8 | a;
}

class Trojkat {
  final Punkt a, b, c;
  final Kolor kolor;
  Trojkat(this.a, this.b, this.c, this.kolor);
}

List<Trojkat> parsuj(String tekst) {
  final wynik = <Trojkat>[];
  for (final linia in tekst.split('\n')) {
    if (linia.isEmpty) continue;
    final p = linia.split(' ');
    Punkt punkt(int i) => Punkt(int.parse(p[i]) / 16, int.parse(p[i + 1]) / 16);
    wynik.add(Trojkat(punkt(1), punkt(3), punkt(5), Kolor.zHex(p[7])));
  }
  return wynik;
}

/// Funkcja krawędziowa: > 0, gdy [p] leży po lewej stronie odcinka a→b.
double krawedz(Punkt a, Punkt b, Punkt p) =>
    (b.x - a.x) * (p.y - a.y) - (b.y - a.y) * (p.x - a.x);

Uint32List renderuj(List<Trojkat> trojkaty) {
  final obraz = List<Kolor>.filled(szer * wys, const Kolor(0, 0, 0, 255));
  for (final t in trojkaty) {
    final pole = krawedz(t.a, t.b, t.c);
    if (pole == 0) continue;
    final xs = [t.a.x, t.b.x, t.c.x], ys = [t.a.y, t.b.y, t.c.y];
    final x0 = xs.reduce((a, b) => a < b ? a : b).floor().clamp(0, szer - 1);
    final x1 = xs.reduce((a, b) => a > b ? a : b).ceil().clamp(0, szer - 1);
    final y0 = ys.reduce((a, b) => a < b ? a : b).floor().clamp(0, wys - 1);
    final y1 = ys.reduce((a, b) => a > b ? a : b).ceil().clamp(0, wys - 1);
    for (var y = y0; y <= y1; y++) {
      for (var x = x0; x <= x1; x++) {
        final p = Punkt(x + 0.5, y + 0.5);
        final w0 = krawedz(t.b, t.c, p) * pole;
        final w1 = krawedz(t.c, t.a, p) * pole;
        final w2 = krawedz(t.a, t.b, p) * pole;
        if (w0 >= 0 && w1 >= 0 && w2 >= 0) {
          final i = y * szer + x;
          obraz[i] = t.kolor.nalozNa(obraz[i]);
        }
      }
    }
  }
  return Uint32List.fromList([for (final k in obraz) k.rgba]);
}

Uint32List wersja0(Uint8List plik) => renderuj(parsuj(utf8.decode(plik)));
```

Do pomiaru służy prosty program z jedną rozgrzewką i medianą z 5 przebiegów. Dla tak długich przebiegów (dziesiątki–setki ms) to wystarcza. Krótsze funkcje wymagają metod z [2.1](../02-profilowanie/01-rzetelny-pomiar.md). Program od razu wypisuje sumę kontrolną, więc każda nowa wersja jest sprawdzana pod kątem poprawności przy okazji pomiaru.

```dart
// Plik: bin/pomiar.dart
import 'dart:async';
import 'dart:io';
import 'dart:typed_data';

import 'package:raster/v0_naiwny.dart' as v0;
import 'package:raster/v1_bez_alokacji.dart' as v1;
import 'package:raster/v2_parser_bajtowy.dart' as v2;
import 'package:raster/v3_calkowite.dart' as v3;
import 'package:raster/v4_bez_dzielenia.dart' as v4;
import 'package:raster/v5_rownolegle.dart' as v5;
import 'package:raster/v6_pasy.dart' as v6;
import 'package:raster/wspolne.dart';

/// Wszystkie wersje: bajty pliku sceny -> piksele RGBA.
final wersje = <String, FutureOr<Uint32List> Function(Uint8List)>{
  'v0': v0.wersja0,
  'v1': v1.wersja1,
  'v2': v2.wersja2,
  'v3': v3.wersja3,
  'v4': v4.wersja4,
  'v5': v5.wersja5,
  'v6': v6.wersja6,
};

/// `dart run bin/pomiar.dart [wersje...]` — mediana z 5 przebiegów po rozgrzewce.
Future<void> main(List<String> args) async {
  final plik = File('scena.txt').readAsBytesSync();
  for (final nazwa in args.isEmpty ? wersje.keys : args) {
    final f = wersje[nazwa]!;
    await f(plik); // rozgrzewka
    final czasy = <int>[];
    late Uint32List obraz;
    for (var i = 0; i < 5; i++) {
      final sw = Stopwatch()..start();
      obraz = await f(plik);
      czasy.add(sw.elapsedMilliseconds);
    }
    czasy.sort();
    print(
      '$nazwa: mediana ${czasy[2]} ms (min ${czasy.first}, max ${czasy.last}), '
      'suma ${sumaKontrolna(obraz)}',
    );
  }
}
```

To ostateczna wersja `pomiar.dart`, która zna już wszystkie kroki. Na tym etapie potrzebny jest tylko `v0`. Pierwszy pomiar:

```console
$ dart run bin/pomiar.dart v0
v0: mediana 1132 ms (min 1006, max 1180), suma 0b0fcfc5
```

Suma `0b0fcfc5` to od teraz wzorzec: każda kolejna wersja musi ją powtórzyć.

---

## 3. Profil v0 → v1: alokacje w pętli po pikselach

Narzędzie do profilowania to rozwinięcie funkcji `profiluj` z [2.2](../02-profilowanie/02-profiler-cpu.md#5-profilowanie-fragmentu-kodu-w-tym-samym-procesie). Program włącza własny VM Service i profiler, uruchamia wersję raz po rozgrzewce i zlicza próbki: **self** (funkcja na szczycie stosu) oraz **inclusive** (funkcja gdziekolwiek na stosie). Inclusive ograniczamy do funkcji z `lib/` projektu, bo inaczej górę tabeli zajmują ramki pętli zdarzeń i `main`, obecne w 100% próbek.

```dart
// Plik: bin/profil.dart
import 'dart:developer';
import 'dart:io';
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

import 'pomiar.dart' show wersje;

/// Profil jednej wersji: `dart run bin/profil.dart v0`.
/// Wypisuje funkcje z największym udziałem na szczycie stosu (self)
/// oraz w dowolnym miejscu stosu (inclusive).
Future<void> main(List<String> args) async {
  final f = wersje[args.single]!;
  final plik = File('scena.txt').readAsBytesSync();
  await f(plik); // rozgrzewka: profilujemy kod już zoptymalizowany

  final info = await Service.controlWebServer(
    enable: true,
    silenceOutput: true,
  );
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;
  await serwis.setFlag('profiler', 'true');
  await serwis.setFlag('profile_period', '250');

  final start = (await serwis.getVMTimelineMicros()).timestamp!;
  await f(plik);
  final koniec = (await serwis.getVMTimelineMicros()).timestamp!;
  final cpu = await serwis.getCpuSamples(izolat, start, koniec - start);

  String nazwa(int i) => switch (cpu.functions![i].function) {
    FuncRef(:final name, :final owner) =>
      owner is ClassRef ? '${owner.name}.$name' : name!,
    NativeFunction(:final name) => '[natywna] $name',
    _ => '?',
  };
  // Inclusive liczymy tylko dla funkcji z lib/ projektu — bez ramek pętli
  // zdarzeń i main, które są w 100% próbek.
  final lib = Directory.current.uri.resolve('lib/').toString();
  bool zProjektu(int i) => cpu.functions![i].resolvedUrl!.startsWith(lib);
  final self = <String, int>{}, incl = <String, int>{};
  for (final p in cpu.samples!) {
    if (p.stack!.isEmpty) continue;
    self.update(nazwa(p.stack!.first), (v) => v + 1, ifAbsent: () => 1);
    for (final n in {
      for (final i in p.stack!)
        if (zProjektu(i)) nazwa(i),
    }) {
      incl.update(n, (v) => v + 1, ifAbsent: () => 1);
    }
  }
  void wypisz(String tytul, Map<String, int> m) {
    print(tytul);
    final top = m.entries.toList()..sort((a, b) => b.value - a.value);
    for (final e in top.take(6)) {
      final proc = 100 * e.value / cpu.sampleCount!;
      print('  ${proc.toStringAsFixed(1).padLeft(5)}%  ${e.key}');
    }
  }

  print('${args.single}: ${cpu.sampleCount} próbek');
  wypisz('self:', self);
  wypisz('inclusive (lib/):', incl);
  await serwis.dispose();
  await Service.controlWebServer(enable: false, silenceOutput: true);
}
```

```console
$ dart run bin/profil.dart v0
v0: 2393 próbek
self:
   46.8%  renderuj
   33.5%  krawedz
    4.6%  wersja0
    4.5%  Kolor.nalozNa
    1.3%  [natywna] __psynch_mutexwait
    1.1%  _GrowableList._allocateData
inclusive (lib/):
   98.6%  wersja0
   88.4%  renderuj
   33.5%  krawedz
    4.5%  Kolor.nalozNa
    1.6%  parsuj
    1.0%  <anonymous closure>
```

Rysowanie to prawie 90% czasu, parsowanie poniżej 2%. W rysowaniu czas idzie na samą pętlę (`renderuj` self, z wstawionymi konstruktorami `Punkt` i `Kolor`) oraz na trzy wywołania `krawedz` na piksel. **Hipoteza:** w najgłębszej pętli powstają dwa obiekty na piksel (`Punkt`, a przy trafieniu także `Kolor`), a obiekty `Kolor` dodatkowo trafiają do dużej listy i żyją, dopóki ich nie nadpiszemy. Jeśli piksel będzie liczbą w `Uint32List`, a punkt parą zmiennych lokalnych, pętla przestanie alokować.

```dart
// Plik: lib/v1_bez_alokacji.dart
import 'dart:convert';
import 'dart:typed_data';

import 'v0_naiwny.dart' show Trojkat, parsuj;
import 'wspolne.dart';

/// Krok 1: ta sama scena i parser, ale pętla po pikselach nic nie alokuje.
/// Obraz to Uint32List (RGBA w jednym słowie), punkt to dwie zmienne lokalne.
Uint32List renderuj(List<Trojkat> trojkaty) {
  final obraz = Uint32List(szer * wys)..fillRange(0, szer * wys, 0x000000ff);
  for (final t in trojkaty) {
    final ax = t.a.x,
        ay = t.a.y,
        bx = t.b.x,
        by = t.b.y,
        cx = t.c.x,
        cy = t.c.y;
    final pole = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    if (pole == 0) continue;
    final x0 = _min3(ax, bx, cx).floor().clamp(0, szer - 1);
    final x1 = _max3(ax, bx, cx).ceil().clamp(0, szer - 1);
    final y0 = _min3(ay, by, cy).floor().clamp(0, wys - 1);
    final y1 = _max3(ay, by, cy).ceil().clamp(0, wys - 1);
    final k = t.kolor;
    final sr = k.r, sg = k.g, sb = k.b, sa = k.a;
    for (var y = y0; y <= y1; y++) {
      final py = y + 0.5;
      for (var x = x0; x <= x1; x++) {
        final px = x + 0.5;
        final w0 = ((cx - bx) * (py - by) - (cy - by) * (px - bx)) * pole;
        final w1 = ((ax - cx) * (py - cy) - (ay - cy) * (px - cx)) * pole;
        final w2 = ((bx - ax) * (py - ay) - (by - ay) * (px - ax)) * pole;
        if (w0 >= 0 && w1 >= 0 && w2 >= 0) {
          final i = y * szer + x;
          final d = obraz[i];
          obraz[i] =
              mieszaj(sr, d >> 24, sa) << 24 |
              mieszaj(sg, d >> 16 & 0xff, sa) << 16 |
              mieszaj(sb, d >> 8 & 0xff, sa) << 8 |
              255;
        }
      }
    }
  }
  return obraz;
}

double _min3(double a, double b, double c) =>
    a < b ? (a < c ? a : c) : (b < c ? b : c);
double _max3(double a, double b, double c) =>
    a > b ? (a > c ? a : c) : (b > c ? b : c);

Uint32List wersja1(Uint8List plik) => renderuj(parsuj(utf8.decode(plik)));
```

```console
$ dart run bin/pomiar.dart v0 v1
v0: mediana 1132 ms (min 1006, max 1180), suma 0b0fcfc5
v1: mediana 138 ms (min 134, max 170), suma 0b0fcfc5
```

Hipoteza potwierdzona: 8× szybciej, ten sam obraz. Wzory w v1 to te same działania na `double` co w v0, w tej samej kolejności, więc identyczny wynik nie jest przypadkiem. Skąd pewność, że rachunki na `double` są dokładne, wyjaśnia krok v3.

---

## 4. Profil v1 → v2: parser

```console
$ dart run bin/profil.dart v1
v1: 447 próbek
self:
   66.9%  renderuj
    5.1%  _OneByteString._splitWithCharCode
    2.9%  _OneByteString._substringUncheckedNative
    2.7%  _GrowableList._grow
    2.5%  int._parseBlock
    1.8%  _GrowableList.add
inclusive (lib/):
   99.6%  wersja1
   73.2%  renderuj
   24.2%  parsuj
    3.8%  punkt
    3.4%  Kolor.Kolor.zHex
    1.8%  _min3
```

Po przyspieszeniu rysowania parsowanie urosło z 2% do 24%. To typowe: każda optymalizacja zmienia proporcje, więc **profil trzeba zbierać po każdym kroku**. Profil pokazuje znajome koszty: `split`, `substring`, `int.parse`, rosnące listy, a do tego dekodowanie UTF-8 całego pliku. Parser na bajtach z [3.3](../03-wydajnosc/03-struktury-danych.md#parsowanie-uint8list-zamiast-string) omija je wszystkie. Wynik zapisuje od razu w układzie SoA: współrzędne w `Int32List`, kolory w `Uint32List`.

```dart
// Plik: lib/v2_parser_bajtowy.dart
import 'dart:typed_data';

import 'wspolne.dart';

/// Scena w układzie SoA: współrzędne (1/16 px) i kolory w typowanych listach.
class Scena {
  final Int32List xy; // 6 liczb na trójkąt: x0 y0 x1 y1 x2 y2
  final Uint32List kolory; // RRGGBBAA
  Scena(this.xy, this.kolory);
  int get length => kolory.length;
}

/// Krok 2: parser na bajtach, bez String, split i int.parse.
Scena parsujBajty(Uint8List b) {
  var n = 0;
  for (final c in b) {
    if (c == 0x0a) n++;
  }
  if (b.isNotEmpty && b.last != 0x0a) n++; // ostatnia linia bez \n
  return parsujZLiczba(b, n);
}

const _maksWspolrzedna = 1 << 24; // w 1/16 px, czyli ok. miliona pikseli

/// Właściwy parser: [n] linii w buforze [b]. Dla danych niezgodnych
/// z formatem rzuca [FormatException] z pozycją błędu.
Scena parsujZLiczba(Uint8List b, int n) {
  final xy = Int32List(6 * n), kolory = Uint32List(n);
  var i = 0;
  // Za końcem bufora czytamy \n: ucięta linia kończy się wtedy jak każda inna.
  int bajt(int i) => i < b.length ? b[i] : 0x0a;
  for (var t = 0; t < n; t++) {
    if (bajt(i) != 0x74 || bajt(i + 1) != 0x20) _blad('oczekiwano "t "', b, i);
    i += 2;
    for (var k = 0; k < 6; k++) {
      var znak = 1;
      if (bajt(i) == 0x2d) {
        znak = -1;
        i++;
      }
      final start = i;
      var v = 0;
      for (int c; (c = bajt(i)) != 0x20; i++) {
        final cyfra = c - 0x30;
        if (cyfra < 0 || cyfra > 9) _blad('oczekiwano cyfry', b, i);
        v = v * 10 + cyfra;
        if (v > _maksWspolrzedna) _blad('za duża współrzędna', b, start);
      }
      if (i == start) _blad('oczekiwano cyfry', b, i);
      xy[6 * t + k] = znak * v;
      i++; // spacja
    }
    var kolor = 0;
    for (final koniec = i + 8; i < koniec; i++) {
      final c = bajt(i), litera = c | 0x20; // A-F → a-f
      if (c >= 0x30 && c <= 0x39) {
        kolor = kolor << 4 | (c - 0x30);
      } else if (litera >= 0x61 && litera <= 0x66) {
        kolor = kolor << 4 | (litera - 0x57);
      } else {
        _blad('oczekiwano cyfry szesnastkowej', b, i);
      }
    }
    kolory[t] = kolor;
    if (bajt(i) == 0x0d) i++; // \r\n
    if (bajt(i) != 0x0a) _blad('oczekiwano końca linii', b, i);
    i++;
  }
  return Scena(xy, kolory);
}

Never _blad(String komunikat, Uint8List b, int i) =>
    throw FormatException(komunikat, b, i);

/// Rysowanie jak w v1, tylko dane czytane z typowanych list.
Uint32List renderuj(Scena s) {
  final obraz = Uint32List(szer * wys)..fillRange(0, szer * wys, 0x000000ff);
  final xy = s.xy;
  for (var t = 0; t < s.length; t++) {
    final ax = xy[6 * t] / 16, ay = xy[6 * t + 1] / 16;
    final bx = xy[6 * t + 2] / 16, by = xy[6 * t + 3] / 16;
    final cx = xy[6 * t + 4] / 16, cy = xy[6 * t + 5] / 16;
    final pole = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    if (pole == 0) continue;
    final x0 = _min3(ax, bx, cx).floor().clamp(0, szer - 1);
    final x1 = _max3(ax, bx, cx).ceil().clamp(0, szer - 1);
    final y0 = _min3(ay, by, cy).floor().clamp(0, wys - 1);
    final y1 = _max3(ay, by, cy).ceil().clamp(0, wys - 1);
    final k = s.kolory[t];
    final sr = k >> 24, sg = k >> 16 & 0xff, sb = k >> 8 & 0xff, sa = k & 0xff;
    for (var y = y0; y <= y1; y++) {
      final py = y + 0.5;
      for (var x = x0; x <= x1; x++) {
        final px = x + 0.5;
        final w0 = ((cx - bx) * (py - by) - (cy - by) * (px - bx)) * pole;
        final w1 = ((ax - cx) * (py - cy) - (ay - cy) * (px - cx)) * pole;
        final w2 = ((bx - ax) * (py - ay) - (by - ay) * (px - ax)) * pole;
        if (w0 >= 0 && w1 >= 0 && w2 >= 0) {
          final i = y * szer + x;
          final d = obraz[i];
          obraz[i] =
              mieszaj(sr, d >> 24, sa) << 24 |
              mieszaj(sg, d >> 16 & 0xff, sa) << 16 |
              mieszaj(sb, d >> 8 & 0xff, sa) << 8 |
              255;
        }
      }
    }
  }
  return obraz;
}

double _min3(double a, double b, double c) =>
    a < b ? (a < c ? a : c) : (b < c ? b : c);
double _max3(double a, double b, double c) =>
    a > b ? (a > c ? a : c) : (b > c ? b : c);

Uint32List wersja2(Uint8List plik) => renderuj(parsujBajty(plik));
```

```console
$ dart run bin/pomiar.dart v1 v2
v1: mediana 138 ms (min 134, max 170), suma 0b0fcfc5
v2: mediana 103 ms (min 101, max 105), suma 0b0fcfc5
```

Zysk wynosi 35 ms, nieco więcej niż 24% z profilu. Typowane listy są tańsze w czytaniu również podczas rysowania, bo `t.a.x` wymagało przejścia przez dwa obiekty.

Parser sprawdza każdy znak, bo bez tego błędny plik dałby złe współrzędne albo barwy bez żadnego komunikatu. Uszkodzona linia kończy się `FormatException` z pozycją w bajtach. Linie `\r\n`, wielkie litery w kolorze i brak `\n` na końcu pliku są poprawne. Ta walidacja kosztuje 1–2 ms z ok. 90 (AOT, porównanie z tym samym parserem bez sprawdzeń), więc nie warto jej pomijać.

---

## 5. v3: liczby całkowite i obliczenia przyrostowe

Teraz `renderuj` to 80% czasu, a profil nie powie nic więcej, bo cała pętla jest jedną funkcją. Trzeba spojrzeć na samą pętlę. Dla każdego piksela w prostokącie otaczającym liczymy trzy funkcje krawędziowe, każdą z dwoma mnożeniami i mnożeniem przez `pole`, na `double`. Funkcja krawędziowa jest jednak **liniowa** względem `x`: przesunięcie o piksel w prawo zmienia ją o stałą. Można więc policzyć ją raz na początku wiersza i potem dodawać.

Na `double` takie dodawanie kumulowałoby błędy zaokrągleń i obraz mógłby się różnić na krawędziach. Współrzędne są jednak całkowite w jednostkach 1/16 piksela. Środek piksela `x` to `16x + 8`. Funkcja krawędziowa w tych jednostkach jest **dokładną** liczbą całkowitą (rzędu 2³⁰, daleko od zakresu `int`). Te same obliczenia na `double` w v0–v2 też były dokładne: wartości z dzielenia przez 16 są dokładnie reprezentowalne, a iloczyny mieszczą się w 53 bitach mantysy. Jedynie mnożenie przez `pole` mogło zaokrąglać, ale zaokrąglenie nie zmienia znaku, a liczy się tylko znak. Wersja całkowita musi więc dać identyczny obraz.

Zamiast mnożyć przez `pole`, zamieniamy wierzchołki `a` i `b` w trójkątach o ujemnej orientacji. Trzy testy `>= 0` zastępuje jeden test `(w0 | w1 | w2) >= 0`: liczba jest ujemna wtedy i tylko wtedy, gdy ma ustawiony bit znaku, a OR ustawia go, jeśli ma go którakolwiek z trzech.

Warunek `>= 0` (we wszystkich wersjach) zalicza do trójkąta także piksele, których środek leży na jego krawędzi. Dla rozrzuconych trójkątów z tej sceny nie ma to znaczenia. W siatce dwa sąsiednie trójkąty narysują jednak taki piksel dwukrotnie, co przy półprzezroczystym kolorze widać jako linię. Rasteryzatory przypisują wspólną krawędź jednemu trójkątowi (reguła *top-left*).

Parametry `pierwszyWiersz` i `krokWierszy` przydadzą się w kroku v5.

```dart
// Plik: lib/v3_calkowite.dart
import 'dart:typed_data';

import 'v2_parser_bajtowy.dart' show Scena, parsujBajty;
import 'wspolne.dart';

/// Krok 3: funkcje krawędziowe w liczbach całkowitych (jednostka 1/16 px),
/// liczone przyrostowo: w kolejnym pikselu wystarczy jedno dodawanie.
/// Wynik identyczny z v0–v2, bo tamte obliczenia na double też były dokładne.
Uint32List renderuj(Scena s, {int pierwszyWiersz = 0, int krokWierszy = 1}) {
  final obraz = Uint32List(szer * wys)..fillRange(0, szer * wys, 0x000000ff);
  final xy = s.xy;
  for (var t = 0; t < s.length; t++) {
    var ax = xy[6 * t], ay = xy[6 * t + 1];
    var bx = xy[6 * t + 2], by = xy[6 * t + 3];
    final cx = xy[6 * t + 4], cy = xy[6 * t + 5];
    final pole = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    if (pole == 0) continue;
    if (pole < 0) {
      // zamiana a i b: trójkąt zawsze „dodatni”, warunek to w >= 0
      (ax, bx) = (bx, ax);
      (ay, by) = (by, ay);
    }
    final x0 = _min3(ax, bx, cx) >> 4, x1 = (_max3(ax, bx, cx) + 15) >> 4;
    var y0 = _min3(ay, by, cy) >> 4;
    final y1 = ((_max3(ay, by, cy) + 15) >> 4).clamp(0, wys - 1);
    final xa = x0.clamp(0, szer - 1), xb = x1.clamp(0, szer - 1);
    y0 = y0.clamp(0, wys - 1);
    // pierwszy wiersz >= y0 należący do tego isolate'u (używane w v5)
    y0 += (pierwszyWiersz - y0) % krokWierszy;

    // w(p) = A*px + B*py + C; przesunięcie o 1 px to ±16*A lub ±16*B
    final a0 = by - cy, b0 = cx - bx, a1 = cy - ay, b1 = ax - cx;
    final a2 = ay - by, b2 = bx - ax;
    final k = s.kolory[t];
    final sr = k >> 24, sg = k >> 16 & 0xff, sb = k >> 8 & 0xff, sa = k & 0xff;
    for (var y = y0; y <= y1; y += krokWierszy) {
      final px = xa * 16 + 8, py = y * 16 + 8;
      var w0 = a0 * (px - bx) + b0 * (py - by);
      var w1 = a1 * (px - cx) + b1 * (py - cy);
      var w2 = a2 * (px - ax) + b2 * (py - ay);
      var i = y * szer + xa;
      for (var x = xa; x <= xb; x++, i++) {
        if ((w0 | w1 | w2) >= 0) {
          final d = obraz[i];
          obraz[i] =
              mieszaj(sr, d >> 24, sa) << 24 |
              mieszaj(sg, d >> 16 & 0xff, sa) << 16 |
              mieszaj(sb, d >> 8 & 0xff, sa) << 8 |
              255;
        }
        w0 += 16 * a0;
        w1 += 16 * a1;
        w2 += 16 * a2;
      }
    }
  }
  return obraz;
}

int _min3(int a, int b, int c) => a < b ? (a < c ? a : c) : (b < c ? b : c);
int _max3(int a, int b, int c) => a > b ? (a > c ? a : c) : (b > c ? b : c);

Uint32List wersja3(Uint8List plik) => renderuj(parsujBajty(plik));
```

```console
$ dart run bin/pomiar.dart v2 v3
v2: mediana 119 ms (min 116, max 124), suma 0b0fcfc5
v3: mediana 84 ms (min 80, max 88), suma 0b0fcfc5
```

Około 30% mniej, obraz bez zmian. (Ten pomiar powstał przy obciążonej maszynie: w spokojnych warunkach v2 i v3 to 117 i 79 ms w JIT, patrz tabela na początku modułu. Stosunek jest podobny.)

---

## 6. v4: hipoteza, która prawie nie zadziałała

Profil v3:

```console
$ dart run bin/profil.dart v3
v3: 244 próbek
self:
   77.0%  renderuj
    9.4%  parsujZLiczba
    2.9%  parsujBajty
    2.9%  _TypedListIterator.moveNext
    2.9%  _min3
    1.6%  __Uint32List&_TypedIntListBase&_TypedListMixin.fillRange
inclusive (lib/):
   99.6%  wersja3
   83.6%  renderuj
   15.6%  parsujBajty
    9.4%  parsujZLiczba
    2.9%  _min3
    0.8%  _max3
```

Dwie obserwacje:

1. **`_TypedListIterator.moveNext`** (3–6% w różnych przebiegach) pochodzi z `for (final c in b)` w liczeniu linii w `parsujBajty`. Pętla `for-in` po `Uint8List` nie została tu sprowadzona do indeksowania. Pętla z indeksem jest pewniejsza ([3.3](../03-wydajnosc/03-struktury-danych.md#2-ukryte-alokacje-w-pętlach)).
2. W pętli po pikselach zostały **trzy dzielenia całkowite przez 255** na każdy trafiony piksel (`mieszaj`). Czy kompilator zamienił je na mnożenie? IL odpowiada ([3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md)):

```console
$ dart --print-flow-graph-optimized --print-flow-graph-filter=renderuj bin/pomiar.dart v3 2>&1 | grep "~/"
     v232 <- BinarySmiOp:22(~/ [-o], v231, v121) [0, 510] T{_Smi}
     v249 <- BinarySmiOp:22(~/ [-o], v248, v121) [0, 510] T{_Smi}
     v265 <- BinarySmiOp:22(~/ [-o], v264, v121) [0, 510] T{_Smi}
```

(`v121` to `Constant(#255)`.) Dzielenie zostało dzieleniem. **Hipoteza:** zastąpienie go znanym wzorem `(x + 1 + (x >> 8)) >> 8` przyspieszy pętlę. Zanim go użyjemy, sprawdzamy go wyczerpująco: dla wszystkich 256³ kombinacji `s`, `d`, `a` daje ten sam wynik co `~/ 255` (0 niezgodności). Wersja v4 to v3 z tą zmianą i z pętlą indeksową w parserze. Poniżej tylko zmienione fragmenty, bo funkcja `renderuj` różni się od v3 jedynie wywołaniem `mieszajSzybko` zamiast `mieszaj`:

```dart
// Plik: lib/v4_bez_dzielenia.dart (fragment)
/// To samo co `mieszaj` z wspolne.dart, ale bez `~/`. Wzór
/// `(x + 1 + (x >> 8)) >> 8 == x ~/ 255` sprawdzono dla wszystkich s, d, a z 0..255.
@pragma('vm:prefer-inline')
int mieszajSzybko(int s, int d, int a) {
  final x = s * a + d * (255 - a) + 127;
  return (x + 1 + (x >> 8)) >> 8;
}

/// Parser z v2, ale licznik linii w pętli z indeksem zamiast for-in.
Scena parsujBajty(Uint8List b) {
  var n = 0;
  for (var i = 0; i < b.length; i++) {
    if (b[i] == 0x0a) n++;
  }
  if (b.isNotEmpty && b.last != 0x0a) n++; // ostatnia linia bez \n
  return parsujZLiczba(b, n);
}
```

```console
$ dart run bin/pomiar.dart v3 v4
v3: mediana 65 ms (min 64, max 73), suma 0b0fcfc5
v4: mediana 70 ms (min 66, max 71), suma 0b0fcfc5
$ dart compile exe bin/pomiar.dart -o build/pomiar && build/pomiar v3 v4
Generated: /sciezka/build/pomiar
v3: mediana 56 ms (min 55, max 57), suma 0b0fcfc5
v4: mediana 52 ms (min 52, max 54), suma 0b0fcfc5
```

W tej parze pomiarów JIT nie pokazał różnicy, a AOT 7%. W pomiarze końcowym (sekcja 8) wyszło 3–5% w AOT i 2,5% w JIT. Sprzętowe dzielenie na arm64 jest szybkie, a ta pętla jest ograniczona czymś innym: odczytem i zapisem piksela, rozgałęzieniem testu „wewnątrz” i krótkimi wierszami małych trójkątów. Taką zmianę **zostawia się tylko, jeśli zysk w docelowym trybie (tu AOT) jest powtarzalny**, a kod pozostaje czytelny. Tu wzór jest opisany i sprawdzony wyczerpująco, więc zostaje. Bez takiego sprawdzenia należałoby go cofnąć.

> **Pułapka:** „dzielenie jest wolne” to założenie, które trzeba sprawdzić na konkretnym procesorze i w konkretnym trybie kompilacji. Profil i IL mówią, *co* się wykonuje. Dopiero pomiar pokazuje, czy ma to znaczenie dla czasu.

---

## 7. v5 i v6: równoległość

Jednowątkowo zostało 62 ms. Następny krok to rozłożenie pracy na rdzenie. Mieszanie kolorów nie jest przemienne: kolejność nakładania trójkątów na jeden piksel musi zostać zachowana (ćwiczenie 1). Dlatego dzielimy **obraz**, a nie listę trójkątów. Każdy isolate rysuje wszystkie trójkąty, ale tylko we „własnych” wierszach. Według wniosków z [3.5](../03-wydajnosc/05-wspolbieznosc.md#3-podział-pracy-i-skalowanie-z-liczbą-rdzeni) zaczynamy od przeplotu wierszy. Do workerów trafiają wyłącznie typowane listy sceny (2,8 MB), a nie obiekty.

```dart
// Plik: lib/v5_rownolegle.dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'v2_parser_bajtowy.dart' show Scena;
import 'v4_bez_dzielenia.dart' show parsujBajty, renderuj;
import 'wspolne.dart' show szer, wys;

/// Krok 5: wiersze z przeplotem w [n] isolate'ach (moduł 3.5, sekcja 3).
/// Każdy isolate rysuje wszystkie trójkąty, ale tylko w wierszach
/// y % n == k, więc kolejność nakładania w każdym pikselu się nie zmienia.
Future<Uint32List> renderujRownolegle(Scena s, int n) async {
  final xy = s.xy, kolory = s.kolory; // tylko typowane listy trafią do workera
  final czesci = await Future.wait([
    for (var k = 0; k < n; k++)
      Isolate.run(
        () => renderuj(Scena(xy, kolory), pierwszyWiersz: k, krokWierszy: n),
        debugName: 'wiersze $k/$n',
      ),
  ]);
  final obraz = Uint32List(szer * wys);
  for (var y = 0; y < wys; y++) {
    obraz.setRange(y * szer, (y + 1) * szer, czesci[y % n], y * szer);
  }
  return obraz;
}

Future<Uint32List> wersja5(Uint8List plik) =>
    renderujRownolegle(parsujBajty(plik), Platform.numberOfProcessors);
```

```console
$ build/pomiar v4 v5
v4: mediana 54 ms (min 54, max 56), suma 0b0fcfc5
v5: mediana 33 ms (min 30, max 36), suma 0b0fcfc5
```

1,6× na sześciu isolate'ach to mniej, niż sugerowałby moduł 3.5 (3,6× dla zbioru Mandelbrota). Profil głównego isolate'u niewiele tu pomoże, bo praca dzieje się w workerach ([3.5, sekcja 5](../03-wydajnosc/05-wspolbieznosc.md#5-profilowanie-wielu-isolateów)). Lepiej zmierzyć fazy osobno:

```dart
// Plik: bin/fazy.dart
import 'dart:io';
import 'dart:typed_data';

import 'package:raster/v4_bez_dzielenia.dart';
import 'package:raster/v6_pasy.dart';
import 'package:raster/wspolne.dart';

/// Rozbicie czasu v6 na fazy: parsowanie, rysowanie w n isolate'ach.
Future<void> main() async {
  final plik = File('scena.txt').readAsBytesSync();
  final scena = parsujBajty(plik);
  await renderujPasami(scena, 6); // rozgrzewka

  int mediana(List<int> t) => (t..sort())[t.length ~/ 2];
  final parsowanie = <int>[];
  for (var i = 0; i < 7; i++) {
    final sw = Stopwatch()..start();
    parsujBajty(plik);
    parsowanie.add(sw.elapsedMicroseconds);
  }
  print('parsowanie: ${mediana(parsowanie) ~/ 1000} ms');
  for (final n in [1, 2, 3, 4, 6]) {
    final czasy = <int>[];
    late Uint32List obraz;
    for (var i = 0; i < 7; i++) {
      final sw = Stopwatch()..start();
      obraz = await renderujPasami(scena, n);
      czasy.add(sw.elapsedMicroseconds);
    }
    print(
      'rysowanie (n = $n): ${mediana(czasy) ~/ 1000} ms '
      '(suma ${sumaKontrolna(obraz)})',
    );
  }
}
```

```console
$ dart compile exe bin/fazy.dart -o build/fazy && build/fazy
Generated: /sciezka/build/fazy
parsowanie: 7 ms
rysowanie (n = 1): 48 ms (suma 0b0fcfc5)
rysowanie (n = 2): 28 ms (suma 0b0fcfc5)
rysowanie (n = 3): 27 ms (suma 0b0fcfc5)
rysowanie (n = 4): 24 ms (suma 0b0fcfc5)
rysowanie (n = 6): 21 ms (suma 0b0fcfc5)
```

(Ten wydruk pochodzi już z wersji v6, w której `fazy.dart` woła `renderujPasami`. Pomiar faz v5 wyglądał podobnie: parsowanie 7 ms, rysowanie przy 6 isolate'ach ok. 32 ms.)

Wnioski z pomiaru faz:

- **Parsowanie (7 ms) jest sekwencyjne.** Nawet przy nieskończenie szybkim rysowaniu program nie zejdzie poniżej tego czasu (prawo Amdahla). Zrównoleglenie parsera to ćwiczenie 4.
- **W v5 każdy worker alokuje i wypełnia pełny obraz 3 MB**, a `main` skleja wynik wiersz po wierszu (768 wywołań `setRange`). Ta praca nie maleje z liczbą isolate'ów.
- **Scena jest jednorodna**, więc w przeciwieństwie do zbioru Mandelbrota równy podział na ciągłe pasy nie grozi nierównym obciążeniem. Pas ma przy tym lepszą lokalność pamięci niż co szósty wiersz.

Stąd v6: ciągłe pasy, bufor tylko na własny pas, trójkąty spoza pasa odrzucane od razu, a sklejanie to 6 wywołań `setAll`.

```dart
// Plik: lib/v6_pasy.dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'v2_parser_bajtowy.dart' show Scena;
import 'v4_bez_dzielenia.dart' show mieszajSzybko, parsujBajty;
import 'wspolne.dart' show szer, wys;

/// Krok 6: ciągłe pasy wierszy. Każdy isolate ma bufor tylko na swój pas,
/// a wynik wraca przez Isolate.exit bez kopii i bez scalania co wiersz.
Future<Uint32List> renderujPasami(Scena s, int n) async {
  final xy = s.xy, kolory = s.kolory;
  final pasy = await Future.wait([
    for (var k = 0; k < n; k++)
      _pas(xy, kolory, k * wys ~/ n, (k + 1) * wys ~/ n),
  ]);
  final obraz = Uint32List(szer * wys);
  var i = 0;
  for (final p in pasy) {
    obraz.setAll(i, p);
    i += p.length;
  }
  return obraz;
}

Future<Uint32List> _pas(Int32List xy, Uint32List kolory, int od, int do_) =>
    Isolate.run(
      () => renderujPas(Scena(xy, kolory), od, do_),
      debugName: 'pas $od-$do_',
    );

/// Rysuje tylko wiersze [od, do) do bufora o rozmiarze pasa.
Uint32List renderujPas(Scena s, int od, int do_) {
  final obraz = Uint32List(szer * (do_ - od))
    ..fillRange(0, szer * (do_ - od), 0x000000ff);
  final xy = s.xy;
  for (var t = 0; t < s.length; t++) {
    var ax = xy[6 * t], ay = xy[6 * t + 1];
    var bx = xy[6 * t + 2], by = xy[6 * t + 3];
    final cx = xy[6 * t + 4], cy = xy[6 * t + 5];
    final pole = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    if (pole == 0) continue;
    if (pole < 0) {
      // zamiana a i b: trójkąt zawsze „dodatni”, warunek to w >= 0
      (ax, bx) = (bx, ax);
      (ay, by) = (by, ay);
    }
    final ymin = _min3(ay, by, cy) >> 4, ymax = (_max3(ay, by, cy) + 15) >> 4;
    if (ymax < od || ymin >= do_) continue; // trójkąt poza pasem
    final y0 = ymin.clamp(od, do_ - 1), y1 = ymax.clamp(od, do_ - 1);
    final x0 = _min3(ax, bx, cx) >> 4, x1 = (_max3(ax, bx, cx) + 15) >> 4;
    final xa = x0.clamp(0, szer - 1), xb = x1.clamp(0, szer - 1);

    // w(p) = A*px + B*py + C; przesunięcie o 1 px to ±16*A lub ±16*B
    final a0 = by - cy, b0 = cx - bx, a1 = cy - ay, b1 = ax - cx;
    final a2 = ay - by, b2 = bx - ax;
    final k = s.kolory[t];
    final sr = k >> 24, sg = k >> 16 & 0xff, sb = k >> 8 & 0xff, sa = k & 0xff;
    for (var y = y0; y <= y1; y++) {
      final px = xa * 16 + 8, py = y * 16 + 8;
      var w0 = a0 * (px - bx) + b0 * (py - by);
      var w1 = a1 * (px - cx) + b1 * (py - cy);
      var w2 = a2 * (px - ax) + b2 * (py - ay);
      var i = (y - od) * szer + xa;
      for (var x = xa; x <= xb; x++, i++) {
        if ((w0 | w1 | w2) >= 0) {
          final d = obraz[i];
          obraz[i] =
              mieszajSzybko(sr, d >> 24, sa) << 24 |
              mieszajSzybko(sg, d >> 16 & 0xff, sa) << 16 |
              mieszajSzybko(sb, d >> 8 & 0xff, sa) << 8 |
              255;
        }
        w0 += 16 * a0;
        w1 += 16 * a1;
        w2 += 16 * a2;
      }
    }
  }
  return obraz;
}

int _min3(int a, int b, int c) => a < b ? (a < c ? a : c) : (b < c ? b : c);
int _max3(int a, int b, int c) => a > b ? (a > c ? a : c) : (b > c ? b : c);

Future<Uint32List> wersja6(Uint8List plik) =>
    renderujPasami(parsujBajty(plik), Platform.numberOfProcessors);
```

```console
$ build/pomiar v4 v5 v6
v4: mediana 54 ms (min 54, max 54), suma 0b0fcfc5
v5: mediana 34 ms (min 31, max 37), suma 0b0fcfc5
v6: mediana 28 ms (min 28, max 29), suma 0b0fcfc5
```

Wynik jest lepszy, ale do 6× daleko. Ograniczają go parsowanie, start isolate'ów i kopia sceny dla każdego z nich, scalanie wyniku oraz to, że 4 z 6 rdzeni to wolniejsze rdzenie E. Przy pomiarach v5 i v6 widać też większy rozrzut niż przy wersjach jednowątkowych: równoległe wersje są wrażliwsze na inne procesy na maszynie.

> **W aplikacji graficznej:** jeśli backend rysuje klatki w pętli, nie twórz isolate'ów co klatkę. Użyj puli długożyjących workerów ([3.5, sekcja 4](../03-wydajnosc/05-wspolbieznosc.md#4-granulacja-jak-duże-porcje)), które trzymają scenę u siebie i dostają tylko zmiany. Wtedy kopia sceny i start isolate'u znikają z każdej klatki.

---

## 8. JIT kontra AOT na każdym kroku

Dotąd każdy krok porównywaliśmy z poprzednim, czasem w różnych warunkach. Żeby ocenić całość, trzeba zmierzyć wszystkie wersje razem i sprawdzić, czy kolejność i wielkość zysków zależą od trybu kompilacji.

Ostatni pomiar wszystkich wersji, w spokojnych warunkach (load average ok. 2,4), dwa razy AOT i raz JIT:

```console
$ build/pomiar
v0: mediana 447 ms (min 413, max 563), suma 0b0fcfc5
v1: mediana 129 ms (min 125, max 132), suma 0b0fcfc5
v2: mediana 98 ms (min 95, max 99), suma 0b0fcfc5
v3: mediana 65 ms (min 64, max 70), suma 0b0fcfc5
v4: mediana 62 ms (min 60, max 64), suma 0b0fcfc5
v5: mediana 36 ms (min 35, max 40), suma 0b0fcfc5
v6: mediana 32 ms (min 31, max 33), suma 0b0fcfc5
$ build/pomiar
v0: mediana 443 ms (min 406, max 589), suma 0b0fcfc5
v1: mediana 130 ms (min 124, max 139), suma 0b0fcfc5
v2: mediana 99 ms (min 98, max 101), suma 0b0fcfc5
v3: mediana 65 ms (min 63, max 68), suma 0b0fcfc5
v4: mediana 63 ms (min 62, max 63), suma 0b0fcfc5
v5: mediana 35 ms (min 34, max 35), suma 0b0fcfc5
v6: mediana 33 ms (min 31, max 34), suma 0b0fcfc5
$ dart run bin/pomiar.dart
v0: mediana 1283 ms (min 1140, max 1325), suma 0b0fcfc5
v1: mediana 169 ms (min 165, max 174), suma 0b0fcfc5
v2: mediana 117 ms (min 114, max 119), suma 0b0fcfc5
v3: mediana 79 ms (min 78, max 83), suma 0b0fcfc5
v4: mediana 77 ms (min 75, max 82), suma 0b0fcfc5
v5: mediana 46 ms (min 44, max 47), suma 0b0fcfc5
v6: mediana 39 ms (min 38, max 43), suma 0b0fcfc5
```

Co z tego wynika:

- **Naiwny kod jest w AOT prawie 3× szybszy niż w JIT** (447 kontra 1283 ms), a kod zoptymalizowany już tylko o 15–25%. Kod obiektowy z wieloma alokacjami i wywołaniami najbardziej zależy od decyzji kompilatora. W JIT `krawedz` w ostatecznej kompilacji `renderuj` nie została wstawiona: `dart --print-inlining-tree` pokazuje ją tylko w pierwszej z kilku kompilacji tej funkcji, a profil v0 pokazuje ją jako osobną funkcję z 33% czasu. Mechanizmy opisuje [3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md). Kod „płaski” na typowanych listach JIT kompiluje prawie tak samo dobrze jak AOT.
- **Kolejność kroków i ich względne zyski są w obu trybach podobne.** Wyjątek to v4, której zysk w JIT mieści się w szumie. Profilować wygodniej w JIT, ale decyzję o każdej zmianie podejmuj na podstawie pomiaru w trybie, w którym program będzie działał u użytkownika.
- Gdyby zacząć od pomiaru JIT naiwnej wersji i porównać z AOT wersji końcowej, wyszłoby „40× szybciej”. Porównywać trzeba ten sam tryb: **14× w AOT**, 33× w JIT.

---

## 9. Zabezpieczenie wyniku: test i strażnik regresji

Każdy krok sprawdzaliśmy sumą kontrolną w pomiarze. Na stałe robi to test na małej scenie: wersja zoptymalizowana musi dać ten sam obraz co naiwna, a suma kontrolna jest zapisana, żeby wykryć zmianę w obu naraz (np. w generatorze sceny). Generator tworzy tylko poprawne linie, więc uszkodzone sprawdza osobny test:

```dart
// Plik: test/raster_test.dart
import 'dart:convert';

import 'package:raster/scena.dart';
import 'package:raster/v0_naiwny.dart' as v0;
import 'package:raster/v4_bez_dzielenia.dart' show parsujBajty;
import 'package:raster/v6_pasy.dart' as v6;
import 'package:raster/wspolne.dart';
import 'package:test/test.dart';

void main() {
  // Mała scena: test trwa ułamek sekundy, ale obejmuje trójkąty
  // wystające poza obraz, zdegenerowane i o obu orientacjach.
  final plik = utf8.encode(generujScene(3000, szer, wys, ziarno: 7));

  test('wersja zoptymalizowana rysuje to samo co naiwna', () async {
    final wzor = v0.wersja0(plik);
    final szybka = await v6.wersja6(plik);
    expect(sumaKontrolna(szybka), sumaKontrolna(wzor));
  });

  test('suma kontrolna sceny testowej się nie zmieniła', () async {
    expect(sumaKontrolna(await v6.wersja6(plik)), 'fbfac2c5');
  });

  test('parser odrzuca uszkodzone linie', () {
    const linia = 't 1 2 -3 4 5 6 81F9D0A9';
    expect(parsujBajty(utf8.encode('$linia\r\n$linia')).length, 2);
    for (final zla in ['t 1 2', 't 1 x 3 4 5 6 81f9d0a9', '${linia}0']) {
      expect(() => parsujBajty(utf8.encode(zla)), throwsFormatException);
    }
  });
}
```

```console
$ dart test
+3: All tests passed!
```

Wydajności strzeże program w stylu [2.1, sekcja 6](../02-profilowanie/01-rzetelny-pomiar.md#6-pomiar-w-ci-baza-i-próg-regresji). Mierzy v6 w AOT (15 przebiegów, mediana), porównuje z bazą w JSON i zwraca kod wyjścia 1 przy spowolnieniu ponad próg. Zmiana obrazu to osobny błąd (kod 2). Stała `ISOLATY` pozwala zasymulować regresję bez zmieniania kodu.

```dart
// Plik: benchmark/regresja.dart
import 'dart:convert';
import 'dart:io';

import 'package:raster/v4_bez_dzielenia.dart' show parsujBajty;
import 'package:raster/v6_pasy.dart';
import 'package:raster/wspolne.dart';

/// Strażnik wydajności (moduł 2.1, sekcja 6): mediana v6 kontra baza.
/// `--zapisz-baze` zapisuje bieżący wynik jako nową bazę.
/// `-DISOLATY=n` pozwala zasymulować regresję (mniej isolate'ów).
Future<void> main(List<String> args) async {
  const isolaty = int.fromEnvironment('ISOLATY', defaultValue: 6);
  final plik = File('scena.txt').readAsBytesSync();
  final czasy = <int>[];
  var suma = '';
  for (var i = 0; i < 15; i++) {
    final sw = Stopwatch()..start();
    final obraz = await renderujPasami(parsujBajty(plik), isolaty);
    czasy.add(sw.elapsedMicroseconds);
    suma = sumaKontrolna(obraz);
  }
  czasy.sort();
  final mediana = czasy[czasy.length ~/ 2] / 1000;
  final wynik = {'v6_ms': mediana, 'suma': suma};

  final baza = File('benchmark/baza.json');
  if (args.contains('--zapisz-baze')) {
    baza.writeAsStringSync(jsonEncode(wynik));
    print('zapisano bazę: $wynik');
    return;
  }
  final odniesienie =
      jsonDecode(baza.readAsStringSync()) as Map<String, dynamic>;
  if (odniesienie['suma'] != suma) {
    print('BŁĄD: inny obraz (suma $suma, baza ${odniesienie['suma']})');
    exitCode = 2;
    return;
  }
  final zmiana = mediana / (odniesienie['v6_ms'] as num) - 1;
  const tolerancja = 0.25; // maszyny współdzielone: szeroki próg
  final ok = zmiana <= tolerancja;
  print(
    '${ok ? 'OK' : 'WOLNIEJ'} v6: ${mediana.toStringAsFixed(1)} ms '
    '(baza ${odniesienie['v6_ms']} ms, ${(zmiana * 100).round()}%)',
  );
  exitCode = ok ? 0 : 1;
}
```

```console
$ dart compile exe benchmark/regresja.dart -o build/regresja
Generated: /sciezka/build/regresja
$ build/regresja --zapisz-baze
zapisano bazę: {v6_ms: 29.502, suma: 0b0fcfc5}
$ build/regresja; echo "kod wyjścia: $?"
OK v6: 30.4 ms (baza 29.502 ms, 3%)
kod wyjścia: 0
$ dart compile exe -DISOLATY=1 benchmark/regresja.dart -o build/regresja1
Generated: /sciezka/build/regresja1
$ build/regresja1; echo "kod wyjścia: $?"
WOLNIEJ v6: 63.3 ms (baza 29.502 ms, 114%)
kod wyjścia: 1
```

Próg 25% jest szeroki, bo pomiar wersji równoległej na współdzielonej maszynie ma duży rozrzut. Wcześniejsze uruchomienie przy obciążonej maszynie dało 43–50 ms przy tym samym kodzie. Strażnik ma łapać regresje grube (utracona równoległość, powrót do alokacji w pętli), a subtelne zmiany sprawdza się ręcznie, naprzemiennymi pomiarami ([2.1, ćwiczenie 4](../02-profilowanie/01-rzetelny-pomiar.md#ćwiczenie-4-porównanie-naprzemienne-zadanie)).

---

## Podsumowanie

1. Cykl pracy to: pomiar z kontrolą poprawności → profil → hipoteza → jedna zmiana → pomiar. Suma kontrolna obrazu przy każdym pomiarze od razu wykrywa zmianę, która psuje wynik.
2. Największe zyski dają zmiany struktury danych: brak alokacji w pętli po pikselach (8× w JIT) i dane w typowanych listach zamiast obiektów.
3. Po każdej optymalizacji proporcje się zmieniają. Parsowanie z 2% urosło do 24%. Profil zbieraj po każdym kroku.
4. Gdy profil wskazuje jedną dużą funkcję, przyjrzyj się algorytmowi (obliczenia przyrostowe) i kodowi pośredniemu (IL). Sprawdzaj dokładność arytmetyki, zanim zamienisz `double` na `int` albo odwrotnie.
5. Hipotezy bywają nietrafione. Zmiana zostaje w kodzie tylko wtedy, gdy zysk w trybie docelowym jest powtarzalny, a koszt w czytelności mały.
6. Równoległość ogranicza część sekwencyjna (parsowanie), praca powtarzana w każdym isolate'cie (pełny bufor, scalanie) i niejednakowe rdzenie. Mierz fazy osobno. Podział dobieraj do danych: przeplot dla nierównego kosztu, pasy dla jednorodnego.
7. Porównuj wersje w tym samym trybie. AOT i JIT mogą się różnić kilkukrotnie dla kodu obiektowego i niewiele dla kodu „płaskiego”.
8. Wynik zabezpieczają dwa mechanizmy: test równości z wersją naiwną oraz strażnik wydajności z bazą i szerokim progiem.

---

## Ćwiczenia

Ćwiczenia zakładają projekt z tego modułu (`package:raster`) i plik `scena.txt` w katalogu głównym.

### Ćwiczenie 1: Kolejność trójkątów (Przewidź wynik)

Czy obraz się zmieni, jeśli narysujemy te same trójkąty w odwrotnej kolejności? Co wypisze program?

```dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:raster/scena.dart';
import 'package:raster/v2_parser_bajtowy.dart' show Scena;
import 'package:raster/v4_bez_dzielenia.dart';
import 'package:raster/wspolne.dart';

void main() {
  final s = parsujBajty(utf8.encode(generujScene(2000, szer, wys)));
  final n = s.length;
  // Te same trójkąty w odwrotnej kolejności.
  final xy = Int32List(6 * n), kolory = Uint32List(n);
  for (var t = 0; t < n; t++) {
    xy.setRange(6 * t, 6 * t + 6, s.xy, 6 * (n - 1 - t));
    kolory[t] = s.kolory[n - 1 - t];
  }
  final a = renderuj(s), b = renderuj(Scena(xy, kolory));
  var rozne = 0;
  for (var i = 0; i < a.length; i++) {
    if (a[i] != b[i]) rozne++;
  }
  print('sumy równe: ${sumaKontrolna(a) == sumaKontrolna(b)}');
  print('różnych pikseli: ${rozne > 0}');
}
```

<details><summary>Odpowiedź</summary>

```dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:raster/scena.dart';
import 'package:raster/v2_parser_bajtowy.dart' show Scena;
import 'package:raster/v4_bez_dzielenia.dart';
import 'package:raster/wspolne.dart';

void main() {
  final s = parsujBajty(utf8.encode(generujScene(2000, szer, wys)));
  final n = s.length;
  // Te same trójkąty w odwrotnej kolejności.
  final xy = Int32List(6 * n), kolory = Uint32List(n);
  for (var t = 0; t < n; t++) {
    xy.setRange(6 * t, 6 * t + 6, s.xy, 6 * (n - 1 - t));
    kolory[t] = s.kolory[n - 1 - t];
  }
  final a = renderuj(s), b = renderuj(Scena(xy, kolory));
  var rozne = 0;
  for (var i = 0; i < a.length; i++) {
    if (a[i] != b[i]) rozne++;
  }
  print('sumy równe: ${sumaKontrolna(a) == sumaKontrolna(b)}');
  print('różnych pikseli: ${rozne > 0}');
}
// Oczekiwane wyjście:
// sumy równe: false
// różnych pikseli: true
```

Nałożenie półprzezroczystego koloru A na B daje co innego niż B na A, więc mieszanie z alfą nie jest przemienne. Dlatego w sekcji 7 dzielimy między isolate'y **obraz** (każdy rysuje wszystkie trójkąty w kolejności z pliku), a nie listę trójkątów. Podział listy trójkątów wymagałby złożenia warstw w ustalonej kolejności, co przy półprzezroczystych kolorach jest dodatkowym, kosztownym etapem.

</details>

### Ćwiczenie 2: Brakujące wiersze (Znajdź błąd)

Kolega uprościł obliczanie granic pasów w v6. Dla 4 i 6 isolate'ów wszystko się zgadza, a dla 5 suma kontrolna jest inna. Co jest źle?

```dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:raster/v2_parser_bajtowy.dart' show Scena;
import 'package:raster/v4_bez_dzielenia.dart' show parsujBajty;
import 'package:raster/v6_pasy.dart' show renderujPas;
import 'package:raster/wspolne.dart';

/// Pasy o równej wysokości `wys ~/ n`.
Future<Uint32List> renderujPasami(Scena s, int n) async {
  final xy = s.xy, kolory = s.kolory;
  final wysPasa = wys ~/ n;
  final pasy = await Future.wait([
    for (var k = 0; k < n; k++)
      Isolate.run(
        () => renderujPas(Scena(xy, kolory), k * wysPasa, (k + 1) * wysPasa),
      ),
  ]);
  final obraz = Uint32List(szer * wys);
  var i = 0;
  for (final p in pasy) {
    obraz.setAll(i, p);
    i += p.length;
  }
  return obraz;
}

Future<void> main() async {
  final s = parsujBajty(File('scena.txt').readAsBytesSync());
  for (final n in [4, 6, 5]) {
    final obraz = await renderujPasami(s, n);
    print('n = $n: suma ${sumaKontrolna(obraz)}');
  }
}
// Oczekiwane wyjście:
// n = 4: suma 0b0fcfc5
// n = 6: suma 0b0fcfc5
// n = 5: suma 132a68c5
```

<details><summary>Odpowiedź</summary>

`wys ~/ n` dla `n = 5` to 153, więc pięć pasów pokrywa wiersze 0–764. Ostatnie 3 wiersze (765–767) nie są rysowane, a w złożonym obrazie zostają zerami (nawet nie czarnym `0x000000ff`). 768 dzieli się przez 4 i przez 6, dlatego błąd ujawnia się dopiero przy innej liczbie isolate'ów, np. na maszynie z 5 lub 10 rdzeniami, jeśli `n` pochodzi z `Platform.numberOfProcessors`. Granice trzeba liczyć z całości, tak jak w v6: `k * wys ~/ n` do `(k + 1) * wys ~/ n`. Ostatni pas kończy się wtedy dokładnie na `wys`.

```dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:raster/v2_parser_bajtowy.dart' show Scena;
import 'package:raster/v4_bez_dzielenia.dart' show parsujBajty;
import 'package:raster/v6_pasy.dart' show renderujPas;
import 'package:raster/wspolne.dart';

/// Granice pasów liczone z całości: ostatni pas kończy się dokładnie na `wys`.
Future<Uint32List> renderujPasami(Scena s, int n) async {
  final xy = s.xy, kolory = s.kolory;
  final pasy = await Future.wait([
    for (var k = 0; k < n; k++)
      Isolate.run(
        () => renderujPas(Scena(xy, kolory), k * wys ~/ n, (k + 1) * wys ~/ n),
      ),
  ]);
  final obraz = Uint32List(szer * wys);
  var i = 0;
  for (final p in pasy) {
    obraz.setAll(i, p);
    i += p.length;
  }
  return obraz;
}

Future<void> main() async {
  final s = parsujBajty(File('scena.txt').readAsBytesSync());
  for (final n in [4, 6, 5]) {
    final obraz = await renderujPasami(s, n);
    print('n = $n: suma ${sumaKontrolna(obraz)}');
  }
}
// Oczekiwane wyjście:
// n = 4: suma 0b0fcfc5
// n = 6: suma 0b0fcfc5
// n = 5: suma 0b0fcfc5
```

Wniosek dla testów: test równoległej wersji uruchamiaj dla kilku wartości `n`, w tym takich, które nie dzielą rozmiaru danych.

</details>

### Ćwiczenie 3: Czytelny kolor bez kosztu (Przepisz idiomatycznie)

Wersja v1 jest szybka, ale straciła czytelność v0: zamiast `t.kolor.nalozNa(obraz[i])` są przesunięcia bitowe. Zachowaj strukturę v0 (klasa `Punkt`, `krawedz`, `nalozNa`), ale zamień `Kolor` na typ rozszerzający (*extension type*, [9.2, część 1](../../01-jezyk/09-libraries/02-extensions.md)) nad `int`, a obraz na `Uint32List`. Zmierz efekt.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:io';
import 'dart:typed_data';

import 'package:raster/v0_naiwny.dart' as v0;
import 'package:raster/wspolne.dart';

/// Kolor jako typ rozszerzający: w kodzie wygląda jak klasa,
/// a w czasie wykonania jest zwykłym int (RRGGBBAA). Zero alokacji.
extension type const Kolor(int rgba) {
  int get r => rgba >> 24;
  int get g => rgba >> 16 & 0xff;
  int get b => rgba >> 8 & 0xff;
  int get a => rgba & 0xff;

  Kolor nalozNa(Kolor tlo) => Kolor(
    mieszaj(r, tlo.r, a) << 24 |
        mieszaj(g, tlo.g, a) << 16 |
        mieszaj(b, tlo.b, a) << 8 |
        255,
  );
}

class Punkt {
  final double x, y;
  const Punkt(this.x, this.y);
}

double krawedz(Punkt a, Punkt b, Punkt p) =>
    (b.x - a.x) * (p.y - a.y) - (b.y - a.y) * (p.x - a.x);

/// Ta sama struktura co v0.renderuj; zmieniony tylko typ Kolor i bufor obrazu.
Uint32List renderuj(List<v0.Trojkat> trojkaty) {
  final obraz = Uint32List(szer * wys)..fillRange(0, szer * wys, 0x000000ff);
  for (final t in trojkaty) {
    final a = Punkt(t.a.x, t.a.y), b = Punkt(t.b.x, t.b.y);
    final c = Punkt(t.c.x, t.c.y);
    final kolor = Kolor(t.kolor.rgba);
    final pole = krawedz(a, b, c);
    if (pole == 0) continue;
    final xs = [a.x, b.x, c.x], ys = [a.y, b.y, c.y];
    final x0 = xs.reduce((a, b) => a < b ? a : b).floor().clamp(0, szer - 1);
    final x1 = xs.reduce((a, b) => a > b ? a : b).ceil().clamp(0, szer - 1);
    final y0 = ys.reduce((a, b) => a < b ? a : b).floor().clamp(0, wys - 1);
    final y1 = ys.reduce((a, b) => a > b ? a : b).ceil().clamp(0, wys - 1);
    for (var y = y0; y <= y1; y++) {
      for (var x = x0; x <= x1; x++) {
        final p = Punkt(x + 0.5, y + 0.5);
        final w0 = krawedz(b, c, p) * pole;
        final w1 = krawedz(c, a, p) * pole;
        final w2 = krawedz(a, b, p) * pole;
        if (w0 >= 0 && w1 >= 0 && w2 >= 0) {
          final i = y * szer + x;
          obraz[i] = kolor.nalozNa(Kolor(obraz[i])).rgba;
        }
      }
    }
  }
  return obraz;
}

void main() {
  final trojkaty = v0.parsuj(File('scena.txt').readAsStringSync());
  for (final (nazwa, f) in [
    ('klasa Kolor', v0.renderuj),
    ('extension type', renderuj),
  ]) {
    f(trojkaty); // rozgrzewka
    final czasy = <int>[];
    late Uint32List obraz;
    for (var i = 0; i < 5; i++) {
      final sw = Stopwatch()..start();
      obraz = f(trojkaty);
      czasy.add(sw.elapsedMilliseconds);
    }
    print('$nazwa: ${(czasy..sort())[2]} ms, suma ${sumaKontrolna(obraz)}');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// klasa Kolor: 1298 ms, suma 0b0fcfc5
// extension type: 255 ms, suma 0b0fcfc5
```

W AOT: 582 ms kontra 198 ms. Typ rozszerzający istnieje tylko w czasie kompilacji: w czasie wykonania `Kolor` to zwykły `int`, więc `nalozNa` nie tworzy obiektów, a obraz to płaska tablica liczb. Kod zachowuje wygląd v0 (metody, nazwy kanałów), a działa 5× szybciej w JIT i 3× w AOT, mimo że `Punkt` nadal jest tworzony dla każdego piksela. To pokazuje, że w v0 główny koszt to obiekty `Kolor` zapisywane do dużej listy, a nie krótkotrwałe obiekty `Punkt`. Do pełnej szybkości v3 brakuje jeszcze typowanych list sceny i obliczeń przyrostowych.

</details>

### Ćwiczenie 4: Równoległe parsowanie (Zadanie)

Pomiar faz pokazał, że sekwencyjne parsowanie (ok. 7 ms) ogranicza v6. Napisz `parsujRownolegle(Uint8List plik, int n)`: podziel plik na `n` kawałków na granicach linii, sparsuj każdy w osobnym isolate'cie (`TransferableTypedData`, `parsujBajty`) i połącz wyniki w jedną `Scena`. Sprawdź zgodność z `parsujBajty` i zmierz w AOT. Porównaj wynik z równoległym histogramem z [3.5, ćwiczenie 4](../03-wydajnosc/05-wspolbieznosc.md#ćwiczenie-4-równoległy-histogram-zadanie).

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:raster/v2_parser_bajtowy.dart' show Scena;
import 'package:raster/v4_bez_dzielenia.dart' show parsujBajty;

/// Dzieli plik na [n] kawałków na granicach linii i parsuje je równolegle.
Future<Scena> parsujRownolegle(Uint8List plik, int n) async {
  final granice = [0];
  for (var k = 1; k < n; k++) {
    var i = k * plik.length ~/ n;
    while (i > 0 && i < plik.length && plik[i - 1] != 0x0a) {
      i++; // kawałek zaczyna się zaraz po znaku nowej linii
    }
    granice.add(i);
  }
  granice.add(plik.length);
  final czesci = await Future.wait([
    for (var k = 0; k < n; k++)
      _parsuj(
        TransferableTypedData.fromList([
          Uint8List.sublistView(plik, granice[k], granice[k + 1]),
        ]),
      ),
  ]);
  final razem = czesci.fold(0, (s, c) => s + c.length);
  final xy = Int32List(6 * razem), kolory = Uint32List(razem);
  var t = 0;
  for (final c in czesci) {
    xy.setAll(6 * t, c.xy);
    kolory.setAll(t, c.kolory);
    t += c.length;
  }
  return Scena(xy, kolory);
}

Future<Scena> _parsuj(TransferableTypedData paczka) =>
    Isolate.run(() => parsujBajty(paczka.materialize().asUint8List()));

Future<void> main() async {
  final plik = File('scena.txt').readAsBytesSync();
  final wzor = parsujBajty(plik);
  int mediana(List<int> t) => (t..sort())[t.length ~/ 2];

  final sek = <int>[];
  for (var i = 0; i < 9; i++) {
    final sw = Stopwatch()..start();
    parsujBajty(plik);
    sek.add(sw.elapsedMicroseconds);
  }
  print('sekwencyjnie: ${(mediana(sek) / 1000).toStringAsFixed(1)} ms');

  for (final n in [2, 6]) {
    final czasy = <int>[];
    late Scena s;
    for (var i = 0; i < 9; i++) {
      final sw = Stopwatch()..start();
      s = await parsujRownolegle(plik, n);
      czasy.add(sw.elapsedMicroseconds);
    }
    var zgodne = s.length == wzor.length;
    for (var i = 0; zgodne && i < s.xy.length; i++) {
      zgodne = s.xy[i] == wzor.xy[i];
    }
    for (var i = 0; zgodne && i < s.length; i++) {
      zgodne = s.kolory[i] == wzor.kolory[i];
    }
    print(
      'isolate\'y: $n, czas ${(mediana(czasy) / 1000).toStringAsFixed(1)} ms, '
      'zgodne: $zgodne',
    );
  }
}
// Przykładowe wyjście (zależy od maszyny):
// sekwencyjnie: 8.6 ms
// isolate'y: 2, czas 7.2 ms, zgodne: true
// isolate'y: 6, czas 4.9 ms, zgodne: true
```

To wyjście z JIT. W AOT, dwa uruchomienia na spokojnej maszynie:

```console
$ dart compile exe bin/cw4.dart -o build/cw4 && build/cw4 && build/cw4
Generated: /sciezka/build/cw4
sekwencyjnie: 7.2 ms
isolate'y: 2, czas 4.3 ms, zgodne: true
isolate'y: 6, czas 3.1 ms, zgodne: true
sekwencyjnie: 7.2 ms
isolate'y: 2, czas 4.5 ms, zgodne: true
isolate'y: 6, czas 3.3 ms, zgodne: true
```

W przeciwieństwie do histogramu z 3.5 parsowanie zyskuje (2,3× przy 6 isolate'ach). Parser wykonuje dużo pracy na każdy bajt (rozgałęzienia, mnożenia, zapis do dwóch list), więc kopia kawałka pliku jest tania w porównaniu z obliczeniami. W v6 oszczędza to ok. 4 ms z ok. 32, czyli kilkanaście procent. Działa tu też zasada z 3.5: `TransferableTypedData.fromList([widok])` kopiuje tylko bajty widoku. Gdyby przekazać sam `sublistView`, każdy isolate dostałby cały 4-megabajtowy plik.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Wydajność współbieżności](../03-wydajnosc/05-wspolbieznosc.md) · **Następna część:** [5. Parsowanie danych: tekst, binaria, strumienie](../../05-parsowanie/00-start/01-w-pigulce.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
