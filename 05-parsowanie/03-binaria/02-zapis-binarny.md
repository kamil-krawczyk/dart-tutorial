---
id: "3.2"
title: "Zapis binarny i serializacja"
difficulty: "advanced"
section: "03-binaria"
prerequisites:
  - "Formaty binarne: czytanie"
---

# 3.2 Zapis binarny i serializacja

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [3.1 Formaty binarne: czytanie](01-formaty-binarne.md), [dart:typed_data](../../01-jezyk/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Zbudować pisarza bajtów z rosnącym buforem i rezerwacją pól wypełnianych później (długości, sumy).
  2. Zapisywać całe tablice `Float32List` jednym kopiowaniem pamięci — i nie wpaść w pułapkę `.buffer` widoku.
  3. Napisać koder GLB i PNG (z filtrami wierszy) i sprawdzić je testem w obie strony oraz zewnętrznymi narzędziami.
  4. Ocenić koszt różnych sposobów zapisu prostym pomiarem.

---

Zapis jest prostszy od czytania — dane pochodzą z własnego programu — ale ma własne pułapki: rozmiar wyniku często nie jest znany z góry, pola długości poprzedzają dane, których długość poznamy dopiero po ich zapisaniu, a format wymaga wyrównania i dopełnień. Osobna pułapka to zapisanie **całego** bufora zamiast widoku.

Błędy zapisu są przy tym cichsze niż błędy odczytu. Program, który dopisze o kilka bajtów za dużo albo źle wyrówna blok, kończy się sukcesem, a kłopot widzi dopiero inna aplikacja, która odmawia otwarcia pliku. Dlatego wynik trzeba sprawdzać: odczytać go z powrotem i porównać z danymi, a w miarę możliwości otworzyć także cudzym narzędziem. W tym module napiszesz pisarza z rosnącym buforem, zmierzysz kilka sposobów zapisu dużych tablic i złożysz z tego kodery GLB i PNG.

---

Pomiar ma tu praktyczne znaczenie, bo te same dane da się zapisać poprawnie na kilka sposobów, a w pomiarze z sekcji 2 różnica między najwolniejszym a najszybszym jest ponad trzydziestokrotna.

## 1. Pisarz bajtów

Lustrzane odbicie `CzytnikBajtow` z modułu 3.1: klasa `PisarzBajtow` w pliku `lib/binarne/pisarz.dart`. Składa się z rosnącego bufora (`_zapewnij`), zapisów liczb i bloków (`u8`…`f64`, `bajty`, `f32Lista`, LEB128), rezerwacji pól wypełnianych później i dwóch sposobów odebrania wyniku. Najpierw wybrane fragmenty, pełny plik — pod nimi.

**Podwajanie pojemności.** Każde powiększenie kopiuje dotychczasową zawartość, ale dzięki podwajaniu łączny koszt kopiowania jest liniowy. Jeśli rozmiar znasz (albo umiesz oszacować), podaj `pojemnosc`, wtedy bufor nie będzie powiększany. **`ByteData` tworzony na nowo po każdym powiększeniu.** Widok jest związany z konkretnym `ByteBuffer`; stary widok pisałby do starego bufora.

```dart nocheck
  void _zapewnij(int n) {
    final potrzeba = _dl + n;
    if (potrzeba <= _bajty.length) return;
    var nowa = _bajty.length * 2;
    while (nowa < potrzeba) {
      nowa *= 2;
    }
    _bajty = Uint8List(nowa)..setRange(0, _dl, _bajty);
    _dane = ByteData.sublistView(_bajty);
  }
```

Każdy zapis najpierw woła `_zapewnij`, potem pisze przez `ByteData` i przesuwa długość. Zakresu wartości nie sprawdza nikt: `ByteData` i `Uint8List` zapisują młodsze bity, więc `u8(300)` zapisze 44, a `u16(70000)` 4464, bez wyjątku. Jeśli liczba może się nie zmieścić (licznik elementów, długość), sprawdź ją przed zapisem:

```dart nocheck
  void u32(int v) {
    _zapewnij(4);
    _dane.setUint32(_dl, v, endian);
    _dl += 4;
  }
```

`f32Lista` zapisuje całą tablicę `float32` naraz. Gdy kolejność bajtów zgadza się z hostem, to jedno kopiowanie pamięci zamiast pętli po elementach. Skąd komentarz `NIE v.buffer.asUint8List()!`, wyjaśnia pułapka w sekcji 2:

```dart nocheck
  void f32Lista(Float32List v) {
    if (endian == Endian.host) {
      bajty(Uint8List.sublistView(v)); // NIE v.buffer.asUint8List()!
    } else {
      for (final x in v) {
        f32(x);
      }
    }
  }
```

**`zarezerwujU32` / `wpiszU32`** to „łatanie” pola długości: piszemy zero, zapisujemy dane, wracamy i wpisujemy właściwą wartość. Dzięki temu nie musimy liczyć rozmiaru JSON-a w bajtach UTF-8 przed jego zapisaniem. **`widok` vs `wynik()`.** Widok niczego nie kopiuje, ale unieważnia go następny zapis, który powiększy bufor. `wynik()` kopiuje tyle bajtów, ile zapisano — bufor ma zwykle zapas do 2×.

```dart nocheck
  /// Rezerwuje 4 bajty na `u32` znane dopiero później; zwraca ich pozycję.
  int zarezerwujU32() {
    final poz = _dl;
    u32(0);
    return poz;
  }

  void wpiszU32(int poz, int v) => _dane.setUint32(poz, v, endian);

  /// Widok na zapisane bajty (bez kopii; ważny do następnego zapisu).
  Uint8List get widok => Uint8List.sublistView(_bajty, 0, _dl);

  /// Kopia o dokładnym rozmiarze — bezpieczna do przechowania.
  Uint8List wynik() => Uint8List.fromList(widok);
```

<details><summary>Pełny plik: <code>lib/binarne/pisarz.dart</code> (120 linii)</summary>

```dart
// plik: lib/binarne/pisarz.dart
import 'dart:convert';
import 'dart:typed_data';

/// Pisarz bajtów: rosnący bufor (podwajanie), zapis przez `ByteData`,
/// rezerwacja miejsca na pola uzupełniane później (np. długości).
class PisarzBajtow {
  PisarzBajtow({int pojemnosc = 256, this.endian = Endian.little})
    : _bajty = Uint8List(pojemnosc < 8 ? 8 : pojemnosc) {
    _dane = ByteData.sublistView(_bajty);
  }

  Uint8List _bajty;
  late ByteData _dane;
  final Endian endian;
  int _dl = 0;

  int get dlugosc => _dl;

  void _zapewnij(int n) {
    final potrzeba = _dl + n;
    if (potrzeba <= _bajty.length) return;
    var nowa = _bajty.length * 2;
    while (nowa < potrzeba) {
      nowa *= 2;
    }
    _bajty = Uint8List(nowa)..setRange(0, _dl, _bajty);
    _dane = ByteData.sublistView(_bajty);
  }

  void u8(int v) {
    _zapewnij(1);
    _bajty[_dl++] = v;
  }

  void u16(int v) {
    _zapewnij(2);
    _dane.setUint16(_dl, v, endian);
    _dl += 2;
  }

  void u32(int v) {
    _zapewnij(4);
    _dane.setUint32(_dl, v, endian);
    _dl += 4;
  }

  void i32(int v) {
    _zapewnij(4);
    _dane.setInt32(_dl, v, endian);
    _dl += 4;
  }

  void f32(double v) {
    _zapewnij(4);
    _dane.setFloat32(_dl, v, endian);
    _dl += 4;
  }

  void f64(double v) {
    _zapewnij(8);
    _dane.setFloat64(_dl, v, endian);
    _dl += 8;
  }

  void bajty(List<int> b) {
    _zapewnij(b.length);
    _bajty.setRange(_dl, _dl + b.length, b);
    _dl += b.length;
  }

  /// Cała tablica float32 naraz. Gdy kolejność bajtów zgadza się z hostem,
  /// to jedno kopiowanie pamięci zamiast pętli po elementach.
  void f32Lista(Float32List v) {
    if (endian == Endian.host) {
      bajty(Uint8List.sublistView(v)); // NIE v.buffer.asUint8List()!
    } else {
      for (final x in v) {
        f32(x);
      }
    }
  }

  void utf8Napis(String s) => bajty(utf8.encode(s));

  /// LEB128 bez znaku: 7 bitów na bajt, najstarszy bit = „jest dalej”.
  void leb128(int v) {
    if (v < 0) throw ArgumentError.value(v, 'v', 'leb128 wymaga v >= 0');
    while (v >= 0x80) {
      u8((v & 0x7F) | 0x80);
      v >>= 7;
    }
    u8(v);
  }

  /// Zigzag: 0, -1, 1, -2, … → 0, 1, 2, 3, … (dla |v| < 2^62).
  void leb128zz(int v) => leb128(v >= 0 ? v << 1 : ((-v) << 1) - 1);

  /// Dopełnia do wielokrotności [k] bajtem [wypelnienie].
  void wyrownaj(int k, [int wypelnienie = 0]) {
    while (_dl % k != 0) {
      u8(wypelnienie);
    }
  }

  /// Rezerwuje 4 bajty na `u32` znane dopiero później; zwraca ich pozycję.
  int zarezerwujU32() {
    final poz = _dl;
    u32(0);
    return poz;
  }

  void wpiszU32(int poz, int v) => _dane.setUint32(poz, v, endian);

  /// Widok na zapisane bajty (bez kopii; ważny do następnego zapisu).
  Uint8List get widok => Uint8List.sublistView(_bajty, 0, _dl);

  /// Kopia o dokładnym rozmiarze — bezpieczna do przechowania.
  Uint8List wynik() => Uint8List.fromList(widok);
}
```

</details>

Zapisz jako `lib/binarne/pisarz.dart`.

```dart
import 'package:parsowanie/binarne/czytnik.dart';
import 'package:parsowanie/binarne/pisarz.dart';

String hex(List<int> b) => b.map((x) => x.toRadixString(16).padLeft(2, '0')).join(' ');

void main() {
  final p = PisarzBajtow(pojemnosc: 8);
  final dl = p.zarezerwujU32();
  p
    ..leb128(300)
    ..leb128zz(-2)
    ..utf8Napis('żółw')
    ..wyrownaj(4, 0x20);
  p.wpiszU32(dl, p.dlugosc - 4);
  print(hex(p.widok));

  final c = CzytnikBajtow(p.wynik());
  final n = c.u32();
  print('długość $n, ${c.leb128()}, ${c.leb128zz()}, ${c.utf8Napis(7)}');
}
// Oczekiwane wyjście:
// 0c 00 00 00 ac 02 03 c5 bc c3 b3 c5 82 77 20 20
// długość 12, 300, -2, żółw
```

Słowo `żółw` ma 4 znaki, ale 7 bajtów w UTF-8 — dlatego długości w formatach binarnych zawsze dotyczą bajtów, nie znaków, i najprościej poznać je po zapisaniu.

---

## 2. Ile kosztuje zapis

Cztery sposoby zapisania miliona wierzchołków (3 mln liczb `float32`, 12 MB):

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/pisarz.dart';

void main() {
  const n = 3000000; // 1 mln wierzchołków × 3 współrzędne
  final dane = Float32List.fromList([for (var i = 0; i < n; i++) i * 0.001]);

  int mierz(String nazwa, Uint8List Function() f) {
    f(); // rozgrzewka JIT
    final sw = Stopwatch()..start();
    final wynik = f();
    print('${nazwa.padRight(38)} ${sw.elapsedMilliseconds.toString().padLeft(4)} ms, '
        '${wynik.length} B');
    return wynik.length;
  }

  mierz('BytesBuilder + ByteData(4) na liczbę', () {
    final b = BytesBuilder();
    for (final x in dane) {
      b.add((ByteData(4)..setFloat32(0, x, Endian.little)).buffer.asUint8List());
    }
    return b.takeBytes();
  });
  mierz('PisarzBajtow.f32 w pętli', () {
    final p = PisarzBajtow();
    for (final x in dane) {
      p.f32(x);
    }
    return p.wynik();
  });
  mierz('ByteData o znanym rozmiarze', () {
    final d = ByteData(n * 4);
    for (var i = 0; i < n; i++) {
      d.setFloat32(i * 4, dane[i], Endian.little);
    }
    return d.buffer.asUint8List();
  });
  mierz('PisarzBajtow.f32Lista (kopia pamięci)', () {
    final p = PisarzBajtow()..f32Lista(dane);
    return p.wynik();
  });
}
// Przykładowe wyjście (zależy od maszyny):
// BytesBuilder + ByteData(4) na liczbę     34 ms, 12000000 B
// PisarzBajtow.f32 w pętli                 24 ms, 12000000 B
// ByteData o znanym rozmiarze               6 ms, 12000000 B
// PisarzBajtow.f32Lista (kopia pamięci)     1 ms, 12000000 B
```

Wnioski (pomiary na laptopie z Apple Silicon, JIT, kilka uruchomień — wyniki wahały się o kilkadziesiąt procent):

- `BytesBuilder` z osobnym `ByteData(4)` na każdą liczbę jest najwolniejszy, ale różnica wobec pętli jest niewielka, bo krótko żyjące obiekty są w VM tanie. Przy dużych plikach dochodzi za to praca GC.
- `PisarzBajtow.f32` w pętli płaci za sprawdzenie pojemności przy każdej liczbie i za końcową kopię w `wynik()`.
- `ByteData` o znanym rozmiarze to czysta pętla zapisów — kilka razy szybciej.
- Kopia całej tablicy (`setRange` na bajtach) to w praktyce koszt `memcpy`: kilka razy mniej niż najszybsza pętla.

Jeśli dane już są w `Float32List` (a w aplikacji graficznej zwykle są — tak trafiają do GPU), zapisuj je hurtem. Pętla po elementach ma sens tylko wtedy, gdy trzeba zmienić kolejność bajtów albo przeplatać atrybuty.

> **Pułapka:** w `f32Lista` stoi `Uint8List.sublistView(v)`, a nie `v.buffer.asUint8List()`. Jeśli `v` jest widokiem (np. pozycje jednej siatki wycięte z dużego bufora), `v.buffer` to **cały** bufor pod spodem — zapisalibyśmy cudze dane, a plik byłby za długi. To ten sam problem co przy czytaniu (moduł [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md)), tylko w drugą stronę — i trudniej go zauważyć, bo nic nie rzuca wyjątku. Zobacz ćwiczenie 2.

---

## 3. Koder GLB

Koder GLB z pisarzem: nagłówek z długością całości łataną na końcu, fragment JSON dopełniony spacjami, fragment BIN dopełniony zerami. Indeksy zapisujemy jako `u16`, gdy wierzchołków jest najwyżej 65 535 — to połowa miejsca w buforze indeksów. Specyfikacja glTF wymaga też `min` i `max` dla atrybutu `POSITION` (przeglądarki modeli używają ich np. do ustawienia kamery). Efekt uboczny: gdy któraś współrzędna jest nieskończona albo cała oś to NaN, `min`/`max` nie są liczbami skończonymi i `jsonEncode` rzuca `JsonUnsupportedObjectError`. Pojedyncze NaN przejdzie do pliku niezauważone, więc sprawdzaj współrzędne przed zapisem.

```dart
// plik: lib/binarne/zapis_glb.dart
import 'dart:convert';
import 'dart:typed_data';

import 'pisarz.dart';

/// Zapisuje siatkę trójkątów jako GLB (glTF 2.0, jeden bufor, dwa widoki).
Uint8List zapiszGlb(Float32List pozycje, Uint32List indeksy) {
  if (pozycje.length % 3 != 0) {
    throw ArgumentError('pozycje: liczba współrzędnych niepodzielna przez 3');
  }
  final wierzcholkow = pozycje.length ~/ 3;
  for (final i in indeksy) {
    if (i >= wierzcholkow) throw ArgumentError('indeks $i ≥ $wierzcholkow');
  }
  // Indeksy u16, jeśli się mieszczą — połowa miejsca.
  final krotkie = wierzcholkow <= 0xFFFF;
  final bajtowIndeksow = indeksy.length * (krotkie ? 2 : 4);
  final bajtowPozycji = pozycje.length * 4;
  final dlBin = (bajtowPozycji + bajtowIndeksow + 3) & ~3;

  // glTF wymaga min/max dla atrybutu POSITION.
  final mn = [double.infinity, double.infinity, double.infinity];
  final mx = [-double.infinity, -double.infinity, -double.infinity];
  for (var i = 0; i < pozycje.length; i++) {
    final v = pozycje[i];
    if (v < mn[i % 3]) mn[i % 3] = v;
    if (v > mx[i % 3]) mx[i % 3] = v;
  }

  final json = jsonEncode({
    'asset': {'version': '2.0', 'generator': 'parsowanie'},
    'buffers': [
      {'byteLength': dlBin},
    ],
    'bufferViews': [
      {
        'buffer': 0,
        'byteOffset': 0,
        'byteLength': bajtowPozycji,
        'target': 34962,
      },
      {
        'buffer': 0,
        'byteOffset': bajtowPozycji,
        'byteLength': bajtowIndeksow,
        'target': 34963,
      },
    ],
    'accessors': [
      {
        'bufferView': 0,
        'componentType': 5126,
        'count': wierzcholkow,
        'type': 'VEC3',
        if (wierzcholkow > 0) 'min': mn,
        if (wierzcholkow > 0) 'max': mx,
      },
      {
        'bufferView': 1,
        'componentType': krotkie ? 5123 : 5125,
        'count': indeksy.length,
        'type': 'SCALAR',
      },
    ],
    'meshes': [
      {
        'primitives': [
          {
            'attributes': {'POSITION': 0},
            'indices': 1,
          },
        ],
      },
    ],
  });

  final p = PisarzBajtow(pojemnosc: 64 + json.length + dlBin)
    ..u32(0x46546C67) // "glTF"
    ..u32(2);
  final dlCalosci = p.zarezerwujU32();

  final dlJson = p.zarezerwujU32();
  p
    ..u32(0x4E4F534A) // "JSON"
    ..utf8Napis(json)
    ..wyrownaj(4, 0x20); // JSON dopełniamy spacjami
  p.wpiszU32(dlJson, p.dlugosc - dlJson - 8);

  p
    ..u32(dlBin)
    ..u32(0x004E4942) // "BIN\0"
    ..f32Lista(pozycje);
  for (final i in indeksy) {
    krotkie ? p.u16(i) : p.u32(i);
  }
  p.wyrownaj(4); // BIN dopełniamy zerami
  p.wpiszU32(dlCalosci, p.dlugosc);
  return p.wynik();
}
```

Zapisz jako `lib/binarne/zapis_glb.dart`. Test w obie strony z czytnikiem z modułu 3.1:

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/glb.dart';
import 'package:parsowanie/binarne/zapis_glb.dart';

void main() {
  // Siatka z 70 000 wierzchołków wymusza indeksy u32.
  for (final wierzcholkow in [4, 70000]) {
    final pozycje = Float32List(wierzcholkow * 3);
    for (var i = 0; i < pozycje.length; i++) {
      pozycje[i] = (i % 7) * 0.5;
    }
    final indeksy = Uint32List.fromList([0, 1, 2, 0, 2, wierzcholkow - 1]);
    final plik = zapiszGlb(pozycje, indeksy);
    final s = czytajGlb(plik);
    final zgodne = s.pozycje.length == pozycje.length &&
        [for (var i = 0; i < pozycje.length; i++) s.pozycje[i] == pozycje[i]].every((x) => x) &&
        s.indeksy.join(',') == indeksy.join(',');
    final typ = (s.json['accessors'] as List)[1]['componentType'];
    print('wierzchołki: $wierzcholkow → ${plik.length} B, '
        'długość % 4 = ${plik.length % 4}, componentType $typ, zgodne: $zgodne');
  }
}
// Oczekiwane wyjście:
// wierzchołki: 4 → 556 B, długość % 4 = 0, componentType 5123, zgodne: true
// wierzchołki: 70000 → 840536 B, długość % 4 = 0, componentType 5125, zgodne: true
```

Test w obie strony z własnym czytnikiem nie dowodzi, że plik jest poprawnym glTF — oba mogą mieć ten sam błąd interpretacji specyfikacji. Przed użyciem kodera w produkcji przepuść jego pliki przez oficjalny walidator Khronosa (`gltf-validator`); w tej części tego kroku nie wykonujemy.

---

## 4. Koder PNG i filtry

Koder PNG to odwrotność dekodera z modułu 3.1, z jedną decyzją do podjęcia: **który filtr** zastosować do każdego wiersza. Specyfikacja PNG sugeruje prostą heurystykę: dla każdego wiersza wypróbuj wszystkie pięć filtrów i wybierz ten, który daje najmniejszą sumę wartości bezwzględnych (bajty traktowane jako liczby ze znakiem). Małe różnice → dużo bajtów bliskich zera → lepsza kompresja.

```dart
// plik: lib/binarne/zapis_png.dart
import 'dart:io' show ZLibCodec;
import 'dart:typed_data';

import 'crc32.dart';
import 'pisarz.dart';
import 'png.dart';

/// Strategia wyboru filtra wiersza: stały numer 0–4 albo heurystyka.
enum FiltrPng { brak, sub, up, srednia, paeth, adaptacyjny }

/// Koduje obraz RGBA 8-bit do PNG.
Uint8List zakodujPng(
  ObrazRgba obraz, {
  FiltrPng filtr = FiltrPng.adaptacyjny,
  int poziom = 6,
}) {
  final w = obraz.szerokosc, h = obraz.wysokosc, px = obraz.piksele;
  final wiersz = w * 4;
  if (px.length != wiersz * h) throw ArgumentError('zły rozmiar pikseli');

  final surowe = Uint8List((wiersz + 1) * h);
  final kandydat = Uint8List(wiersz);
  for (var y = 0; y < h; y++) {
    final poz = y * wiersz;
    final cel = y * (wiersz + 1);
    var najlepszy = -1, najlepszaSuma = 1 << 62;
    final typy = filtr == FiltrPng.adaptacyjny
        ? const [0, 1, 2, 3, 4]
        : [filtr.index];
    for (final typ in typy) {
      var suma = 0;
      for (var i = 0; i < wiersz; i++) {
        final a = i >= 4 ? px[poz + i - 4] : 0;
        final b = y > 0 ? px[poz - wiersz + i] : 0;
        final c = i >= 4 && y > 0 ? px[poz - wiersz + i - 4] : 0;
        final x = px[poz + i];
        final v =
            switch (typ) {
              0 => x,
              1 => x - a,
              2 => x - b,
              3 => x - ((a + b) >> 1),
              _ => x - _paeth(a, b, c),
            } &
            0xFF;
        kandydat[i] = v;
        suma += v < 128 ? v : 256 - v; // suma |różnic| jako bajty ze znakiem
      }
      if (suma < najlepszaSuma) {
        najlepszaSuma = suma;
        najlepszy = typ;
        surowe[cel] = typ;
        surowe.setRange(cel + 1, cel + 1 + wiersz, kandydat);
      }
    }
    assert(najlepszy >= 0);
  }

  final p = PisarzBajtow(endian: Endian.big)..bajty(sygnaturaPng);
  void fragment(String typ, Uint8List dane) {
    p.u32(dane.length);
    final start = p.dlugosc;
    p
      ..bajty(typ.codeUnits)
      ..bajty(dane);
    p.u32(crc32(Uint8List.sublistView(p.widok, start)));
  }

  final ihdr = ByteData(13)
    ..setUint32(0, w)
    ..setUint32(4, h)
    ..setUint8(8, 8)
    ..setUint8(9, 6);
  fragment('IHDR', ihdr.buffer.asUint8List());
  fragment('IDAT', Uint8List.fromList(ZLibCodec(level: poziom).encode(surowe)));
  fragment('IEND', Uint8List(0));
  return p.wynik();
}

int _paeth(int a, int b, int c) {
  final p = a + b - c;
  final pa = (p - a).abs(), pb = (p - b).abs(), pc = (p - c).abs();
  if (pa <= pb && pa <= pc) return a;
  if (pb <= pc) return b;
  return c;
}
```

Zapisz jako `lib/binarne/zapis_png.dart`. CRC liczymy z typu i danych fragmentu prosto z `p.widok` — bez kopiowania do osobnej listy. Porównanie strategii na syntetycznym obrazie (oświetlona kula na gradientowym tle):

```dart
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/binarne/png.dart';
import 'package:parsowanie/binarne/zapis_png.dart';

/// Oświetlona kula na pionowym gradiencie.
ObrazRgba kula(int w, int h) {
  final px = Uint8List(w * h * 4);
  for (var y = 0; y < h; y++) {
    for (var x = 0; x < w; x++) {
      final nx = (x - w / 2) / (w / 2.5), ny = (y - h / 2) / (h / 2.5);
      final r2 = nx * nx + ny * ny;
      final i = (y * w + x) * 4;
      if (r2 < 1) {
        final nz = sqrt(1 - r2);
        final s = 0.2 + 0.8 * max(0.0, -0.4 * nx - 0.5 * ny + 0.77 * nz);
        px.setAll(i, [(230 * s).round(), (90 * s).round(), (40 * s).round(), 255]);
      } else {
        final t = y * 60 ~/ h;
        px.setAll(i, [20 + t, 24 + t, 40 + 4 * t ~/ 3, 255]);
      }
    }
  }
  return ObrazRgba(w, h, px);
}

void main() {
  final obraz = kula(256, 192);
  print('surowe piksele: ${obraz.piksele.length} B');
  for (final f in FiltrPng.values) {
    final png = zakodujPng(obraz, filtr: f);
    final d = dekodujPng(png);
    var zgodne = true;
    for (var i = 0; i < d.piksele.length; i++) {
      if (d.piksele[i] != obraz.piksele[i]) zgodne = false;
    }
    print('${f.name.padRight(12)} ${png.length.toString().padLeft(6)} B, w obie strony: $zgodne');
  }
}
// Oczekiwane wyjście:
// surowe piksele: 196608 B
// brak          14179 B, w obie strony: true
// sub           13070 B, w obie strony: true
// up            14365 B, w obie strony: true
// srednia       14828 B, w obie strony: true
// paeth         15540 B, w obie strony: true
// adaptacyjny   15291 B, w obie strony: true
```

Każdy obraz przeszedł test w obie strony z naszym dekoderem, a pliki zapisane na dysk rozpoznają zewnętrzne narzędzia:

```console
$ file kula_*.png
kula_adaptacyjny.png: PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
kula_brak.png:        PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
kula_paeth.png:       PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
kula_srednia.png:     PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
kula_sub.png:         PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
kula_up.png:          PNG image data, 256 x 192, 8-bit/color RGBA, non-interlaced
$ magick identify kula_*.png
kula_adaptacyjny.png PNG 256x192 256x192+0+0 8-bit sRGB 15291B 0.000u 0:00.000
kula_brak.png PNG 256x192 256x192+0+0 8-bit sRGB 14179B 0.000u 0:00.000
kula_paeth.png PNG 256x192 256x192+0+0 8-bit sRGB 15540B 0.000u 0:00.000
kula_srednia.png PNG 256x192 256x192+0+0 8-bit sRGB 14828B 0.000u 0:00.000
kula_sub.png PNG 256x192 256x192+0+0 8-bit sRGB 13070B 0.000u 0:00.000
kula_up.png PNG 256x192 256x192+0+0 8-bit sRGB 14365B 0.000u 0:00.000
```

`file` jest i na macOS, i na Linuksie. `magick identify` (ImageMagick, `nix-shell -p imagemagick` albo pakiet systemowy) nie tylko czyta nagłówek, ale dekoduje cały plik, więc to mocniejszy test; na macOS to samo sprawdzisz wbudowanym `sips -g pixelWidth -g pixelHeight`.

**Heurystyka nie wygrała.** Na tym obrazie najlepszy jest stały filtr `sub`, a heurystyka wybiera filtry, które lokalnie minimalizują sumę różnic, ale gorzej współgrają z kompresją słownikową zlib (powtarzające się ciągi bajtów dają więcej niż małe wartości). Na ikonie systemowej macOS (256×256, wyeksportowanej przez `sips`) wyniki wyszły tak: brak 45 981 B, sub 43 788 B, up 48 475 B, średnia 45 563 B, Paeth 44 152 B, adaptacyjny 43 938 B — heurystyka blisko najlepszego, ale nie najlepsza. Dlatego optymalizatory PNG (np. `oxipng`) próbują wielu strategii i **kompresują** każdą wersję, zamiast zgadywać. Jeśli rozmiar plików ma znaczenie, zmierz na swoich danych, zamiast ufać heurystyce.

> **W aplikacji graficznej:** do zrzutów ekranu i miniatur, gdzie liczy się czas, użyj `filtr: FiltrPng.sub` i `poziom: 1`: odpada wypróbowywanie pięciu filtrów na wiersz, a zlib szuka powtórzeń krócej. Plik będzie większy; o ile, zmierz na swoich obrazach. Heurystykę i wysoki poziom zostaw na eksport „do archiwum”.

## Ściągawka

| Problem | Rozwiązanie | Pułapka |
|---------|-------------|---------|
| nieznany rozmiar | bufor z podwajaniem (amortyzowane O(1)) | `List<int>` zamiast `Uint8List` — 8 B na bajt |
| pole długości przed danymi | zarezerwuj 4 B, wpisz po zapisaniu danych | zapomnieć odjąć rozmiar nagłówka fragmentu |
| tablica liczb | `Uint8List.sublistView(lista)` + jedno kopiowanie | `lista.buffer.asUint8List()` — cały bufor, nie widok |
| kolejność bajtów | jawny `Endian` w pisarzu | szybka ścieżka tylko gdy `endian == Endian.host` |
| wyrównanie | dopełnij do `k` (spacje w JSON GLB, zera w BIN) | dopełnienie liczy się do długości fragmentu |
| poprawność | test w obie strony + obce narzędzie | koder i dekoder z tym samym błędem przejdą test w obie strony |

---

## Podsumowanie

1. Pisarz z buforem podwajanym ma amortyzowany koszt O(1) na bajt; znany rozmiar podaj w konstruktorze.
2. Pola długości łataj po zapisaniu danych (`zarezerwujU32`/`wpiszU32`) — szczególnie gdy długość zależy od kodowania UTF-8.
3. Tablice liczb zapisuj hurtem przez `Uint8List.sublistView(lista)`; nigdy przez `lista.buffer`, jeśli lista może być widokiem.
4. Szybka ścieżka (kopia pamięci) działa tylko, gdy kolejność bajtów formatu zgadza się z hostem.
5. Wyrównanie i dopełnienie są częścią formatu: GLB dopełnia JSON spacjami, BIN zerami, a długości fragmentów obejmują dopełnienie.
6. Test w obie strony (zapis → odczyt) jest konieczny, ale niewystarczający — sprawdzaj pliki obcym narzędziem.
7. Heurystyki kompresji (filtry PNG) warto zmierzyć na własnych danych.

---

## Ćwiczenia

### Ćwiczenie 1: Bajty varintów (Przewidź wynik)

```dart
import 'package:parsowanie/binarne/pisarz.dart';

void main() {
  final p = PisarzBajtow()
    ..leb128(127)
    ..leb128(128)
    ..leb128zz(-3)
    ..leb128(624485);
  print(p.widok.map((b) => b.toRadixString(16).padLeft(2, '0')).join(' '));
  print(p.dlugosc);
}
// Oczekiwane wyjście:
// 7f 80 01 05 e5 8e 26
// 7
```

<details><summary>Odpowiedź</summary>

- `127` mieści się w 7 bitach: `7f`.
- `128` = `1_0000000`: najpierw 7 niskich bitów (`0`) z bitem kontynuacji → `80`, potem `1` → `01`.
- `-3` zigzag → `5` → `05`.
- `624485` = `0b0100110_0001110_1100101`: grupy po 7 bitów od najmłodszej: `1100101` (0x65) + bit kontynuacji → `e5`, `0001110` (0x0E) + bit → `8e`, `0100110` (0x26) bez bitu → `26`. To przykład z opisu LEB128 w Wikipedii.

Razem 7 bajtów.

</details>

### Ćwiczenie 2: Za duży plik (Znajdź błąd)

Funkcja zapisuje pozycje jednej siatki, ale plik ma dwa razy więcej bajtów, niż powinien. Dlaczego?

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/pisarz.dart';

void zapiszPozycje(PisarzBajtow p, Float32List pozycje) {
  p.bajty(pozycje.buffer.asUint8List());
}

void main() {
  // Bufor ze wszystkimi siatkami sceny; druga siatka to współrzędne 6..11.
  final wszystkie = Float32List.fromList([for (var i = 0; i < 12; i++) i.toDouble()]);
  final druga = Float32List.sublistView(wszystkie, 6, 12);
  final p = PisarzBajtow();
  zapiszPozycje(p, druga);
  print('${druga.length} liczb, zapisano ${p.dlugosc} B');
}
// Oczekiwane wyjście:
// 6 liczb, zapisano 48 B
```

<details><summary>Odpowiedź</summary>

`druga.buffer` to bufor **wszystkich** siatek (48 B), a `asUint8List()` bez argumentów obejmuje go w całości. Zapisaliśmy 12 liczb zamiast 6 — w tym cudze dane. Poprawnie: `Uint8List.sublistView(pozycje)`, które uwzględnia `offsetInBytes` i `lengthInBytes` widoku.

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/pisarz.dart';

void zapiszPozycje(PisarzBajtow p, Float32List pozycje) {
  p.bajty(Uint8List.sublistView(pozycje));
}

void main() {
  final wszystkie = Float32List.fromList([for (var i = 0; i < 12; i++) i.toDouble()]);
  final druga = Float32List.sublistView(wszystkie, 6, 12);
  final p = PisarzBajtow();
  zapiszPozycje(p, druga);
  print('${druga.length} liczb, zapisano ${p.dlugosc} B');
}
// Oczekiwane wyjście:
// 6 liczb, zapisano 24 B
```

</details>

### Ćwiczenie 3: Fragmenty z długością (Przepisz idiomatycznie)

Kod zapisuje kontener z fragmentami `[długość u32 | typ 4 B | dane]`, liczy długości z góry i składa wynik z kawałków. Przepisz go na `PisarzBajtow` z łataniem długości.

```dart
import 'dart:convert';
import 'dart:typed_data';

Uint8List kontener(Map<String, String> fragmenty) {
  final b = BytesBuilder();
  fragmenty.forEach((typ, tresc) {
    final dane = utf8.encode(tresc);
    final dl = ByteData(4)..setUint32(0, dane.length, Endian.little);
    b.add(dl.buffer.asUint8List());
    b.add(ascii.encode(typ));
    b.add(dane);
  });
  return b.takeBytes();
}

void main() {
  final k = kontener({'NAME': 'kula', 'NOTE': 'zażółć'});
  print('${k.length} B: $k');
}
// Oczekiwane wyjście:
// 30 B: [4, 0, 0, 0, 78, 65, 77, 69, 107, 117, 108, 97, 10, 0, 0, 0, 78, 79, 84, 69, 122, 97, 197, 188, 195, 179, 197, 130, 196, 135]
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:parsowanie/binarne/pisarz.dart';

Uint8List kontener(Map<String, String> fragmenty) {
  final p = PisarzBajtow();
  for (final MapEntry(key: typ, value: tresc) in fragmenty.entries) {
    final dl = p.zarezerwujU32();
    p
      ..bajty(ascii.encode(typ))
      ..utf8Napis(tresc);
    p.wpiszU32(dl, p.dlugosc - dl - 8); // bez pola długości i typu
  }
  return p.wynik();
}

void main() {
  final k = kontener({'NAME': 'kula', 'NOTE': 'zażółć'});
  print('${k.length} B: $k');
}
// Oczekiwane wyjście:
// 30 B: [4, 0, 0, 0, 78, 65, 77, 69, 107, 117, 108, 97, 10, 0, 0, 0, 78, 79, 84, 69, 122, 97, 197, 188, 195, 179, 197, 130, 196, 135]
```

Wynik jest identyczny bajt w bajt. Zysk: nie ma tymczasowych `ByteData(4)` ani osobnej listy z zakodowanym tekstem, a gdyby treść fragmentu składała się z wielu zapisów (np. zagnieżdżonych struktur), łatanie działa bez zmian — liczenie długości z góry już nie.

</details>

### Ćwiczenie 4: Zapis STL (Zadanie)

Napisz `Uint8List zapiszStl(Float32List pozycje)` dla binarnego STL (format z ćwiczenia 4 modułu 3.1: 80 B nagłówka, `u32` liczba trójkątów, rekordy po 50 B: normalna, 3 wierzchołki, `u16` = 0). Normalną policz jako znormalizowany iloczyn wektorowy `(b − a) × (c − a)`; dla trójkąta zdegenerowanego wpisz `(0, 0, 0)`. Rozmiar wyniku jest znany z góry — wykorzystaj to. Sprawdź wynik czytnikiem.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';
import 'package:parsowanie/binarne/pisarz.dart';

Uint8List zapiszStl(Float32List poz) {
  if (poz.length % 9 != 0) throw ArgumentError('potrzeba 9 liczb na trójkąt');
  final n = poz.length ~/ 9;
  final p = PisarzBajtow(pojemnosc: 84 + 50 * n)
    ..bajty(Uint8List(80)) // nagłówek: same zera
    ..u32(n);
  for (var t = 0; t < n; t++) {
    final o = t * 9;
    final (ux, uy, uz) = (poz[o + 3] - poz[o], poz[o + 4] - poz[o + 1], poz[o + 5] - poz[o + 2]);
    final (vx, vy, vz) = (poz[o + 6] - poz[o], poz[o + 7] - poz[o + 1], poz[o + 8] - poz[o + 2]);
    var (nx, ny, nz) = (uy * vz - uz * vy, uz * vx - ux * vz, ux * vy - uy * vx);
    final dl = sqrt(nx * nx + ny * ny + nz * nz);
    (nx, ny, nz) = dl > 0 ? (nx / dl, ny / dl, nz / dl) : (0.0, 0.0, 0.0);
    p
      ..f32(nx)
      ..f32(ny)
      ..f32(nz);
    for (var k = 0; k < 9; k++) {
      p.f32(poz[o + k]);
    }
    p.u16(0);
  }
  assert(p.dlugosc == 84 + 50 * n);
  return p.wynik();
}

void main() {
  final plik = zapiszStl(Float32List.fromList([
    0, 0, 0, 1, 0, 0, 0, 1, 0, // w płaszczyźnie XY → normalna +Z
    0, 0, 0, 0, 0, 1, 1, 0, 0, // w płaszczyźnie XZ → normalna +Y
    1, 1, 1, 2, 2, 2, 3, 3, 3, // zdegenerowany
  ]));
  final c = CzytnikBajtow(plik)..poz = 80;
  final n = c.u32();
  print('${plik.length} B, trójkąty: $n');
  for (var t = 0; t < n; t++) {
    c.poz = 84 + 50 * t;
    print('normalna: ${[c.f32(), c.f32(), c.f32()]}');
  }
}
// Oczekiwane wyjście:
// 234 B, trójkąty: 3
// normalna: [0.0, 0.0, 1.0]
// normalna: [0.0, 1.0, 0.0]
// normalna: [0.0, 0.0, 0.0]
```

Pisarz z dokładną pojemnością nie powiększa bufora ani razu; `wynik()` robi jedną kopię — żeby uniknąć i jej, można zwrócić `p.widok`, bo bufor ma dokładnie właściwy rozmiar. Do pełniejszej kontroli przepuść wynik przez `czytajStl` z modułu 3.1 — sprawdza warunek `84 + 50·n`.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [3.1 Formaty binarne: czytanie](01-formaty-binarne.md) · **Następny moduł:** [4.1 Parsowanie strumieniowe dużych plików](../04-strumienie/01-parsowanie-strumieniowe.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
