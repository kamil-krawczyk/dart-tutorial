---
id: "3.1"
title: "Formaty binarne: czytanie"
difficulty: "advanced"
section: "03-binaria"
prerequisites:
  - "dart:math i dart:typed_data"
  - "Rozszerzenia: extension types"
---

# 3.1 Formaty binarne: czytanie

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [dart:typed_data, `ByteData` i kolejność bajtów](../../01-jezyk/10-standard-library/06-dart-math-typed.md), [Extension types](../../01-jezyk/09-libraries/02-extensions.md), [Rekordy i wzorce](../../01-jezyk/07-records-patterns/01-records-patterns.md)
- **Cele nauki:**
  1. Zbudować czytnik bajtów z kursorem, który sprawdza granice przy każdym odczycie i zgłasza `FormatException` z offsetem.
  2. Czytać typowe elementy formatów: sygnatury, wersje, fragmenty z długością, wyrównanie, liczby o zmiennej długości (LEB128, zigzag), tablice struktur — z widokiem bez kopii, gdy to możliwe.
  3. Przeczytać dwa powszechnie używane formaty graficzne: glTF-Binary (GLB: nagłówek, fragment JSON, fragment BIN, akcesory) i PNG (fragmenty, CRC-32, filtry, zlib).
  4. Bronić się przed złośliwymi danymi: kłamiące długości, ogromne liczniki, przesunięcia poza plik — i sprawdzić to prostym fuzzerem.

---

Podstawy — `ByteData`, `Endian`, widoki i kopie, prosty rekord binarny — są w module [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md). Tutaj budujemy na nich narzędzia do formatów, w których plik sam opisuje swoją strukturę: długości, liczniki, przesunięcia. Każda z tych liczb może kłamać — przez uszkodzenie albo celowo.

Czytnik napisany na poprawnych plikach działa na nich bez zarzutu. Potem trafia na plik ucięty w połowie pobierania albo celowo spreparowany: pole długości obiecuje cztery gigabajty i program próbuje tyle zaalokować, a przesunięcie wskazuje poza bufor i z wnętrza biblioteki wylatuje `RangeError` bez słowa o tym, co było czytane. Czytanie formatu binarnego polega więc w dużej części na sprawdzaniu każdej liczby, zanim się jej uwierzy. W tym module zbudujesz czytnik z kontrolą granic, na nim dekodery dwóch formatów graficznych, GLB i PNG, a na koniec program, który te dekodery atakuje.

---

## 1. Czytnik z kursorem

Kod czytający format binarny bez pomocnika wygląda tak: `d.getUint32(off, Endian.little); off += 4;` powtórzone sto razy, z ręcznym pilnowaniem, czy `off` nie wyszło poza bufor. Każda pomyłka to `RangeError` z głębi `ByteData` (bez informacji, co czytaliśmy) albo — gorzej — cicha błędna wartość. Zamykamy to w klasie `CzytnikBajtow` (plik `lib/binarne/czytnik.dart`). Ma trzy grupy metod: odczyty liczb z kontrolą granic (`wymagaj`, `u8`…`f64`), odczyty bloków i nawigację (`bajty`, `podczytnik`, napisy, `magia`, `wyrownaj`, `skocz`) oraz liczby o zmiennej długości i tablice (`leb128`, `leb128zz`, `f32Lista`). Najpierw wybrane fragmenty, pełny plik — pod nimi.

**Kursor to pole klasy, nie extension type.** Extension type ma jedno pole reprezentacji i nie może trzymać zmiennej pozycji. Extension type nadaje się natomiast na **widok** o stałym układzie (sekcja 3). Czytnik trzyma bajty, widok `ByteData` na te same bajty, kolejność bajtów i pozycję:

```dart nocheck
class CzytnikBajtow {
  CzytnikBajtow(Uint8List bajty, {this.endian = Endian.little})
    : _bajty = bajty,
      _dane = ByteData.sublistView(bajty);

  final Uint8List _bajty;
  final ByteData _dane;
  final Endian endian;

  /// Bieżąca pozycja względem początku tego czytnika.
  int poz = 0;
```

Każdy odczyt zaczyna się od `wymagaj`. **`wymagaj(n)` sprawdza także ujemne `n`.** Długość odczytana jako `i32` albo policzona z różnicy przesunięć może być ujemna, a `Uint8List.sublistView` z ujemną długością rzuciłby `RangeError`. **Każdy błąd to `FormatException`** z offsetem w pliku (metoda `blad`). Kod wywołujący łapie jeden typ wyjątku i dostaje komunikat, który da się pokazać użytkownikowi („akcesor 0 wychodzi poza bufor”), a nie `RangeError (index): Invalid value`:

```dart nocheck
  Never blad(String komunikat, [int? offset]) =>
      throw FormatException(komunikat, _bajty, offset ?? poz);

  /// Sprawdza, że [n] bajtów jest dostępnych. Liczy na `int`, więc ujemne
  /// i absurdalnie duże długości z pliku też są odrzucane.
  void wymagaj(int n, String co) {
    if (n < 0 || n > pozostalo) {
      blad('$co: potrzeba $n B, zostało $pozostalo B');
    }
  }

  int u32() {
    wymagaj(4, 'u32');
    final v = _dane.getUint32(poz, endian);
    poz += 4;
    return v;
  }
```

**`bajty(n)` zwraca widok**, nie kopię, więc koszt nie zależy od rozmiaru bloku. Kopię zrób dopiero, gdy wynik ma przeżyć bufor pliku. Na tym samym widoku stoi `podczytnik`: nowy czytnik, który nie wyjdzie poza swój fragment:

```dart nocheck
  /// Widok (bez kopii) na następne [n] bajtów.
  Uint8List bajty(int n, [String co = 'bajty']) {
    wymagaj(n, co);
    final v = Uint8List.sublistView(_bajty, poz, poz + n);
    poz += n;
    return v;
  }

  /// Podczytnik ograniczony do [n] bajtów — nie wyjdzie poza swój fragment.
  CzytnikBajtow podczytnik(int n, [String co = 'fragment']) =>
      CzytnikBajtow(bajty(n, co), endian: endian);
```

`f32Lista` czyta tablicę `float32`. Gdy dane są wyrównane do 4, a kolejność bajtów zgadza się z procesorem, zwraca widok bez kopii; w przeciwnym razie kopiuje element po elemencie (więcej w podsekcji „Widok czy kopia” w sekcji 3). Liczba elementów jest sprawdzana przed alokacją:

```dart nocheck
  Float32List f32Lista(int n) {
    if (n < 0 || n > pozostalo ~/ 4) blad('f32 × $n: za mało danych');
    final bezwzgledny = _bajty.offsetInBytes + poz;
    if (bezwzgledny % 4 == 0 && endian == Endian.host) {
      final v = _bajty.buffer.asFloat32List(bezwzgledny, n);
      poz += 4 * n;
      return v;
    }
    final wynik = Float32List(n);
    for (var i = 0; i < n; i++) {
      wynik[i] = _dane.getFloat32(poz + 4 * i, endian);
    }
    poz += 4 * n;
    return wynik;
  }
```

<details><summary>Pełny plik: <code>lib/binarne/czytnik.dart</code> (151 linii)</summary>

```dart
// plik: lib/binarne/czytnik.dart
import 'dart:convert';
import 'dart:typed_data';

/// Czytnik bajtów z kursorem. Każdy odczyt sprawdza granice i rzuca
/// [FormatException] z offsetem — nigdy `RangeError` z głębi `ByteData`.
class CzytnikBajtow {
  CzytnikBajtow(Uint8List bajty, {this.endian = Endian.little})
    : _bajty = bajty,
      _dane = ByteData.sublistView(bajty);

  final Uint8List _bajty;
  final ByteData _dane;
  final Endian endian;

  /// Bieżąca pozycja względem początku tego czytnika.
  int poz = 0;

  int get dlugosc => _bajty.length;
  int get pozostalo => _bajty.length - poz;
  bool get naKoncu => poz >= _bajty.length;

  Never blad(String komunikat, [int? offset]) =>
      throw FormatException(komunikat, _bajty, offset ?? poz);

  /// Sprawdza, że [n] bajtów jest dostępnych. Liczy na `int`, więc ujemne
  /// i absurdalnie duże długości z pliku też są odrzucane.
  void wymagaj(int n, String co) {
    if (n < 0 || n > pozostalo) {
      blad('$co: potrzeba $n B, zostało $pozostalo B');
    }
  }

  int u8() {
    wymagaj(1, 'u8');
    return _dane.getUint8(poz++);
  }

  int u16() {
    wymagaj(2, 'u16');
    final v = _dane.getUint16(poz, endian);
    poz += 2;
    return v;
  }

  int u32() {
    wymagaj(4, 'u32');
    final v = _dane.getUint32(poz, endian);
    poz += 4;
    return v;
  }

  int i32() {
    wymagaj(4, 'i32');
    final v = _dane.getInt32(poz, endian);
    poz += 4;
    return v;
  }

  double f32() {
    wymagaj(4, 'f32');
    final v = _dane.getFloat32(poz, endian);
    poz += 4;
    return v;
  }

  double f64() {
    wymagaj(8, 'f64');
    final v = _dane.getFloat64(poz, endian);
    poz += 8;
    return v;
  }

  /// Widok (bez kopii) na następne [n] bajtów.
  Uint8List bajty(int n, [String co = 'bajty']) {
    wymagaj(n, co);
    final v = Uint8List.sublistView(_bajty, poz, poz + n);
    poz += n;
    return v;
  }

  /// Podczytnik ograniczony do [n] bajtów — nie wyjdzie poza swój fragment.
  CzytnikBajtow podczytnik(int n, [String co = 'fragment']) =>
      CzytnikBajtow(bajty(n, co), endian: endian);

  String utf8Napis(int n) => utf8.decode(bajty(n, 'napis'));

  String ascii(int n) => String.fromCharCodes(bajty(n, 'ascii'));

  /// Sprawdza sygnaturę („magię”) pliku.
  void magia(List<int> oczekiwana, String format) {
    final start = poz;
    final jest = bajty(oczekiwana.length, 'sygnatura $format');
    for (var i = 0; i < oczekiwana.length; i++) {
      if (jest[i] != oczekiwana[i]) blad('to nie jest plik $format', start + i);
    }
  }

  /// Przesuwa pozycję do wielokrotności [k] (wyrównanie, np. 4).
  void wyrownaj(int k) {
    final reszta = poz % k;
    if (reszta != 0) bajty(k - reszta, 'dopełnienie');
  }

  /// Bezwzględny skok (np. z tabeli przesunięć) z kontrolą zakresu.
  void skocz(int offset) {
    if (offset < 0 || offset > dlugosc) {
      blad('przesunięcie $offset poza plikiem');
    }
    poz = offset;
  }

  /// Liczba bez znaku w kodowaniu LEB128 (varint): 7 bitów na bajt,
  /// najstarszy bit = „będzie kolejny bajt”.
  int leb128() {
    final start = poz;
    var wynik = 0, przesuniecie = 0;
    while (true) {
      if (przesuniecie > 56) blad('varint dłuższy niż 9 bajtów', start);
      final b = u8();
      wynik |= (b & 0x7F) << przesuniecie;
      if (b & 0x80 == 0) return wynik;
      przesuniecie += 7;
    }
  }

  /// Liczba ze znakiem w kodowaniu zigzag + LEB128 (jak w protobuf):
  /// 0, -1, 1, -2, 2 … → 0, 1, 2, 3, 4 …
  int leb128zz() {
    final u = leb128();
    return (u >>> 1) ^ -(u & 1);
  }

  /// [n] liczb `float32`. Gdy dane są wyrównane do 4 i kolejność bajtów
  /// zgadza się z procesorem — widok bez kopii; w przeciwnym razie kopia.
  Float32List f32Lista(int n) {
    if (n < 0 || n > pozostalo ~/ 4) blad('f32 × $n: za mało danych');
    final bezwzgledny = _bajty.offsetInBytes + poz;
    if (bezwzgledny % 4 == 0 && endian == Endian.host) {
      final v = _bajty.buffer.asFloat32List(bezwzgledny, n);
      poz += 4 * n;
      return v;
    }
    final wynik = Float32List(n);
    for (var i = 0; i < n; i++) {
      wynik[i] = _dane.getFloat32(poz + 4 * i, endian);
    }
    poz += 4 * n;
    return wynik;
  }
}
```

</details>

Zapisz jako `lib/binarne/czytnik.dart`.

### Liczby o zmiennej długości: LEB128 i zigzag

Formaty, które często zapisują małe liczby (indeksy, delty, długości), kodują je w **LEB128** (*Little Endian Base 128*, „varint”): 7 bitów wartości na bajt, najstarszy bit mówi „to nie koniec”. Liczba 300 = `0b1_0010_1100` to dwa bajty: `0xAC` (`0101100` + bit kontynuacji) i `0x02` (`10`). Używają tego m.in. protobuf, WebAssembly, DWARF i wiele kompresji siatek. Liczby ujemne koduje się zwykle **zigzagiem**: 0, -1, 1, -2, 2 → 0, 1, 2, 3, 4, żeby małe ujemne też były krótkie.

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';

void main() {
  final c = CzytnikBajtow(Uint8List.fromList([
    0x00, 0x7F, 0xAC, 0x02, 0xFF, 0xFF, 0x03, // 0, 127, 300, 65535
    0x00, 0x01, 0x02, 0x03, 0xC6, 0x01, // zigzag: 0, -1, 1, -2, 99
    0x80, 0x80, // niedokończony varint
  ]));
  print([for (var i = 0; i < 4; i++) c.leb128()]);
  print([for (var i = 0; i < 5; i++) c.leb128zz()]);
  try {
    c.leb128();
  } on FormatException catch (e) {
    print('${e.message} (offset ${e.offset})');
  }
  // 20 bajtów z ustawionym bitem kontynuacji: bez limitu czytalibyśmy śmieci.
  try {
    CzytnikBajtow(Uint8List(20)..fillRange(0, 20, 0xFF)).leb128();
  } on FormatException catch (e) {
    print('${e.message} (offset ${e.offset})');
  }
}
// Oczekiwane wyjście:
// [0, 127, 300, 65535]
// [0, -1, 1, -2, 99]
// u8: potrzeba 1 B, zostało 0 B (offset 15)
// varint dłuższy niż 9 bajtów (offset 0)
```

> **Pułapka:** varint bez limitu długości to dwa problemy naraz. Przesunięcie `<< 70` w Darcie nie rzuca wyjątku — na natywnej platformie bity wypadają poza 64-bitowy `int`, a wynik jest bezsensowny. A plik złożony z samych bajtów `0xFF` sprawia, że pętla czyta aż do końca bufora. Limit 9 bajtów (63 bity) w `leb128()` usuwa oba. Ma swoją cenę: protobuf zapisuje ujemne `int32` i `int64` (bez zigzaga) na 10 bajtach, więc do czytania takich pól trzeba dopuścić dziesiąty bajt.

---

## 2. Próbki do testów

Żeby przykłady były samodzielne, generujemy małe pliki „na piechotę” — czworościan w GLB i gradient w PNG. Wydajny zapis binarny to temat modułu [3.2](02-zapis-binarny.md); tu potrzebne są tylko poprawne pliki (PNG odczytuje m.in. narzędzie `sips` z macOS). Potrzebne będzie też CRC-32, którym PNG chroni każdy fragment:

```dart
// plik: lib/binarne/crc32.dart
import 'dart:typed_data';

/// CRC-32 (wielomian 0xEDB88320, jak w PNG, ZIP i gzip), tablicowo.
final Uint32List _tablica = () {
  final t = Uint32List(256);
  for (var n = 0; n < 256; n++) {
    var c = n;
    for (var k = 0; k < 8; k++) {
      c = (c & 1) != 0 ? 0xEDB88320 ^ (c >>> 1) : c >>> 1;
    }
    t[n] = c;
  }
  return t;
}();

/// Aktualizuje CRC o kolejne bajty; zacznij od `crc32(dane)`, kontynuuj
/// przez `crc32(kolejne, poprzedni)`.
int crc32(List<int> dane, [int poprzedni = 0]) {
  var c = poprzedni ^ 0xFFFFFFFF;
  for (final b in dane) {
    c = _tablica[(c ^ b) & 0xFF] ^ (c >>> 8);
  }
  return c ^ 0xFFFFFFFF;
}
```

```dart
// plik: lib/binarne/probki.dart
import 'dart:convert';
import 'dart:io' show ZLibCodec;
import 'dart:typed_data';

import 'crc32.dart';

/// Minimalny GLB: czworościan (4 wierzchołki, 4 trójkąty). Pisany „na piechotę”
/// przez ByteData — porządny zapis binarny pokazuje moduł 3.2.
Uint8List probkaGlb() {
  final pozycje = Float32List.fromList([0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0, 1]);
  final indeksy = Uint16List.fromList([0, 2, 1, 0, 1, 3, 0, 3, 2, 1, 2, 3]);
  final bin = BytesBuilder()
    ..add(pozycje.buffer.asUint8List())
    ..add(indeksy.buffer.asUint8List()); // 48 + 24 = 72 B (wyrównane do 4)
  final json = utf8.encode(
    jsonEncode({
      'asset': {'version': '2.0'},
      'buffers': [
        {'byteLength': 72},
      ],
      'bufferViews': [
        {'buffer': 0, 'byteOffset': 0, 'byteLength': 48},
        {'buffer': 0, 'byteOffset': 48, 'byteLength': 24},
      ],
      'accessors': [
        {'bufferView': 0, 'componentType': 5126, 'count': 4, 'type': 'VEC3'},
        {'bufferView': 1, 'componentType': 5123, 'count': 12, 'type': 'SCALAR'},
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
    }),
  );
  final jsonDl = (json.length + 3) & ~3; // dopełnienie spacjami do 4
  final calosc = ByteData(12 + 8 + jsonDl + 8 + 72);
  calosc
    ..setUint32(0, 0x46546C67, Endian.little) // "glTF"
    ..setUint32(4, 2, Endian.little)
    ..setUint32(8, calosc.lengthInBytes, Endian.little)
    ..setUint32(12, jsonDl, Endian.little)
    ..setUint32(16, 0x4E4F534A, Endian.little); // "JSON"
  final b = calosc.buffer.asUint8List();
  b.setAll(20, json);
  b.fillRange(20 + json.length, 20 + jsonDl, 0x20);
  calosc
    ..setUint32(20 + jsonDl, 72, Endian.little)
    ..setUint32(24 + jsonDl, 0x004E4942, Endian.little); // "BIN\0"
  b.setAll(28 + jsonDl, bin.takeBytes());
  return b;
}

/// Minimalny PNG RGBA 8-bit: gradient [szer]×[wys], filtr 0 we wszystkich wierszach.
Uint8List probkaPng(int szer, int wys) {
  final surowe = BytesBuilder();
  for (var y = 0; y < wys; y++) {
    surowe.addByte(0); // typ filtra: None
    for (var x = 0; x < szer; x++) {
      surowe.add([x * 255 ~/ (szer - 1), y * 255 ~/ (wys - 1), 128, 255]);
    }
  }
  Uint8List fragment(String typ, List<int> dane) {
    final typIDane = [...ascii.encode(typ), ...dane];
    final d = ByteData(12 + dane.length)..setUint32(0, dane.length);
    final b = d.buffer.asUint8List()..setAll(4, typIDane);
    d.setUint32(8 + dane.length, crc32(typIDane));
    return b;
  }

  final ihdr = ByteData(13)
    ..setUint32(0, szer)
    ..setUint32(4, wys)
    ..setUint8(8, 8) // głębia
    ..setUint8(9, 6); // RGBA; kompresja, filtr, przeplot = 0
  return (BytesBuilder()
        ..add([0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A])
        ..add(fragment('IHDR', ihdr.buffer.asUint8List()))
        ..add(fragment('IDAT', ZLibCodec().encode(surowe.takeBytes())))
        ..add(fragment('IEND', [])))
      .takeBytes();
}
```

Zapisz jako `lib/binarne/crc32.dart` i `lib/binarne/probki.dart`. Kontrolna wartość CRC-32 dla `"123456789"` to `cbf43926` — warto ją mieć w teście, bo pomylenie wielomianu albo zapomnienie końcowego `^ 0xFFFFFFFF` daje sumy, które „wyglądają dobrze”.

---

## 3. glTF-Binary (GLB)

glTF to standardowy format wymiany scen 3D (Khronos). Wersja binarna, GLB, to jeden plik:

```text
nagłówek (12 B):  magia "glTF" | wersja u32 = 2 | długość całego pliku u32
fragment JSON:    długość u32 | typ "JSON" | JSON (UTF-8), dopełniony spacjami do 4 B
fragment BIN:     długość u32 | typ "BIN\0" | dane binarne, dopełnione zerami do 4 B
```

Wszystkie liczby są little-endian. JSON opisuje, **gdzie** w bloku BIN leżą dane: `accessors` (typ, liczba elementów) wskazują na `bufferViews` (przesunięcie i długość w buforze). Czytnik musi więc połączyć dwa światy: binarny kontener i strukturę JSON — i każdą liczbę z JSON-a potraktować tak samo podejrzliwie jak bajty.

```mermaid
flowchart LR
    M["meshes[0]<br/>.primitives[0]"] -->|"POSITION / indices<br/>= nr akcesora"| A["accessors[nr]<br/>componentType, count, type"]
    A -->|bufferView| V["bufferViews[w]<br/>byteOffset, byteLength"]
    V -->|"przesunięcie<br/>+ długość"| B["fragment BIN<br/>(bajty)"]
    B --> L["typowana lista<br/>Float32List, Uint16List…"]
```

Plik `lib/binarne/glb.dart` ma dwie główne funkcje. `czytajGlb` sprawdza nagłówek, przechodzi przez fragmenty, w JSON-ie znajduje pierwszy prymityw siatki i sprawdza indeksy. `_akcesor` przechodzi ścieżkę z diagramu: od numeru akcesora do typowanej listy, z walidacją liczb. Fragmenty po kolei:

**`NaglowekGlb` to extension type nad `ByteData`** — nazwane gettery (`wersja`, `dlugosc`) bez żadnej alokacji ani kopiowania. Do tego extension type pasuje najlepiej: struktura o stałym układzie, czytana spod stałych przesunięć.

```dart nocheck
extension type NaglowekGlb(ByteData _d) {
  int get magia => _d.getUint32(0, Endian.little);
  int get wersja => _d.getUint32(4, Endian.little);
  int get dlugosc => _d.getUint32(8, Endian.little);
}
```

**Nieznane fragmenty są pomijane.** Specyfikacja glTF pozwala na fragmenty rozszerzeń — czytnik, który rzuca błąd na nieznany typ, łamie zgodność w przód. Długość fragmentu przechodzi przez `c.bajty`, więc kłamiąca długość kończy się `FormatException`, a po każdym fragmencie kursor jest wyrównywany do 4:

```dart nocheck
  // Fragmenty (chunks): [długość u32][typ u32][dane], dane wyrównane do 4.
  Map<String, Object?>? json;
  Uint8List? bin;
  while (!c.naKoncu) {
    final dlugosc = c.u32();
    final typ = c.u32();
    final dane = c.bajty(dlugosc, 'fragment');
    switch (typ) {
      case _typJson when json == null:
        final w = jsonDecode(utf8.decode(dane));
        if (w is! Map<String, Object?>) c.blad('JSON GLB musi być obiektem');
        json = w;
      case _typBin when bin == null:
        bin = dane;
      default: // nieznane fragmenty wolno (i trzeba) pomijać
    }
    c.wyrownaj(4);
  }
```

**Wzorce map z rekordami** (`{'meshes': [{'primitives': [final Map p, ...]}, ...]}`) walidują strukturę JSON-a i wyciągają wartości jednym `switch` — temat modułu [10.5, część 1](../../01-jezyk/10-standard-library/05-dart-convert.md) w praktyce. Gdy struktura nie pasuje, gałąź `_` zgłasza błąd:

```dart nocheck
  // Ścieżka: meshes[0].primitives[0] → accessor → bufferView → bajty.
  final prymityw = switch (json) {
    {'meshes': [{'primitives': [final Map<String, Object?> p, ...]}, ...]} => p,
    _ => c.blad('brak meshes[0].primitives[0]'),
  };
  final pozycje = switch (prymityw) {
    {'attributes': {'POSITION': final int a}} => _akcesor(json, binarne, a, c),
    _ => c.blad('prymityw bez atrybutu POSITION'),
  };
```

**Indeksy sprawdzamy względem liczby wierzchołków.** Indeks spoza zakresu to w Darcie `RangeError` przy dostępie do listy, ale w aplikacji graficznej ten bufor trafi do GPU — tam to odczyt poza buforem, z niezdefiniowanymi skutkami.

```dart nocheck
  for (final i in indeksy) {
    if (i >= pozycje.length ~/ 3) {
      c.blad('indeks $i poza zakresem wierzchołków');
    }
  }
```

**Granice przed alokacją.** W `_akcesor` `count` z JSON-a mnożymy przez rozmiar elementu i sprawdzamy względem widoku i bloku BIN, zanim powstanie jakakolwiek lista:

```dart nocheck
  final przesAkcesora = przesuniecie(akcesor);
  // Najpierw granice, dopiero potem alokacja — złośliwe `count` nie zaalokuje
  // gigabajtów. Odejmowanie i `liczba > dlWidoku` chronią przed przepełnieniem.
  final bajtow = liczba * skladowe * rozmiar;
  if (przesWidoku < 0 ||
      dlWidoku < 0 ||
      dlWidoku > bin.length - przesWidoku ||
      przesAkcesora < 0 ||
      liczba < 0 ||
      liczba > dlWidoku ||
      przesAkcesora > dlWidoku - bajtow) {
    c.blad(
      'akcesor $nr wychodzi poza bufor ($bajtow B od $przesAkcesora '
      'w widoku $dlWidoku B, BIN ma ${bin.length} B)',
    );
  }
```

<details><summary>Pełny plik: <code>lib/binarne/glb.dart</code> (174 linie)</summary>

```dart
// plik: lib/binarne/glb.dart
import 'dart:convert';
import 'dart:typed_data';

import 'czytnik.dart';

/// Siatka z pliku glTF-Binary (GLB): pozycje i indeksy gotowe dla GPU.
class SiatkaGlb {
  SiatkaGlb(this.pozycje, this.indeksy, this.json);
  final Float32List pozycje; // x, y, z, x, y, z, ...
  final Uint32List indeksy;
  final Map<String, Object?> json;
}

const _magiaGlb = [0x67, 0x6C, 0x54, 0x46]; // "glTF"
const _typJson = 0x4E4F534A; // "JSON" jako u32 little-endian
const _typBin = 0x004E4942; // "BIN\0"

/// Zerokosztowy widok nagłówka GLB (12 bajtów) — extension type nad ByteData.
extension type NaglowekGlb(ByteData _d) {
  int get magia => _d.getUint32(0, Endian.little);
  int get wersja => _d.getUint32(4, Endian.little);
  int get dlugosc => _d.getUint32(8, Endian.little);
}

SiatkaGlb czytajGlb(Uint8List plik) {
  final c = CzytnikBajtow(plik); // glTF jest little-endian
  if (plik.length < 12) c.blad('plik krótszy niż nagłówek GLB');
  final naglowek = NaglowekGlb(ByteData.sublistView(plik, 0, 12));
  c.magia(_magiaGlb, 'GLB');
  if (naglowek.wersja != 2) {
    c.blad('nieobsługiwana wersja GLB: ${naglowek.wersja}', 4);
  }
  if (naglowek.dlugosc != plik.length) {
    c.blad('nagłówek mówi ${naglowek.dlugosc} B, plik ma ${plik.length} B', 8);
  }
  c.poz = 12;

  // Fragmenty (chunks): [długość u32][typ u32][dane], dane wyrównane do 4.
  Map<String, Object?>? json;
  Uint8List? bin;
  while (!c.naKoncu) {
    final dlugosc = c.u32();
    final typ = c.u32();
    final dane = c.bajty(dlugosc, 'fragment');
    switch (typ) {
      case _typJson when json == null:
        final w = jsonDecode(utf8.decode(dane));
        if (w is! Map<String, Object?>) c.blad('JSON GLB musi być obiektem');
        json = w;
      case _typBin when bin == null:
        bin = dane;
      default: // nieznane fragmenty wolno (i trzeba) pomijać
    }
    c.wyrownaj(4);
  }
  if (json == null) c.blad('brak fragmentu JSON');
  final binarne = bin ?? Uint8List(0);

  // Ścieżka: meshes[0].primitives[0] → accessor → bufferView → bajty.
  final prymityw = switch (json) {
    {'meshes': [{'primitives': [final Map<String, Object?> p, ...]}, ...]} => p,
    _ => c.blad('brak meshes[0].primitives[0]'),
  };
  final pozycje = switch (prymityw) {
    {'attributes': {'POSITION': final int a}} => _akcesor(json, binarne, a, c),
    _ => c.blad('prymityw bez atrybutu POSITION'),
  };
  if (pozycje is! Float32List) c.blad('POSITION musi być typu float');
  final indeksy = switch (prymityw) {
    {'indices': final int a} => switch (_akcesor(json, binarne, a, c)) {
      final Uint32List u => u,
      final Uint16List u => Uint32List.fromList(u),
      _ => c.blad('nieobsługiwany typ indeksów'),
    },
    _ => Uint32List.fromList([for (var i = 0; i < pozycje.length ~/ 3; i++) i]),
  };
  for (final i in indeksy) {
    if (i >= pozycje.length ~/ 3) {
      c.blad('indeks $i poza zakresem wierzchołków');
    }
  }
  return SiatkaGlb(pozycje, indeksy, json);
}

/// Odczyt akcesora glTF z pełną walidacją zakresów.
TypedData _akcesor(
  Map<String, Object?> json,
  Uint8List bin,
  int nr,
  CzytnikBajtow c,
) {
  int przesuniecie(Map<String, Object?> m) => switch (m['byteOffset']) {
    null => 0,
    final int o => o,
    final inne => c.blad('byteOffset musi być liczbą całkowitą, jest $inne'),
  };
  final (akcesor, widok) = switch (json) {
    {'accessors': final List<Object?> a, 'bufferViews': final List<Object?> v}
        when nr >= 0 && nr < a.length =>
      switch (a[nr]) {
        {'bufferView': final int w} && final Map<String, Object?> m
            when w >= 0 && w < v.length =>
          (m, v[w]),
        _ => c.blad('akcesor $nr: zły bufferView'),
      },
    _ => c.blad('brak akcesora $nr'),
  };
  final (int przesWidoku, int dlWidoku) = switch (widok) {
    {'byteLength': final int l} && final Map<String, Object?> m => (
      przesuniecie(m),
      l,
    ),
    _ => c.blad('bufferView bez byteLength'),
  };
  if (widok case {'byteStride': final int s} when s != 0) {
    c.blad(
      'przeplatane bufory (byteStride=$s) nieobsługiwane w tym przykładzie',
    );
  }
  final (typKomponentu, liczba, skladowe) = switch (akcesor) {
    {
      'componentType': final int t,
      'count': final int n,
      'type': final String typ,
    } =>
      (
        t,
        n,
        switch (typ) {
          'SCALAR' => 1,
          'VEC2' => 2,
          'VEC3' => 3,
          'VEC4' => 4,
          _ => c.blad('nieobsługiwany typ akcesora $typ'),
        },
      ),
    _ => c.blad('akcesor $nr: brak componentType/count/type'),
  };
  final rozmiar = switch (typKomponentu) {
    5126 || 5125 => 4, // FLOAT, UNSIGNED_INT
    5123 => 2, // UNSIGNED_SHORT
    _ => c.blad('nieobsługiwany componentType $typKomponentu'),
  };
  final przesAkcesora = przesuniecie(akcesor);
  // Najpierw granice, dopiero potem alokacja — złośliwe `count` nie zaalokuje
  // gigabajtów. Odejmowanie i `liczba > dlWidoku` chronią przed przepełnieniem.
  final bajtow = liczba * skladowe * rozmiar;
  if (przesWidoku < 0 ||
      dlWidoku < 0 ||
      dlWidoku > bin.length - przesWidoku ||
      przesAkcesora < 0 ||
      liczba < 0 ||
      liczba > dlWidoku ||
      przesAkcesora > dlWidoku - bajtow) {
    c.blad(
      'akcesor $nr wychodzi poza bufor ($bajtow B od $przesAkcesora '
      'w widoku $dlWidoku B, BIN ma ${bin.length} B)',
    );
  }
  final dane = CzytnikBajtow(
    Uint8List.sublistView(
      bin,
      przesWidoku + przesAkcesora,
      przesWidoku + przesAkcesora + bajtow,
    ),
  );
  final n = liczba * skladowe;
  return switch (typKomponentu) {
    5126 => dane.f32Lista(n),
    5125 => Uint32List.fromList([for (var i = 0; i < n; i++) dane.u32()]),
    _ => Uint16List.fromList([for (var i = 0; i < n; i++) dane.u16()]),
  };
}
```

</details>

Zapisz jako `lib/binarne/glb.dart`.

```dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:parsowanie/binarne/glb.dart';
import 'package:parsowanie/binarne/probki.dart';

void main() {
  final plik = probkaGlb();
  final n = NaglowekGlb(ByteData.sublistView(plik, 0, 12));
  print('magia 0x${n.magia.toRadixString(16)}, wersja ${n.wersja}, '
      'długość ${n.dlugosc} B (plik: ${plik.length} B)');

  final siatka = czytajGlb(plik);
  print('wierzchołków: ${siatka.pozycje.length ~/ 3}, trójkątów: ${siatka.indeksy.length ~/ 3}');
  print('pozycje: ${siatka.pozycje}');
  print('indeksy: ${siatka.indeksy}');
  print('pozycje to widok na plik: ${siatka.pozycje.buffer == plik.buffer}');

  // Złośliwy plik: w JSON-ie "count":4 → "count":9 (ta sama długość bajtów).
  final zly = Uint8List.fromList(plik);
  final json = utf8.decode(zly.sublist(20, 20 + 400), allowMalformed: true);
  final i = 20 + json.indexOf('"count":4');
  zly[i + 8] = 0x39; // '9'
  try {
    czytajGlb(zly);
  } on FormatException catch (e) {
    print('odrzucono: ${e.message}');
  }
}
// Oczekiwane wyjście:
// magia 0x46546c67, wersja 2, długość 476 B (plik: 476 B)
// wierzchołków: 4, trójkątów: 4
// pozycje: [0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]
// indeksy: [0, 2, 1, 0, 1, 3, 0, 3, 2, 1, 2, 3]
// pozycje to widok na plik: true
// odrzucono: akcesor 0 wychodzi poza bufor (108 B od 0 w widoku 48 B, BIN ma 72 B)
```

Pozycje są **widokiem** na bajty pliku (ten sam `ByteBuffer`) — dane były wyrównane do 4 i little-endian, jak procesor, więc `f32Lista` nie kopiowała niczego. Dla siatki z milionem wierzchołków to 12 MB, których nie trzeba przepisywać. Indeksy `u16` zostały rozszerzone do `Uint32List`, bo tak wygodniej dalej — to świadoma kopia.

> **W aplikacji graficznej:** widok bez kopii ma cenę — trzyma przy życiu cały bufor pliku (moduł [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md), „`.buffer` to cały bufor”). Jeśli z 200-megabajtowego GLB bierzesz jedną małą siatkę, zrób `Float32List.fromList(widok)` i pozwól GC zwolnić plik. Jeśli bierzesz prawie wszystko, zostań przy widoku.

> **Pułapka:** `identical(widok.buffer, plik.buffer)` zwraca `false`, nawet gdy widok dzieli pamięć z plikiem — getter `.buffer` w maszynie wirtualnej Darta tworzy za każdym razem nowy obiekt-opakowanie (`identical(a.buffer, a.buffer)` to też `false`). Do sprawdzania współdzielenia służy `==`, które `ByteBuffer` porównuje po pamięci pod spodem.

### Widok czy kopia: wyrównanie

`ByteBuffer.asFloat32List(offset, n)` wymaga, żeby `offset` był wielokrotnością 4. Plik w pamięci jest wyrównany, ale fragment wycięty z niego pod nieparzystym przesunięciem — już nie. `f32Lista` sprawdza to i w razie potrzeby kopiuje element po elemencie:

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';

void main() {
  final bufor = Uint8List(4 + 12);
  ByteData.sublistView(bufor)
    ..setFloat32(4, 1.5, Endian.little)
    ..setFloat32(8, -2, Endian.little)
    ..setFloat32(12, 0.25, Endian.little);

  final wyrownany = CzytnikBajtow(bufor)..poz = 4;
  final a = wyrownany.f32Lista(3);
  print('$a widok: ${a.buffer == bufor.buffer}');

  // Ten sam blok, ale bufor zaczyna się o 1 bajt wcześniej → offset nieparzysty.
  final przesuniety = Uint8List(17)..setRange(5, 17, bufor, 4);
  final b = (CzytnikBajtow(Uint8List.sublistView(przesuniety, 1))..poz = 4).f32Lista(3);
  print('$b widok: ${b.buffer == przesuniety.buffer}');

  // Big-endian: zawsze kopia z zamianą kolejności bajtów.
  final be = ByteData(8)..setFloat32(0, 3.5)..setFloat32(4, 7);
  print(CzytnikBajtow(be.buffer.asUint8List(), endian: Endian.big).f32Lista(2));
}
// Oczekiwane wyjście:
// [1.5, -2.0, 0.25] widok: true
// [1.5, -2.0, 0.25] widok: false
// [3.5, 7.0]
```

---

## 4. PNG

PNG to sygnatura 8 bajtów i ciąg fragmentów: `długość u32 BE | typ (4 znaki ASCII) | dane | CRC-32 z typu i danych`. Pierwszy fragment to `IHDR` (wymiary, głębia, typ koloru), dane obrazu leżą w jednym lub wielu `IDAT` (skompresowane zlib), ostatni to `IEND`. Przed kompresją każdy wiersz pikseli jest poprzedzony bajtem **filtra** (0–4), który zamienia piksele na różnice względem sąsiadów — lepiej się kompresują. Dekoder musi filtry odwrócić.

Plik `lib/binarne/png.dart` ma dwie warstwy. Generator `fragmentyPng` tnie plik na fragmenty i sprawdza ich CRC. `dekodujPng` zbiera z nich `IHDR` i `IDAT`, rozpakowuje dane zlib i odwraca filtry wierszy (z pomocniczą funkcją `_paeth`). Fragmenty po kolei:

**`fragmentyPng` to generator `sync*`** (moduł [3.4, część 1](../../01-jezyk/03-functions/04-generators.md)) — przechodzi przez plik leniwie. Narzędzie, które chce tylko wymiarów, zatrzyma się po `IHDR` i nie dotknie reszty pliku. **CRC sprawdzamy dla każdego fragmentu.** To wykrywa przypadkowe uszkodzenia, zanim zlib dostanie śmieci. Przed złośliwym plikiem nie chroni: atakujący policzy poprawną sumę.

```dart nocheck
Iterable<FragmentPng> fragmentyPng(Uint8List plik) sync* {
  final c = CzytnikBajtow(plik, endian: Endian.big); // PNG jest big-endian
  c.magia(sygnaturaPng, 'PNG');
  while (true) {
    final offset = c.poz;
    final dlugosc = c.u32();
    if (dlugosc > 0x7FFFFFFF) {
      c.blad('długość fragmentu > 2^31-1', offset);
    }
    final typIDane = c.bajty(4 + dlugosc, 'fragment');
    final zapisaneCrc = c.u32();
    if (crc32(typIDane) != zapisaneCrc) {
      c.blad('zła suma CRC fragmentu', offset);
    }
    final typ = String.fromCharCodes(typIDane, 0, 4);
    yield (typ: typ, dane: Uint8List.sublistView(typIDane, 4), offset: offset);
    if (typ == 'IEND') return;
  }
}
```

**`maksPikseli`**: kilkudziesięciobajtowy plik może zadeklarować obraz 65535×65535 (16 GB RGBA). Wymiary z nagłówka trzeba ograniczyć, zanim zaalokuje się bufor. To samo dotyczy samego zlib: mały `IDAT` może rozpakować się do gigabajtów („bomba dekompresyjna”). Tu `ZLibCodec().decode` rozpakowuje całość, a dopiero potem porównujemy rozmiar — produkcyjny dekoder powinien dekompresować strumieniowo z limitem. Samo sprawdzenie wymiarów też ma lukę: dla skrajnych wartości iloczyn `szer * wys` przepełnia `int`. Znajdzie ją fuzzer w ćwiczeniu 4 modułu [5.1](../05-testowanie/01-testowanie-parserow.md).

```dart nocheck
        // Ochrona przed „bombą”: wymiary z nagłówka decydują o alokacji.
        if (szer == 0 || wys == 0 || szer * wys > maksPikseli) {
          c.blad('niedozwolone wymiary $szer×$wys', f.offset);
        }
```

```dart nocheck
  final surowe = ZLibCodec().decode(idat.takeBytes()) as Uint8List;
  final bpp = kanaly, wiersz = szer * kanaly;
  if (surowe.length != wys * (wiersz + 1)) {
    throw FormatException(
      'IDAT: ${surowe.length} B zamiast ${wys * (wiersz + 1)} B',
    );
  }
```

**Filtry działają na bajtach, nie pikselach** — „lewy sąsiad” to bajt o `bpp` wcześniej. Arytmetyka modulo 256 (`& 0xFF`). Filtry są odwracane w miejscu, na buforze `surowe`, więc „górny” sąsiad to już odfiltrowany poprzedni wiersz:

```dart nocheck
    for (var i = 0; i < wiersz; i++) {
      final a = i >= bpp ? surowe[biez + i - bpp] : 0; // lewy
      final b = y > 0 ? surowe[poprz + i] : 0; // górny
      final cc = (y > 0 && i >= bpp)
          ? surowe[poprz + i - bpp]
          : 0; // lewy-górny
      final x = surowe[biez + i];
      surowe[biez + i] =
          switch (typFiltra) {
            0 => x,
            1 => x + a,
            2 => x + b,
            3 => x + ((a + b) >> 1),
            4 => x + _paeth(a, b, cc),
            _ => throw FormatException(
              'zły typ filtra $typFiltra w wierszu $y',
            ),
          } &
          0xFF;
    }
```

<details><summary>Pełny plik: <code>lib/binarne/png.dart</code> (128 linii)</summary>

```dart
// plik: lib/binarne/png.dart
import 'dart:io' show ZLibCodec;
import 'dart:typed_data';

import 'crc32.dart';
import 'czytnik.dart';

class ObrazRgba {
  ObrazRgba(this.szerokosc, this.wysokosc, this.piksele);
  final int szerokosc, wysokosc;
  final Uint8List piksele; // RGBA, 4 bajty na piksel, wiersz po wierszu
}

const sygnaturaPng = [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A];

/// Fragment PNG: typ, dane (widok) i offset w pliku.
typedef FragmentPng = ({String typ, Uint8List dane, int offset});

/// Przechodzi przez fragmenty PNG i sprawdza CRC każdego z nich.
Iterable<FragmentPng> fragmentyPng(Uint8List plik) sync* {
  final c = CzytnikBajtow(plik, endian: Endian.big); // PNG jest big-endian
  c.magia(sygnaturaPng, 'PNG');
  while (true) {
    final offset = c.poz;
    final dlugosc = c.u32();
    if (dlugosc > 0x7FFFFFFF) {
      c.blad('długość fragmentu > 2^31-1', offset);
    }
    final typIDane = c.bajty(4 + dlugosc, 'fragment');
    final zapisaneCrc = c.u32();
    if (crc32(typIDane) != zapisaneCrc) {
      c.blad('zła suma CRC fragmentu', offset);
    }
    final typ = String.fromCharCodes(typIDane, 0, 4);
    yield (typ: typ, dane: Uint8List.sublistView(typIDane, 4), offset: offset);
    if (typ == 'IEND') return;
  }
}

/// Dekoder PNG: 8 bitów na kanał, typ koloru 2 (RGB) lub 6 (RGBA), bez przeplotu.
ObrazRgba dekodujPng(Uint8List plik, {int maksPikseli = 1 << 26}) {
  int? szer, wys, kanaly;
  final idat = BytesBuilder(copy: false);
  for (final f in fragmentyPng(plik)) {
    switch (f.typ) {
      case 'IHDR':
        final c = CzytnikBajtow(f.dane, endian: Endian.big);
        szer = c.u32();
        wys = c.u32();
        final (glebia, typKoloru) = (c.u8(), c.u8());
        final (kompresja, filtr, przeplot) = (c.u8(), c.u8(), c.u8());
        if (glebia != 8 || kompresja != 0 || filtr != 0 || przeplot != 0) {
          c.blad(
            'nieobsługiwany wariant PNG (głębia $glebia, przeplot $przeplot)',
            f.offset,
          );
        }
        kanaly = switch (typKoloru) {
          2 => 3,
          6 => 4,
          _ => c.blad('nieobsługiwany typ koloru $typKoloru', f.offset),
        };
        // Ochrona przed „bombą”: wymiary z nagłówka decydują o alokacji.
        if (szer == 0 || wys == 0 || szer * wys > maksPikseli) {
          c.blad('niedozwolone wymiary $szer×$wys', f.offset);
        }
      case 'IDAT':
        idat.add(f.dane);
      default:
      // tEXt, gAMA, pHYs... — pomijamy. Fragmenty krytyczne (wielka
      // pierwsza litera) inne niż IHDR/IDAT/IEND/PLTE powinny być błędem.
    }
  }
  if (szer == null || wys == null || kanaly == null) {
    throw const FormatException('brak IHDR');
  }
  final surowe = ZLibCodec().decode(idat.takeBytes()) as Uint8List;
  final bpp = kanaly, wiersz = szer * kanaly;
  if (surowe.length != wys * (wiersz + 1)) {
    throw FormatException(
      'IDAT: ${surowe.length} B zamiast ${wys * (wiersz + 1)} B',
    );
  }

  // Odwracanie filtrów wiersz po wierszu (w miejscu, na buforze `surowe`).
  final wynik = Uint8List(szer * wys * 4);
  for (var y = 0; y < wys; y++) {
    final p = y * (wiersz + 1); // bajt typu filtra
    final typFiltra = surowe[p];
    final biez = p + 1,
        poprz = biez - (wiersz + 1); // poprzedni wiersz (bez filtra)
    for (var i = 0; i < wiersz; i++) {
      final a = i >= bpp ? surowe[biez + i - bpp] : 0; // lewy
      final b = y > 0 ? surowe[poprz + i] : 0; // górny
      final cc = (y > 0 && i >= bpp)
          ? surowe[poprz + i - bpp]
          : 0; // lewy-górny
      final x = surowe[biez + i];
      surowe[biez + i] =
          switch (typFiltra) {
            0 => x,
            1 => x + a,
            2 => x + b,
            3 => x + ((a + b) >> 1),
            4 => x + _paeth(a, b, cc),
            _ => throw FormatException(
              'zły typ filtra $typFiltra w wierszu $y',
            ),
          } &
          0xFF;
    }
    for (var px = 0; px < szer; px++) {
      final z = biez + px * kanaly, d = (y * szer + px) * 4;
      wynik[d] = surowe[z];
      wynik[d + 1] = surowe[z + 1];
      wynik[d + 2] = surowe[z + 2];
      wynik[d + 3] = kanaly == 4 ? surowe[z + 3] : 255;
    }
  }
  return ObrazRgba(szer, wys, wynik);
}

int _paeth(int a, int b, int c) {
  final p = a + b - c;
  final pa = (p - a).abs(), pb = (p - b).abs(), pc = (p - c).abs();
  if (pa <= pb && pa <= pc) return a;
  return pb <= pc ? b : c;
}
```

</details>

Zapisz jako `lib/binarne/png.dart`.

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/png.dart';
import 'package:parsowanie/binarne/probki.dart';

void main() {
  final plik = probkaPng(4, 3);
  for (final f in fragmentyPng(plik)) {
    print('${f.typ} @${f.offset}: ${f.dane.length} B');
  }
  final obraz = dekodujPng(plik);
  print('${obraz.szerokosc}×${obraz.wysokosc}, pierwszy wiersz RGBA:');
  print(obraz.piksele.sublist(0, 16));

  // Uszkodzenie jednego bajtu danych IHDR → CRC się nie zgadza.
  final zly = Uint8List.fromList(plik)..[18] ^= 0x01;
  try {
    dekodujPng(zly);
  } on FormatException catch (e) {
    print('${e.message} (offset ${e.offset})');
  }
}
// Oczekiwane wyjście:
// IHDR @8: 13 B
// IDAT @33: 41 B
// IEND @86: 0 B
// 4×3, pierwszy wiersz RGBA:
// [0, 0, 128, 255, 85, 0, 128, 255, 170, 0, 128, 255, 255, 0, 128, 255]
// zła suma CRC fragmentu (offset 8)
```

Dekoder jest sprawdzony także na pliku z innego programu: ikonie wyeksportowanej do PNG przez `sips` (narzędzie wbudowane w macOS), która używa filtrów 0, 1, 2 i 4 oraz fragmentów `gAMA`, `cHRM`, `eXIf`, `pHYs`, `iTXt`. Suma CRC-32 zdekodowanych pikseli zgodziła się z niezależnym dekoderem napisanym w Pythonie (`df219e70` dla obu). Taki test różnicowy z obcą implementacją wykrywa błędy, które powtórzyłyby się we własnym koderze i dekoderze.

```console
$ sips -s format png -z 48 64 /System/Library/CoreServices/CoreTypes.bundle/Contents/Resources/GenericFolderIcon.icns --out ikona.png
$ dart run bin/png_info.dart ikona.png
64x48 crc=df219e70
```

(`bin/png_info.dart` wywołuje `dekodujPng(File(args[0]).readAsBytesSync())` i wypisuje wymiary oraz `crc32(obraz.piksele)`).

Ten sam test zrobisz na macOS i na Linuksie z ImageMagick (`nix-shell -p imagemagick` albo pakiet systemowy). Wbudowany obraz `rose:` zapisany jako PNG to plik RGB bez kanału alfa (typ koloru 2), z filtrami 1–4 — także filtrem średniej, którego w ikonie z `sips` nie było. ImageMagick jest tu też niezależnym dekoderem: surowe piksele RGBA, które z niego wyciągamy, mają tę samą sumę CRC-32 co wynik naszego dekodera:

```console
$ magick rose: -resize '64x48!' roza.png
$ dart run bin/png_info.dart roza.png
64x48 crc=e547b842
$ magick roza.png -depth 8 rgba:roza.rgba
$ python3 -c "import zlib; print('%08x' % zlib.crc32(open('roza.rgba','rb').read()))"
e547b842
```

---

## 5. Złośliwe dane: mini-fuzzer

Jak sprawdzić, że czytnik **zawsze** kończy się albo wynikiem, albo `FormatException` — i nigdy `RangeError`, `TypeError`, zawieszeniem czy alokacją gigabajtów? Można go zaatakować automatycznie. Bierzemy poprawny plik, ucinamy go na każdej możliwej długości i losowo psujemy bajty; liczymy, jakie wyjątki wychodzą na zewnątrz.

```dart
import 'dart:math';
import 'dart:typed_data';

import 'package:parsowanie/binarne/glb.dart';
import 'package:parsowanie/binarne/probki.dart';

void main() {
  final wzor = probkaGlb();
  final r = Random(1);
  final typy = <String, int>{};
  void sprobuj(Uint8List dane) {
    try {
      czytajGlb(dane);
      typy.update('poprawny', (n) => n + 1, ifAbsent: () => 1);
    } on FormatException {
      typy.update('FormatException', (n) => n + 1, ifAbsent: () => 1);
    } catch (e) {
      typy.update('${e.runtimeType}', (n) => n + 1, ifAbsent: () => 1);
    }
  }

  // 1. Każde możliwe ucięcie pliku.
  for (var n = 0; n < wzor.length; n++) {
    sprobuj(Uint8List.sublistView(wzor, 0, n));
  }
  // 2. Losowe zmiany 1–4 bajtów.
  for (var i = 0; i < 20000; i++) {
    final kopia = Uint8List.fromList(wzor);
    for (var k = r.nextInt(4); k >= 0; k--) {
      kopia[r.nextInt(kopia.length)] = r.nextInt(256);
    }
    sprobuj(kopia);
  }
  print(typy);
}
// Oczekiwane wyjście:
// {FormatException: 19574, poprawny: 902}
```

Ponad 20 tysięcy uszkodzonych plików, i każdy błąd to `FormatException` (także te z `jsonDecode` i `utf8.decode`, które też rzucają `FormatException`). Kilkaset przypadków jest „poprawnych”: zmiana trafiła w dopełnienie, białe znaki JSON-a albo w wartość współrzędnej. Taki test powinien być w CI dla każdego czytnika binarnego.

Zielony wynik nie dowodzi jednak, że innych wyjątków nie ma. Lokalna funkcja `przesuniecie` w `_akcesor` sprawdza typ `byteOffset` wzorcem. Gdyby stało tam krótsze `(m['byteOffset'] as int?) ?? 0`, plik z `[]` zamiast liczby rzuciłby `TypeError`, a ten test by tego nie pokazał: losowa zmiana 1–4 bajtów praktycznie nie ma szansy zbudować takiego przypadku. Znaleźć go pomaga fuzzer, który zmienia wartości w strukturze JSON, a nie bajty. W module [5.1](../05-testowanie/01-testowanie-parserow.md) rozbudujemy ten pomysł o zapisywanie i minimalizację znalezionych przypadków.

> **Pułapka:** `catch (e)` bez typu w kodzie produkcyjnym czytnika „naprawia” wszystkie te problemy, zamieniając je na ogólny błąd — i ukrywa błędy w samym kodzie (np. `RangeError` z pomyłki w przesunięciu). Łap `FormatException` na granicy modułu, a inne wyjątki przepuszczaj, żeby testy je pokazały.

## Ściągawka

| Element formatu | Technika | Na co uważać |
|-----------------|----------|--------------|
| sygnatura („magia”) | porównaj pierwsze bajty | komunikat „to nie jest plik X”, a nie „zły bajt 3” |
| liczby wielobajtowe | `ByteData.getUint32(poz, endian)` | PNG — big-endian, glTF — little-endian; **zawsze** jawnie |
| fragment z długością | podczytnik ograniczony do fragmentu | długość z pliku sprawdź przed odczytem |
| wyrównanie | `poz % k`, dopełnienie | widoki typowane wymagają wyrównania |
| varint (LEB128) | 7 bitów na bajt + bit kontynuacji | limit długości, inaczej pętla po śmieciach |
| tablica struktur | widok `Float32List` lub kopia | widok tylko przy wyrównaniu i zgodnej kolejności bajtów |
| licznik × rozmiar | sprawdź **przed** alokacją | `count = 2^31` nie może zaalokować 8 GB |
| przesunięcia | zakres `[0, długość]` | cykle w tablicach przesunięć |

---

## Podsumowanie

1. Czytnik z kursorem i kontrolą granic przy każdym odczycie zamienia całą klasę błędów (`RangeError`, ciche śmieci) w `FormatException` z offsetem.
2. Kolejność bajtów podawaj zawsze jawnie: PNG — big-endian, glTF — little-endian.
3. Extension type nad `ByteData` to widok struktury o stałym układzie, bez dodatkowego obiektu; kursor wymaga zwykłej klasy.
4. LEB128 i zigzag kodują małe liczby krótko; czytnik musi mieć limit długości.
5. Tablice `float32` czytaj jako widok, gdy dane są wyrównane i kolejność bajtów zgadza się z hostem; inaczej kopiuj. Widok trzyma przy życiu cały bufor.
6. Długości, liczniki i przesunięcia z pliku sprawdzaj przed alokacją; wymiary obrazu i rozmiar po dekompresji ograniczaj.
7. Nieznane fragmenty pomijaj (zgodność w przód); sumy kontrolne sprawdzaj (CRC-32 w PNG).
8. Prosty fuzzer (ucinanie + losowe bajty) szybko pokazuje, czy na zewnątrz wychodzi tylko `FormatException`.

---

## Ćwiczenia

### Ćwiczenie 1: Varinty (Przewidź wynik)

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';

void main() {
  final c = CzytnikBajtow(Uint8List.fromList([0x96, 0x01, 0x80, 0x01, 0x05, 0x04, 0x81, 0x00]));
  print(c.leb128());
  print(c.leb128());
  print(c.leb128zz());
  print(c.leb128zz());
  print(c.leb128());
  print(c.naKoncu);
}
// Oczekiwane wyjście:
// 150
// 128
// -3
// 2
// 1
// true
```

<details><summary>Odpowiedź</summary>

- `0x96 0x01`: `0x16 | (1 << 7)` = 22 + 128 = **150** (przykład z dokumentacji protobuf).
- `0x80 0x01`: `0 | 1 << 7` = **128**.
- `0x05` zigzag: nieparzyste → ujemne: `-(5 + 1) / 2` = **-3**.
- `0x04` zigzag: parzyste → `4 / 2` = **2**.
- `0x81 0x00`: `1 | 0 << 7` = **1** — niekanoniczne (nadmiarowy bajt zera), ale poprawne. Niektóre formaty (WebAssembly) dopuszczają takie kodowanie, inne go zabraniają; jeśli zależy ci na jednoznaczności (np. podpisy, hashowanie), odrzucaj niekanoniczne varinty.

</details>

### Ćwiczenie 2: Gigantyczny plik (Znajdź błąd)

Ten kod czyta nagłówek GLB i twierdzi, że plik ma ponad 3 GB, a wersja formatu to 33 miliony. Plik ma 476 bajtów. Gdzie jest błąd?

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/probki.dart';

void main() {
  final plik = probkaGlb();
  final d = ByteData.sublistView(plik);
  final wersja = d.getUint32(4);
  final dlugosc = d.getUint32(8);
  print('wersja $wersja, długość $dlugosc B, plik ma ${plik.length} B');
}
// Oczekiwane wyjście:
// wersja 33554432, długość 3691053056 B, plik ma 476 B
```

<details><summary>Odpowiedź</summary>

`ByteData.getUint32` bez drugiego argumentu czyta **big-endian**, a GLB jest little-endian. `2` zapisane jako `02 00 00 00` czytane od tyłu to `0x02000000` = 33554432. Plik o długości 476 B (`0x1DC`) ma w nagłówku `DC 01 00 00` → `0xDC010000` = 3691053056. Zawsze podawaj `Endian` jawnie (albo używaj czytnika, który ma go w konstruktorze).

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/probki.dart';

void main() {
  final plik = probkaGlb();
  final d = ByteData.sublistView(plik);
  final wersja = d.getUint32(4, Endian.little);
  final dlugosc = d.getUint32(8, Endian.little);
  print('wersja $wersja, długość $dlugosc B, plik ma ${plik.length} B');
}
// Oczekiwane wyjście:
// wersja 2, długość 476 B, plik ma 476 B
```

</details>

### Ćwiczenie 3: Ręczne przesunięcia (Przepisz idiomatycznie)

Przepisz funkcję czytającą nagłówek własnego formatu na `CzytnikBajtow`. Porównaj, co się dzieje dla uciętego pliku w obu wersjach.

```dart
import 'dart:typed_data';

({int wersja, int liczba, double skala}) naglowek(Uint8List b) {
  final d = ByteData.sublistView(b);
  var off = 0;
  if (b[0] != 0x53 || b[1] != 0x43 || b[2] != 0x4E) throw FormatException('zła magia');
  off += 3;
  final wersja = d.getUint8(off);
  off += 1;
  final liczba = d.getUint32(off, Endian.little);
  off += 4;
  final skala = d.getFloat32(off, Endian.little);
  return (wersja: wersja, liczba: liczba, skala: skala);
}

void main() {
  final ok = Uint8List.fromList([0x53, 0x43, 0x4E, 1, 10, 0, 0, 0, 0, 0, 0x80, 0x3F]);
  print(naglowek(ok));
  try {
    naglowek(Uint8List.sublistView(ok, 0, 9));
  } catch (e) {
    print('${e.runtimeType}');
  }
}
// Oczekiwane wyjście:
// (liczba: 10, skala: 1.0, wersja: 1)
// IndexError
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';

({int wersja, int liczba, double skala}) naglowek(Uint8List b) {
  final c = CzytnikBajtow(b)..magia([0x53, 0x43, 0x4E], 'SCN');
  return (wersja: c.u8(), liczba: c.u32(), skala: c.f32());
}

void main() {
  final ok = Uint8List.fromList([0x53, 0x43, 0x4E, 1, 10, 0, 0, 0, 0, 0, 0x80, 0x3F]);
  print(naglowek(ok));
  try {
    naglowek(Uint8List.sublistView(ok, 0, 9));
  } on FormatException catch (e) {
    print('${e.message} (offset ${e.offset})');
  }
}
// Oczekiwane wyjście:
// (liczba: 10, skala: 1.0, wersja: 1)
// f32: potrzeba 4 B, zostało 1 B (offset 8)
```

Pola rekordu są wyliczane od lewej do prawej, więc kolejność odczytów odpowiada kolejności w pliku. Ucięty plik daje `FormatException` z informacją, co i gdzie się nie zmieściło, zamiast samego `IndexError` (podklasy `RangeError`) z wnętrza `ByteData`, który nie mówi nic o formacie.

</details>

### Ćwiczenie 4: Binarny STL (Zadanie)

Binarny STL (format siatek drukarek 3D) to: 80 bajtów nagłówka (dowolny tekst), `u32` liczba trójkątów `n`, potem `n` rekordów po 50 bajtów: normalna (3 × `f32`), trzy wierzchołki (9 × `f32`), `u16` „atrybut”. Wszystko little-endian. Napisz `Float32List czytajStl(Uint8List plik)`, która zwraca pozycje wierzchołków (9 liczb na trójkąt) i:

- sprawdza, że plik ma dokładnie `84 + 50·n` bajtów (zanim cokolwiek zaalokuje),
- odrzuca pliki ASCII STL (zaczynające się od `solid` **i** niespełniające warunku długości),
- zgłasza błędy jako `FormatException`.

Wskazówka: rekord ma 50 bajtów, więc kolejne wierzchołki nie są wyrównane do 4 — widok `Float32List` nie wchodzi w grę.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

import 'package:parsowanie/binarne/czytnik.dart';

Float32List czytajStl(Uint8List plik) {
  final c = CzytnikBajtow(plik);
  if (plik.length < 84) c.blad('plik krótszy niż nagłówek STL (84 B)');
  final naglowek = c.bajty(80);
  final n = c.u32();
  if (plik.length != 84 + 50 * n) {
    final ascii = String.fromCharCodes(naglowek.take(5)) == 'solid';
    c.blad(ascii
        ? 'to wygląda na STL w formacie ASCII'
        : 'nagłówek deklaruje trójkąty: $n (${84 + 50 * n} B), plik ma ${plik.length} B');
  }
  final wynik = Float32List(n * 9);
  for (var t = 0; t < n; t++) {
    c.poz += 12; // normalna — przeliczymy ją sami, plikom nie warto ufać
    for (var k = 0; k < 9; k++) {
      wynik[t * 9 + k] = c.f32();
    }
    c.u16(); // atrybut
  }
  return wynik;
}

Uint8List probkaStl(int n) {
  final d = ByteData(84 + 50 * n)..setUint32(80, n, Endian.little);
  for (var t = 0; t < n; t++) {
    for (var k = 0; k < 9; k++) {
      d.setFloat32(84 + 50 * t + 12 + 4 * k, t + k / 10, Endian.little);
    }
  }
  return d.buffer.asUint8List();
}

void main() {
  final p = czytajStl(probkaStl(2));
  print('${p.length ~/ 9} trójkąty, pierwszy: ${p.sublist(0, 9)}');
  for (final zly in [
    Uint8List.sublistView(probkaStl(2), 0, 120),
    Uint8List.fromList([...'solid kostka\n'.codeUnits, ...List.filled(90, 0x20)]),
    Uint8List(10),
  ]) {
    try {
      czytajStl(zly);
    } on FormatException catch (e) {
      print('błąd: ${e.message}');
    }
  }
}
// Oczekiwane wyjście:
// 2 trójkąty, pierwszy: [0.0, 0.10000000149011612, 0.20000000298023224, 0.30000001192092896, 0.4000000059604645, 0.5, 0.6000000238418579, 0.699999988079071, 0.800000011920929]
// błąd: nagłówek deklaruje trójkąty: 2 (184 B), plik ma 120 B
// błąd: to wygląda na STL w formacie ASCII
// błąd: plik krótszy niż nagłówek STL (84 B)
```

Niektóre programy zapisują binarne STL z nagłówkiem zaczynającym się od `solid` — dlatego o formacie decyduje warunek długości, a „solid” służy tylko do lepszego komunikatu.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [2.2 `petitparser` w praktyce](../02-kombinatory/02-petitparser.md) · **Następny moduł:** [3.2 Zapis binarny i serializacja](02-zapis-binarny.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
