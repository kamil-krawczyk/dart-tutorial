---
id: "3.5"
title: "Wydajność współbieżności"
difficulty: "advanced"
section: "03-wydajnosc"
prerequisites:
  - "Isolate'y — prawdziwa równoległość"
  - "Rzetelny pomiar wydajności"
  - "Profiler CPU"
  - "Struktury danych pod wydajność"
---

# 3.5 Wydajność współbieżności

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Isolate'y — prawdziwa równoległość](../../01-jezyk/08-async/04-isolates.md) (porty, `Isolate.run`, `Isolate.exit`, `TransferableTypedData`), [Rzetelny pomiar wydajności](../02-profilowanie/01-rzetelny-pomiar.md), [Profiler CPU](../02-profilowanie/02-profiler-cpu.md), [Struktury danych pod wydajność](03-struktury-danych.md)
- **Cele nauki:**
  1. Znać zmierzone koszty: start isolate'u, wymiana wiadomości, kopiowanie różnych rodzajów danych, zwrot wyniku przez `Isolate.exit`.
  2. Przesyłać duże bufory bez zbędnych kopii i rozpoznawać pułapki: widok na bufor, domknięcie przechwytujące `this`.
  3. Dobierać podział pracy (pasy, przeplot, kolejka porcji) i wielkość porcji do zadania i do procesora.
  4. Profilować kilka isolate'ów naraz i odczytywać, który z nich jest wąskim gardłem.

---

Masz pętlę, która liczy się pół sekundy, i procesor z kilkoma rdzeniami. Pierwszy odruch to rozdzielić pracę po równo między isolate'y i oczekiwać tylu razy krótszego czasu, ile jest rdzeni. W praktyce wychodzi często dwa razy zamiast sześciu, a bywa, że trzy isolate'y są wolniejsze niż dwa. Czas znika w miejscach, których nie widać w kodzie: w kopiowaniu danych do workera, w czekaniu na najwolniejszą część i w narzucie zbyt drobnych porcji.

Moduł [8.4, część 1](../../01-jezyk/08-async/04-isolates.md) wyjaśnia model isolate'ów. Tutaj liczymy, ile on kosztuje. Równoległość w Darcie przyspiesza program tylko wtedy, gdy praca jednego isolate'u jest wyraźnie droższa niż przesłanie mu danych i odebranie wyniku. Do tego praca musi rozłożyć się równo na rdzenie, które w nowoczesnych procesorach nie są jednakowe.

Jedna reguła porządkuje ten moduł: **dane trzymaj w typowanych listach, wysyłaj je raz i dziel pracę na porcje, które trwają od pojedynczych do dziesiątek milisekund.**

Zanim do niej dojdziemy, zmierzymy każdy z tych kosztów osobno: start isolate'u i wiadomość, przesłanie danych w różnych postaciach oraz zwrot wyniku, potem dwa sposoby podziału pracy i wpływ wielkości porcji. Na końcu zobaczysz, jak profilować kilka isolate'ów naraz, żeby wskazać ten, który hamuje resztę.

---

## 1. Koszt startu i wymiany wiadomości

Najpierw dwie liczby bazowe: ile kosztuje `Isolate.run` z pustą funkcją oraz ile trwa wymiana wiadomości z workerem, który już działa. Czasy są krótkie, więc liczymy w tickach `Stopwatch`, a nie w mikrosekundach, i bierzemy medianę z 301 prób po rozgrzewce.

```dart
import 'dart:async';
import 'dart:isolate';

/// Liczba ticków `Stopwatch` na sekundę.
final _czestotliwosc = Stopwatch().frequency;

/// Mediana czasów; [t] w tickach `Stopwatch`, wynik w µs.
String mediana(List<int> t) {
  final s = [...t]..sort();
  final m = s[s.length ~/ 2]; // proby jest nieparzyste
  return (m * 1e6 / _czestotliwosc).toStringAsFixed(1);
}

void echo(SendPort doMain) {
  final port = ReceivePort();
  doMain.send(port.sendPort);
  port.listen((m) => m == null ? port.close() : doMain.send(m));
}

Future<void> main() async {
  const proby = 301;
  final sw = Stopwatch()..start();

  // 1. Isolate.run z pustą funkcją: start + wynik + sprzątanie.
  final run = <int>[];
  for (var i = 0; i < proby + 20; i++) {
    sw.reset();
    await Isolate.run(() => 0);
    if (i >= 20) run.add(sw.elapsedTicks);
  }

  // 2. Wymiana wiadomości z działającym workerem (round trip).
  final odp = ReceivePort();
  final wiadomosci = StreamIterator(odp);
  await Isolate.spawn(echo, odp.sendPort);
  await wiadomosci.moveNext();
  final doWorkera = wiadomosci.current as SendPort;
  final rt = <int>[];
  for (var i = 0; i < proby + 20; i++) {
    sw.reset();
    doWorkera.send(i);
    await wiadomosci.moveNext();
    if (i >= 20) rt.add(sw.elapsedTicks);
  }
  doWorkera.send(null);
  await wiadomosci.cancel();

  print('Isolate.run(() => 0):     ${mediana(run)} µs');
  print('round trip do workera:    ${mediana(rt)} µs');
}
// Przykładowe wyjście (zależy od maszyny):
// Isolate.run(() => 0):     56.8 µs
// round trip do workera:    4.0 µs
```

Ten sam program po kompilacji AOT, trzy uruchomienia:

```console
$ dart compile exe bin/start.dart -o build/start
Generated: /sciezka/build/start
$ build/start
Isolate.run(() => 0):     18.0 µs
round trip do workera:    1.5 µs
$ build/start
Isolate.run(() => 0):     19.2 µs
round trip do workera:    1.9 µs
$ build/start
Isolate.run(() => 0):     39.0 µs
round trip do workera:    2.7 µs
```

Wnioski:

- Start isolate'u w AOT kosztuje kilkanaście–kilkadziesiąt mikrosekund, w JIT około trzy razy więcej. Rozrzut jest duży, bo zależy od tego, na którym rdzeniu (P czy E) wylądował nowy wątek. Wzorzec „jeden `Isolate.run` na element” przy elementach liczonych w mikrosekundach to więc sam narzut.
- Wiadomość do działającego workera i odpowiedź to pojedyncze mikrosekundy. Długożyjący worker opłaca się więc już przy porcjach pracy rzędu dziesiątek mikrosekund.
- JIT i AOT różnią się tu kilkukrotnie. Wnioski o równoległości wyciągaj z pomiarów AOT, jeśli backend ma działać jako plik wykonywalny ([2.1](../02-profilowanie/01-rzetelny-pomiar.md)).

> **Pułapka:** w JIT każdy nowy isolate należy do tej samej grupy i korzysta z kodu skompilowanego przez innych, ale **liczniki wywołań** i decyzje optymalizatora też są wspólne dla grupy. Pierwszy pomiar równoległy w JIT obejmuje więc kompilację. Zrób najpierw przebieg rozgrzewkowy (tak jak w sekcjach 3 i 4).

---

## 2. Co kosztuje przesłanie danych

Wiadomość między isolate'ami jest kopiowana. Koszt kopii zależy jednak bardzo od tego, **jak** dane są zbudowane. Program wysyła do workera po 8 MB danych w różnych postaciach i mierzy czas do potwierdzenia odbioru:

```dart
import 'dart:async';
import 'dart:isolate';
import 'dart:typed_data';

class Punkt {
  final double x, y;
  Punkt(this.x, this.y);
}

/// Worker odpowiada krótkim potwierdzeniem na każdą wiadomość.
void worker(SendPort doMain) {
  final port = ReceivePort();
  doMain.send(port.sendPort);
  port.listen((m) {
    if (m == null) return port.close();
    if (m is TransferableTypedData) {
      doMain.send(m.materialize().asFloat64List().length);
    } else {
      doMain.send(1);
    }
  });
}

Future<void> main() async {
  const n = 1000000; // 1 mln liczb = 8 MB jako Float64List
  final odp = ReceivePort();
  final it = StreamIterator(odp);
  await Isolate.spawn(worker, odp.sendPort);
  await it.moveNext();
  final doWorkera = it.current as SendPort;

  final f64 = Float64List(n)..fillRange(0, n, 1.5);
  final przypadki = <String, Object Function()>{
    'Float64List (8 MB)': () => f64,
    'List<double>': () => List<double>.generate(n, (i) => i * 0.5),
    'List<int> (Smi)': () => List<int>.generate(n, (i) => i),
    'List<Punkt> (500 tys.)': () => [for (var i = 0; i < n ~/ 2; i++) Punkt(1, 2)],
    'String (8 mln znaków)': () => 'x' * (8 * n),
    'TransferableTypedData': () => f64, // opakowanie powstaje w pomiarze
  };

  for (final MapEntry(key: nazwa, value: utworz) in przypadki.entries) {
    final czasy = <int>[];
    for (var i = 0; i < 9; i++) {
      final dane = utworz(); // tworzenie danych poza pomiarem
      final sw = Stopwatch()..start();
      // fromList kopiuje bajty raz — to jest część kosztu, więc w pomiarze:
      final wiadomosc = nazwa == 'TransferableTypedData'
          ? TransferableTypedData.fromList([dane as Float64List])
          : dane;
      doWorkera.send(wiadomosc);
      await it.moveNext();
      czasy.add(sw.elapsedMicroseconds);
    }
    czasy.sort();
    print('${nazwa.padRight(24)} ${(czasy[4] / 1000).toStringAsFixed(2).padLeft(7)} ms');
  }
  doWorkera.send(null);
  await it.cancel();
}
// Przykładowe wyjście (zależy od maszyny):
// Float64List (8 MB)          0.79 ms
// List<double>                4.07 ms
// List<int> (Smi)             2.19 ms
// List<Punkt> (500 tys.)     50.69 ms
// String (8 mln znaków)       0.02 ms
// TransferableTypedData       0.57 ms
```

```console
$ dart compile exe bin/kopiowanie.dart -o build/kop && build/kop
Generated: /sciezka/build/kop
Float64List (8 MB)          0.60 ms
List<double>                2.82 ms
List<int> (Smi)             1.50 ms
List<Punkt> (500 tys.)     47.15 ms
String (8 mln znaków)       0.00 ms
TransferableTypedData       0.53 ms
```

Jak to czytać:

- **`Float64List`** to jeden obiekt z ciągłym blokiem bajtów, więc kopia to w praktyce `memcpy`.
- **`List<double>`** to tablica referencji do miliona osobnych obiektów `double` (pakowanie opisane w [3.1](01-jak-vm-wykonuje-kod.md)). Każdy z nich trzeba skopiować osobno, stąd kilka razy dłużej.
- **`List<int>`** z małymi liczbami (Smi) nie ma osobnych obiektów, ale to wciąż tablica referencji: VM sprawdza każdy element, zamiast skopiować blok bajtów jednym ruchem.
- **`List<Punkt>`** to najgorszy przypadek: pół miliona obiektów własnej klasy, każdy z dwoma polami `double`. Kopia trwa kilkadziesiąt razy dłużej niż te same liczby w `Float64List`. Jeśli backend przekazuje workerom geometrię jako listy obiektów, to prawdopodobnie tu traci czas.
- **`String`** jest niezmienny, więc VM go nie kopiuje. W obrębie grupy isolate'ów wystarczy przekazać referencję. Dotyczy to też innych obiektów głęboko niezmiennych, np. stałych `const`.
- **`TransferableTypedData`** kopiuje bajty raz, w `fromList` (jest to wliczone w pomiar). Potem przejście przez port i `materialize()` po stronie workera odbywają się bez kopii. Przy jednym przesłaniu zysk względem zwykłego `send` jest niewielki. Duży zysk pojawia się, gdy oszczędzasz w ten sposób drugą kopię albo gdy zamiast widoku, który zabrałby ze sobą cały bufor, przesyłasz tylko jego bajty (sekcja 2.2).

Kopię robi **nadawca**, synchronicznie, wewnątrz `send`. Dla `List<Punkt>` prawie cały zmierzony czas upływa więc w isolate'cie wysyłającym. Jeśli jest nim isolate interfejsu, te kilkadziesiąt milisekund to zgubione klatki, mimo że obliczenia wykonuje worker.

> **W aplikacji graficznej:** wierzchołki, kolory i piksele przekazuj workerom jako typowane listy w układzie SoA ([3.3](03-struktury-danych.md#5-struktura-tablic-soa-kontra-tablica-obiektów-aos)). Lista obiektów `Wierzcholek` może kosztować więcej przy samym przesłaniu niż przy obliczeniach w workerze.

### 2.1 Powrót wyniku: `Isolate.exit` a `send`

`Isolate.run` oddaje wynik przez `Isolate.exit`, które nie kopiuje grafu obiektów, tylko przekazuje go odbiorcy ([8.4, część 1](../../01-jezyk/08-async/04-isolates.md)). Ile to daje w praktyce?

```dart
import 'dart:isolate';
import 'dart:typed_data';

class Punkt {
  final double x, y;
  Punkt(this.x, this.y);
}

/// To samo 8 MB danych jako jedna typowana lista (x, y na przemian).
Float64List siatkaTyp() {
  final l = Float64List(1000000);
  for (var i = 0; i < l.length; i += 2) {
    l[i] = i / 2;
    l[i + 1] = 2;
  }
  return l;
}

List<Punkt> siatka() => [for (var i = 0; i < 500000; i++) Punkt(i * 1.0, 2)];

/// Wynik wysyłany zwykłym `send` (kopia), potem isolate kończy się sam.
Future<List<Punkt>> przezSend() async {
  final port = ReceivePort();
  await Isolate.spawn((SendPort p) => p.send(siatka()), port.sendPort);
  return await port.first as List<Punkt>;
}

Future<int> mediana(Future<Object?> Function() f) async {
  final czasy = <int>[];
  for (var i = 0; i < 9; i++) {
    final sw = Stopwatch()..start();
    await f();
    czasy.add(sw.elapsedMilliseconds);
  }
  return (czasy..sort())[4];
}

Future<void> main() async {
  print('tylko obliczenie (zwraca długość):  '
      '${await mediana(() => Isolate.run(() => siatka().length))} ms');
  print('Isolate.run zwraca listę (exit):    '
      '${await mediana(() => Isolate.run(siatka))} ms');
  print('send + koniec isolate\'u (kopia):    '
      '${await mediana(przezSend)} ms');
  print('Float64List: obliczenie / exit:     '
      '${await mediana(() => Isolate.run(() => siatkaTyp().length))} ms / '
      '${await mediana(() => Isolate.run(siatkaTyp))} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// tylko obliczenie (zwraca długość):  19 ms
// Isolate.run zwraca listę (exit):    29 ms
// send + koniec isolate'u (kopia):    56 ms
// Float64List: obliczenie / exit:     1 ms / 0 ms
```

```console
$ dart compile exe bin/powrot.dart -o build/pow && build/pow
Generated: /sciezka/build/pow
tylko obliczenie (zwraca długość):  14 ms
Isolate.run zwraca listę (exit):    32 ms
send + koniec isolate'u (kopia):    59 ms
Float64List: obliczenie / exit:     1 ms / 0 ms
```

`Isolate.exit` jest około dwa razy tańsze niż kopia, ale przy pół miliona obiektów nadal kosztuje kilkanaście milisekund. VM musi przejść cały graf i sprawdzić, czy da się go wysłać (np. czy nie zawiera `ReceivePort`). Typowana lista to jeden obiekt, więc wraca natychmiast. Wniosek jest ten sam co wyżej: **wynik też zwracaj w typowanej liście**.

### 2.2 Pułapka: widok na bufor wysyła cały bufor

Typowy pomysł na podział obrazu między workery to `Uint8List.sublistView`, czyli widok na fragment bez kopiowania. Widok jest jednak tylko „oknem” na wspólny `ByteBuffer`, a wysyłana jest cała jego zawartość:

```dart
import 'dart:isolate';
import 'dart:typed_data';

Future<void> main() async {
  final obraz = Uint8List(1920 * 1080 * 4);
  final pas = Uint8List.sublistView(obraz, 0, obraz.length ~/ 6);

  final (dl, bufor) =
      await Isolate.run(() => (pas.length, pas.buffer.lengthInBytes));
  print('widok:   $dl B, bufor u workera: $bufor B');

  final kopia = pas.sublist(0);
  final (dl2, bufor2) =
      await Isolate.run(() => (kopia.length, kopia.buffer.lengthInBytes));
  print('sublist: $dl2 B, bufor u workera: $bufor2 B');

  final paczka = TransferableTypedData.fromList([pas]);
  final bufor3 =
      await Isolate.run(() => paczka.materialize().lengthInBytes);
  print('TransferableTypedData z widoku: bufor u workera: $bufor3 B');
}
// Oczekiwane wyjście:
// widok:   1382400 B, bufor u workera: 8294400 B
// sublist: 1382400 B, bufor u workera: 1382400 B
// TransferableTypedData z widoku: bufor u workera: 1382400 B
```

Worker dostał pas obrazu Full HD (1/6), ale razem z całymi 8 MB bufora. Przy sześciu workerach to sześć pełnych kopii obrazu zamiast jednej. `sublist` (jawna kopia fragmentu) i `TransferableTypedData.fromList([widok])` kopiują tylko bajty widoku. Pomiar skutków tej pułapki znajdziesz w ćwiczeniu 3.

> **Pułapka:** ta sama zasada działa przy domknięciach. `Isolate.run(() => f(Uint8List.sublistView(obraz, a, b)))` przechwytuje `obraz`, czyli cały bufor, bo widok tworzy się dopiero w workerze. Twórz fragment **przed** wywołaniem `Isolate.run` i przekazuj go funkcji, która przechwytuje tylko ten fragment.

---

## 3. Podział pracy i skalowanie z liczbą rdzeni

Maszyna użyta do pomiarów ma 6 rdzeni: 2 wydajnościowe (P) i 4 energooszczędne (E). `Platform.numberOfProcessors` zwraca 6, ale rdzenie E liczą wolniej. Do tego zbiór Mandelbrota ma bardzo nierówny koszt wierszy: środek obrazu (wnętrze zbioru) wymaga 1000 iteracji na piksel, brzegi kilku. Porównujemy dwa podziały wierszy między `n` isolate'ów:

- **pasy**: isolate `k` liczy kolejne wiersze od `k·wys/n` do `(k+1)·wys/n`,
- **przeplot**: isolate `k` liczy wiersze `k`, `k+n`, `k+2n`, ...

```dart
import 'dart:isolate';
import 'dart:typed_data';

const szer = 1600, wys = 1000, maxIter = 1000;

/// Liczba iteracji dla wiersza [y] zbioru Mandelbrota.
/// Wiersze środkowe (wnętrze zbioru) są wielokrotnie droższe niż brzegowe.
void wiersz(int y, Uint16List cel, int offset) {
  final ci = (y / wys) * 2.4 - 1.2;
  for (var x = 0; x < szer; x++) {
    final cr = (x / szer) * 3.2 - 2.2;
    var zr = 0.0, zi = 0.0;
    var n = 0;
    while (n < maxIter && zr * zr + zi * zi <= 4) {
      final t = zr * zr - zi * zi + cr;
      zi = 2 * zr * zi + ci;
      zr = t;
      n++;
    }
    cel[offset + x] = n;
  }
}

/// Liczy wskazane wiersze; zwraca je spakowane jeden po drugim.
Uint16List licz(List<int> wiersze) {
  final wynik = Uint16List(wiersze.length * szer);
  for (var i = 0; i < wiersze.length; i++) {
    wiersz(wiersze[i], wynik, i * szer);
  }
  return wynik;
}

/// Podział statyczny: pas kolejnych wierszy na isolate.
List<List<int>> pasy(int n) => [
      for (var k = 0; k < n; k++)
        [for (var y = k * wys ~/ n; y < (k + 1) * wys ~/ n; y++) y],
    ];

/// Podział z przeplotem: wiersz y trafia do isolate'u y % n.
List<List<int>> przeplot(int n) => [
      for (var k = 0; k < n; k++) [for (var y = k; y < wys; y += n) y],
    ];

Future<int> zmierz(List<List<int>> podzial) async {
  final sw = Stopwatch()..start();
  await Future.wait([for (final w in podzial) Isolate.run(() => licz(w))]);
  return sw.elapsedMilliseconds;
}

Future<void> main() async {
  await zmierz(pasy(6)); // rozgrzewka (w JIT także kompilacja)
  final jeden = await zmierz(pasy(1));
  print('isolate\'y   pasy   przeplot   (1 isolate: $jeden ms)');
  for (final n in [1, 2, 3, 4, 6, 8, 12]) {
    final p = await zmierz(pasy(n));
    final q = await zmierz(przeplot(n));
    print('${'$n'.padLeft(5)}  ${'$p ms'.padLeft(8)} ${'$q ms'.padLeft(9)}'
        '   przyspieszenie ${(jeden / p).toStringAsFixed(1)}× / '
        '${(jeden / q).toStringAsFixed(1)}×');
  }
}
// Przykładowe wyjście (AOT, zależy od maszyny):
// isolate'y   pasy   przeplot   (1 isolate: 723 ms)
//     1    734 ms    774 ms   przyspieszenie 1.0× / 0.9×
//     2    382 ms    389 ms   przyspieszenie 1.9× / 1.9×
//     3    541 ms    305 ms   przyspieszenie 1.3× / 2.4×
//     4    375 ms    270 ms   przyspieszenie 1.9× / 2.7×
//     6    319 ms    201 ms   przyspieszenie 2.3× / 3.6×
//     8    276 ms    193 ms   przyspieszenie 2.6× / 3.7×
//    12    268 ms    230 ms   przyspieszenie 2.7× / 3.1×
```

Wyjście pochodzi z pliku AOT (`dart compile exe bin/skalowanie.dart`), uruchomionego na nieobciążonej maszynie. Drugie uruchomienie dało prawie identyczne liczby: przeplot przy 6 isolate'ach 202 ms, pasy 319 ms.

Co tu widać:

1. **Pasy przy 3 isolate'ach są wolniejsze niż przy 2.** Środkowy pas dostał prawie całe wnętrze zbioru i liczy się długo, a dwa pozostałe czekają bezczynnie. Czas równoległej pracy to czas **najwolniejszej** części.
2. **Przeplot wyrównuje koszt,** bo każdy isolate dostaje wiersze z całego obrazu. Przy 6 isolate'ach daje 3,6× zamiast 2,3×.
3. **Sufit to ok. 3,6×, a nie 6×.** Dwa rdzenie P i cztery wolniejsze rdzenie E dają łącznie mniej niż „6 rdzeni P”. System przydziela wątki do rdzeni sam, a Dart nie ma wpływu na to, który isolate trafi na który rdzeń.
4. **Więcej isolate'ów niż rdzeni** (8, 12) nie przyspiesza przeplotu. Przy pasach trochę pomaga, bo mniejsze pasy dają systemowi okazję do lepszego rozłożenia pracy. To dowód, że problemem pasów był nierówny podział, a nie liczba rdzeni.

> **W aplikacji graficznej:** kafle rasteryzacji, wiersze filtru, fragmenty siatki prawie nigdy nie mają równego kosztu. Zakładaj nierówność z góry: przeplot albo kolejka porcji (sekcja 4) zamiast „jeden pas na rdzeń”.

---

## 4. Granulacja: jak duże porcje?

Przeplot wymaga, żeby z góry wiedzieć, jak podzielić pracę. Ogólniejsze rozwiązanie to **kolejka porcji**: pula długożyjących workerów, z których każdy po skończeniu porcji dostaje następną. Pozostaje pytanie, jak duża ma być porcja. Za mała oznacza narzut na wiadomości, za duża przywraca nierówny podział. Ten sam obraz dzielimy na 25 600 kafli 8×8 pikseli:

```dart
import 'dart:async';
import 'dart:isolate';
import 'dart:typed_data';

const szer = 1600, wys = 1024, kafel = 8, maxIter = 1000;
const kafliWRzedzie = szer ~/ kafel; // 200
const kafli = kafliWRzedzie * (wys ~/ kafel); // 25 600

/// Liczy kafle [od, od+ile) zbioru Mandelbrota; wynik: iteracje pikseli.
Uint16List liczKafle(int od, int ile) {
  final wynik = Uint16List(ile * kafel * kafel);
  var i = 0;
  for (var k = od; k < od + ile; k++) {
    final x0 = (k % kafliWRzedzie) * kafel, y0 = (k ~/ kafliWRzedzie) * kafel;
    for (var y = y0; y < y0 + kafel; y++) {
      final ci = (y / wys) * 2.4 - 1.2;
      for (var x = x0; x < x0 + kafel; x++) {
        final cr = (x / szer) * 3.2 - 2.2;
        var zr = 0.0, zi = 0.0, n = 0;
        while (n < maxIter && zr * zr + zi * zi <= 4) {
          final t = zr * zr - zi * zi + cr;
          zi = 2 * zr * zi + ci;
          zr = t;
          n++;
        }
        wynik[i++] = n;
      }
    }
  }
  return wynik;
}

/// Długożyjący worker nr [id]: dostaje (od, ile), odsyła (id, wynik albo błąd).
void worker((SendPort, int) start) {
  final (doMain, id) = start;
  final port = ReceivePort();
  doMain.send(port.sendPort);
  port.listen((m) {
    if (m == null) return port.close();
    final (int od, int ile) = m as (int, int);
    try {
      doMain.send((id, liczKafle(od, ile)));
    } catch (e, st) {
      doMain.send((id, RemoteError('$e', '$st')));
    }
  });
}

/// Pula [n] workerów pobierających porcje po [porcja] kafli z kolejki.
Future<int> pula(int n, int porcja) async {
  final sw = Stopwatch()..start();
  final odp = ReceivePort();
  final it = StreamIterator(odp);
  final porty = <SendPort>[];
  for (var i = 0; i < n; i++) {
    await Isolate.spawn(worker, (odp.sendPort, i));
    await it.moveNext();
    porty.add(it.current as SendPort);
  }
  var nastepny = 0, wPracy = 0;
  final wolne = [for (var i = 0; i < n; i++) i];
  void rozdaj() {
    while (wolne.isNotEmpty && nastepny < kafli) {
      final ile = (kafli - nastepny).clamp(0, porcja);
      porty[wolne.removeLast()].send((nastepny, ile));
      nastepny += ile;
      wPracy++;
    }
  }

  try {
    rozdaj();
    while (wPracy > 0) {
      await it.moveNext();
      final (int id, Object wynik) = it.current as (int, Object);
      if (wynik is RemoteError) throw wynik;
      wPracy--;
      wolne.add(id); // ten worker jest wolny: dostanie następną porcję
      rozdaj();
    }
  } finally {
    for (final p in porty) {
      p.send(null); // także po błędzie: inaczej isolate'y trzymałyby proces
    }
    await it.cancel();
  }
  return sw.elapsedMilliseconds;
}

Future<void> main() async {
  await pula(6, 64); // rozgrzewka
  final sw = Stopwatch()..start();
  await Future.wait([for (var k = 0; k < kafli; k++) Isolate.run(() => liczKafle(k, 1))]);
  print('Isolate.run na każdy kafel:     ${sw.elapsedMilliseconds} ms');
  for (final porcja in [1, 16, 256, 1024, 4267]) {
    print('pula 6 workerów, porcja ${'$porcja'.padLeft(4)}: ${await pula(6, porcja)} ms');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// Isolate.run na każdy kafel:     1105 ms
// pula 6 workerów, porcja    1: 317 ms
// pula 6 workerów, porcja   16: 202 ms
// pula 6 workerów, porcja  256: 197 ms
// pula 6 workerów, porcja 1024: 203 ms
// pula 6 workerów, porcja 4267: 325 ms
```

```console
$ dart compile exe bin/granulacja.dart -o build/gran && build/gran
Generated: /sciezka/build/gran
Isolate.run na każdy kafel:     583 ms
pula 6 workerów, porcja    1: 304 ms
pula 6 workerów, porcja   16: 193 ms
pula 6 workerów, porcja  256: 192 ms
pula 6 workerów, porcja 1024: 209 ms
pula 6 workerów, porcja 4267: 310 ms
```

Krzywa ma kształt litery U:

- **`Isolate.run` na każdy kafel** jest najwolniejszy: 25 600 startów isolate'u. W JIT jeszcze gorzej (1105 ms).
- **Porcja 1** to 25 600 wiadomości tam i z powrotem. Przy kaflu trwającym kilkadziesiąt mikrosekund narzut na wiadomość jest wyraźny.
- **Porcje 16–1024** dają minimum (ok. 190–210 ms), czyli tyle, ile przeplot w sekcji 3. Szerokie płaskie dno oznacza, że dokładny wybór nie jest krytyczny.
- **Porcja 4267** to 6 porcji na 6 workerów, czyli z powrotem „pasy”, z tym samym nierównym podziałem.

Praktyczna reguła: porcja powinna trwać **od ok. 1 ms do kilku ms**, a porcji powinno być **co najmniej kilka razy więcej niż workerów**. Wtedy narzut na wiadomości jest pomijalny, a ostatnie porcje kończą się mniej więcej równocześnie.

> **Pułapka:** w pętli rozdzielającej porcje łatwo założyć, że workery odpowiadają w tej kolejności, w jakiej dostały pracę. Nie odpowiadają: porcje trwają różnie długo. Dlatego worker odsyła swój numer (`(id, wynik)`), a pula oznacza jako wolny właśnie ten worker.

> **Pułapka:** nieobsłużony wyjątek w workerze kończy jego isolate, odpowiedź nie przychodzi, a pętla `while (wPracy > 0)` czeka bez końca. Dlatego worker łapie wyjątek i odsyła go jako odpowiedź (`RemoteError` przenosi treść i stos jako napisy), a pula rzuca go u siebie. Isolate'u zakończonego z zewnątrz (`kill`) tak nie wykryjesz: do tego służy port `onExit` w `Isolate.spawn`.

---

## 5. Profilowanie wielu isolate'ów

Profiler VM zbiera próbki **osobno dla każdego isolate'u** ([2.2](../02-profilowanie/02-profiler-cpu.md)), więc pytanie „co robi worker X” ma precyzyjną odpowiedź. Program włącza własny VM Service (jak w [2.2, sekcja 5](../02-profilowanie/02-profiler-cpu.md#5-profilowanie-fragmentu-kodu-w-tym-samym-procesie)), uruchamia dwa workery z nazwami (`debugName`) i dla każdego pobiera próbki przez `getCpuSamples`. Identyfikator isolate'u w protokole daje `Service.getIsolateId(isolate)`.

```dart
import 'dart:async';
import 'dart:developer';
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

@pragma('vm:never-inline')
double rozmycie(int n) {
  var s = 0.0;
  for (var i = 0; i < n; i++) {
    s += (i % 7) * 0.25;
  }
  return s;
}

@pragma('vm:never-inline')
int parsujLiczby(String tekst) {
  var suma = 0;
  for (final slowo in tekst.split(',')) {
    suma += int.parse(slowo);
  }
  return suma;
}

/// Worker liczy ok. 0,5 s, melduje „gotowe” i czeka na sygnał końca,
/// żeby jego próbki były jeszcze dostępne.
void worker((SendPort, String) start) {
  final (doMain, rodzaj) = start;
  final stop = ReceivePort();
  final sw = Stopwatch()..start();
  var wynik = 0.0;
  final tekst = List.generate(10000, (i) => '$i').join(',');
  while (sw.elapsedMilliseconds < 500) {
    wynik += rodzaj == 'filtr' ? rozmycie(100000) : parsujLiczby(tekst);
  }
  doMain.send((rodzaj, wynik, stop.sendPort));
  stop.first.then((_) => stop.close());
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  await serwis.setFlag('profiler', 'true');

  final odp = ReceivePort();
  final it = StreamIterator(odp);
  final izolaty = <String, Isolate>{
    for (final r in ['filtr', 'parser'])
      r: await Isolate.spawn(worker, (odp.sendPort, r), debugName: r),
  };
  final stopy = <SendPort>[];
  for (var i = 0; i < izolaty.length; i++) {
    await it.moveNext();
    stopy.add((it.current as (String, double, SendPort)).$3);
  }

  final vm = await serwis.getVM();
  print('isolate\'y w VM: ${vm.isolates!.map((i) => i.name).join(', ')}');
  for (final MapEntry(key: nazwa, value: iso) in izolaty.entries) {
    final id = Service.getIsolateId(iso)!;
    final cpu = await serwis.getCpuSamples(id, 0, 1 << 62);
    final self = <String, int>{};
    for (final p in cpu.samples!) {
      if (p.stack!.isEmpty) continue;
      final f = cpu.functions![p.stack!.first].function;
      final n = f is FuncRef ? f.name! : (f as NativeFunction).name!;
      self.update(n, (v) => v + 1, ifAbsent: () => 1);
    }
    final top = self.entries.toList()..sort((a, b) => b.value - a.value);
    final wazne = top.where((e) => e.value * 10 >= cpu.sampleCount!); // ≥ 10%
    print('$nazwa: ${cpu.sampleCount} próbek, najczęściej: '
        '${wazne.map((e) => '${e.key} ${(100 * e.value / cpu.sampleCount!).round()}%').join(', ')}');
  }

  for (final s in stopy) {
    s.send(null);
  }
  await it.cancel();
  await serwis.dispose();
  await Service.controlWebServer(enable: false, silenceOutput: true);
}
// Przykładowe wyjście (zależy od maszyny):
// isolate'y w VM: main, filtr, parser
// filtr: 311 próbek, najczęściej: rozmycie 99%
// parser: 307 próbek, najczęściej: _splitWithCharCode 28%, _tryParseSmi 18%, _substringUncheckedNative 15%, parse 12%
```

Szczegóły, które mają znaczenie:

- **Workery czekają na sygnał końca.** Próbki należą do isolate'u, a po jego zakończeniu `getCpuSamples` nie ma już czego zwrócić. W długożyjącej puli to naturalne. Przy `Isolate.run` profiluj w trakcie pracy (okno czasowe jak w 2.2) albo użyj DevTools, który pobiera próbki na bieżąco.
- **`debugName`** pojawia się w `getVM().isolates`, w DevTools (lista isolate'ów w selektorze u dołu ekranu) i w edytorze, gdzie każdy isolate jest osobnym wątkiem ([1.1](../01-debugowanie/01-debuger-w-edytorze.md#6-wiele-isolateów)). Nazywaj workery, bo domyślne nazwy niewiele mówią. `Isolate.run` też przyjmuje `debugName`.
- **Profil jednego isolate'u nie pokazuje czekania.** Jeśli `main` spędza czas na czekaniu na workery, to nie wynika z jego próbek. Do analizy „kto na kogo czeka” służy timeline z `TimelineTask` i przepływami między isolate'ami ([2.3](../02-profilowanie/03-timeline.md)). W DevTools (zakładka Performance) każdy isolate ma tam osobny wiersz z wątkiem.

> **W aplikacji graficznej:** gdy równoległa wersja jest wolniejsza od oczekiwań, sprawdź trzy rzeczy w tej kolejności. (1) Czy jakiś worker liczy wyraźnie dłużej niż inne (nierówny podział, sekcja 3)? (2) Czy w profilu workera widać kopiowanie i alokacje zamiast obliczeń (sekcja 2)? (3) Czy `main` nie jest wąskim gardłem, bo sam składa wyniki albo przygotowuje dane?

## Ściągawka

| Operacja | Zmierzony koszt (AOT, A18 Pro) | Na co uważać |
|----------|-------------------------------|--------------|
| `Isolate.run(() => 0)` | ok. 18 µs (JIT: ok. 57 µs) | na każdy mały element to za dużo |
| wiadomość tam i z powrotem do działającego workera | ok. 1–2 µs (JIT: 4 µs) | przy bardzo małych porcjach ten koszt przeważa |
| wysłanie `Float64List` 8 MB | ok. 0,6 ms | kopia bajtów, liniowa |
| wysłanie `List<double>` 1 mln | ok. 3 ms | każdy `double` to osobny obiekt |
| wysłanie 500 tys. obiektów `Punkt` | ok. 47 ms | grafy obiektów to najdroższy przypadek |
| wysłanie `String` 8 mln znaków | ok. 0 ms | niezmienne napisy są współdzielone |
| widok (`sublistView`) na 1/6 bufora | kopia **całego** bufora | wyślij `sublist` albo `TransferableTypedData` |
| zwrot wyniku przez `Isolate.exit` | bez kopii, ale z przejściem po grafie | typowana lista wraca natychmiast |
| skalowanie na 2P + 4E rdzeniach | najwyżej ok. 3,6× | rdzenie E są wolniejsze, a podział musi być równy |

---

## Podsumowanie

1. `Isolate.run` kosztuje kilkanaście–kilkadziesiąt µs w AOT (kilka razy więcej w JIT). Wiadomość do działającego workera to pojedyncze µs. Do wielu małych zadań używaj puli długożyjących workerów.
2. Koszt kopii zależy od struktury danych, nie od liczby bajtów. Typowana lista to `memcpy`. Lista obiektów jest kilkadziesiąt razy droższa. Niezmienne napisy w ogóle nie są kopiowane.
3. `Isolate.exit` (więc i wynik `Isolate.run`) nie kopiuje, ale przechodzi graf obiektów. Typowana lista wraca natychmiast.
4. Wysłanie widoku (`sublistView`) wysyła cały bufor. Używaj `sublist` albo `TransferableTypedData.fromList([widok])`. Uważaj też na domknięcia, które przechwytują duży bufor albo `this`.
5. Czas pracy równoległej to czas najwolniejszej części. Nierówny koszt (Mandelbrot, kafle sceny) wymaga przeplotu albo kolejki porcji. Na procesorach P+E nie oczekuj przyspieszenia równego liczbie rdzeni.
6. Porcje powinny trwać od milisekundy do kilku, a porcji powinno być kilka razy więcej niż workerów. Krzywa czasu od wielkości porcji ma kształt U z szerokim dnem.
7. Profiler zbiera próbki osobno dla każdego isolate'u. Nazywaj workery (`debugName`), profiluj je przed zakończeniem, a do analizy czekania używaj timeline'u.

---

## Ćwiczenia

### Ćwiczenie 1: Ile bajtów dojdzie? (Przewidź wynik)

Bufor ma 1000 bajtów. Co wypisze program?

```dart
import 'dart:isolate';
import 'dart:typed_data';

Future<void> main() async {
  final bufor = Uint8List(1000);
  final a = Uint8List.sublistView(bufor, 100, 200);
  final b = Uint8List.view(bufor.buffer, 900);
  final c = a.sublist(10, 20);
  for (final (nazwa, x) in [('a', a), ('b', b), ('c', c)]) {
    final (dl, buf, off) = await Isolate.run(
        () => (x.length, x.buffer.lengthInBytes, x.offsetInBytes));
    print('$nazwa: długość $dl, bufor $buf, offset $off');
  }
}
```

<details><summary>Odpowiedź</summary>

```dart
import 'dart:isolate';
import 'dart:typed_data';

Future<void> main() async {
  final bufor = Uint8List(1000);
  final a = Uint8List.sublistView(bufor, 100, 200);
  final b = Uint8List.view(bufor.buffer, 900);
  final c = a.sublist(10, 20);
  for (final (nazwa, x) in [('a', a), ('b', b), ('c', c)]) {
    final (dl, buf, off) = await Isolate.run(
        () => (x.length, x.buffer.lengthInBytes, x.offsetInBytes));
    print('$nazwa: długość $dl, bufor $buf, offset $off');
  }
}
// Oczekiwane wyjście:
// a: długość 100, bufor 1000, offset 100
// b: długość 100, bufor 1000, offset 900
// c: długość 10, bufor 10, offset 0
```

Widoki `a` i `b` przechodzą razem z całym buforem (1000 B) i zachowują swoje przesunięcia. Kopia `c` z `sublist` ma własny bufor o rozmiarze 10 B. Przy obrazach zamiast 1000 B mówimy o megabajtach powielanych dla każdego workera (sekcja 2.2).

</details>

### Ćwiczenie 2: Renderer, który wysyła scenę (Znajdź błąd)

Każde wywołanie `kafel` liczy coś drobnego, a mimo to 100 wywołań trwa ponad 100 ms. Dlaczego? Popraw kod.

```dart
import 'dart:isolate';
import 'dart:typed_data';

class Renderer {
  /// Duża scena: 2 mln współrzędnych (16 MB).
  final Float64List scena = Float64List(2000000);
  final int jasnosc;
  Renderer(this.jasnosc);

  double get srodekX => scena[0];

  /// Liczy jeden kafel w osobnym isolate'cie.
  Future<int> kafel(int k) => Isolate.run(() => k * jasnosc);
}

Future<void> main() async {
  final r = Renderer(3);
  final sw = Stopwatch()..start();
  final wyniki = await Future.wait([for (var k = 0; k < 100; k++) r.kafel(k)]);
  print('suma: ${wyniki.reduce((a, b) => a + b)}, czas: ${sw.elapsedMilliseconds} ms');
  print('środek sceny: ${r.srodekX}');
}
// Przykładowe wyjście (zależy od maszyny):
// suma: 14850, czas: 137 ms
// środek sceny: 0.0
```

<details><summary>Odpowiedź</summary>

Domknięcie `() => k * jasnosc` odwołuje się do pola, więc przechwytuje `this`. Do każdego z 100 isolate'ów trafia kopia całego obiektu `Renderer`, razem ze sceną o rozmiarze 16 MB. Rozwiązanie: funkcja statyczna, która dostaje tylko potrzebne wartości. Wtedy domknięcie przechwytuje dwie liczby całkowite.

```dart
import 'dart:isolate';
import 'dart:typed_data';

class Renderer {
  final Float64List scena = Float64List(2000000);
  final int jasnosc;
  Renderer(this.jasnosc);

  double get srodekX => scena[0];

  Future<int> kafel(int k) => _kafel(k, jasnosc);

  /// Statyczna: domknięcie przechwytuje tylko `k` i `jasnosc`, nie `this`.
  static Future<int> _kafel(int k, int jasnosc) =>
      Isolate.run(() => k * jasnosc);
}

Future<void> main() async {
  final r = Renderer(3);
  final sw = Stopwatch()..start();
  final wyniki = await Future.wait([for (var k = 0; k < 100; k++) r.kafel(k)]);
  print('suma: ${wyniki.reduce((a, b) => a + b)}, czas: ${sw.elapsedMilliseconds} ms');
  print('środek sceny: ${r.srodekX}');
}
// Przykładowe wyjście (zależy od maszyny):
// suma: 14850, czas: 13 ms
// środek sceny: 0.0
```

W AOT różnica jest jeszcze wyraźniejsza: 108–118 ms przed poprawką i 2 ms po niej. Przykład pokazuje też pułapkę pomiaru: dopóki pole `scena` nie było nigdzie **czytane** (nie było gettera `srodekX`), wersja AOT błędu nie wykazywała. Analiza całego programu (TFA, [3.1](01-jak-vm-wykonuje-kod.md)) usunęła nieużywane pole z klasy, więc nie było czego kopiować. Pomiar na uproszczonym przykładzie potrafi więc ukryć problem, który istnieje w pełnym programie.

</details>

### Ćwiczenie 3: Filtr na pasach obrazu (Przepisz idiomatycznie)

Funkcja zamienia obraz 4K RGBA (33 MB) na odcienie szarości w 6 isolate'ach:

<!-- pomin -->
```dart
Future<List<Uint8List>> zWidokami(Uint8List obraz, int n) {
  final dl = obraz.length ~/ n;
  return Future.wait([
    for (var k = 0; k < n; k++)
      Isolate.run(() => szarosc(Uint8List.sublistView(obraz, k * dl, (k + 1) * dl))),
  ]);
}
```

Przepisz ją tak, żeby każdy worker dostawał tylko swój pas, i zmierz różnicę. (Pełny program z funkcją `szarosc` jest w rozwiązaniu.)

<details><summary>Rozwiązanie referencyjne</summary>

Domknięcie przechwytuje `obraz`, więc każdy z 6 isolate'ów dostaje kopię całych 33 MB. Pas trzeba wyciąć przed `Isolate.run` i opakować w `TransferableTypedData` (jedna kopia samego pasa). Domknięcie tworzymy w osobnej funkcji `_pas`, żeby przechwytywało tylko paczkę, a nie zmienne pętli i `obraz`.

```dart
import 'dart:isolate';
import 'dart:typed_data';

const szer = 3840, wys = 2160; // 4K, RGBA = 33 MB

/// Odcienie szarości: (r + g + b) / 3 w każdym pikselu pasa.
Uint8List szarosc(Uint8List pas) {
  final wynik = Uint8List(pas.length ~/ 4);
  for (var i = 0, j = 0; i < pas.length; i += 4, j++) {
    wynik[j] = (pas[i] + pas[i + 1] + pas[i + 2]) ~/ 3;
  }
  return wynik;
}

/// Wersja „przed”: każdy isolate dostaje widok na swój pas.
Future<List<Uint8List>> zWidokami(Uint8List obraz, int n) {
  final dl = obraz.length ~/ n;
  return Future.wait([
    for (var k = 0; k < n; k++)
      Isolate.run(() => szarosc(Uint8List.sublistView(obraz, k * dl, (k + 1) * dl))),
  ]);
}

/// Wersja „po”: do isolate'u trafia tylko jego pas, bez drugiej kopii.
Future<List<Uint8List>> zPaczkami(Uint8List obraz, int n) {
  final dl = obraz.length ~/ n;
  return Future.wait([
    for (var k = 0; k < n; k++)
      _pas(TransferableTypedData.fromList(
          [Uint8List.sublistView(obraz, k * dl, (k + 1) * dl)])),
  ]);
}

Future<Uint8List> _pas(TransferableTypedData paczka) =>
    Isolate.run(() => szarosc(paczka.materialize().asUint8List()));

Future<void> main() async {
  final obraz = Uint8List(szer * wys * 4);
  for (var i = 0; i < obraz.length; i++) {
    obraz[i] = i * 31 & 0xff;
  }
  for (final (nazwa, f) in [('widoki', zWidokami), ('paczki', zPaczkami)]) {
    final czasy = <int>[];
    var suma = 0;
    for (var p = 0; p < 7; p++) {
      final sw = Stopwatch()..start();
      final pasy = await f(obraz, 6);
      czasy.add(sw.elapsedMilliseconds);
      suma = pasy.fold(0, (s, pas) => s + pas.fold(0, (a, b) => a + b));
    }
    czasy.sort();
    print('$nazwa: mediana ${czasy[3]} ms, suma kontrolna $suma');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// widoki: mediana 17 ms, suma kontrolna 1057924800
// paczki: mediana 5 ms, suma kontrolna 1057924800
```

To wyjście z JIT. W AOT: 14 ms kontra 4 ms. Wynik jest identyczny (suma kontrolna), a czas spada trzykrotnie, bo zamiast 6 × 33 MB kopiujemy łącznie 33 MB.

</details>

### Ćwiczenie 4: Równoległy histogram (Zadanie)

Napisz `histogramRownolegle(Uint8List rgba, int n)`, który liczy histogram jasności obrazu RGBA w `n` isolate'ach (pasy wycięte na granicach pikseli, przekazane jako `TransferableTypedData`, wyniki jako `Int32List` sumowane w `main`). Sprawdź zgodność z wersją sekwencyjną i zmierz przyspieszenie dla 2 i 6 isolate'ów na obrazie 4K. Czy równoległość się opłaca?

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

/// Histogram jasności (0..255) obrazu RGBA; jasność = (r*77 + g*150 + b*29) >> 8.
Int32List histogram(Uint8List rgba) {
  final h = Int32List(256);
  for (var i = 0; i < rgba.length; i += 4) {
    h[(rgba[i] * 77 + rgba[i + 1] * 150 + rgba[i + 2] * 29) >> 8]++;
  }
  return h;
}

/// Dzieli obraz na [n] pasów (granice na pełnych pikselach), każdy pas
/// przekazuje jako TransferableTypedData, a histogramy sumuje.
Future<Int32List> histogramRownolegle(Uint8List rgba, int n) async {
  final piksele = rgba.length ~/ 4;
  final czesci = await Future.wait([
    for (var k = 0; k < n; k++)
      _czesc(TransferableTypedData.fromList([
        Uint8List.sublistView(
            rgba, k * piksele ~/ n * 4, (k + 1) * piksele ~/ n * 4),
      ])),
  ]);
  final wynik = Int32List(256);
  for (final h in czesci) {
    for (var i = 0; i < 256; i++) {
      wynik[i] += h[i];
    }
  }
  return wynik;
}

Future<Int32List> _czesc(TransferableTypedData paczka) =>
    Isolate.run(() => histogram(paczka.materialize().asUint8List()));

int mediana(List<int> t) => (t..sort())[t.length ~/ 2];

Future<void> main() async {
  final obraz = Uint8List(3840 * 2160 * 4);
  for (var i = 0; i < obraz.length; i++) {
    obraz[i] = (i * 7919) >> 3 & 0xff;
  }
  final wzor = histogram(obraz);

  final sek = <int>[];
  for (var p = 0; p < 7; p++) {
    final sw = Stopwatch()..start();
    histogram(obraz);
    sek.add(sw.elapsedMicroseconds);
  }
  print('sekwencyjnie: ${mediana(sek) ~/ 1000} ms');

  for (final n in [2, Platform.numberOfProcessors]) {
    final czasy = <int>[];
    var zgodne = true;
    for (var p = 0; p < 7; p++) {
      final sw = Stopwatch()..start();
      final h = await histogramRownolegle(obraz, n);
      czasy.add(sw.elapsedMicroseconds);
      for (var i = 0; i < 256; i++) {
        zgodne &= h[i] == wzor[i];
      }
    }
    print('isolate\'y: $n, czas ${mediana(czasy) ~/ 1000} ms, zgodne: $zgodne');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// sekwencyjnie: 16 ms
// isolate'y: 2, czas 21 ms, zgodne: true
// isolate'y: 6, czas 20 ms, zgodne: true
```

To wyjście z JIT. W AOT, dwa uruchomienia:

```console
$ dart compile exe bin/cw4.dart -o build/cw4 && build/cw4 && build/cw4
Generated: /sciezka/build/cw4
sekwencyjnie: 12 ms
isolate'y: 2, czas 13 ms, zgodne: true
isolate'y: 6, czas 11 ms, zgodne: true
sekwencyjnie: 13 ms
isolate'y: 2, czas 12 ms, zgodne: true
isolate'y: 6, czas 9 ms, zgodne: true
```

Wynik jest poprawny, ale równoległość prawie nic nie daje. Histogram to kilka operacji na piksel, więc jest ograniczony przepustowością pamięci. Samo skopiowanie pasów w `TransferableTypedData.fromList` czyta i zapisuje tyle samo bajtów, ile przetwarza histogram. Opłacalność ocenia się więc stosunkiem **pracy na bajt** do kosztu przesłania bajtu, a nie czasem samego zadania. Histogram będzie się skalował, jeśli obraz **już jest** w workerach: worker sam go wczytał lub wygenerował, albo liczy kilka rzeczy na tych samych danych. Wtedy do `main` wracają tylko 256-elementowe histogramy.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [SIMD: Float32x4 i spółka](04-simd.md) · **Następny moduł:** [Projekt końcowy: od wolnego programu do szybkiego](../04-projekt/01-projekt-koncowy.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
