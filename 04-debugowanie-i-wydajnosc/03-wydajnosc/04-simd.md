---
id: "3.4"
title: "SIMD: Float32x4 i spółka"
difficulty: "advanced"
section: "03-wydajnosc"
prerequisites:
  - "Jak VM wykonuje kod"
  - "Struktury danych pod wydajność"
---

# 3.4 SIMD: Float32x4 i spółka

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Jak VM wykonuje kod](01-jak-vm-wykonuje-kod.md) (IL, pakowanie), [Struktury danych pod wydajność](03-struktury-danych.md) (typowane listy, SoA), widoki typowanych list z [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Posługiwać się typami `Float32x4`, `Float64x2`, `Int32x4` i listami `Float32x4List`/`Int32x4List`/`Float64x2List`: arytmetyka, `shuffle`/`shuffleMix`, porównania i maski, `select`, `min`/`max`/`clamp`.
  2. Przepisać typowe operacje graficzne (mieszanie kolorów RGBA, transformacja punktów macierzą 4×4) na SIMD i zmierzyć zysk w JIT i AOT.
  3. Sprawdzić w IL i kodzie maszynowym, że operacje SIMD są wykonywane na rejestrach wektorowych bez pakowania.
  4. Rozpoznawać sytuacje, w których SIMD **spowalnia** program.

---

Obraz Full HD to ponad dwa miliony pikseli, a każdy ma cztery składowe, na których wykonuje się te same działania. Pętla skalarna przerabia je po jednej, choć procesor ma rejestry mieszczące cztery liczby `float` naraz i instrukcje, które liczą na nich jednocześnie. Przy operacji powtarzanej co klatkę ta różnica decyduje, czy efekt zmieści się w budżecie czasu.

SIMD (*single instruction, multiple data*) to jedna instrukcja procesora działająca na kilku liczbach naraz. `dart:typed_data` udostępnia 128-bitowe typy wektorowe; na arm64 kompilator VM tłumaczy ich operacje bezpośrednio na instrukcje NEON (na x64 — SSE). Każda z tych liczb zajmuje w wektorze osobną pozycję, nazywaną **lane** (tor); `Float32x4` ma cztery: `x`, `y`, `z` i `w`. Kompilator **sam nie wektoryzuje pętli**: jeśli chcesz SIMD, piszesz go jawnie.

Jawne pisanie na wektorach ma swoją cenę: kod jest dłuższy, dane muszą leżeć w odpowiednim układzie, a źle użyte typy wektorowe potrafią spowolnić program, i to nawet stukrotnie. Dlatego moduł po omówieniu typów i dwóch udanych przypadków, czyli mieszania kolorów i transformacji punktów, pokazuje równie dokładnie przypadek nieudany i sposób sprawdzenia, czy kompilator rzeczywiście użył rejestrów wektorowych.

Wyniki pomiarów z tego modułu (AOT, Apple A18 Pro, Dart 3.14.2):

| Operacja | Skalarnie | `Float32x4` | Przyspieszenie |
|----------|-----------|-------------|----------------|
| mieszanie RGBA, Full HD | 4,46 ms | 1,54 ms | 2,9× |
| transformacja 1 mln punktów macierzą 4×4 | 3,74 ms | 0,75 ms | 5× |
| kontrast/jasność z obcięciem, Full HD (ćw. 3) | 5,32 ms | 1,13 ms | 4,7× |
| AABB 1 mln punktów (ćw. 4) | 1,96 ms | 0,52 ms | 3,8× |
| iloczyny skalarne 3D „na siłę” | 1,36 ms | 1,99 ms | **0,7×** (wolniej) |

---

## 1. Typy i operacje

Poniższy program przechodzi przez to, czego będą wymagały dalsze przykłady: arytmetykę na wektorach, przestawianie ich składowych, porównania z wyborem bez skoku oraz dwa pozostałe typy, `Int32x4` i `Float64x2`.

```dart
import 'dart:typed_data';

// toString() typów SIMD w VM zwraca tylko 'V128' — formatujemy sami.
String f4(Float32x4 v) => '(${v.x}, ${v.y}, ${v.z}, ${v.w})';
String i4(Int32x4 v) => '(${v.x}, ${v.y}, ${v.z}, ${v.w})';

void main() {
  final a = Float32x4(1, 2, 3, 4);
  final b = Float32x4.splat(10); // (10, 10, 10, 10)
  print(a); // niespodzianka
  print(f4(a + b)); // dodawanie po kolumnach (lane'ach)
  print(f4(a * b));
  print(f4(a.shuffle(Float32x4.wzyx))); // odwrócenie kolejności
  print(f4(a.shuffleMix(b, Float32x4.xyxy))); // x,y z a + x,y z b
  print(f4(a.withW(0))); // kopia z podmienionym w

  // Porównanie daje maskę Int32x4: -1 (wszystkie bity 1) albo 0.
  final maska = a.greaterThan(Float32x4.splat(2.5));
  print(i4(maska));
  print(f4(maska.select(a, Float32x4.zero()))); // „if” bez skoku, na 4 lane'ach
  print(maska.signMask); // bity znaku kolejnych lane'ów: 0b1100 = 12

  // Int32x4: operacje bitowe; Float64x2: dwie liczby double.
  final i = Int32x4(0xff, 0xf0, 0x0f, 0x00);
  print(i4(i & Int32x4(0x0f, 0x0f, 0x0f, 0x0f)));
  final d = Float64x2(2.25, 6.25).sqrt();
  print('(${d.x}, ${d.y})');

  // Widok Float32x4List na zwykłej Float32List — bez kopiowania.
  final f = Float32List.fromList([1, 2, 3, 4, 5, 6, 7, 8]);
  final v = Float32x4List.view(f.buffer);
  v[1] = v[1] * Float32x4.splat(2);
  print(f);
  print('${v.length} wektory, ${v.lengthInBytes} B');
}
// Oczekiwane wyjście:
// V128
// (11.0, 12.0, 13.0, 14.0)
// (10.0, 20.0, 30.0, 40.0)
// (4.0, 3.0, 2.0, 1.0)
// (1.0, 2.0, 10.0, 10.0)
// (1.0, 2.0, 3.0, 0.0)
// (0, 0, -1, -1)
// (0.0, 0.0, 3.0, 4.0)
// 12
// (15, 0, 15, 0)
// (1.5, 2.5)
// [1.0, 2.0, 3.0, 4.0, 10.0, 12.0, 14.0, 16.0]
// 2 wektory, 32 B
```

> **Pułapka:** w Dart VM 3.14.2 `toString()` typów `Float32x4`, `Int32x4` i `Float64x2` zwraca `V128` (tak jest zapisane w `typed_data_patch.dart` w SDK) — zarówno w JIT, jak i w AOT. `print(wektor)` nie pokaże więc wartości; pisz własną funkcję formatującą albo czytaj `.x`, `.y`, `.z`, `.w`.

Podstawowe operacje:

- **arytmetyka** `+ - * /` oraz `sqrt()`, `reciprocal()`, `reciprocalSqrt()`, `abs()`, `scale(s)` — niezależnie w każdym lane'ie;
- **`shuffle(maska)`** przestawia lane'y jednego wektora; stałe `Float32x4.xxxx` … `Float32x4.wwww` (256 kombinacji) — `xxxx` „rozgłasza” jedną składową na cały wektor;
- **`shuffleMix(inny, maska)`** — dwa pierwsze lane'y z `this`, dwa ostatnie z `inny`;
- **porównania** (`greaterThan`, `lessThanOrEqual`, `equal`…) zwracają `Int32x4` z wartościami −1 (prawda — wszystkie bity ustawione) albo 0; **`select(a, b)`** na takiej masce wybiera lane z `a` albo `b` — to „if” bez skoku warunkowego;
- **`signMask`** zbiera najstarsze bity lane'ów w liczbę 0–15 — szybki test „czy którykolwiek/wszystkie”;
- `withX`, `withY`… tworzą kopię z podmienionym lane'em; wektory są **niezmienne**, jak liczby.

Typy SIMD są tylko 128-bitowe. Na arm64 to naturalny rozmiar rejestrów NEON; na x64 z AVX2/AVX-512 część możliwości procesora pozostaje niewykorzystana.

---

## 2. Mieszanie kolorów RGBA

Klasyczna operacja kompozycji „źródło na cel” (*source-over*) dla kolorów z premnożoną alfą: `wynik = src + dst × (1 − src.a)`. Jeden piksel RGBA w `float` to jeden `Float32x4`:

```dart
import 'dart:typed_data';

// Mieszanie „źródło na cel” (src-over) dla kolorów z premnożoną alfą:
// wynik = src + dst * (1 - src.a). Piksel = 4 liczby float: r, g, b, a.

void blendSkalarny(Float32List src, Float32List dst) {
  for (var i = 0; i < dst.length; i += 4) {
    final k = 1.0 - src[i + 3];
    dst[i] = src[i] + dst[i] * k;
    dst[i + 1] = src[i + 1] + dst[i + 1] * k;
    dst[i + 2] = src[i + 2] + dst[i + 2] * k;
    dst[i + 3] = src[i + 3] + dst[i + 3] * k;
  }
}

void blendSimd(Float32x4List src, Float32x4List dst) {
  final jeden = Float32x4.splat(1.0);
  for (var i = 0; i < dst.length; i++) {
    final s = src[i];
    final k = jeden - s.shuffle(Float32x4.wwww); // (1-a) we wszystkich lane'ach
    dst[i] = s + dst[i] * k;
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
  const piksele = 1920 * 1080;
  final src = Float32List(piksele * 4);
  final dst = Float32List(piksele * 4);
  for (var p = 0; p < piksele; p++) {
    final a = (p % 256) / 255;
    src
      ..[4 * p] = 0.8 * a
      ..[4 * p + 1] = 0.2 * a
      ..[4 * p + 2] = 0.1 * a
      ..[4 * p + 3] = a;
    dst
      ..[4 * p] = 0.1
      ..[4 * p + 1] = 0.5
      ..[4 * p + 2] = 0.9
      ..[4 * p + 3] = 1.0;
  }
  final dst2 = Float32List.fromList(dst);
  // Widoki SIMD na tych samych bajtach — bez kopiowania.
  final src4 = Float32x4List.view(src.buffer);
  final dst4 = Float32x4List.view(dst2.buffer);

  pomiar('skalarnie', () {
    blendSkalarny(src, dst);
    return dst[4 * 1000];
  });
  pomiar('Float32x4', () {
    blendSimd(src4, dst4);
    return dst2[4 * 1000];
  });
}
// Przykładowe wyjście (zależy od maszyny):
// skalarnie                4.01 ms  (0.800000011920929)
// Float32x4                2.42 ms  (0.800000011920929)
```

```console
$ dart compile exe blend.dart -o blend && ./blend
skalarnie                4.46 ms  (0.800000011920929)
Float32x4                1.54 ms  (0.800000011920929)
```

AOT: 2,9× szybciej, JIT: 1,65×. Teoretyczne maksimum to 4× (cztery liczby na instrukcję) — nie osiągamy go, bo część czasu to odczyt i zapis pamięci (2 × 33 MB na przebieg), który SIMD nie przyspiesza.

### Czy nic nie jest pakowane?

IL wnętrza pętli w AOT (bez linii `ParallelMove`):

```console
$ ./aotil.sh blend.dart --print-flow-graph-optimized --print-flow-graph-filter=blendSimd
...
 28: B3[target]:20 loop(0)
 30:     t0 <- GenericCheckBound:26(v107 T{_Smi}, v6 T{<:int}) [0, v106-1] int64
 32:     v125 <- LoadField(v2 T{_Float32x4ArrayView} . PointerBase.data, MayLoadInnerPointer) untagged
 34:     v37 <- LoadIndexed([_Float32x4ArrayView] v125 T{_Float32x4ArrayView}, v6 T{<:int}) float32x4
 36:     v19 <- SimdOp:28(Float32x4Shuffle, mask = 255, v37 T{_Float32x4}) float32x4
 38:     v22 <- SimdOp:30(Float32x4Sub, v76 T{_Float32x4}, v19 T{_Float32x4}) float32x4
 40:     v126 <- LoadField(v3 T{_Float32x4ArrayView} . PointerBase.data, MayLoadInnerPointer) untagged
 42:     v46 <- LoadIndexed([_Float32x4ArrayView] v126 T{_Float32x4ArrayView}, v6 T{<:int}) float32x4
 44:     v25 <- SimdOp:34(Float32x4Mul, v46 T{_Float32x4}, v22 T{_Float32x4}) float32x4
 46:     v28 <- SimdOp:36(Float32x4Add, v37 T{_Float32x4}, v25 T{_Float32x4}) float32x4
 48:     v64 <- BinaryInt64Op(<< [tr], v6 T{<:int}, v66) [-9223372036854775808, 9223372036854775807] int64
 50:     v61 <- BinaryInt64Op(+ [tr], v110 T{_Smi}, v64 T{<:int}) [-9223372036854775808, 9223372036854775807] int64
 52:     v127 <- LoadField(v87 T{<:_TypedList} . PointerBase.data, MayLoadInnerPointer) untagged
 54:     StoreIndexed([_Float32x4List] v127 T{<:_TypedList}, v61 T{<:int}, v28 T{_Float32x4}, NoStoreBarrier)
 56:     v18 <- BinaryInt64Op(+ [tr], v6 T{<:int}, v114 T{_Smi}) [1, v106] int64
```

Wszystkie wartości wektorowe mają reprezentację `float32x4` (rejestr), operacje to `SimdOp`, nie ma `Box`. W zoptymalizowanym kodzie JIT (`dart --print-flow-graph-optimized ...`) też nie ma żadnego `Box` w pętli. Kod maszynowy pokazuje instrukcje NEON:

```console
$ ./aotil.sh blend.dart --disassemble-optimized --print-flow-graph-filter=_::_blendSimd
...
0x10d085a04    3dc00200               fldrq v0, [tmp]
0x10d085a08    4e1c0402               vdups v2, v0[3]
0x10d085a0c    4ea2d423               vsubs v3, v1, v2
0x10d085a10    f8407041               ldr r1, [r2, #7]
0x10d085a14    8b071030               add tmp, r1, r7 lsl #4
0x10d085a18    3dc00202               fldrq v2, [tmp]
0x10d085a1c    6e23dc44               vmuls v4, v2, v3
0x10d085a20    4e24d402               vadds v2, v0, v4
...
0x10d085a30    3ca96822               fstrq v2, [r1, r9 uxtx]
```

`fldrq`/`fstrq` — 128-bitowy odczyt i zapis, `vdups v2, v0[3]` — `shuffle(wwww)` jako jedna instrukcja, `vsubs`/`vmuls`/`vadds` — cztery operacje `float` naraz. Widać też koszt widoku: ponieważ `dst4` to `Float32x4List.view(...)`, zapis wymaga doczytania wskaźnika i przesunięcia widoku (`ldr r1, [r4, #7]`, `add r9, r8, r1`).

### Wszystko zależy od wbudowania operacji SIMD

Metody `Float32x4` w SDK są „rozpoznawane” przez kompilator i zamieniane na pojedyncze instrukcje. Flaga VM `--no-enable-simd-inline` wyłącza ten mechanizm — wtedy każda operacja to wywołanie funkcji natywnej i nowy obiekt na stercie:

```console
$ dart --no-enable-simd-inline blend.dart
skalarnie                5.00 ms  (0.800000011920929)
Float32x4                466.68 ms  (0.800000011920929)
```

Prawie 100× wolniej niż wersja skalarna. Podobny koszt pojawia się, gdy wektor „ucieka” z rejestru — np. trafia do `List<Object>`, pola typu `Object`, `dynamic` albo do kodu nieoptymalizowanego. W gorących pętlach SIMD trzymaj wektory w zmiennych lokalnych i typowanych listach `Float32x4List`.

> **W aplikacji graficznej:** kompozycja warstw, kontrast, jasność i macierze kolorów to operacje „na piksel”, które dobrze pasują do `Float32x4`. Inaczej jest z korekcją gamma: wymaga potęgowania, a `Float32x4` nie ma takiej operacji (są tylko pierwiastek i odwrotności), więc zwykle stosuje się tablicę wartości albo przybliżenie. Trzymaj obraz roboczy jako `Float32List` RGBA i twórz z niego widok `Float32x4List` bez kopiowania. Do 8-bitowego formatu konwertuj raz, na końcu.

---

## 3. Transformacja punktów macierzą 4×4

Mnożenie macierzy przez punkt to suma czterech kolumn przeskalowanych przez składowe punktu: `M·p = c0·x + c1·y + c2·z + c3·w`. Z `shuffle` do rozgłoszenia składowych to cztery mnożenia i trzy dodawania wektorowe:

```dart
import 'dart:typed_data';

// Macierz 4x4 w porządku kolumnowym (jak w OpenGL/Metal): m[kolumna * 4 + wiersz].
void transformujSkalarnie(Float32List m, Float32List p, Float32List wynik) {
  for (var i = 0; i < p.length; i += 4) {
    final x = p[i], y = p[i + 1], z = p[i + 2], w = p[i + 3];
    wynik[i] = m[0] * x + m[4] * y + m[8] * z + m[12] * w;
    wynik[i + 1] = m[1] * x + m[5] * y + m[9] * z + m[13] * w;
    wynik[i + 2] = m[2] * x + m[6] * y + m[10] * z + m[14] * w;
    wynik[i + 3] = m[3] * x + m[7] * y + m[11] * z + m[15] * w;
  }
}

void transformujSimd(Float32x4List m, Float32x4List p, Float32x4List wynik) {
  final c0 = m[0], c1 = m[1], c2 = m[2], c3 = m[3]; // kolumny w rejestrach
  for (var i = 0; i < p.length; i++) {
    final v = p[i];
    wynik[i] =
        c0 * v.shuffle(Float32x4.xxxx) +
        c1 * v.shuffle(Float32x4.yyyy) +
        c2 * v.shuffle(Float32x4.zzzz) +
        c3 * v.shuffle(Float32x4.wwww);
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
  // Obrót o 90° wokół osi Z + przesunięcie o (10, 20, 30).
  final m = Float32List.fromList([
    0, 1, 0, 0, // kolumna 0
    -1, 0, 0, 0, // kolumna 1
    0, 0, 1, 0, // kolumna 2
    10, 20, 30, 1, // kolumna 3
  ]);
  final punkty = Float32List(4 * n);
  for (var i = 0; i < n; i++) {
    punkty
      ..[4 * i] = (i % 100).toDouble()
      ..[4 * i + 1] = (i % 7).toDouble()
      ..[4 * i + 2] = 1
      ..[4 * i + 3] = 1;
  }
  final w1 = Float32List(4 * n), w2 = Float32List(4 * n);
  final m4 = Float32x4List.view(m.buffer);
  final p4 = Float32x4List.view(punkty.buffer);
  final w4 = Float32x4List.view(w2.buffer);

  transformujSkalarnie(m, punkty, w1);
  transformujSimd(m4, p4, w4);
  print('punkt 3: ${punkty.sublist(12, 16)} -> ${w1.sublist(12, 16)}');
  print(
    'wyniki identyczne: ${List.generate(4 * n, (i) => w1[i] == w2[i]).every((b) => b)}',
  );

  pomiar('skalarnie', () {
    transformujSkalarnie(m, punkty, w1);
    return w1[4 * 999];
  });
  pomiar('Float32x4', () {
    transformujSimd(m4, p4, w4);
    return w2[4 * 999];
  });
}
// Przykładowe wyjście (zależy od maszyny):
// punkt 3: [3.0, 3.0, 1.0, 1.0] -> [7.0, 23.0, 31.0, 1.0]
// wyniki identyczne: true
// skalarnie                3.22 ms  (5.0)
// Float32x4                1.04 ms  (5.0)
```

```console
$ dart compile exe macierz.dart -o macierz && ./macierz
punkt 3: [3.0, 3.0, 1.0, 1.0] -> [7.0, 23.0, 31.0, 1.0]
wyniki identyczne: true
skalarnie                3.74 ms  (5.0)
Float32x4                0.75 ms  (5.0)
```

AOT 5×, JIT 3×. Wersja SIMD przyspiesza tu bardziej niż przy mieszaniu kolorów, bo więcej liczy na każdy bajt przeczytany z pamięci, a kolumny macierzy siedzą w rejestrach przez całą pętlę.

Wyniki są identyczne, bo dane to małe liczby całkowite. W ogólności **nie będą**: wersja skalarna liczy w `double` (odczyt z `Float32List` daje `double`) i zaokrągla do `float` dopiero przy zapisie, a `Float32x4` liczy w `float` na każdym kroku. Różnice są rzędu 1e−7 (ćwiczenie 3) — w grafice są niewidoczne, ale porównanie `==` w teście może się przez nie nie udać.

---

## 4. Kiedy SIMD nie pomaga

Skoro dwa poprzednie przykłady dały kilkukrotny zysk, kusi przepisać na wektory każdą pętlę z arytmetyką. Poniższy program robi to dla iloczynu skalarnego i przegrywa z wersją zwykłą.

```dart
import 'dart:typed_data';

// Iloczyn skalarny par wektorów 3D zapisanych w Float32List (xyz xyz ...).
double sumaIloczynowSkalarnie(Float32List a, Float32List b) {
  var s = 0.0;
  for (var i = 0; i < a.length; i += 3) {
    s += a[i] * b[i] + a[i + 1] * b[i + 1] + a[i + 2] * b[i + 2];
  }
  return s;
}

// „Na siłę SIMD”: pakowanie skalarów do wektora i suma pozioma w każdej iteracji.
double sumaIloczynowSimdZle(Float32List a, Float32List b) {
  var s = 0.0;
  for (var i = 0; i < a.length; i += 3) {
    final va = Float32x4(a[i], a[i + 1], a[i + 2], 0);
    final vb = Float32x4(b[i], b[i + 1], b[i + 2], 0);
    final p = va * vb;
    s += p.x + p.y + p.z; // suma pozioma: z powrotem do skalarów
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
  final a = Float32List.fromList([
    for (var i = 0; i < 3 * n; i++) (i % 5) * 0.5,
  ]);
  final b = Float32List.fromList([
    for (var i = 0; i < 3 * n; i++) (i % 3) * 0.25,
  ]);
  pomiar('skalarnie', () => sumaIloczynowSkalarnie(a, b));
  pomiar('SIMD na siłę', () => sumaIloczynowSimdZle(a, b));
}
// Przykładowe wyjście (zależy od maszyny):
// skalarnie                1.19 ms  (750000.0)
// SIMD na siłę             1.98 ms  (750000.0)
```

```console
$ dart compile exe zle.dart -o zle && ./zle
skalarnie                1.36 ms  (750000.0)
SIMD na siłę             1.99 ms  (750000.0)
```

Wersja „SIMD” jest o 45–65% **wolniejsza**. Ma trzy błędy:

1. **Dane w złym układzie.** Wektory 3D zapisane jako `xyz xyz` nie pasują do 4-lane'owych rejestrów, więc każdy wektor trzeba złożyć z trzech skalarów (`Float32x4(a[i], a[i+1], a[i+2], 0)`) — to kilka instrukcji przenoszenia danych na jedno mnożenie.
2. **Suma pozioma w każdej iteracji** (`p.x + p.y + p.z`) — wyciąganie lane'ów z rejestru wektorowego z powrotem do skalarów.
3. **Zmarnowany lane** — co czwarte mnożenie liczy zero.

Poprawnie: układ SoA ([3.3](03-struktury-danych.md)) — osobne tablice `ax`, `ay`, `az` — i liczenie **czterech iloczynów naraz**: `ax4[i] * bx4[i] + ay4[i] * by4[i] + az4[i] * bz4[i]`, z jedną sumą poziomą na samym końcu. Ogólna reguła: SIMD opłaca się, gdy dane już leżą w pamięci po 4 i operacja jest taka sama dla każdego lane'u. Jeśli większość pracy to przekładanie liczb między lane'ami, zostań przy kodzie skalarnym.

Kiedy jeszcze nie zyskasz:

- **kod ograniczony pamięcią** — proste kopiowanie albo jedna operacja na element; procesor i tak czeka na RAM;
- **kod z rozgałęzieniami zależnymi od danych** w każdym lane'ie — trzeba liczyć obie gałęzie i składać wynik `select`em;
- **kod, w którym wektory uciekają z rejestrów** (sekcja 2) — `Object`, `dynamic`, kolekcje ogólne, funkcje niewbudowane;
- **web** — przy kompilacji do JavaScriptu typy SIMD są emulowane. Ten moduł nie zawiera pomiarów dla weba.

## Ściągawka

| Typ | Zawartość | Typowe zastosowanie | Na co uważać |
|-----|-----------|---------------------|--------------|
| `Float32x4` | 4 × `float` (32 bity) | kolor RGBA, punkt xyzw, kolumna macierzy | precyzja `float`, nie `double` |
| `Float64x2` | 2 × `double` | obliczenia wymagające precyzji | tylko 2 lane'y — mniejszy zysk |
| `Int32x4` | 4 × `int32` | maski porównań, operacje bitowe, piksele w liczbach całkowitych | brak mnożenia |
| `Float32x4List` itd. | ciągła tablica wektorów | dane wejściowe/wyjściowe pętli SIMD | widok na `Float32List` wymaga przesunięcia podzielnego przez 16 B |
| `shuffle(Float32x4.wzyx)` | przestawienie lane'ów | rozgłoszenie (`xxxx`), odwrócenie | 256 stałych w klasie `Float32x4` |
| `greaterThan`, `lessThan`… | maska `Int32x4` (−1 / 0) | `select`, warunki bez rozgałęzień | `toString()` nie pokazuje wartości |
| `min`, `max`, `clamp` | po lane'ach | obcinanie kolorów, AABB | — |

---

## Podsumowanie

1. `Float32x4`, `Float64x2`, `Int32x4` i odpowiadające im listy to 128-bitowe wektory; operacje VM tłumaczy na pojedyncze instrukcje NEON (arm64) lub SSE (x64). Kompilator nie wektoryzuje pętli sam.
2. Podstawowe narzędzia: `shuffle`/`shuffleMix` do przestawiania lane'ów, porównania dające maski `Int32x4`, `select` zamiast `if`, `min`/`max`/`clamp`.
3. `toString()` wektorów SIMD w VM zwraca `V128` — formatuj ręcznie.
4. Zmierzone zyski w AOT: 2,9× (mieszanie RGBA), 5× (macierz 4×4), 4,7× (kontrast z obcięciem), 3,8× (AABB). W JIT zysk jest mniejszy (1,6–3×).
5. W zoptymalizowanym kodzie wektory żyją w rejestrach (`SimdOp`, brak `Box`); gdy uciekną z rejestrów, koszt gwałtownie rośnie — z `--no-enable-simd-inline` spowolnienie wyniosło ~100×.
6. SIMD spowalnia, gdy dane nie leżą po 4 i trzeba je składać ze skalarów oraz sumować poziomo w każdej iteracji. Najpierw układ danych (SoA, RGBA w `Float32List`), potem SIMD.
7. `Float32x4` liczy w precyzji `float`; wynik może różnić się od wersji skalarnej (liczącej w `double`) na ostatnich bitach.

---

## Ćwiczenia

### Ćwiczenie 1: Lane'y (Przewidź wynik)

Co wypisze program?

```dart
import 'dart:typed_data';

void main() {
  final a = Float32x4(-1, 0.5, 2, 0.1);
  final b = a.clamp(Float32x4.zero(), Float32x4.splat(1));
  print('${b.x} ${b.y} ${b.z} ${b.w}');
  final m = a.lessThan(Float32x4.zero()) | a.greaterThan(Float32x4.splat(1));
  print(m.signMask);
  final c = a.shuffle(Float32x4.zzxx);
  print('${c.x} ${c.y} ${c.z} ${c.w}');
  print(Float32x4(0.1, 0, 0, 0).x == 0.1);
}
```

<details><summary>Odpowiedź</summary>

```console
$ dart run lane.dart
0.0 0.5 1.0 0.10000000149011612
5
2.0 2.0 -1.0 -1.0
false
```

- `clamp(0, 1)` obcina −1 do 0 i 2 do 1. Lane `w` to `0.1` zapisane jako `float` i odczytane jako `double`: `0.10000000149011612`.
- Maska „poza zakresem [0, 1]” jest prawdziwa dla lane'ów `x` (−1) i `z` (2): bity 0 i 2 → `0b0101` = 5.
- `zzxx` → `(z, z, x, x)` = `(2, 2, -1, -1)`.
- `0.1` jako `float` to nie to samo co `0.1` jako `double`, więc porównanie daje `false`. Porównując wyniki SIMD z oczekiwanymi wartościami `double`, używaj tolerancji albo konwertuj oczekiwane wartości przez `Float32List`.

</details>

### Ćwiczenie 2: Rozjaśniony za dużo (Znajdź błąd)

Funkcja ma rozjaśnić tylko piksele 1 i 2 z czterech, a rozjaśnia wszystkie. Znajdź błąd i popraw.

```dart
import 'dart:typed_data';

// Rozjaśnia tylko wskazany fragment obrazu RGBA (float, 4 liczby na piksel).
void rozjasnijFragment(Float32List obraz, int odPiksela, int ilePikseli) {
  final fragment = Float32List.sublistView(
    obraz,
    4 * odPiksela,
    4 * (odPiksela + ilePikseli),
  );
  final wektory = Float32x4List.view(fragment.buffer);
  final mnoznik = Float32x4(1.5, 1.5, 1.5, 1.0);
  for (var i = 0; i < wektory.length; i++) {
    wektory[i] = wektory[i] * mnoznik;
  }
}

void main() {
  final obraz = Float32List(4 * 4)..fillRange(0, 16, 0.5); // 4 piksele
  rozjasnijFragment(obraz, 1, 2); // tylko piksele 1 i 2
  print(obraz);
}
// Oczekiwane wyjście:
// [0.75, 0.75, 0.75, 0.5, 0.75, 0.75, 0.75, 0.5, 0.75, 0.75, 0.75, 0.5, 0.75, 0.75, 0.75, 0.5]
```

<details><summary>Odpowiedź</summary>

`fragment.buffer` to **cały** bufor obrazu, nie fragment — `Float32x4List.view(fragment.buffer)` obejmuje więc wszystkie piksele (ta sama pułapka co w [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md), sekcja „`.buffer` to cały bufor”). Poprawnie: `Float32x4List.sublistView(obraz, start, end)`, gdzie `start` i `end` liczone są w elementach listy źródłowej (tu: `float`):

```dart
import 'dart:typed_data';

// Rozjaśnia tylko wskazany fragment obrazu RGBA (float, 4 liczby na piksel).
void rozjasnijFragment(Float32List obraz, int odPiksela, int ilePikseli) {
  // sublistView liczy start/end w elementach listy źródłowej (tu: float),
  // a wynikowy widok respektuje przesunięcie i długość.
  final wektory = Float32x4List.sublistView(
    obraz,
    4 * odPiksela,
    4 * (odPiksela + ilePikseli),
  );
  final mnoznik = Float32x4(1.5, 1.5, 1.5, 1.0);
  for (var i = 0; i < wektory.length; i++) {
    wektory[i] = wektory[i] * mnoznik;
  }
}

void main() {
  final obraz = Float32List(4 * 4)..fillRange(0, 16, 0.5); // 4 piksele
  rozjasnijFragment(obraz, 1, 2); // tylko piksele 1 i 2
  print(obraz);
}
// Oczekiwane wyjście:
// [0.5, 0.5, 0.5, 0.5, 0.75, 0.75, 0.75, 0.5, 0.75, 0.75, 0.75, 0.5, 0.5, 0.5, 0.5, 0.5]
```

Druga pułapka czeka, gdy fragment nie zaczyna się na granicy 16 bajtów: `Float32x4List.view(bufor, 4)` i `Float32x4List.sublistView(...)` dla przesunięcia 4 B rzucają `RangeError: Offset (4) must be a multiple of BYTES_PER_ELEMENT (16)`. Dla RGBA w `float` każdy piksel zaczyna się na granicy 16 B, więc fragmenty liczone w pikselach są zawsze poprawne.

</details>

### Ćwiczenie 3: Kontrast i jasność (Przepisz idiomatycznie)

Przepisz korektę kontrastu i jasności z wersji skalarnej na `Float32x4` (kanał alfa ma zostać bez zmian) i zmierz. Jak duże są różnice w wynikach?

```dart
import 'dart:typed_data';

void korektaSkalarna(Float32List px, double kontrast, double jasnosc) {
  double clamp01(double v) => v < 0 ? 0 : (v > 1 ? 1 : v);
  for (var i = 0; i < px.length; i += 4) {
    px[i] = clamp01((px[i] - 0.5) * kontrast + 0.5 + jasnosc);
    px[i + 1] = clamp01((px[i + 1] - 0.5) * kontrast + 0.5 + jasnosc);
    px[i + 2] = clamp01((px[i + 2] - 0.5) * kontrast + 0.5 + jasnosc);
  }
}

void main() {
  final px = Float32List.fromList([0.25, 0.5, 0.75, 1.0]);
  korektaSkalarna(px, 2, 0);
  print(px);
}
// Oczekiwane wyjście:
// [0.0, 0.5, 1.0, 1.0]
```

<details><summary>Rozwiązanie referencyjne</summary>

Kanał alfa zachowują dwie stałe: mnożnik `(k, k, k, 1)` i przesunięcie `(j, j, j, 0)` — alfa przechodzi bez zmian bez żadnego warunku. `clamp` działa na wszystkich lane'ach (alfa jest w [0, 1], więc jej nie zmienia).

```dart
import 'dart:typed_data';

// Kontrast i jasność: c' = clamp((c - 0.5) * kontrast + 0.5 + jasnosc, 0, 1)
// dla r, g, b; kanał alfa bez zmian.
void korektaSkalarna(Float32List px, double kontrast, double jasnosc) {
  double clamp01(double v) => v < 0 ? 0 : (v > 1 ? 1 : v);
  for (var i = 0; i < px.length; i += 4) {
    px[i] = clamp01((px[i] - 0.5) * kontrast + 0.5 + jasnosc);
    px[i + 1] = clamp01((px[i + 1] - 0.5) * kontrast + 0.5 + jasnosc);
    px[i + 2] = clamp01((px[i + 2] - 0.5) * kontrast + 0.5 + jasnosc);
  }
}

void korektaSimd(Float32x4List px, double kontrast, double jasnosc) {
  final pol = Float32x4.splat(0.5);
  final k = Float32x4(kontrast, kontrast, kontrast, 1); // alfa * 1
  final j = Float32x4(jasnosc, jasnosc, jasnosc, 0); //    alfa + 0
  final zero = Float32x4.zero(), jeden = Float32x4.splat(1);
  for (var i = 0; i < px.length; i++) {
    px[i] = ((px[i] - pol) * k + pol + j).clamp(zero, jeden);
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
  const piksele = 1920 * 1080;
  final a = Float32List(4 * piksele);
  for (var i = 0; i < a.length; i++) {
    a[i] = (i % 4 == 3) ? 1.0 : (i % 97) / 97;
  }
  final b = Float32List.fromList(a);
  final b4 = Float32x4List.view(b.buffer);
  korektaSkalarna(a, 1.2, 0.05);
  korektaSimd(b4, 1.2, 0.05);
  var maxRoznica = 0.0;
  for (var i = 0; i < a.length; i++) {
    final r = (a[i] - b[i]).abs();
    if (r > maxRoznica) maxRoznica = r;
  }
  print('piksel 5: ${a.sublist(20, 24)}');
  print('maks. różnica: $maxRoznica');
  pomiar('skalarnie', () {
    korektaSkalarna(a, 1.01, 0.0);
    return a.length;
  });
  pomiar('Float32x4', () {
    korektaSimd(b4, 1.01, 0.0);
    return b4.length;
  });
}
// Przykładowe wyjście (zależy od maszyny):
// piksel 5: [0.19742268323898315, 0.2097938060760498, 0.22216494381427765, 1.0]
// maks. różnica: 5.960464477539063e-8
// skalarnie                3.37 ms  (8294400)
// Float32x4                1.92 ms  (2073600)
```

```console
$ dart compile exe korekta.dart -o korekta && ./korekta
piksel 5: [0.19742268323898315, 0.2097938060760498, 0.22216494381427765, 1.0]
maks. różnica: 5.960464477539063e-8
skalarnie                5.32 ms  (8294400)
Float32x4                1.13 ms  (2073600)
```

AOT: 4,7×, JIT: 1,75×. Maksymalna różnica 6e−8 to odstęp między sąsiednimi wartościami `float` tuż poniżej 1 — skutek liczenia w `float` zamiast w `double`. (Wartość w nawiasie to długość listy: 8 294 400 liczb, czyli 2 073 600 wektorów).

</details>

### Ćwiczenie 4: Prostopadłościan otaczający (Zadanie)

Napisz funkcję liczącą AABB (*axis-aligned bounding box*: minimum i maksimum każdej współrzędnej) dla miliona punktów `xyzw` — wersję skalarną i wersję na `Float32x4` bez żadnych rozgałęzień w pętli. Sprawdź, że wyniki są zgodne, i zmierz.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

String f4(Float32x4 v) => '(${v.x}, ${v.y}, ${v.z})';

/// Prostopadłościan otaczający (AABB) chmury punktów xyzw — wersja skalarna.
(Float32x4, Float32x4) aabbSkalarnie(Float32List p) {
  var minX = double.infinity, minY = double.infinity, minZ = double.infinity;
  var maxX = -double.infinity, maxY = -double.infinity, maxZ = -double.infinity;
  for (var i = 0; i < p.length; i += 4) {
    final x = p[i], y = p[i + 1], z = p[i + 2];
    if (x < minX) minX = x;
    if (y < minY) minY = y;
    if (z < minZ) minZ = z;
    if (x > maxX) maxX = x;
    if (y > maxY) maxY = y;
    if (z > maxZ) maxZ = z;
  }
  return (Float32x4(minX, minY, minZ, 0), Float32x4(maxX, maxY, maxZ, 0));
}

/// To samo na Float32x4: min/max po wszystkich lane'ach naraz, bez rozgałęzień.
(Float32x4, Float32x4) aabbSimd(Float32x4List p) {
  var mn = Float32x4.splat(double.infinity);
  var mx = Float32x4.splat(-double.infinity);
  for (var i = 0; i < p.length; i++) {
    final v = p[i];
    mn = mn.min(v);
    mx = mx.max(v);
  }
  return (mn, mx);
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
  final p = Float32List(4 * n);
  for (var i = 0; i < n; i++) {
    p
      ..[4 * i] = ((i * 37) % 1001) - 500.0
      ..[4 * i + 1] = ((i * 53) % 301) * 0.5
      ..[4 * i + 2] = -((i * 11) % 77).toDouble()
      ..[4 * i + 3] = 1;
  }
  final p4 = Float32x4List.view(p.buffer);
  final (a, b) = aabbSkalarnie(p);
  final (c, d) = aabbSimd(p4);
  print('skalarnie: min ${f4(a)} max ${f4(b)}');
  print('SIMD:      min ${f4(c)} max ${f4(d)}');
  pomiar('skalarnie', () => aabbSkalarnie(p).$1.x);
  pomiar('Float32x4', () => aabbSimd(p4).$1.x);
}
// Przykładowe wyjście (zależy od maszyny):
// skalarnie: min (-500.0, 0.0, -66.0) max (500.0, 150.0, -0.0)
// SIMD:      min (-500.0, 0.0, -66.0) max (500.0, 150.0, -0.0)
// skalarnie                1.25 ms  (-500.0)
// Float32x4                0.61 ms  (-500.0)
```

```console
$ dart compile exe aabb.dart -o aabb && ./aabb
skalarnie: min (-500.0, 0.0, -66.0) max (500.0, 150.0, -0.0)
SIMD:      min (-500.0, 0.0, -66.0) max (500.0, 150.0, -0.0)
skalarnie                1.96 ms  (-500.0)
Float32x4                0.52 ms  (-500.0)
```

AOT 3,8×, JIT 2×. Wersja SIMD liczy przy okazji min/max lane'u `w`. Ta wartość jest zbędna, ale nic nie kosztuje: zysk bierze się z braku rozgałęzień i liczenia trzech współrzędnych jedną instrukcją. `-0.0` jako maksimum `z` to nie błąd: punkty mają `z = -((i * 11) % 77)`, a dla zera to `-0.0`. Rekord `(Float32x4, Float32x4)` zwracany z funkcji nie kosztuje nic, bo funkcja jest wbudowana w wywołującego (por. [3.3](03-struktury-danych.md), sekcja 2).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Struktury danych pod wydajność](03-struktury-danych.md) · **Następny moduł:** [Wydajność współbieżności](05-wspolbieznosc.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
