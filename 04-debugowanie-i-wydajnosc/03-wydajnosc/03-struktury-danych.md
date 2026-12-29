---
id: "3.3"
title: "Struktury danych pod wydajność"
difficulty: "advanced"
section: "03-wydajnosc"
prerequisites:
  - "Jak VM wykonuje kod"
  - "Pragmy i inspekcja kodu maszynowego"
---

# 3.3 Struktury danych pod wydajność

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Jak VM wykonuje kod](01-jak-vm-wykonuje-kod.md) (Smi, pakowanie `double`, IL), [Pragmy i inspekcja kodu maszynowego](02-pragmy-i-kod-maszynowy.md), typowane listy i widoki z [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md), `StringBuffer` z [1.4, część 1](../../01-jezyk/01-basics/04-strings.md)
- **Cele nauki:**
  1. Wybierać między `List<double>` a `Float64List` (i rodziną typowanych list) na podstawie zmierzonego czasu i pamięci.
  2. Rozpoznawać alokacje ukryte w pętlach: rekordy zwracane z funkcji, iteratory, domknięcia, leniwe łańcuchy `Iterable`.
  3. Budować duże napisy i parsować duże pliki bez kwadratowej złożoności i bez zbędnych obiektów — pracując na bajtach (`Uint8List`).
  4. Dobierać kontener: `List.filled` zamiast rosnącej listy, tablica indeksowana zamiast `Map` dla gęstych kluczy, struktura tablic (SoA) zamiast tablicy obiektów (AoS) w gorących pętlach.

---

Ten sam algorytm na tych samych danych potrafi działać kilkanaście razy wolniej tylko dlatego, że liczby leżą w innym kontenerze. Kod z listą obiektów, rekordami i łańcuchem `where().map()` czyta się dobrze i w większości programu jest właściwym wyborem. Kłopot powstaje w tych kilku pętlach, które przechodzą po milionach elementów wiele razy na sekundę: tam każda niewidoczna alokacja mnoży się przez liczbę obiegów, a profil pokazuje czas w odśmiecaczu i w funkcjach, których nikt świadomie nie wywołał.

Zasada przewodnia całego modułu: **w gorącej pętli każdy obiekt na stercie kosztuje** — alokację, pośredni odczyt przez wskaźnik, miejsce w pamięci podręcznej procesora i pracę dla GC. Najszybszy kod Darta przypomina kod C: płaskie typowane tablice, indeksy, liczby w rejestrach.

Ta zasada nie każe pisać tak całego programu. Moduł pokazuje, gdzie dokładnie powstaje koszt i ile wynosi: w listach liczb, w konstrukcjach, które alokują po cichu, przy składaniu i parsowaniu tekstu, w doborze kontenera i w układzie pól w pamięci. Znając te liczby, możesz zdecydować, czy w danym miejscu warto oddać czytelność za szybkość.

Pomiary: Apple A18 Pro, Dart 3.14.2; helper `pomiar` z modułu [3.1](01-jak-vm-wykonuje-kod.md) (minimum z kilkunastu powtórzeń, po rozgrzewce). Przy programach są dwa wyniki: z JIT (`dart run`, w bloku kodu) i z AOT (`dart compile exe`, w bloku konsoli).

---

## 1. `List<double>` kontra `Float64List`

`List<double>` to lista **wskaźników** do obiektów `_Double` (moduł [3.1](01-jak-vm-wykonuje-kod.md), sekcja 4). Każdy odczyt to dodatkowy skok w pamięci i `Unbox`, każdy zapis nowej wartości — alokacja. `Float64List` przechowuje surowe 8-bajtowe liczby jedna obok drugiej.

```dart
import 'dart:typed_data';

void krokLista(List<double> x, List<double> v, double dt) {
  for (var i = 0; i < x.length; i++) {
    x[i] += v[i] * dt;
  }
}

void krokTypowana(Float64List x, Float64List v, double dt) {
  for (var i = 0; i < x.length; i++) {
    x[i] += v[i] * dt;
  }
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 1000000;
  final x1 = List<double>.filled(n, 0.0);
  final v1 = List<double>.generate(n, (i) => (i % 100) / 100);
  final x2 = Float64List(n);
  final v2 = Float64List.fromList(v1);
  pomiar('List<double>', () {
    krokLista(x1, v1, 0.016);
    return x1[n - 1];
  });
  pomiar('Float64List', () {
    krokTypowana(x2, v2, 0.016);
    return x2[n - 1];
  });
}
// Przykładowe wyjście (zależy od maszyny):
// List<double>             3.50 ms  (0.28512)
// Float64List              0.66 ms  (0.28512)
```

```console
$ dart compile exe listy.dart -o listy && ./listy
List<double>             2.92 ms  (0.28512)
Float64List              0.55 ms  (0.28512)
```

5× szybciej w obu trybach. Pamięć (przyrost RSS przy 4 mln liczb, mierzony `ProcessInfo.currentRss`):

```dart
import 'dart:io';
import 'dart:typed_data';

int mb(int bajty) => bajty ~/ (1 << 20);

void main(List<String> args) {
  const n = 4000000;
  final przed = ProcessInfo.currentRss;
  final Object dane;
  if (args.contains('typowana')) {
    final t = Float64List(n);
    for (var i = 0; i < n; i++) {
      t[i] = i * 0.5;
    }
    dane = t;
  } else {
    dane = List<double>.generate(n, (i) => i * 0.5);
  }
  final po = ProcessInfo.currentRss;
  print(
    '${args.join()}: +${mb(po - przed)} MB RSS dla ${(dane as List).length} liczb',
  );
}
```

```console
$ dart run pamiec.dart lista
lista: +116 MB RSS dla 4000000 liczb
$ dart run pamiec.dart typowana
typowana: +30 MB RSS dla 4000000 liczb
$ dart compile exe pamiec.dart -o pamiec && ./pamiec lista && ./pamiec typowana
lista: +125 MB RSS dla 4000000 liczb
typowana: +30 MB RSS dla 4000000 liczb
```

30 MB to 4 000 000 × 8 B. Lista obiektów zajmuje ~4 razy więcej: wskaźnik w tablicy plus osobny obiekt na stercie dla każdej liczby (i zapas pojemności rosnącej tablicy).

> **W aplikacji graficznej:** współrzędne wierzchołków, kolory, macierze, próbki audio trzymaj w typowanych listach. `Float32List` ma też taki układ, jakiego oczekuje GPU i biblioteki C, więc przekazanie bufora do renderera (przez FFI albo `TransferableTypedData` do innego isolate'u) nie wymaga konwersji formatu. Samo kopiowanie bajtów może być nadal potrzebne.

> **Pułapka:** `Float64List.fromList([for ...])` i `setAll(0, iterable)` najpierw budują **tymczasową** listę obiektów — w szczycie zużywasz tyle pamięci, co `List<double>`, plus bufor docelowy. Przy dużych danych wypełniaj typowaną listę pętlą (ćwiczenie 1).

---

## 2. Ukryte alokacje w pętlach

`Float64List` nie pomoże, jeśli sama pętla po drodze tworzy obiekty. Trudność polega na tym, że w kodzie nie ma wtedy żadnego wywołania konstruktora: alokacja kryje się w rekordzie, iteratorze, domknięciu albo parametrze generycznym. Poniższy program mierzy te same obliczenia zapisane na kilka sposobów.

```dart
import 'dart:typed_data';

// 1. Rekord jako wynik funkcji pomocniczej.
(double, double) obroc(double x, double y, double c, double s) =>
    (x * c - y * s, x * s + y * c);

// To samo, ale funkcja nie może zostać wbudowana.
@pragma('vm:never-inline')
(double, double) obrocOsobno(double x, double y, double c, double s) =>
    (x * c - y * s, x * s + y * c);

double sumaRekordyOsobno(Float64List xy, double c, double s) {
  var suma = 0.0;
  for (var i = 0; i < xy.length; i += 2) {
    final (nx, ny) = obrocOsobno(xy[i], xy[i + 1], c, s);
    suma += nx + ny;
  }
  return suma;
}

double sumaRekordy(Float64List xy, double c, double s) {
  var suma = 0.0;
  for (var i = 0; i < xy.length; i += 2) {
    final (nx, ny) = obroc(xy[i], xy[i + 1], c, s);
    suma += nx + ny;
  }
  return suma;
}

// 2. Pętla for-in, pętla z indeksem, forEach z domknięciem, fold.
double sumaForIn(List<double> l) {
  var s = 0.0;
  for (final x in l) {
    s += x;
  }
  return s;
}

double sumaIndeks(List<double> l) {
  var s = 0.0;
  for (var i = 0; i < l.length; i++) {
    s += l[i];
  }
  return s;
}

double sumaForEach(List<double> l) {
  var s = 0.0;
  l.forEach((x) => s += x);
  return s;
}

double sumaFold(List<double> l) => l.fold(0.0, (a, x) => a + x);

double sumaIterable(Iterable<double> l) {
  var s = 0.0;
  for (final x in l) {
    s += x;
  }
  return s;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 1000000;
  final xy = Float64List.fromList([
    for (var i = 0; i < 2 * n; i++) i % 10 / 10,
  ]);
  pomiar('rekord (wbudowany)', () => sumaRekordy(xy, 0.6, 0.8));
  pomiar('rekord (never-inline)', () => sumaRekordyOsobno(xy, 0.6, 0.8));
  final l = List<double>.generate(n, (i) => i % 10 / 10);
  pomiar('for (i = 0; ...)', () => sumaIndeks(l));
  pomiar('for-in na List', () => sumaForIn(l));
  pomiar('for-in na Iterable', () => sumaIterable(l));
  pomiar('forEach', () => sumaForEach(l));
  pomiar('fold', () => sumaFold(l));
  pomiar(
    'where + map',
    () => sumaIterable(l.where((x) => x > 0).map((x) => x * 2)),
  );
}
// Przykładowe wyjście (zależy od maszyny):
// rekord (wbudowany)       0.86 ms  (460000.00000010885)
// rekord (never-inline)    13.05 ms  (460000.00000010885)
// for (i = 0; ...)         0.75 ms  (450000.0)
// for-in na List           0.80 ms  (450000.0)
// for-in na Iterable       0.85 ms  (450000.0)
// forEach                  3.99 ms  (450000.0)
// fold                     4.09 ms  (450000.0)
// where + map              10.92 ms  (900000.0)
```

```console
$ dart compile exe petle.dart -o petle && ./petle
rekord (wbudowany)       0.75 ms  (460000.00000010885)
rekord (never-inline)    5.62 ms  (460000.00000010885)
for (i = 0; ...)         0.77 ms  (450000.0)
for-in na List           0.75 ms  (450000.0)
for-in na Iterable       4.93 ms  (450000.0)
forEach                  0.67 ms  (450000.0)
fold                     3.32 ms  (450000.0)
where + map              11.43 ms  (900000.0)
```

Po kolei:

**Rekordy.** Gdy funkcja zwracająca rekord zostaje wbudowana, rekord „rozpływa się” na dwie wartości w rejestrach — koszt zerowy. Gdy nie zostanie wbudowana (duża funkcja, rekurencja, wywołanie przez interfejs), robi się drogo: 7× wolniej w AOT, 15× w JIT. IL w AOT pokazuje, skąd koszt — rekord wraca w parze rejestrów (`tagged_pair`), ale oba `double` trzeba **spakować** w obiekty:

```console
$ ./aotil.sh petle.dart --print-flow-graph-optimized --print-flow-graph-filter=obrocOsobno,sumaRekordyOsobno
==== file:///sciezka/petle.dart_::_sumaRekordyOsobno (RegularFunction)
 28:     v14 <- StaticCall:30( obrocOsobno<0> v48 T{_Double}, v50 T{_Double}, result_type = T{_Record}) tagged_pair
==== file:///sciezka/petle.dart_::_obrocOsobno (RegularFunction)
 16:     v17 <- Box(v8) T{_Double}
 18:     v18 <- Box(v11) T{_Double}
 22:     DartReturn:24(v21 T{<:_Record})
```

(TFA zauważyło, że `c` i `s` są w tym programie zawsze takie same, dlatego nie ma ich wśród argumentów.)

**`for-in` na `List`** jest równie szybkie jak pętla z indeksem — kompilator rozpoznaje iterator listy i rozwija go do indeksu.

**`for-in` na `Iterable`** jest szybkie, dopóki funkcja dostaje tylko listy. W tym programie `sumaIterable` dostaje też leniwy łańcuch `where().map()`. AOT musi więc wygenerować kod ogólny: wywołania `iterator`, `moveNext()` i `current` przez tablicę metod dla **każdego** elementu — 6,5× wolniej. W JIT pomiar listy odbył się, zanim funkcja zobaczyła łańcuch, więc spekulacja jeszcze trzymała (ćwiczenie 2 pokazuje odwrotną kolejność).

**`forEach` z domknięciem**: w AOT wbudowane i bez dodatkowego kosztu; w JIT 5× wolniej (domknięcie zmienia zmienną `s` z otaczającego zakresu, więc `s` żyje w obiekcie kontekstu, a każda aktualizacja to zapis spakowanego `double`).

**`fold`** — 4× wolniej w obu trybach: akumulator przechodzi przez parametr generyczny `T`, więc jest pakowany przy każdym kroku.

**`where().map()`** — każdy element przechodzi przez dwa iteratory i dwa domknięcia: 15×. Leniwe łańcuchy są czytelne i dobre dla małych kolekcji albo przy jednorazowym przetwarzaniu, ale nie w pętli wykonywanej co klatkę.

---

## 3. Napisy: `StringBuffer` i praca na bajtach

### `+=` jest kwadratowe

Napisy są niezmienne, więc `s += x` tworzy nowy napis i kopiuje do niego cały dotychczasowy tekst. N dopisań to O(N²) kopiowanych znaków:

```dart
String plus(int n) {
  var s = '';
  for (var i = 0; i < n; i++) {
    s += 'v $i ${i * 2}\n';
  }
  return s;
}

String bufor(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b
      ..write('v ')
      ..write(i)
      ..write(' ')
      ..write(i * 2)
      ..write('\n');
  }
  return b.toString();
}

String bufInterp(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b.write('v $i ${i * 2}\n');
  }
  return b.toString();
}

String join(int n) => [for (var i = 0; i < n; i++) 'v $i ${i * 2}\n'].join();

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  for (final n in [1000, 10000, 30000]) {
    print('n = $n');
    pomiar('  +=', () => plus(n).length, powtorzen: 3);
    pomiar('  StringBuffer.write', () => bufor(n).length, powtorzen: 3);
    pomiar('  StringBuffer + interp.', () => bufInterp(n).length, powtorzen: 3);
    pomiar('  lista + join', () => join(n).length, powtorzen: 3);
  }
}
// Przykładowe wyjście (zależy od maszyny):
// n = 1000
//   +=                     0.23 ms  (10335)
//   StringBuffer.write     0.26 ms  (10335)
//   StringBuffer + interp. 0.06 ms  (10335)
//   lista + join           0.06 ms  (10335)
// n = 10000
//   +=                     22.02 ms  (123335)
//   StringBuffer.write     0.54 ms  (123335)
//   StringBuffer + interp. 0.50 ms  (123335)
//   lista + join           0.39 ms  (123335)
// n = 30000
//   +=                     950.64 ms  (403335)
//   StringBuffer.write     1.73 ms  (403335)
//   StringBuffer + interp. 1.59 ms  (403335)
//   lista + join           1.84 ms  (403335)
```

```console
$ dart compile exe napisy.dart -o napisy && ./napisy
n = 1000
  +=                     0.51 ms  (10335)
  StringBuffer.write     0.13 ms  (10335)
  StringBuffer + interp. 0.12 ms  (10335)
  lista + join           0.11 ms  (10335)
n = 10000
  +=                     22.23 ms  (123335)
  StringBuffer.write     0.49 ms  (123335)
  StringBuffer + interp. 0.65 ms  (123335)
  lista + join           0.61 ms  (123335)
n = 30000
  +=                     456.38 ms  (403335)
  StringBuffer.write     1.89 ms  (403335)
  StringBuffer + interp. 2.28 ms  (403335)
  lista + join           2.50 ms  (403335)
```

Trzykrotnie więcej linii (10 000 → 30 000) to 20–40 razy dłuższy czas `+=`, a przy 50 000 liniach JIT potrzebował 5,4 s. Trzy pozostałe metody rosną liniowo i są porównywalne — wybieraj tę, która jest czytelniejsza. Rozbijanie na osobne `write` nie daje przewagi nad interpolacją.

### Parsowanie: `Uint8List` zamiast `String`

Plik z dysku przychodzi jako bajty. Droga „napisowa” — `utf8.decode`, `split('\n')`, `split(',')`, `int.parse` — tworzy jeden duży napis i po jednym obiekcie na każdą linię i każde pole. Parser bajtowy przechodzi przez dane raz i nie alokuje niczego:

```dart
import 'dart:convert';
import 'dart:typed_data';

// Plik z wierzchołkami: "x,y,z" w każdej linii, liczby całkowite.
Uint8List generuj(int linii) {
  final b = StringBuffer();
  for (var i = 0; i < linii; i++) {
    b.write('${i % 1000},${(i * 7) % 1000},${(i * 13) % 1000}\n');
  }
  return utf8.encode(b.toString());
}

// Wersja „napisowa”: dekoduj, podziel, parsuj.
int sumaNapisy(Uint8List dane) {
  var suma = 0;
  for (final linia in utf8.decode(dane).split('\n')) {
    if (linia.isEmpty) continue;
    for (final pole in linia.split(',')) {
      suma += int.parse(pole);
    }
  }
  return suma;
}

// Wersja bajtowa: jeden przebieg, zero alokacji.
int sumaBajty(Uint8List dane) {
  const przecinek = 0x2c, nowaLinia = 0x0a, zero = 0x30;
  var suma = 0, liczba = 0;
  for (var i = 0; i < dane.length; i++) {
    final c = dane[i];
    if (c == przecinek || c == nowaLinia) {
      suma += liczba;
      liczba = 0;
    } else {
      liczba = liczba * 10 + (c - zero);
    }
  }
  return suma + liczba;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  final dane = generuj(200000);
  print('rozmiar: ${dane.length} B');
  pomiar('utf8.decode + split', () => sumaNapisy(dane));
  pomiar('Uint8List', () => sumaBajty(dane));
}
// Przykładowe wyjście (zależy od maszyny):
// rozmiar: 2334000 B
// utf8.decode + split      22.98 ms  (299700000)
// Uint8List                1.64 ms  (299700000)
```

```console
$ dart compile exe bajty.dart -o bajty && ./bajty
rozmiar: 2334000 B
utf8.decode + split      17.54 ms  (299700000)
Uint8List                1.78 ms  (299700000)
```

10–14× szybciej. Format plików, z którymi pracuje backend graficzny (OBJ, PLY, PGM/PPM, SVG path, CSV z danymi), zapisuje liczby i separatory znakami ASCII. Można je więc parsować na bajtach bez dekodowania UTF-8, porównując z kodami znaków (`0x2c` to `,`, `0x0a` to `\n`, `0x30` to `0`). Dotyczy to także plików z polskimi nazwami: bajty znaków spoza ASCII mają w UTF-8 wartości od `0x80`, więc nie pomylą się z separatorem. Dekoduj wtedy tylko pola z tekstem.

> **Pułapka:** parser bajtowy przyjmuje wszystko, czego nie odrzucisz jawnie. Powyższy przykład dla pliku z `-12` albo `1.5` po cichu zwróci błędną sumę. Parser dla danych z zewnątrz musi sprawdzać zakres cyfr i rzucać `FormatException` z pozycją błędu (ćwiczenie 4).

---

## 4. Kontenery: `List.filled`, typowane listy i tablica zamiast mapy

Domyślnym odruchem jest rosnąca lista i mapa, bo pasują do wszystkiego. Gdy z góry wiadomo, ile będzie elementów albo jakie mogą być klucze, ta ogólność tylko kosztuje.

```dart
import 'dart:typed_data';

List<int> rosnaca(int n) {
  final l = <int>[];
  for (var i = 0; i < n; i++) {
    l.add(i);
  }
  return l;
}

List<int> stala(int n) {
  final l = List<int>.filled(n, 0);
  for (var i = 0; i < n; i++) {
    l[i] = i;
  }
  return l;
}

Int32List typowana(int n) {
  final l = Int32List(n);
  for (var i = 0; i < n; i++) {
    l[i] = i;
  }
  return l;
}

// Histogram jasności: klucze to gęste liczby 0..255.
Map<int, int> histogramMapa(Uint8List piksele) {
  final h = <int, int>{};
  for (var i = 0; i < piksele.length; i++) {
    final p = piksele[i];
    h[p] = (h[p] ?? 0) + 1;
  }
  return h;
}

Int32List histogramTablica(Uint8List piksele) {
  final h = Int32List(256);
  for (var i = 0; i < piksele.length; i++) {
    h[piksele[i]]++;
  }
  return h;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 1000000;
  pomiar('growable + add', () => rosnaca(n).length);
  pomiar('List.filled', () => stala(n).length);
  pomiar('Int32List', () => typowana(n).length);
  final piksele = Uint8List.fromList([
    for (var i = 0; i < n; i++) (i * 31) & 255,
  ]);
  pomiar('histogram: Map', () => histogramMapa(piksele)[7]);
  pomiar('histogram: Int32List', () => histogramTablica(piksele)[7]);
}
// Przykładowe wyjście (zależy od maszyny):
// growable + add           5.01 ms  (1000000)
// List.filled              1.95 ms  (1000000)
// Int32List                0.50 ms  (1000000)
// histogram: Map           8.07 ms  (3907)
// histogram: Int32List     0.62 ms  (3907)
```

```console
$ dart compile exe kolekcje.dart -o kolekcje && ./kolekcje
growable + add           8.78 ms  (1000000)
List.filled              2.51 ms  (1000000)
Int32List                0.69 ms  (1000000)
histogram: Map           12.11 ms  (3907)
histogram: Int32List     0.69 ms  (3907)
```

- **Rosnąca lista** (`<int>[]` + `add`) co jakiś czas przenosi zawartość do większej tablicy, a każde `add` sprawdza pojemność. Gdy długość jest znana, `List.filled(n, 0)` jest 3× szybsze, a `Int32List(n)` — 12× (brak bariery zapisu GC, 4 bajty zamiast 8 na element).
- **`Map<int, int>` dla kluczy 0..255** to haszowanie, porównania i obiekty wpisów przy każdym `h[p] = ...`. Tablica 256 liczników jest 13–18× szybsza i mieści się w 1 KB pamięci podręcznej L1. Ta sama zasada dotyczy identyfikatorów węzłów sceny, indeksów materiałów czy numerów warstw: jeśli klucze są gęste, numeruj je i używaj tablic.

---

## 5. Struktura tablic (SoA) kontra tablica obiektów (AoS)

Ostatnie pytanie dotyczy nie rodzaju kontenera, ale tego, jak ułożyć w pamięci wiele elementów z kilkoma polami. Popularna rada mówi, że tablice pól zawsze wygrywają z listą obiektów, więc warto ją sprawdzić pomiarem.

Klasyczny układ obiektowy (*array of structures*, AoS): lista obiektów `Czastka`. Układ „kolumnowy” (*structure of arrays*, SoA): jedna typowana lista na każde pole.

```dart
import 'dart:math';
import 'dart:typed_data';

// AoS: tablica obiektów.
final class Czastka {
  double x, y, vx, vy, masa;
  int kolor; // „zimne” pole, nieużywane w pętli fizyki
  Czastka(this.x, this.y, this.vx, this.vy, this.masa, this.kolor);
}

void krokAoS(List<Czastka> cz, double dt) {
  for (var i = 0; i < cz.length; i++) {
    final c = cz[i];
    c.vy -= 9.81 * dt;
    c.x += c.vx * dt;
    c.y += c.vy * dt;
  }
}

// SoA: osobna tablica na każde pole.
final class Czastki {
  final Float64List x, y, vx, vy, masa;
  final Int32List kolor;
  Czastki(int n)
    : x = Float64List(n),
      y = Float64List(n),
      vx = Float64List(n),
      vy = Float64List(n),
      masa = Float64List(n),
      kolor = Int32List(n);
  int get length => x.length;
}

void krokSoA(Czastki c, double dt) {
  final x = c.x, y = c.y, vx = c.vx, vy = c.vy;
  for (var i = 0; i < x.length; i++) {
    vy[i] -= 9.81 * dt;
    x[i] += vx[i] * dt;
    y[i] += vy[i] * dt;
  }
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 1000000;
  final aos = [
    for (var i = 0; i < n; i++) Czastka(0, 0, i % 7 - 3.0, 10, 1, 0),
  ];
  pomiar('AoS, kolejno w pamięci', () {
    krokAoS(aos, 0.016);
    return aos[0].vy;
  });
  // Wymieszaj kolejność obiektów, jak po długim działaniu programu
  // (usuwanie, dodawanie, sortowanie).
  aos.shuffle(Random(1));
  final soa = Czastki(n);
  for (var i = 0; i < n; i++) {
    soa.vx[i] = aos[i].vx;
    soa.vy[i] = 10;
    soa.masa[i] = 1;
  }
  pomiar('AoS, wymieszane', () {
    krokAoS(aos, 0.016);
    return aos[0].vy;
  });
  pomiar('SoA (Float64List)', () {
    krokSoA(soa, 0.016);
    return soa.vy[0];
  });
}
// Przykładowe wyjście (zależy od maszyny):
// AoS, kolejno w pamięci   2.38 ms  (7.174720000000004)
// AoS, wymieszane          5.07 ms  (4.349440000000008)
// SoA (Float64List)        1.13 ms  (7.174720000000004)
```

```console
$ dart compile exe soa.dart -o soa && ./soa
AoS, kolejno w pamięci   1.38 ms  (7.174720000000004)
AoS, wymieszane          5.33 ms  (4.349440000000008)
SoA (Float64List)        1.12 ms  (7.174720000000004)
```

(Wynik „wymieszane” jest inny, bo po przetasowaniu `aos[0]` to inna cząstka, która przeszła więcej kroków symulacji.)

Wnioski są bardziej subtelne niż „SoA zawsze wygrywa”:

1. **W AOT, gdy obiekty leżą w pamięci kolejno** (utworzone jeden po drugim, jak tu), AoS jest prawie tak szybkie jak SoA (1,38 vs 1,12 ms). Pola `double` są przechowywane w obiekcie bez pakowania, a procesor dobrze przewiduje sekwencyjny dostęp.
2. **Po wymieszaniu kolejności** (co w długo działającym programie dzieje się samo: usuwanie, dodawanie, sortowanie, przenoszenie obiektów przez GC) AoS zwalnia 4×: każdy obiekt to inny, nieprzewidywalny adres w pamięci.
3. **SoA nie zależy od historii programu** — tablice są zawsze ciągłe. Pętla dotyka tylko potrzebnych pól (`x`, `y`, `vx`, `vy`), a zimne pola (`masa`, `kolor`) nie zajmują miejsca w pamięci podręcznej.
4. SoA ma swoją cenę: usuwanie elementów (zamiana z ostatnim + zmniejszenie licznika), osobna logika „widoku” jednej cząstki. Opłaca się dla dużych, jednorodnych zbiorów przetwarzanych hurtowo — cząstki, wierzchołki, piksele, punkty chmury.

> **W aplikacji graficznej:** SoA to też format, który lubią GPU i SIMD ([3.4](04-simd.md)): cztery kolejne `x` z `Float32List` to jeden rejestr `Float32x4`. Bufor przeplatany `xyzxyz` (*interleaved*) to kompromis — jeden ciągły bufor, wygodny do wysłania jako bufor wierzchołków.

## Ściągawka

| Zamiast | Użyj | Zysk (zmierzony w tym module, AOT) | Na co uważać |
|---------|------|-------------------------------------|--------------|
| `List<double>` | `Float64List` / `Float32List` | 4–5× szybciej, ~4× mniej pamięci | stała długość; `Float32List` traci precyzję |
| funkcja zwracająca rekord, niewbudowana | wbudowana funkcja albo bufor wyjściowy | do 7× | rekord wbudowany jest darmowy |
| `forEach`, `fold`, `where().map()` | zwykła pętla `for` | 4–15× (zależnie od trybu) | `for-in` na `List` jest tak szybkie jak indeks |
| `s += '...'` w pętli | `StringBuffer` albo `join` | ×200 przy 30 000 linii — złożoność kwadratowa | — |
| `utf8.decode` + `split` + `int.parse` | jeden przebieg po `Uint8List` | ~10× | ręczna obsługa formatu i błędów |
| `<int>[]` + `add` | `List.filled(n, 0)` / `Int32List(n)` | 3× / 12× | znana długość z góry |
| `Map<int, int>` dla kluczy 0..N | `Int32List(N)` | ~18× | tylko dla gęstych kluczy |
| `List<Czastka>` (obiekty) | osobna `Float64List` na pole (SoA) | 1,3× gdy obiekty leżą kolejno, ~5× gdy są rozrzucone | trudniejsze dodawanie/usuwanie elementów |

---

## Podsumowanie

1. W gorącej pętli każdy obiekt na stercie kosztuje; najszybszy kod operuje na płaskich typowanych listach i liczbach w rejestrach.
2. `Float64List` zamiast `List<double>`: ~5× szybciej, ~4× mniej pamięci. Wypełniaj ją pętlą, nie przez `fromList` z literału listy.
3. Rekord zwrócony z wbudowanej funkcji jest darmowy; z niewbudowanej — alokuje spakowane `double` (w pomiarze 7× wolniej w AOT).
4. `for-in` na `List` = pętla z indeksem. `for-in` na `Iterable`, który bywa leniwym łańcuchem, oraz `fold` i `where().map()` — kilkukrotnie wolniej.
5. `s += ...` w pętli jest kwadratowe; `StringBuffer`, interpolacja w `write` i `join` są liniowe i podobnie szybkie.
6. Parsowanie formatów ASCII na `Uint8List` jest ~10× szybsze niż `utf8.decode` + `split` + `int.parse`, ale wymaga ręcznej walidacji.
7. Znana długość → `List.filled`/typowana lista; gęste klucze → tablica zamiast `Map`.
8. SoA wygrywa zdecydowanie, gdy obiekty AoS są rozrzucone w pamięci (w pomiarze ~5×); gdy leżą kolejno, różnica w AOT jest niewielka. SoA daje przewidywalną wydajność niezależną od historii programu.

---

## Ćwiczenia

### Ćwiczenie 1: Cztery sposoby na 4 mln liczb (Przewidź wynik)

Program buduje 4 000 000 liczb na cztery sposoby (każdy w osobnym procesie) i wypisuje przyrost **szczytowego** zużycia pamięci (`ProcessInfo.maxRss`). Uszereguj sposoby od najmniejszego do największego szczytu i oszacuj wartości.

```dart
import 'dart:io';
import 'dart:typed_data';

const n = 4000000;

Object zbuduj(String sposob) => switch (sposob) {
  'lista' => List<double>.generate(n, (i) => i * 0.5),
  'fromList' => Float64List.fromList([for (var i = 0; i < n; i++) i * 0.5]),
  'setAll' => Float64List(n)..setAll(0, Iterable.generate(n, (i) => i * 0.5)),
  _ => wypelnij(Float64List(n)),
};

Float64List wypelnij(Float64List t) {
  for (var i = 0; i < t.length; i++) {
    t[i] = i * 0.5;
  }
  return t;
}

void main(List<String> args) {
  final przed = ProcessInfo.currentRss;
  final dane = zbuduj(args.single);
  final szczyt = ProcessInfo.maxRss;
  print(
    '${args.single}: +${(szczyt - przed) >> 20} MB w szczycie, '
    '${(dane as List).length} liczb',
  );
}
```

<details><summary>Odpowiedź</summary>

```console
$ for s in lista fromList setAll petla; do dart run zuzycie.dart $s; done
lista: +125 MB w szczycie, 4000000 liczb
fromList: +156 MB w szczycie, 4000000 liczb
setAll: +147 MB w szczycie, 4000000 liczb
petla: +30 MB w szczycie, 4000000 liczb
```

(W AOT: 124, 167, 156 i 30 MB.) Tylko pętla wypełniająca gotową `Float64List` ma szczyt równy rozmiarowi danych (4 mln × 8 B ≈ 30 MB). `fromList` z literału listy najpierw buduje `List<double>` (wskaźniki + obiekty `_Double`), dopiero potem kopiuje — szczyt jest **większy** niż dla samej `List<double>`. Zaskakujące jest `setAll`: implementacja `setRange` dla typowanych list w SDK 3.14.2 zamienia przekazany `Iterable` na tymczasową listę (`from.skip(skipCount).toList(growable: false)` w `typed_data_patch.dart`), więc także alokuje 4 mln obiektów. Szczyt pamięci ma znaczenie, gdy backend działa obok aplikacji graficznej na urządzeniu z ograniczoną pamięcią.

</details>

### Ćwiczenie 2: Suma, która zwolniła „sama” (Znajdź błąd)

Funkcja `suma` liczy sumę jasności co klatkę. Po dodaniu w innym miejscu programu jednej linii z `where` gorąca ścieżka zwolniła 6×, choć nikt jej nie zmieniał. Dlaczego i jak to naprawić?

```dart
double suma(Iterable<double> wartosci) {
  var s = 0.0;
  for (final x in wartosci) {
    s += x;
  }
  return s;
}

double sumaListy(List<double> wartosci) {
  var s = 0.0;
  for (var i = 0; i < wartosci.length; i++) {
    s += wartosci[i];
  }
  return s;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  final jasnosci = List<double>.generate(1000000, (i) => i % 10 / 10);
  // Gdzieś indziej w programie, raz na jakiś czas:
  print('jasne: ${suma(jasnosci.where((j) => j > 0.5))}');
  // Gorąca ścieżka, w każdej klatce:
  pomiar('suma(Iterable)', () => suma(jasnosci));
  pomiar('sumaListy(List)', () => sumaListy(jasnosci));
}
// Przykładowe wyjście (zależy od maszyny):
// jasne: 300000.0
// suma(Iterable)           3.48 ms  (450000.0)
// sumaListy(List)          0.60 ms  (450000.0)
```

<details><summary>Odpowiedź</summary>

`suma` przyjmuje `Iterable<double>` i jest wywoływana z dwoma rodzajami obiektów: listą i leniwym `WhereIterable`. Pętla `for-in` na `Iterable` to wywołania `iterator`, `moveNext()` i `current`; kompilator rozwija je do pętli z indeksem tylko wtedy, gdy wie (AOT: z analizy całego programu) albo zaobserwował (JIT: spekulacja), że to lista. Jedno wywołanie z `where` wystarczy: w AOT TFA widzi dwa typy, w JIT funkcja jest optymalizowana z wiedzą o obu. Wynik w AOT:

```console
$ dart compile exe suma.dart -o suma && ./suma
jasne: 300000.0
suma(Iterable)           3.76 ms  (450000.0)
sumaListy(List)          0.59 ms  (450000.0)
```

Naprawa: gorąca ścieżka przyjmuje konkretny typ (`List<double>`, a jeszcze lepiej `Float64List`), a rzadkie, „wygodne” wywołania z leniwymi łańcuchami mają osobną funkcję albo materializują dane (`.toList()`) przed przekazaniem. Ogólniej: im węższy typ parametru gorącej funkcji, tym mniej może ją „zatruć” kod z drugiego końca programu.

</details>

### Ćwiczenie 3: Siatka wierzchołków (Przepisz idiomatycznie)

Siatka jest trzymana jako `List<Wierzcholek>` i skalowana co klatkę. Przepisz ją na jeden bufor przeplatany `Float32List` (`xyzxyz...`, format bufora wierzchołków GPU), opakowany w typ rozszerzający (*extension type*, [9.2, część 1](../../01-jezyk/09-libraries/02-extensions.md)) — bez kosztu dodatkowego obiektu. Zmierz w JIT i AOT.

```dart
class Wierzcholek {
  double x, y, z;
  Wierzcholek(this.x, this.y, this.z);
}

void skalujObiekty(List<Wierzcholek> w, double s) {
  for (final v in w) {
    v.x *= s;
    v.y *= s;
    v.z *= s;
  }
}

void main() {
  final siatka = [Wierzcholek(1, 2, 3), Wierzcholek(4, 5, 6)];
  skalujObiekty(siatka, 2);
  print([for (final v in siatka) (v.x, v.y, v.z)]);
}
// Oczekiwane wyjście:
// [(2.0, 4.0, 6.0), (8.0, 10.0, 12.0)]
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

// Przed: siatka jako lista obiektów.
class Wierzcholek {
  double x, y, z;
  Wierzcholek(this.x, this.y, this.z);
}

void skalujObiekty(List<Wierzcholek> w, double s) {
  for (final v in w) {
    v.x *= s;
    v.y *= s;
    v.z *= s;
  }
}

// Po: bufor przeplatany xyzxyz... — dokładnie taki format przyjmuje GPU.
extension type Siatka(Float32List xyz) {
  Siatka.zLiczba(int n) : this(Float32List(3 * n));
  int get liczba => xyz.length ~/ 3;
  void skaluj(double s) {
    for (var i = 0; i < xyz.length; i++) {
      xyz[i] *= s;
    }
  }
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 500000;
  final obiekty = [for (var i = 0; i < n; i++) Wierzcholek(i % 10, 1, 2)]
    ..shuffle();
  final siatka = Siatka.zLiczba(n);
  for (var i = 0; i < n; i++) {
    siatka.xyz[3 * i] = obiekty[i].x;
    siatka.xyz[3 * i + 1] = obiekty[i].y;
    siatka.xyz[3 * i + 2] = obiekty[i].z;
  }
  pomiar('List<Wierzcholek>', () {
    skalujObiekty(obiekty, 1.0001);
    return obiekty.length;
  });
  pomiar('Float32List xyz', () {
    siatka.skaluj(1.0001);
    return siatka.liczba;
  });
}
// Przykładowe wyjście (zależy od maszyny):
// List<Wierzcholek>        0.56 ms  (500000)
// Float32List xyz          0.59 ms  (500000)
```

```console
$ dart compile exe siatka.dart -o siatka && ./siatka
List<Wierzcholek>        1.05 ms  (500000)
Float32List xyz          0.58 ms  (500000)
```

W JIT nie ma różnicy, w AOT jest 1,8×. Główne zyski są gdzie indziej: 500 000 obiektów `Wierzcholek` to ok. 25 MB przyrostu RSS, a bufor — 6 MB (500 000 × 3 × 4 B); bufor można przekazać rendererowi albo do isolate'u bez żadnej konwersji; GC nie musi śledzić pół miliona obiektów. `extension type` nie tworzy obiektu opakowania — w czasie wykonania `Siatka` to `Float32List`. `Float32List` przechowuje liczby pojedynczej precyzji — przy kumulowaniu wielu skalowań błąd zaokrągleń rośnie szybciej niż w `double`.

</details>

### Ćwiczenie 4: Parser PGM na bajtach (Zadanie)

Napisz parser tekstowego formatu PGM (`P2`, obraz w odcieniach szarości: nagłówek `P2 szerokość wysokość maks`, potem piksele oddzielone białymi znakami) działający bezpośrednio na `Uint8List`, z walidacją (`FormatException` z pozycją błędu). Porównaj z wersją opartą na `utf8.decode` + `split(RegExp(r'\s+'))` + `int.parse` dla obrazu 1000×800.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:typed_data';

/// Obraz w odcieniach szarości.
final class Obraz {
  final int szerokosc, wysokosc;
  final Uint8List piksele;
  Obraz(this.szerokosc, this.wysokosc, this.piksele);
}

/// Parsuje tekstowy PGM (P2): "P2 szer wys maks" i piksele oddzielone białymi znakami.
/// Komentarz zaczyna się od `#` i sięga do końca linii.
Obraz parsujPgm(Uint8List b, {int maksPikseli = 64 << 20}) {
  var i = 0;
  bool bialy(int c) => c == 0x20 || c == 0x0a || c == 0x0d || c == 0x09;

  void pominOdstep() {
    for (; i < b.length; i++) {
      if (b[i] == 0x23) {
        while (i < b.length && b[i] != 0x0a) {
          i++;
        }
        if (i == b.length) return;
      } else if (!bialy(b[i])) {
        return;
      }
    }
  }

  int liczba(int limit) {
    pominOdstep();
    if (i == b.length) throw FormatException('plik ucięty', b, i);
    final start = i;
    var w = 0;
    while (i < b.length && !bialy(b[i])) {
      final cyfra = b[i] - 0x30;
      if (cyfra < 0 || cyfra > 9) {
        throw FormatException('oczekiwano cyfry', b, i);
      }
      w = w * 10 + cyfra;
      if (w > limit) throw FormatException('liczba większa niż $limit', b, start);
      i++;
    }
    return w;
  }

  if (b.length < 3 || b[0] != 0x50 || b[1] != 0x32 || !bialy(b[2])) {
    throw const FormatException('to nie jest P2');
  }
  i = 2;
  final szer = liczba(maksPikseli), wys = liczba(maksPikseli);
  if (szer == 0 || wys == 0 || szer * wys > maksPikseli) {
    throw FormatException('niedozwolony rozmiar $szer×$wys', b, i);
  }
  final maks = liczba(255);
  if (maks == 0) throw FormatException('maks musi być dodatnie', b, i);
  final piksele = Uint8List(szer * wys);
  for (var p = 0; p < piksele.length; p++) {
    piksele[p] = liczba(maks);
  }
  pominOdstep();
  if (i < b.length) throw FormatException('dane po ostatnim pikselu', b, i);
  return Obraz(szer, wys, piksele);
}

/// Wersja napisowa, bez walidacji — dla porównania.
Obraz parsujPgmNapisy(Uint8List b) {
  final tokeny = utf8.decode(b).split(RegExp(r'\s+'))
    ..removeWhere((t) => t.isEmpty);
  if (tokeny.first != 'P2') throw const FormatException('to nie jest P2');
  final szer = int.parse(tokeny[1]), wys = int.parse(tokeny[2]);
  final piksele = Uint8List(szer * wys);
  for (var p = 0; p < piksele.length; p++) {
    piksele[p] = int.parse(tokeny[4 + p]);
  }
  return Obraz(szer, wys, piksele);
}

double srednia(Obraz o) {
  var s = 0;
  for (final p in o.piksele) {
    s += p;
  }
  return s / o.piksele.length;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const szer = 1000, wys = 800;
  final tekst = StringBuffer('P2\n$szer $wys\n255\n');
  for (var y = 0; y < wys; y++) {
    for (var x = 0; x < szer; x++) {
      tekst.write('${(x + y) % 256} ');
    }
    tekst.write('\n');
  }
  final bajty = utf8.encode(tekst.toString());
  print('plik: ${bajty.length} B');
  print('średnia: ${srednia(parsujPgm(bajty)).toStringAsFixed(3)}');
  pomiar('bajty', () => parsujPgm(bajty).piksele.length, powtorzen: 7);
  pomiar(
    'napisy + RegExp',
    () => parsujPgmNapisy(bajty).piksele.length,
    powtorzen: 7,
  );
  for (final zly in [
    'P2 2 1 255 7 x',
    'P2 2 1 255 7',
    'P2 2 1 255 7 300',
    'P2 2 1 255 7 8 9',
    'P2 99999 99999 255 7',
  ]) {
    try {
      parsujPgm(utf8.encode(zly));
    } on FormatException catch (e) {
      print('błąd: ${e.message} (pozycja ${e.offset})');
    }
  }
}
// Przykładowe wyjście (zależy od maszyny):
// plik: 2857441 B
// średnia: 127.524
// bajty                    7.02 ms  (800000)
// napisy + RegExp          175.85 ms  (800000)
// błąd: oczekiwano cyfry (pozycja 13)
// błąd: plik ucięty (pozycja 12)
// błąd: liczba większa niż 255 (pozycja 13)
// błąd: dane po ostatnim pikselu (pozycja 15)
// błąd: niedozwolony rozmiar 99999×99999 (pozycja 14)
```

```console
$ dart compile exe pgm.dart -o pgm && ./pgm
plik: 2857441 B
średnia: 127.524
bajty                    5.53 ms  (800000)
napisy + RegExp          176.78 ms  (800000)
błąd: oczekiwano cyfry (pozycja 13)
błąd: plik ucięty (pozycja 12)
błąd: liczba większa niż 255 (pozycja 13)
błąd: dane po ostatnim pikselu (pozycja 15)
błąd: niedozwolony rozmiar 99999×99999 (pozycja 14)
```

25–30× szybciej. Wersja napisowa traci czas głównie na `split` z wyrażeniem regularnym (800 000 obiektów `String`) i `removeWhere`. Parser bajtowy ma lokalne domknięcia `bialy`, `pominOdstep` i `liczba` — kompilator je wbudowuje, bo są wywoływane w tej samej funkcji; jeśli profiler pokaże je jako osobne ramki, wyciągnij je do funkcji najwyższego poziomu albo dodaj `vm:prefer-inline` ([3.2](02-pragmy-i-kod-maszynowy.md)). `FormatException(message, source, offset)` pozwala wskazać miejsce błędu w pliku.

Plik może pochodzić od użytkownika, więc parser sprawdza więcej niż same cyfry:

- koniec bufora przed każdą liczbą, żeby ucięty plik dał `FormatException`, a nie `RangeError`,
- zakres piksela, bo `Uint8List` zapisałby tylko najmłodszy bajt: `300` stałoby się `44`,
- rozmiar z nagłówka **przed** alokacją, bo inaczej kilkunastobajtowy plik mógłby zażądać gigabajtów pamięci,
- dane po ostatnim pikselu, które oznaczają, że nagłówek nie pasuje do treści.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Pragmy i inspekcja kodu maszynowego](02-pragmy-i-kod-maszynowy.md) · **Następny moduł:** [SIMD: Float32x4 i spółka](04-simd.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
