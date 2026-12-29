---
id: "6.1"
title: "Projekt końcowy: kompilator sceny"
difficulty: "advanced"
section: "06-projekt"
prerequisites:
  - "Wszystkie moduły 1.1–5.1"
---

# 6.1 Projekt końcowy: kompilator sceny

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** wszystkie poprzednie moduły; kod z modułów 1.x **z poprawkami z modułu [5.1](../05-testowanie/01-testowanie-parserow.md)** (zakres `\u{...}`, limit zagnieżdżenia)
- **Cele nauki:**
  1. Złożyć pełny potok: tekst → tokeny → AST → wartości → walidacja → dane typowane gotowe dla GPU → plik binarny.
  2. Zaprojektować walidację semantyczną ze schematem, która zgłasza wszystkie błędy naraz i nie produkuje kaskad.
  3. Zapakować wynik w płaskie tablice `Float32List` z polami `uint32` w tym samym buforze.
  4. Zbudować narzędzie wiersza poleceń z kodami wyjścia, testami (tabelarycznymi, binarnymi, fuzz) i pomiarem etapów.

---

Dotąd każdy moduł rozwiązywał jeden problem na własnych przykładach. Gotowe narzędzie musi je połączyć i odpowiedzieć na pytania, których pojedyncza warstwa nie widzi. Plik może być poprawny składniowo, a mimo to bez sensu: kula bez promienia, odwołanie do materiału, którego nikt nie zadeklarował, literówka w nazwie właściwości. Użytkownik powinien dostać wszystkie takie błędy naraz, z pozycją w pliku, a skrypt wywołujący narzędzie musi po kodzie wyjścia rozpoznać, co się stało.

Język sceny z modułów 1.x opisuje materiały i obiekty. Silnik renderujący (shader, ray tracer na GPU) nie chce AST ani map — potrzebuje **płaskich buforów** o stałym układzie. Kompilator łączy części z poprzednich modułów:

```text
scena.scn ──► Lekser (1.1) ──► ParserScenyPratt (1.3)
                                   │ błąd? → ParserOdporny (1.4): wszystkie błędy składni
                                   ▼
                         Scena (AST, 1.2) ──► Ewaluator (1.5) ──► schemat i walidacja (6.1)
                                                                       ▼
                                   ScenaGpu: Float32List × 4 (6.1) ──► .scnb (3.2 PisarzBajtow)
                                                                       ▲
                                     czytajScnb: widoki bez kopii (3.1 CzytnikBajtow)
```

---

Na wyjściu powstają płaskie tablice o stałym układzie, więc każda liczba musi trafić dokładnie tam, gdzie odbiorca jej oczekuje. Zbudujesz walidację, ten układ i narzędzie wiersza poleceń, a całość sprawdzisz testami i pomiarem.

## 1. Model dla GPU

Każdy obiekt to 8 liczb `float32` (32 bajty — wyrównanie przyjazne dla buforów `std430`/`storage` w shaderach), materiał — 4. Indeks materiału to liczba całkowita, ale trzymamy go w tym samym buforze co floaty: zapisujemy **bity** `uint32` przez widok `Uint32List` na ten sam `ByteBuffer`. Shader odczyta je przez `floatBitsToUint` (GLSL) albo `bitcast<u32>` (WGSL).

```dart
// plik: lib/projekt/scena_gpu.dart
import 'dart:typed_data';

import '../binarne/czytnik.dart';
import '../binarne/pisarz.dart';

/// Scena gotowa do wysłania na GPU: płaskie tablice float32, po 8 liczb
/// (32 B) na obiekt i 4 na materiał. Indeks materiału leży w tym samym
/// buforze jako bity `uint32` — zapisany przez widok `Uint32List`.
///
/// Układ (float32 / u32):
///   materiał: r, g, b, chropowatość
///   kula:     cx, cy, cz, promień, mat(u32), 0, 0, 0
///   prostopadłościan: minx, miny, minz, mat(u32), maxx, maxy, maxz, 0
///   płaszczyzna: nx, ny, nz, przesunięcie, mat(u32), 0, 0, 0
class ScenaGpu {
  ScenaGpu(this.materialy, this.kule, this.pudla, this.plaszczyzny);

  static const naObiekt = 8, naMaterial = 4;

  final Float32List materialy, kule, pudla, plaszczyzny;

  int get liczbaMaterialow => materialy.length ~/ naMaterial;
  int get liczbaKul => kule.length ~/ naObiekt;
  int get liczbaPudel => pudla.length ~/ naObiekt;
  int get liczbaPlaszczyzn => plaszczyzny.length ~/ naObiekt;

  /// Indeks materiału obiektu [i] z tablicy [t] — bity float32 czytane jako u32.
  static int material(Float32List t, int i, int pole) =>
      Uint32List.sublistView(t)[i * naObiekt + pole];
}

const _magia = [0x53, 0x43, 0x4E, 0x42]; // "SCNB"

/// Zapis: nagłówek 24 B (magia, wersja, 4 liczniki), potem cztery tablice.
Uint8List zapiszScnb(ScenaGpu s) {
  final p =
      PisarzBajtow(
          pojemnosc:
              24 +
              4 *
                  (s.materialy.length +
                      s.kule.length +
                      s.pudla.length +
                      s.plaszczyzny.length),
        )
        ..bajty(_magia)
        ..u32(1)
        ..u32(s.liczbaMaterialow)
        ..u32(s.liczbaKul)
        ..u32(s.liczbaPudel)
        ..u32(s.liczbaPlaszczyzn)
        ..f32Lista(s.materialy)
        ..f32Lista(s.kule)
        ..f32Lista(s.pudla)
        ..f32Lista(s.plaszczyzny);
  return p.wynik();
}

/// Odczyt: tablice są widokami na [plik] (bez kopii), jeśli jest wyrównany.
ScenaGpu czytajScnb(Uint8List plik) {
  final c = CzytnikBajtow(plik)..magia(_magia, 'SCNB');
  final wersja = c.u32();
  if (wersja != 1) c.blad('nieobsługiwana wersja $wersja', 4);
  final (m, k, b, p) = (c.u32(), c.u32(), c.u32(), c.u32());
  final potrzeba =
      4 * (m * ScenaGpu.naMaterial + (k + b + p) * ScenaGpu.naObiekt);
  if (potrzeba != c.pozostalo) {
    c.blad('liczniki wymagają $potrzeba B danych, plik ma ${c.pozostalo} B');
  }
  return ScenaGpu(
    c.f32Lista(m * ScenaGpu.naMaterial),
    c.f32Lista(k * ScenaGpu.naObiekt),
    c.f32Lista(b * ScenaGpu.naObiekt),
    c.f32Lista(p * ScenaGpu.naObiekt),
  );
}
```

Zapisz jako `lib/projekt/scena_gpu.dart`. Format `.scnb` to nagłówek 24 B i cztery tablice bez żadnych dopełnień — wszystkie elementy mają po 4 bajty, więc każda tablica zaczyna się na granicy 4 i `czytajScnb` zwraca widoki na bajty pliku (moduł 3.1). Liczniki w nagłówku sprawdzamy wobec rozmiaru pliku **przed** utworzeniem widoków. Zawartości tablic `czytajScnb` nie sprawdza: indeks materiału spoza zakresu albo NaN przejdzie bez błędu. To w porządku, gdy plik powstał w tym samym procesie budowania; plik z niepewnego źródła wymaga jeszcze przejścia po indeksach i wartościach.

---

## 2. Kompilator

Plik `lib/projekt/kompilator.dart` składa się ze schematu `_schemat`, publicznej funkcji `kompiluj` (z pomocniczą `_parsuj`) i klasy `_Kompilator`. Klasa przechodzi po scenie dwa razy, a każdy obiekt sprawdza w `_wlasciwosci` (nazwy i typy według schematu) i `_sprawdz` (wartości).

**Schemat jako dane.** `_schemat` opisuje dla każdego rodzaju obiektu dozwolone właściwości, typ i to, czy są wymagane (`true` = wymagana). Komunikat o nieznanej właściwości wypisuje listę dozwolonych na podstawie tego samego schematu:

```dart nocheck
enum _Typ { liczba, wektor, material }

/// Schemat: właściwości każdego rodzaju obiektu (`true` = wymagana).
const _schemat = <RodzajObiektu, Map<String, (_Typ, bool)>>{
  RodzajObiektu.material: {
    'color': (_Typ.wektor, true),
    'roughness': (_Typ.liczba, false),
  },
  RodzajObiektu.sphere: {
    'center': (_Typ.wektor, true),
    'radius': (_Typ.liczba, true),
    'material': (_Typ.material, false),
  },
  RodzajObiektu.box: {
    'min': (_Typ.wektor, true),
    'max': (_Typ.wektor, true),
    'material': (_Typ.material, false),
  },
  RodzajObiektu.plane: {
    'normal': (_Typ.wektor, true),
    'offset': (_Typ.liczba, true),
    'material': (_Typ.material, false),
  },
};
```

**Błędy w wyniku, nie w wyjątku.** Wynik `kompiluj` to rekord `(ScenaGpu?, List<BladSkladni>)`; scena jest `null`, jeśli był jakikolwiek błąd, a błędy — składni, nazw, typów i wartości — są posortowane według położenia w źródle. Funkcja nigdy nie rzuca, także dla sumy kilku tysięcy składników (`1+1+…`): limit głębokości w ewaluatorze (moduł [5.1](../05-testowanie/01-testowanie-parserow.md)) zamienia przepełnienie stosu w zwykły błąd.

**Szybka ścieżka parsowania.** Parser odporny śledzi oczekiwane tokeny i jest wyraźnie wolniejszy (sekcja 4). Poprawne pliki to typowy przypadek, więc najpierw próbujemy zwykłego parsera Pratta, a odporny uruchamiamy dopiero, gdy ten zgłosi błąd. Oba parsery budują to samo drzewo — sprawdza to test różnicowy z modułu 5.1.

```dart nocheck
(ScenaGpu?, List<BladSkladni>) kompiluj(String zrodlo) {
  final (drzewo, bledy) = _parsuj(zrodlo);
  final k = _Kompilator(zrodlo, bledy);
  final wynik = k.kompiluj(drzewo);
  bledy.sort((a, b) => a.offset - b.offset);
  return (bledy.isEmpty ? wynik : null, bledy);
}

(Scena, List<BladSkladni>) _parsuj(String zrodlo) {
  try {
    return (ParserScenyPratt(zrodlo).scena(), <BladSkladni>[]);
  } on BladSkladni {
    return analizuj(zrodlo);
  }
}
```

**Dwa przebiegi.** Pierwszy zbiera nazwy obiektów, więc `material: czerwony` może wskazywać na materiał zdefiniowany niżej. Każdy materiał dostaje przy tym kolejny indeks; indeks 0 to materiał domyślny:

```dart nocheck
    // Przebieg 1: nazwy obiektów (odwołania mogą wskazywać w przód).
    for (final i in scena.instrukcje) {
      if (i case Obiekt(
        :final nazwa,
        :final rodzaj,
        :final start,
        :final koniec,
      )) {
        if (_rodzaje.containsKey(nazwa)) {
          _blad('obiekt "$nazwa" zdefiniowany ponownie', start, koniec);
        }
        _rodzaje[nazwa] = rodzaj;
        if (rodzaj == RodzajObiektu.material) {
          _indeksMaterialu.putIfAbsent(nazwa, () => _indeksMaterialu.length);
        }
      }
    }
```

W drugim przebiegu zmienne `let` są oceniane w kolejności — odwołanie do zmiennej zdefiniowanej później to błąd (tak jak w większości języków). Obiekt trafia do wyniku tylko wtedy, gdy `_wlasciwosci` nie zwróci `null`:

```dart nocheck
    // Przebieg 2: zmienne w kolejności, obiekty według schematu.
    for (final i in scena.instrukcje) {
      switch (i) {
        case Let(:final nazwa, :final wartosc):
          try {
            ew.zmienne[nazwa] = ew.ocen(wartosc);
          } on BladSkladni catch (e) {
            bledy.add(e);
          }
        case Obiekt():
          final w = _wlasciwosci(i, ew);
          if (w == null) continue;
```

**Bez kaskad.** Jeśli w zakresie obiektu jest błąd składni, parser odporny mógł „zjeść” część właściwości. Zgłoszenie wtedy „brak wymaganej właściwości `radius`” byłoby fałszywym alarmem — obiekt pomijamy w całości. Obiekt z błędną wartością też nie trafia do wyniku, ale pozostałe są sprawdzane dalej: użytkownik dostaje wszystkie błędy z jednego uruchomienia. Jedna kaskada jednak zostaje: gdy `let r = …;` zawiera błąd, zmienna nie powstaje, więc każde jej użycie zgłasza dodatkowo „nieznana nazwa "r"”. Usunęłoby ją zapamiętywanie nazw zmiennych, których nie udało się obliczyć, i pomijanie błędów, które z nich wynikają.

```dart nocheck
    // Błąd składni w obiekcie mógł „zjeść” właściwość — wtedy brak
    // wymaganej właściwości byłby tylko kaskadą tamtego błędu.
    final uszkodzony = _bledySkladni.any(
      (e) => e.offset >= o.start && e.offset <= o.koniec,
    );
    if (uszkodzony) return null;
    for (final MapEntry(key: nazwa, value: (_, wymagana)) in schemat.entries) {
      if (wymagana &&
          !wynik.containsKey(nazwa) &&
          !o.wlasciwosci.any((w) => w.nazwa == nazwa)) {
        _blad(
          '${o.rodzaj.name} "${o.nazwa}": brak wymaganej właściwości "$nazwa"',
          o.start,
          o.start + o.rodzaj.name.length,
        );
        ok = false;
      }
    }
    return ok ? wynik : null;
```

**Wartości skończone.** `sqrt(-1)` albo `1 / 0` to w Darcie poprawne `double` (NaN, Infinity). Na GPU dają czarne piksele, migoczące artefakty albo „dziury” w strukturach przyspieszających — kompilator sceny to ostatnie miejsce, gdzie da się je wskazać w źródle. `_sprawdz` to jeden `switch` po parze (typ, wartość); pierwsze przypadki pilnują skończoności i zakresów liczb. Do bufora trafia `float32`, więc sprawdzamy wartość po zaokrągleniu do tego typu (`_f32`): `radius: 1e300` jest skończone jako `double`, ale w `Float32List` staje się `Infinity`. Normalna musi mieć długość, przez którą da się podzielić: `(1e-200, 0, 0)` nie jest zerowa, a po normalizacji dałaby NaN:

```dart nocheck
  String? _sprawdz(Obiekt o, String nazwa, _Typ typ, Wartosc w) {
    bool skonczona(double x) => _f32(x).isFinite;
    return switch ((typ, w)) {
      (_Typ.liczba, Skalar(:final v)) when !skonczona(v) =>
        '"$nazwa" = $v — wartość musi być skończoną liczbą float32',
      (_Typ.liczba, Skalar(:final v)) when nazwa == 'radius' && _f32(v) <= 0 =>
        'promień musi być dodatni, jest $v',
      (_Typ.liczba, Skalar(:final v))
          when nazwa == 'roughness' && (v < 0 || v > 1) =>
        'chropowatość musi być w [0, 1], jest $v',
      (_Typ.liczba, Skalar()) => null,
```

<details><summary>Pełny plik: <code>lib/projekt/kompilator.dart</code> (266 linii)</summary>

```dart
// plik: lib/projekt/kompilator.dart
import 'dart:typed_data';

import '../scena/ast.dart';
import '../scena/ewaluator.dart';
import '../scena/odporny.dart';
import '../scena/pratt.dart';
import '../scena/zrodlo.dart';
import 'scena_gpu.dart';

/// Typ oczekiwany dla właściwości.
enum _Typ { liczba, wektor, material }

/// Schemat: właściwości każdego rodzaju obiektu (`true` = wymagana).
const _schemat = <RodzajObiektu, Map<String, (_Typ, bool)>>{
  RodzajObiektu.material: {
    'color': (_Typ.wektor, true),
    'roughness': (_Typ.liczba, false),
  },
  RodzajObiektu.sphere: {
    'center': (_Typ.wektor, true),
    'radius': (_Typ.liczba, true),
    'material': (_Typ.material, false),
  },
  RodzajObiektu.box: {
    'min': (_Typ.wektor, true),
    'max': (_Typ.wektor, true),
    'material': (_Typ.material, false),
  },
  RodzajObiektu.plane: {
    'normal': (_Typ.wektor, true),
    'offset': (_Typ.liczba, true),
    'material': (_Typ.material, false),
  },
};

final _bufor = Float32List(1);

/// [x] zaokrąglone do float32, czyli wartość, która trafi do bufora GPU.
double _f32(double x) {
  _bufor[0] = x;
  return _bufor[0];
}

/// Kompiluje źródło sceny. Nigdy nie rzuca: zwraca scenę (null przy błędach)
/// i wszystkie błędy — składni, nazw, typów i wartości — posortowane.
(ScenaGpu?, List<BladSkladni>) kompiluj(String zrodlo) {
  final (drzewo, bledy) = _parsuj(zrodlo);
  final k = _Kompilator(zrodlo, bledy);
  final wynik = k.kompiluj(drzewo);
  bledy.sort((a, b) => a.offset - b.offset);
  return (bledy.isEmpty ? wynik : null, bledy);
}

/// Szybka ścieżka: zwykły parser Pratta (bez śledzenia oczekiwanych
/// tokenów). Dopiero przy pierwszym błędzie — parser odporny, który zbierze
/// wszystkie błędy. Poprawne pliki to typowy przypadek, więc płacimy za
/// diagnostykę tylko wtedy, gdy jest potrzebna.
(Scena, List<BladSkladni>) _parsuj(String zrodlo) {
  try {
    return (ParserScenyPratt(zrodlo).scena(), <BladSkladni>[]);
  } on BladSkladni {
    return analizuj(zrodlo);
  }
}

class _Kompilator {
  _Kompilator(this.zrodlo, this.bledy) : _bledySkladni = [...bledy];

  final String zrodlo;
  final List<BladSkladni> bledy;
  final _rodzaje = <String, RodzajObiektu>{};
  final List<BladSkladni> _bledySkladni; // tylko te z parsera
  final _indeksMaterialu = <String, int>{'domyślny': 0};

  void _blad(String komunikat, int start, int koniec) =>
      bledy.add(BladSkladni(komunikat, zrodlo, start, koniec: koniec));

  ScenaGpu kompiluj(Scena scena) {
    // Przebieg 1: nazwy obiektów (odwołania mogą wskazywać w przód).
    for (final i in scena.instrukcje) {
      if (i case Obiekt(
        :final nazwa,
        :final rodzaj,
        :final start,
        :final koniec,
      )) {
        if (_rodzaje.containsKey(nazwa)) {
          _blad('obiekt "$nazwa" zdefiniowany ponownie', start, koniec);
        }
        _rodzaje[nazwa] = rodzaj;
        if (rodzaj == RodzajObiektu.material) {
          _indeksMaterialu.putIfAbsent(nazwa, () => _indeksMaterialu.length);
        }
      }
    }
    final ew = Ewaluator(zrodlo, obiekty: _rodzaje.keys.toSet());
    final materialy = Float32List(_indeksMaterialu.length * 4)
      ..setAll(0, [0.8, 0.8, 0.8, 0.5]); // materiał domyślny
    final kule = <double>[], pudla = <double>[], plaszczyzny = <double>[];

    // Przebieg 2: zmienne w kolejności, obiekty według schematu.
    for (final i in scena.instrukcje) {
      switch (i) {
        case Let(:final nazwa, :final wartosc):
          try {
            ew.zmienne[nazwa] = ew.ocen(wartosc);
          } on BladSkladni catch (e) {
            bledy.add(e);
          }
        case Obiekt():
          final w = _wlasciwosci(i, ew);
          if (w == null) continue;
          double s(String n, [double domyslna = 0]) =>
              (w[n] as Skalar?)?.v ?? domyslna;
          Wek3 v(String n) => w[n] as Wek3;
          final mat =
              _indeksMaterialu[(w['material'] as Odwolanie?)?.nazwa] ?? 0;
          switch (i.rodzaj) {
            case RodzajObiektu.material:
              final c = v('color');
              materialy.setAll(_indeksMaterialu[i.nazwa]! * 4, [
                c.x,
                c.y,
                c.z,
                s('roughness', 0.5),
              ]);
            case RodzajObiektu.sphere:
              final c = v('center');
              kule.addAll([c.x, c.y, c.z, s('radius'), _bity(mat), 0, 0, 0]);
            case RodzajObiektu.box:
              final (a, b) = (v('min'), v('max'));
              if (a.x > b.x || a.y > b.y || a.z > b.z) {
                _blad(
                  'box "${i.nazwa}": min $a większe niż max $b',
                  i.start,
                  i.koniec,
                );
                continue;
              }
              pudla.addAll([a.x, a.y, a.z, _bity(mat), b.x, b.y, b.z, 0]);
            case RodzajObiektu.plane:
              final n = v('normal').skaluj(1 / v('normal').dlugosc);
              plaszczyzny.addAll([
                n.x,
                n.y,
                n.z,
                s('offset'),
                _bity(mat),
                0,
                0,
                0,
              ]);
          }
      }
    }
    return ScenaGpu(
      materialy,
      Float32List.fromList(kule),
      Float32List.fromList(pudla),
      Float32List.fromList(plaszczyzny),
    );
  }

  /// Liczba, której bity float32 są równe bitom u32 [n] (indeks w buforze float).
  static double _bity(int n) =>
      Float32List.view((Uint32List(1)..[0] = n).buffer)[0];

  /// Ocenia i sprawdza właściwości obiektu; null, jeśli coś się nie zgadza.
  Map<String, Wartosc>? _wlasciwosci(Obiekt o, Ewaluator ew) {
    final schemat = _schemat[o.rodzaj]!;
    final wynik = <String, Wartosc>{};
    var ok = true;
    for (final wl in o.wlasciwosci) {
      final koniecNazwy = wl.start + wl.nazwa.length;
      final typ = schemat[wl.nazwa];
      if (typ == null) {
        _blad(
          'nieznana właściwość "${wl.nazwa}" dla ${o.rodzaj.name} '
          '(dozwolone: ${schemat.keys.join(', ')})',
          wl.start,
          koniecNazwy,
        );
        ok = false;
        continue;
      }
      if (wynik.containsKey(wl.nazwa)) {
        _blad(
          'właściwość "${wl.nazwa}" podana dwa razy',
          wl.start,
          koniecNazwy,
        );
        ok = false;
        continue;
      }
      final Wartosc wartosc;
      try {
        wartosc = ew.ocen(wl.wartosc);
      } on BladSkladni catch (e) {
        bledy.add(e);
        ok = false;
        continue;
      }
      final blad = _sprawdz(o, wl.nazwa, typ.$1, wartosc);
      if (blad != null) {
        _blad(blad, wl.wartosc.start, wl.wartosc.koniec);
        ok = false;
        continue;
      }
      wynik[wl.nazwa] = wartosc;
    }
    // Błąd składni w obiekcie mógł „zjeść” właściwość — wtedy brak
    // wymaganej właściwości byłby tylko kaskadą tamtego błędu.
    final uszkodzony = _bledySkladni.any(
      (e) => e.offset >= o.start && e.offset <= o.koniec,
    );
    if (uszkodzony) return null;
    for (final MapEntry(key: nazwa, value: (_, wymagana)) in schemat.entries) {
      if (wymagana &&
          !wynik.containsKey(nazwa) &&
          !o.wlasciwosci.any((w) => w.nazwa == nazwa)) {
        _blad(
          '${o.rodzaj.name} "${o.nazwa}": brak wymaganej właściwości "$nazwa"',
          o.start,
          o.start + o.rodzaj.name.length,
        );
        ok = false;
      }
    }
    return ok ? wynik : null;
  }

  /// Komunikat błędu albo null. Wartości muszą być skończone — NaN
  /// i nieskończoności na GPU dają czarne piksele albo „dziury” w scenie.
  String? _sprawdz(Obiekt o, String nazwa, _Typ typ, Wartosc w) {
    bool skonczona(double x) => _f32(x).isFinite;
    return switch ((typ, w)) {
      (_Typ.liczba, Skalar(:final v)) when !skonczona(v) =>
        '"$nazwa" = $v — wartość musi być skończoną liczbą float32',
      (_Typ.liczba, Skalar(:final v)) when nazwa == 'radius' && _f32(v) <= 0 =>
        'promień musi być dodatni, jest $v',
      (_Typ.liczba, Skalar(:final v))
          when nazwa == 'roughness' && (v < 0 || v > 1) =>
        'chropowatość musi być w [0, 1], jest $v',
      (_Typ.liczba, Skalar()) => null,
      (_Typ.wektor, Wek3(:final x, :final y, :final z))
          when ![x, y, z].every(skonczona) =>
        '"$nazwa" = $w — składowe muszą być skończonymi liczbami float32',
      (_Typ.wektor, Wek3(:final x, :final y, :final z))
          when nazwa == 'normal' && Wek3(x, y, z).dlugosc < 1e-30 =>
        'normalna nie może być wektorem zerowym',
      (_Typ.wektor, Wek3()) => null,
      (_Typ.material, Odwolanie(nazwa: final n))
          when _rodzaje[n] != RodzajObiektu.material =>
        '"$n" to ${_rodzaje[n]!.name}, a nie material',
      (_Typ.material, Odwolanie()) => null,
      _ =>
        '"$nazwa" musi być typu ${typ.name}, jest ${switch (w) {
          Skalar() => 'liczba',
          Wek3() => 'wektor',
          Tekst() => 'napis',
          Odwolanie() => 'obiekt',
        }}',
    };
  }
}
```

</details>

Zapisz jako `lib/projekt/kompilator.dart`.

```dart
import 'package:parsowanie/projekt/kompilator.dart';
import 'package:parsowanie/projekt/scena_gpu.dart';
import 'package:parsowanie/scena/format_bledu.dart';

void main() {
  const zrodlo = '''
let r = 1.5;
material czerwony { color: rgb(0.9, 0.1, 0.1); roughness: 0.2; }
sphere kula { center: (0, r, 0); radius: r; material: czerwony; }
box podest { min: (-2, -0.5, -2); max: (2, 0, 2); }
plane podloga { normal: (0, 2, 0); offset: -0.5; material: czerwony; }
''';
  final (scena, bledy) = kompiluj(zrodlo);
  print('błędy: $bledy');
  final s = scena!;
  print('materiały: ${s.materialy}');
  print('kula:      ${s.kule}');
  print('  materiał kuli: ${ScenaGpu.material(s.kule, 0, 4)}');
  print('płaszczyzna: ${s.plaszczyzny.sublist(0, 4)} (normalna znormalizowana)');

  const zla = '''
material m { color: (1, 1); }
sphere a { center: (0, 0, 0); radius: -1; material: b; kolor: 3; }
box b { min: (1, 1, 1); max: (0, 0, 0); }
plane p { normal: (0, 0, 0); offset: sqrt(-1); }
sphere c { radius: 1 }
''';
  for (final b in kompiluj(zla).$2) {
    print(formatujBlad(b, plik: 'zla.scn'));
  }
}
// Oczekiwane wyjście:
// błędy: []
// materiały: [0.800000011920929, 0.800000011920929, 0.800000011920929, 0.5, 0.8999999761581421, 0.10000000149011612, 0.10000000149011612, 0.20000000298023224]
// kula:      [0.0, 1.5, 0.0, 1.5, 1.401298464324817e-45, 0.0, 0.0, 0.0]
//   materiał kuli: 1
// płaszczyzna: [0.0, 1.0, 0.0, -0.5] (normalna znormalizowana)
// zla.scn:1:21: błąd: wektor musi mieć 3 składowe, ma 2
//   |
// 1 | material m { color: (1, 1); }
//   |                     ^^^^^^
// zla.scn:2:39: błąd: promień musi być dodatni, jest -1.0
//   |
// 2 | sphere a { center: (0, 0, 0); radius: -1; material: b; kolor: 3; }
//   |                                       ^^
// zla.scn:2:53: błąd: "b" to box, a nie material
//   |
// 2 | sphere a { center: (0, 0, 0); radius: -1; material: b; kolor: 3; }
//   |                                                     ^
// zla.scn:2:56: błąd: nieznana właściwość "kolor" dla sphere (dozwolone: center, radius, material)
//   |
// 2 | sphere a { center: (0, 0, 0); radius: -1; material: b; kolor: 3; }
//   |                                                        ^^^^^
// zla.scn:3:1: błąd: box "b": min (1.0, 1.0, 1.0) większe niż max (0.0, 0.0, 0.0)
//   |
// 3 | box b { min: (1, 1, 1); max: (0, 0, 0); }
//   | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
// zla.scn:4:19: błąd: normalna nie może być wektorem zerowym
//   |
// 4 | plane p { normal: (0, 0, 0); offset: sqrt(-1); }
//   |                   ^^^^^^^^^
// zla.scn:4:38: błąd: "offset" = NaN — wartość musi być skończoną liczbą float32
//   |
// 4 | plane p { normal: (0, 0, 0); offset: sqrt(-1); }
//   |                                      ^^^^^^^^
// zla.scn:5:22: błąd: oczekiwano: ";" albo operator; jest: "}"
//   |
// 5 | sphere c { radius: 1 }
//   |                      ^
```

Objaśnienia do wyjścia. Indeks materiału w buforze kuli wyświetla się jako `1.401298464324817e-45` — to bity liczby 1 interpretowane jako float32 (najmniejsza liczba subnormalna); odczytany przez `Uint32List` daje z powrotem 1. Normalna `(0, 2, 0)` została znormalizowana do `(0, 1, 0)`. W złym pliku każdy błąd ma własny zakres, a kula `c` z błędem składni (brak `;` przed `}`) nie generuje dodatkowych komunikatów o brakujących `center` i `radius`.

> **Pułapka:** bity małych liczb całkowitych jako float32 to liczby subnormalne. Niektóre GPU i tryby kompilacji shaderów zerują subnormalne (*flush-to-zero*) przy operacjach arytmetycznych — dlatego shader musi odczytać te bity przez `floatBitsToUint`/`bitcast`, a nie np. przez `uint(wartosc)`. Kopiowanie całych buforów zachowuje bity. Przepisywanie przez `double`, jak w `_bity`, jest bezpieczne dla małych indeksów, ale nie dla dowolnych bitów: `0x7F800001` (sygnalizujący NaN) wraca jako `0x7FC00001`. Dla takich danych pisz bezpośrednio przez widok `Uint32List`.

---

## 3. Narzędzie wiersza poleceń

```dart
// plik: bin/scenec.dart
import 'dart:io';
import 'dart:isolate';

import 'package:parsowanie/projekt/kompilator.dart';
import 'package:parsowanie/projekt/scena_gpu.dart';
import 'package:parsowanie/scena/format_bledu.dart';
import 'package:parsowanie/scena/lekser.dart';
import 'package:parsowanie/scena/odporny.dart';
import 'package:parsowanie/scena/pratt.dart';
import 'package:parsowanie/scena/zrodlo.dart';

const uzycie = 'użycie: scenec <plik.scn> [-o <plik.scnb>] [--czasy]';

Future<void> main(List<String> args) async {
  final czasy = args.contains('--czasy');
  final reszta = [...args]..remove('--czasy');
  final (String wejscie, String? wyjscie) = switch (reszta) {
    [final w] => (w, null),
    [final w, '-o', final o] => (w, o),
    _ => _zleUzycie(),
  };

  final String zrodlo;
  try {
    zrodlo = File(wejscie).readAsStringSync();
  } on FileSystemException catch (e) {
    stderr.writeln(
      'scenec: nie można odczytać $wejscie: ${e.osError?.message ?? e.message}',
    );
    exit(66);
  }

  if (czasy) _mierzEtapy(zrodlo);

  // Kompilacja poza głównym isolate'em — w aplikacji to isolate UI.
  final sw = Stopwatch()..start();
  final (scena, bledy) = await Isolate.run(() => kompiluj(zrodlo));
  if (czasy) {
    stderr.writeln('kompilacja w Isolate.run: ${sw.elapsedMilliseconds} ms');
  }

  if (bledy.isNotEmpty) {
    final mapa = MapaLinii(zrodlo);
    for (final b in bledy.take(10)) {
      stderr.writeln(formatujBlad(b, plik: wejscie, mapa: mapa));
    }
    if (bledy.length > 10) {
      stderr.writeln('… i ${bledy.length - 10} więcej');
    }
    stderr.writeln('scenec: błędów: ${bledy.length}');
    exit(65);
  }

  final s = scena!;
  print(
    'materiały: ${s.liczbaMaterialow}, kule: ${s.liczbaKul}, '
    'prostopadłościany: ${s.liczbaPudel}, płaszczyzny: ${s.liczbaPlaszczyzn}',
  );
  if (wyjscie != null) {
    final bajty = zapiszScnb(s);
    try {
      File(wyjscie).writeAsBytesSync(bajty);
    } on FileSystemException catch (e) {
      stderr.writeln(
        'scenec: nie można zapisać $wyjscie: ${e.osError?.message ?? e.message}',
      );
      exit(73);
    }
    print('zapisano $wyjscie (${bajty.length} B)');
  }
}

Never _zleUzycie() {
  stderr.writeln(uzycie);
  exit(64);
}

void _mierzEtapy(String zrodlo) {
  void mierz(String etap, Object? Function() f) {
    final sw = Stopwatch()..start();
    f();
    stderr.writeln('$etap: ${sw.elapsedMilliseconds} ms');
  }

  mierz('lekser', () => Lekser(zrodlo).wszystkie());
  mierz('lekser + parser Pratta', () => ParserScenyPratt(zrodlo).scena());
  mierz('lekser + parser odporny', () => analizuj(zrodlo));
  mierz('kompiluj (całość)', () => kompiluj(zrodlo));
}
```

Zapisz jako `bin/scenec.dart`. Kody wyjścia według konwencji `sysexits`: 64 — złe użycie, 65 — błędne dane, 66 — nie można odczytać pliku wejściowego, 73 — nie można zapisać wyniku (więcej o konwencjach w [module 10.4 części 1](../../01-jezyk/10-standard-library/04-dart-io.md)). Kompilacja odbywa się w `Isolate.run` — w narzędziu CLI to bez znaczenia, ale ten sam kod w aplikacji graficznej nie zablokuje isolate'u UI, a wynik (tablice typowane) wraca bez kopiowania (moduł 4.2).

```console
$ dart run bin/scenec.dart scena.scn -o scena.scnb
materiały: 2, kule: 1, prostopadłościany: 1, płaszczyzny: 1
zapisano scena.scnb (152 B)
$ echo $?
0
$ dart run bin/scenec.dart zla.scn
zla.scn:1:21: błąd: wektor musi mieć 3 składowe, ma 2
  |
1 | material m { color: (1, 1); }
  |                     ^^^^^^
zla.scn:2:39: błąd: promień musi być dodatni, jest -1.0
  |
2 | sphere a { center: (0, 0, 0); radius: -1; material: b; }
  |                                       ^^
zla.scn:2:53: błąd: "b" to box, a nie material
  |
2 | sphere a { center: (0, 0, 0); radius: -1; material: b; }
  |                                                     ^
zla.scn:3:40: błąd: oczekiwano: ";" albo operator; jest: "}"
  |
3 | box b { min: (1, 1, 1); max: (0, 0, 0) }
  |                                        ^
scenec: błędów: 4
$ echo $?
65
$ dart run bin/scenec.dart
użycie: scenec <plik.scn> [-o <plik.scnb>] [--czasy]
$ dart run bin/scenec.dart brak.scn
scenec: nie można odczytać brak.scn: No such file or directory
$ dart run bin/scenec.dart scena.scn -o brak/scena.scnb
materiały: 2, kule: 1, prostopadłościany: 1, płaszczyzny: 1
scenec: nie można zapisać brak/scena.scnb: No such file or directory
$ echo $?
73
$ xxd scena.scnb | head -2
00000000: 5343 4e42 0100 0000 0200 0000 0100 0000  SCNB............
00000010: 0100 0000 0100 0000 cdcc 4c3f cdcc 4c3f  ..........L?..L?
```

(`scena.scn` to poprawna scena z sekcji 2, `zla.scn` — trzy pierwsze linie złej sceny, z brakującym `;` w ostatniej.) `box b` ma `min > max`, ale tego błędu nie widać — obiekt zawiera błąd składni, więc jest pomijany w całości. Po poprawieniu średnika użytkownik zobaczy błąd `min`/`max`. To kompromis: lepiej pokazać błąd później niż fałszywy alarm teraz.

`xxd` pokazuje układ pliku: `SCNB`, wersja 1, liczniki 2/1/1/1 (little-endian), a potem pierwszy materiał — domyślny szary `0.8` = `cdcc4c3f`.

---

## 4. Testy i pomiary

```dart
// plik: test/kompilator_test.dart
import 'dart:typed_data';

import 'package:parsowanie/projekt/kompilator.dart';
import 'package:parsowanie/projekt/scena_gpu.dart';
import 'package:parsowanie/testowanie/fuzzer.dart';
import 'package:test/test.dart';

const poprawna = '''
let r = 1.5;
material czerwony { color: rgb(0.9, 0.1, 0.1); roughness: 0.2; }
sphere kula { center: (0, r, 0); radius: r; material: czerwony; }
box podest { min: (-2, -0.5, -2); max: (2, 0, 2); }
plane podloga { normal: (0, 2, 0); offset: -0.5; material: czerwony; }
''';

/// Pierwszy komunikat błędu dla źródła.
String blad(String zrodlo) {
  final (_, bledy) = kompiluj(zrodlo);
  return bledy.isEmpty ? 'brak' : bledy.first.message;
}

void main() {
  test('poprawna scena', () {
    final (s, bledy) = kompiluj(poprawna);
    expect(bledy, isEmpty);
    expect(
      [s!.liczbaMaterialow, s.liczbaKul, s.liczbaPudel, s.liczbaPlaszczyzn],
      [2, 1, 1, 1],
    );
    expect(ScenaGpu.material(s.kule, 0, 4), 1); // czerwony
    expect(ScenaGpu.material(s.pudla, 0, 3), 0); // domyślny
    expect(s.plaszczyzny.sublist(0, 4), [0, 1, 0, -0.5]); // znormalizowana
  });

  group('błędy semantyczne', () {
    const przypadki = {
      'sphere s { center: (0, 0); radius: 1; }':
          'wektor musi mieć 3 składowe, ma 2',
      'sphere s { center: (0, 0, 0); radius: 0; }':
          'promień musi być dodatni, jest 0.0',
      'sphere s { center: (0, 0, 0); }':
          'sphere "s": brak wymaganej właściwości "radius"',
      'plane p { normal: (0, 1, 0); offset: 1 / 0; }':
          '"offset" = Infinity — wartość musi być skończoną liczbą float32',
      'box b { min: 1; max: (1, 1, 1); }':
          '"min" musi być typu wektor, jest liczba',
      'box b { min: (0, 0, 0); max: (1, 1, 1); material: b; }':
          '"b" to box, a nie material',
      'material m { color: (1, 1, 1); roughness: 2; }':
          'chropowatość musi być w [0, 1], jest 2.0',
      'sphere s { center: c; radius: 1; }': 'nieznana nazwa "c"',
      'sphere s { center: (0, 0, 0); radius: 1e300; }':
          '"radius" = 1e+300 — wartość musi być skończoną liczbą float32',
      'plane p { normal: (1e-200, 0, 0); offset: 0; }':
          'normalna nie może być wektorem zerowym',
    };
    for (final MapEntry(key: zrodlo, value: oczekiwany) in przypadki.entries) {
      test(zrodlo, () => expect(blad(zrodlo), oczekiwany));
    }
  });

  test('długa suma to błąd, nie przepełnienie stosu', () {
    expect(
      blad('let a = 1${'+1' * 100000};'),
      'wyrażenie zbyt złożone (limit: 500 poziomów)',
    );
  });

  test('zapis i odczyt .scnb (widoki bez kopii)', () {
    final s = kompiluj(poprawna).$1!;
    final plik = zapiszScnb(s);
    final s2 = czytajScnb(plik);
    expect(s2.kule, s.kule);
    expect(s2.plaszczyzny, s.plaszczyzny);
    expect(s2.kule.buffer == plik.buffer, isTrue);
    expect(
      () => czytajScnb(Uint8List.sublistView(plik, 0, plik.length - 4)),
      throwsFormatException,
    );
  });

  test('kompiluj nigdy nie rzuca (fuzzing, 20 000 wejść)', () {
    final f = Fuzzer([poprawna], ziarno: 7);
    for (var i = 0; i < 20000; i++) {
      final s = f.nastepny();
      try {
        kompiluj(s);
      } catch (e) {
        bool pada(String x) {
          try {
            kompiluj(x);
            return false;
          } catch (_) {
            return true;
          }
        }

        fail(
          '${e.runtimeType} dla "${minimalizuj(s, pada).replaceAll('\n', r'\n')}"\n$e',
        );
      }
    }
  });
}
```

Zapisz jako `test/kompilator_test.dart`. Przykład błędu, który znajduje test fuzzingowy: gdy pomijanie kaskad jest zrobione przez `break` w pętli sprawdzającej wymagane właściwości (zamiast `return null`), uszkodzony obiekt przechodzi dalej bez wymaganych pól. Fuzzer zminimalizował ten przypadek do 8 znaków:

```console
$ dart test test/kompilator_test.dart
+13 -1: kompiluj nigdy nie rzuca (fuzzing, 20 000 wejść) [E]
  _TypeError dla "plane p{"
  type 'Null' is not a subtype of type 'Wek3' in type cast
```

Po poprawce:

```console
$ dart test
+29: All tests passed!
```

(Wszystkie testy projektu: tabelaryczne z 1.4, wzorcowe, właściwości i fuzz z 5.1 oraz kompilatora.)

### Pomiar etapów

Generator dużej sceny — siatka 100 000 kul i prostopadłościanów:

```dart
// plik: bin/scena_gen.dart
import 'dart:io';
import 'dart:math';

/// Generuje scenę: [n] kul i prostopadłościanów w siatce, 8 materiałów.
void main(List<String> args) {
  final n = int.parse(args[1]);
  final r = Random(1);
  final sb = StringBuffer('let skala = 0.5;\n');
  for (var m = 0; m < 8; m++) {
    sb.writeln(
      'material m$m { color: rgb(${r.nextDouble().toStringAsFixed(3)}, '
      '${r.nextDouble().toStringAsFixed(3)}, ${r.nextDouble().toStringAsFixed(3)}); '
      'roughness: ${(m / 7).toStringAsFixed(2)}; }',
    );
  }
  sb.writeln('plane podloga { normal: (0, 1, 0); offset: 0; }');
  for (var i = 0; i < n; i++) {
    final (x, z) = (i % 100, i ~/ 100);
    if (i.isEven) {
      sb.writeln(
        'sphere k$i { center: ($x, skala * ${r.nextInt(5)} + 1, $z); '
        'radius: skala * ${(0.2 + r.nextDouble() * 0.3).toStringAsFixed(3)}; material: m${i % 8}; }',
      );
    } else {
      sb.writeln(
        'box b$i { min: ($x - 0.4, 0, $z - 0.4); max: ($x + 0.4, ${r.nextInt(3) + 1}, $z + 0.4); }',
      );
    }
  }
  File(args[0]).writeAsStringSync(sb.toString());
  print('${args[0]}: $n obiektów, ${File(args[0]).lengthSync() >> 10} KB');
}
```

```console
$ dart run bin/scena_gen.dart duza.scn 100000
duza.scn: 100000 obiektów, 8064 KB
$ dart compile exe bin/scenec.dart -o scenec
$ ./scenec duza.scn -o duza.scnb --czasy
lekser: 234 ms
lekser + parser Pratta: 391 ms
lekser + parser odporny: 712 ms
kompiluj (całość): 480 ms
kompilacja w Isolate.run: 460 ms
materiały: 9, kule: 50000, prostopadłościany: 50000, płaszczyzny: 1
zapisano duza.scnb (3200200 B)
```

(Kolejne uruchomienia: lekser 178–252 ms, Pratt 317–391 ms, odporny 712–789 ms, całość 480–518 ms. Przed dodaniem szybkiej ścieżki „całość” wynosiła 765–829 ms.)

Wnioski:

- **Lekser to ponad połowa czasu parsowania** — 3 mln tokenów, z alokacją obiektu `Token` na każdy. Moduł 1.1 pokazał, jak go przyspieszyć (pakowanie tokenów); tu ważniejsza jest czytelność.
- **Parser odporny jest ok. 2× wolniejszy** od zwykłego. Szybka ścieżka skróciła kompilację poprawnych plików o ok. 40%, a plik z błędem parsowany jest za to dwa razy.
- **Ewaluacja, walidacja i pakowanie** to tylko ok. 90 ms na 100 000 obiektów. Gdyby trzeba było przyspieszyć, kolejnym krokiem byłoby pominięcie AST (ewaluacja w parserze) albo równoległe parsowanie (moduł 4.2) — dopóki pół sekundy na 8 MB sceny w osobnym isolate'cie wystarcza, nie ma po co komplikować kodu.
- **`Isolate.run` nie dodaje mierzalnego kosztu** w porównaniu z kompilacją w głównym isolate'cie — wynik wraca przez `Isolate.exit`.

> **W aplikacji graficznej:** plik `.scnb` z widokami bez kopii pasuje na format pośredni: kompilujesz `.scn` raz (przy zapisie w edytorze albo w procesie budowania zasobów), a aplikacja przy starcie wczytuje 3 MB i nakłada na nie widoki `Float32List` — bez leksera i parsera na ścieżce ładowania. Pliki `.scn` zostają formatem źródłowym dla ludzi i systemu kontroli wersji.

## Ściągawka

| Etap | Moduł | Co może pójść źle | Jak zgłaszamy |
|------|-------|-------------------|----------------|
| leksykalny | 1.1, 5.1 | nieznany znak, zła ucieczka | `BladSkladni` z zakresem |
| składniowy | 1.3–1.4 | brakujący `;`, nawias | wszystkie błędy, bez kaskad |
| nazwy i typy | 1.5 | nieznana nazwa, `wektor + liczba` | `BladSkladni` z zakresem węzła |
| schemat | 6.1 | nieznana / brakująca / powtórzona właściwość | zakres nazwy właściwości |
| wartości | 6.1 | promień ≤ 0, NaN, normalna zerowa, `min > max` | zakres wartości |

---

## Podsumowanie

1. Kompilator to złożenie etapów z poprzednich modułów; każdy etap zgłasza błędy w tej samej postaci (`BladSkladni` z zakresem), więc jeden formatter obsługuje wszystkie.
2. Schemat jako dane daje walidację i komunikaty z listą dozwolonych właściwości.
3. Błędy semantyczne zbieraj wszystkie naraz, ale nie zgłaszaj kaskad: obiekt z błędem składni pomiń w całości.
4. Sprawdzaj wartości, które na GPU psują obraz bez komunikatu: NaN, nieskończoności, zerowe normalne, odwrócone prostopadłościany.
5. Płaskie bufory z polami całkowitymi zapisanymi jako bity w tym samym `ByteBuffer`; shader czyta je przez `floatBitsToUint`/`bitcast`.
6. Szybka ścieżka (zwykły parser) + dokładna diagnostyka tylko przy błędzie.
7. Fuzzing kompilatora znajduje błędy, których testy tabelaryczne nie przewidzą.

---

## Ćwiczenia

### Ćwiczenie 1: Bity materiału (Przewidź wynik)

```dart
import 'dart:typed_data';

void main() {
  final bufor = Float32List(4);
  final calkowite = Uint32List.view(bufor.buffer);
  calkowite[1] = 3;
  bufor[2] = 3;
  print(bufor);
  print(calkowite);
  print(bufor[1] == 0);
  print(calkowite[1] == bufor[1].toInt());
}
// Oczekiwane wyjście:
// [0.0, 4.203895392974451e-45, 3.0, 0.0]
// [0, 3, 1077936128, 0]
// false
// false
```

<details><summary>Odpowiedź</summary>

- `calkowite[1] = 3` zapisuje bity `0x00000003` — jako float32 to liczba subnormalna 3 × 2^-149 ≈ `4.2e-45`.
- `bufor[2] = 3` zapisuje float `3.0` = bity `0x40400000` = 1077936128 jako `uint32`.
- `bufor[1] == 0` to `false` — liczba jest bardzo mała, ale niezerowa.
- `bufor[1].toInt()` to 0, a nie 3 — konwersja wartości to nie to samo co reinterpretacja bitów. Ten sam błąd w shaderze (`uint(x)` zamiast `floatBitsToUint(x)`) daje wszystkim obiektom materiał 0.

</details>

### Ćwiczenie 2: Pominięta kaskada (Znajdź błąd)

Uproszczona walidacja kuli. Programista chciał nie zgłaszać brakujących właściwości dla obiektów z błędem składni. Dlaczego program się wywraca?

```dart
({double x, double y, double z})? waliduj(
  Map<String, Object> wlasciwosci,
  bool uszkodzony,
  List<String> bledy,
) {
  var ok = true;
  for (final wymagana in ['center', 'radius']) {
    if (uszkodzony) break;
    if (!wlasciwosci.containsKey(wymagana)) {
      bledy.add('brak "$wymagana"');
      ok = false;
    }
  }
  if (!ok) return null;
  final c = wlasciwosci['center'] as List<double>;
  return (x: c[0], y: c[1], z: c[2]);
}

void main() {
  final bledy = <String>[];
  print(waliduj({'center': [0.0, 1.0, 0.0], 'radius': 1.0}, false, bledy));
  print(waliduj({'radius': 1.0}, false, bledy));
  print(bledy);
  try {
    print(waliduj({'radius': 1.0}, true, bledy));
  } catch (e) {
    print('${e.runtimeType}: $e');
  }
}
// Oczekiwane wyjście:
// (x: 0.0, y: 1.0, z: 0.0)
// null
// [brak "center"]
// _TypeError: type 'Null' is not a subtype of type 'List<double>' in type cast
```

<details><summary>Odpowiedź</summary>

`break` pomija sprawdzanie, ale zostawia `ok == true`, więc funkcja przechodzi do budowania wyniku z niekompletnej mapy i rzutowanie `null as List<double>` rzuca `TypeError`. Pominięcie komunikatów musi oznaczać pominięcie **obiektu**:

```dart
({double x, double y, double z})? waliduj(
  Map<String, Object> wlasciwosci,
  bool uszkodzony,
  List<String> bledy,
) {
  if (uszkodzony) return null; // błąd już zgłoszono; nie dokładamy kaskady
  var ok = true;
  for (final wymagana in ['center', 'radius']) {
    if (!wlasciwosci.containsKey(wymagana)) {
      bledy.add('brak "$wymagana"');
      ok = false;
    }
  }
  if (!ok) return null;
  final c = wlasciwosci['center'] as List<double>;
  return (x: c[0], y: c[1], z: c[2]);
}

void main() {
  final bledy = <String>[];
  print(waliduj({'center': [0.0, 1.0, 0.0], 'radius': 1.0}, false, bledy));
  print(waliduj({'radius': 1.0}, false, bledy));
  print(bledy);
  print(waliduj({'radius': 1.0}, true, bledy));
}
// Oczekiwane wyjście:
// (x: 0.0, y: 1.0, z: 0.0)
// null
// [brak "center"]
// null
```

To ten sam błąd, który pokazuje wydruk fuzzera w sekcji 4.

</details>

### Ćwiczenie 3: Mapy do bufora (Przepisz idiomatycznie)

Wynik „kompilacji” jako lista map, spłaszczany do bufora tuż przed wysłaniem na GPU. Przepisz tak, żeby od razu powstawał `Float32List` w układzie z sekcji 1 (8 liczb na kulę, indeks materiału jako bity `uint32` w polu 4).

```dart
import 'dart:typed_data';

void main() {
  final kule = <Map<String, dynamic>>[
    {'center': [0.0, 1.0, 0.0], 'radius': 1.0, 'material': 2},
    {'center': [3.0, 0.5, -1.0], 'radius': 0.5, 'material': 0},
  ];
  final plaskie = <double>[];
  for (final k in kule) {
    plaskie.addAll((k['center'] as List).cast<double>());
    plaskie.add(k['radius'] as double);
    plaskie.add((k['material'] as int).toDouble());
    plaskie.addAll([0, 0, 0]);
  }
  final bufor = Float32List.fromList(plaskie);
  print(bufor);
}
// Oczekiwane wyjście:
// [0.0, 1.0, 0.0, 1.0, 2.0, 0.0, 0.0, 0.0, 3.0, 0.5, -1.0, 0.5, 0.0, 0.0, 0.0, 0.0]
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:typed_data';

typedef Kula = ({double x, double y, double z, double r, int material});

Float32List spakuj(List<Kula> kule) {
  final f = Float32List(kule.length * 8);
  final u = Uint32List.view(f.buffer);
  for (final (i, k) in kule.indexed) {
    f.setAll(i * 8, [k.x, k.y, k.z, k.r]);
    u[i * 8 + 4] = k.material; // bity, nie wartość
  }
  return f;
}

void main() {
  final bufor = spakuj([
    (x: 0, y: 1, z: 0, r: 1, material: 2),
    (x: 3, y: 0.5, z: -1, r: 0.5, material: 0),
  ]);
  print(bufor);
  print(Uint32List.view(bufor.buffer)[4]);
}
// Oczekiwane wyjście:
// [0.0, 1.0, 0.0, 1.0, 2.802596928649634e-45, 0.0, 0.0, 0.0, 3.0, 0.5, -1.0, 0.5, 0.0, 0.0, 0.0, 0.0]
// 2
```

Zmiany: rekordy zamiast `Map<String, dynamic>` (literówka w kluczu to błąd kompilacji, nie `null` w czasie działania), jedna alokacja bufora o znanym rozmiarze zamiast rosnącej `List<double>` z opakowanymi liczbami, a przede wszystkim indeks materiału zapisany jako **bity** `uint32`. Oryginał zapisywał `2.0` jako float, czyli bity `0x40000000`; shader czytający pole przez `floatBitsToUint` dostałby 1073741824.

</details>

### Ćwiczenie 4: Nieużywane materiały (Zadanie)

Dodaj ostrzeżenia: materiał zdefiniowany, ale nieużyty przez żaden obiekt. Napisz `List<String> nieuzyteMaterialy(Scena scena)`, która przechodzi po AST (po instrukcjach i wszystkich wyrażeniach właściwości — odwołanie może być zagnieżdżone, np. w przyszłej funkcji `mix(a, b)`) i zwraca nazwy nieużytych materiałów w kolejności definicji. Przetestuj na scenie, w której jeden materiał jest używany bezpośrednio, drugi tylko w zmiennej `let`, a trzeci wcale.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:parsowanie/scena/ast.dart';
import 'package:parsowanie/scena/odporny.dart';

/// Wszystkie nazwy, do których odwołuje się wyrażenie.
Iterable<String> nazwy(Wyr w) sync* {
  switch (w) {
    case Nazwa(:final nazwa):
      yield nazwa;
    case Negacja(:final arg) || Skladowa(obiekt: final arg):
      yield* nazwy(arg);
    case Binarny(:final lewy, :final prawy):
      yield* nazwy(lewy);
      yield* nazwy(prawy);
    case Wektor(skladowe: final lista) || Wywolanie(argumenty: final lista):
      for (final e in lista) {
        yield* nazwy(e);
      }
    case Liczba() || Napis():
  }
}

List<String> nieuzyteMaterialy(Scena scena) {
  final materialy = [
    for (final i in scena.instrukcje)
      if (i case Obiekt(rodzaj: RodzajObiektu.material, :final nazwa)) nazwa,
  ];
  final uzyte = <String>{
    for (final i in scena.instrukcje)
      ...switch (i) {
        Let(:final wartosc) => nazwy(wartosc),
        Obiekt(:final wlasciwosci) => [for (final w in wlasciwosci) ...nazwy(w.wartosc)],
      },
  };
  return [for (final m in materialy) if (!uzyte.contains(m)) m];
}

void main() {
  final (scena, bledy) = analizuj('''
material czerwony { color: (1, 0, 0); }
material zielony { color: (0, 1, 0); }
material niebieski { color: (0, 0, 1); }
let ulubiony = zielony;
sphere a { center: (0, 0, 0); radius: 1; material: czerwony; }
''');
  print('błędy: $bledy');
  print('nieużyte: ${nieuzyteMaterialy(scena)}');
}
// Oczekiwane wyjście:
// błędy: []
// nieużyte: [niebieski]
```

Wynik zależy od definicji „użycia”: `zielony` jest przypisany do zmiennej `ulubiony`, której nikt nie używa — czy to użycie? Ta wersja liczy każde odwołanie w źródle (prosto i bez fałszywych alarmów). Dokładniejsza analiza śledziłaby, które zmienne są osiągalne z obiektów — to już analiza przepływu danych, jak w kompilatorach. Ostrzeżenia warto zwracać osobno od błędów (nie blokują kompilacji) i formatować tym samym `formatujBlad` z dopiskiem „ostrzeżenie”.

</details>

To koniec części 5. Wróć do [spisu treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie), żeby powtórzyć wybrane tematy.

<!-- nawigacja -->

---

**Poprzedni moduł:** [5.1 Testowanie parserów](../05-testowanie/01-testowanie-parserow.md) · **Następna część:** [6. Generowanie kodu](../../06-generowanie-kodu/00-start/01-generowanie-kodu-w-pigulce.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
