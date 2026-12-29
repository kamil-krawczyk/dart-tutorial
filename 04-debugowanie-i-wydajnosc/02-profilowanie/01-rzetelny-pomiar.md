---
id: "2.1"
title: "Rzetelny pomiar wydajności"
difficulty: "advanced"
section: "02-profilowanie"
prerequisites:
  - "Debugowanie i wydajność w pigułce"
  - "Programowe sterowanie VM: package:vm_service"
---

# 2.1 Rzetelny pomiar wydajności

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Debugowanie i wydajność w pigułce](../00-start/01-mapa-narzedzi.md), [Programowe sterowanie VM: package:vm_service](../01-debugowanie/03-vm-service-programowo.md), [`dart compile`](../../02-cli/03-uruchamianie-kompilacja/02-dart-compile.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego pojedynczy pomiar `Stopwatch` prawie zawsze kłamie: rozgrzewka JIT, eliminacja martwego kodu, szum systemu, rdzenie P/E.
  2. Zbudować własny mini-harness z rozgrzewką, kalibracją partii, medianą i percentylami.
  3. Używać `package:benchmark_harness` (`BenchmarkBase`, `AsyncBenchmarkBase`, `ScoreEmitterV2`, komenda `bench`) i znać jego pułapki.
  4. Porównywać ten sam kod w JIT i AOT, na macOS i na Linuksie, oraz pilnować regresji wydajności w CI.

> **Środowisko:** pomiary na macOS (Apple Silicon) z Dartem 3.14.2 i pakietem `benchmark_harness`. Część linuksowa (`PerfBenchmarkBase`, porównanie macOS–Linux, `taskset`): programy kompilowane na Macu przez `dart compile exe --target-os linux --target-arch arm64`, uruchamiane w kontenerze Podman Linux arm64 z `perf` (obraz `localhost/perf-bookworm` z modułu [2.5](05-profilery-natywne.md#program-i-kontener), uruchamiany z `--privileged`). Kontener działa w maszynie wirtualnej Podmana, więc linuksowe czasy są orientacyjne.

---

Typowa historia wygląda tak: przepisujesz pętlę, mierzysz raz `Stopwatch`, wychodzi dwa razy szybciej i zmiana idzie do repozytorium. Po wydaniu nic się nie poprawiło, a czasem jest gorzej. Oba pomiary mogły dotyczyć czego innego: pierwszy obejmował rozgrzewkę, drugi nie, kompilator usunął część pracy, bo nikt nie czytał wyniku, albo system przeniósł wątek na wolniejszy rdzeń.

Pomiar wydajności to eksperyment. Bez kontroli warunków dostajesz liczby, które wyglądają poważnie, a niczego nie znaczą. W Darcie dochodzą dwa czynniki specyficzne dla maszyny wirtualnej. Kompilator JIT zmienia kod *w trakcie* pomiaru. Kompilator optymalizujący może też usunąć obliczenia, których wyniku nikt nie używa.

Dlatego **porównuj stosunki, nie wartości bezwzględne**. Raportuj medianę i rozrzut, a nie najlepszy wynik z jednej próby.

Moduł pokazuje te źródła błędów po kolei, każde na programie, który sam uruchomisz. Potem składasz z nich własny harness, porównujesz go z `package:benchmark_harness`, sprawdzasz różnice między JIT i AOT oraz ustawiasz w CI próg, który wykrywa regresje. Od rzetelności tego pomiaru zależy każdy następny moduł o wydajności: profiler powie, gdzie szukać, ale dopiero pomiar rozstrzygnie, czy poprawka cokolwiek dała.

> Liczby w tym module pochodzą z MacBooka z układem Apple A18 Pro (2 rdzenie wydajnościowe P + 4 energooszczędne E), a te oznaczone jako linuksowe z kontenera na tym samym Macu. Podczas pomiarów maszyna była dodatkowo obciążona innymi procesami. Dzięki temu widać, jak duży bywa szum.

---

## 1. Rozgrzewka JIT: pierwsze rundy kłamią

`dart run` uruchamia kod w trybie JIT. Funkcja startuje w wersji niezoptymalizowanej, która zbiera informacje o typach (*type feedback*). Po przekroczeniu progu wywołań lub iteracji pętli VM kompiluje ją w tle kompilatorem optymalizującym. Długie pętle mogą zostać podmienione w trakcie wykonania, przez OSR (*on-stack replacement*). Mechanizm opisuje moduł [3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md). Tu interesuje nas tylko, jak to widać w pomiarach.

```dart
// Pomiar kolejnych rund tej samej funkcji: widać rozgrzewkę JIT.
double dlugoscLamanej(List<double> xs, List<double> ys) {
  var suma = 0.0;
  for (var i = 1; i < xs.length; i++) {
    final dx = xs[i] - xs[i - 1];
    final dy = ys[i] - ys[i - 1];
    suma += dx * dx + dy * dy;
  }
  return suma;
}

void main() {
  final n = 100000;
  final xs = List<double>.generate(n, (i) => i * 0.5);
  final ys = List<double>.generate(n, (i) => (i % 7) * 1.0);
  var wynik = 0.0;
  final sw = Stopwatch();
  for (var runda = 1; runda <= 8; runda++) {
    sw
      ..reset()
      ..start();
    wynik += dlugoscLamanej(xs, ys);
    sw.stop();
    print('runda $runda: ${sw.elapsedMicroseconds} µs');
  }
  print('wynik: $wynik');
}
// Przykładowe wyjście (zależy od maszyny):
// runda 1: 4244 µs
// runda 2: 2300 µs
// runda 3: 508 µs
// runda 4: 504 µs
// runda 5: 515 µs
// runda 6: 516 µs
// runda 7: 515 µs
// runda 8: 519 µs
// wynik: 4999790.0
```

Pierwsze dwie rundy są 4–8 razy wolniejsze od kolejnych. Pomiar jednego wywołania obejmuje więc głównie kod niezoptymalizowany i kompilację. Ten sam program uruchomiony drugi raz dał rundy ustalone na ok. **312 µs** zamiast 510 µs. Wątek trafił tym razem na rdzeń wydajnościowy (P), a nie energooszczędny (E). macOS nie pozwala przypiąć procesu do rdzenia. Jedyną obroną jest wiele uruchomień i statystyka. Na Linuksie przypięcie daje `taskset -c <rdzeń> ./program` (działa też w kontenerze). W maszynie wirtualnej Podmana przypinasz jednak proces do wirtualnego procesora, a nie do konkretnego rdzenia P albo E.

> **Pułapka:** „zmierzę raz, ale długo” nie pomaga, jeśli cały pomiar obejmuje rozgrzewkę. Średnia z 8 powyższych rund to ok. 1200 µs. Mediana to 515 µs. Średnia wymiesza dwa różne programy: niezoptymalizowany i zoptymalizowany.

---

## 2. Eliminacja martwego kodu

Kompilator optymalizujący usuwa obliczenia, których wynik nie jest nigdzie używany i które nie mają efektów ubocznych. Benchmark mierzy wtedy pustą pętlę.

```dart
import 'dart:math' as math;

double obliczenie(double x) => math.sqrt(x) * 1.0001 + x * 0.5;

void main() {
  const n = 50000000;
  for (var proba = 0; proba < 3; proba++) {
    // Wersja 1: wynik wyrzucany — kompilator może usunąć całą pracę.
    final sw1 = Stopwatch()..start();
    for (var i = 0; i < n; i++) {
      obliczenie(i.toDouble());
    }
    sw1.stop();

    // Wersja 2: wynik akumulowany i wypisany — praca musi się wykonać.
    final sw2 = Stopwatch()..start();
    var suma = 0.0;
    for (var i = 0; i < n; i++) {
      suma += obliczenie(i.toDouble());
    }
    sw2.stop();
    print('wyrzucony: ${sw1.elapsedMilliseconds} ms, '
        'użyty: ${sw2.elapsedMilliseconds} ms (suma=${suma.toStringAsExponential(3)})');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// wyrzucony: 70 ms, użyty: 714 ms (suma=6.252e+14)
// wyrzucony: 48 ms, użyty: 632 ms (suma=6.252e+14)
// wyrzucony: 44 ms, użyty: 507 ms (suma=6.252e+14)
```

W JIT wersja „wyrzucona” jest **ponad 10 razy szybsza**. Kompilator wstawił `obliczenie` w miejsce wywołania (*inlining*), zobaczył, że wynik jest nieużywany, i usunął `sqrt` razem z arytmetyką. Została sama pętla. Ten sam plik skompilowany do AOT (`dart compile exe`) daje inny obraz:

```console
$ dart compile exe dce.dart -o dce && ./dce
Generated: /sciezka/dce
wyrzucony: 188 ms, użyty: 291 ms (suma=6.252e+14)
wyrzucony: 190 ms, użyty: 293 ms (suma=6.252e+14)
wyrzucony: 197 ms, użyty: 309 ms (suma=6.252e+14)
```

AOT usunął mniej, ale wersja „wyrzucona” nadal jest szybsza, czyli też nie wykonuje całej pracy. Nie da się przewidzieć, co usunie konkretna wersja kompilatora w konkretnym trybie. Stąd reguła: **wynik każdego mierzonego wywołania musi wpłynąć na coś obserwowalnego**. Zwykle wystarcza zmienna najwyższego poziomu („ujście”), do której dopisujesz wynik przez `^=` albo `+=`, i odczyt tej zmiennej na końcu programu.

> **Pułapka:** odwrotny błąd też się zdarza. Jeśli ujście jest kosztowne (np. `lista.add(wynik)` z rosnącą listą), mierzysz ujście, a nie badany kod. Tanie `ujscie ^= wynik` na `int` kosztuje jedną instrukcję.

---

## 3. Własny mini-harness: partie, mediana, percentyle

Rozdzielczość `Stopwatch` to na macOS 1 µs (`Stopwatch.frequency` = 1 000 000). Funkcji trwającej 200 ns nie zmierzysz pojedynczo. Mierzysz partię wywołań, a czas dzielisz przez liczbę wywołań. Do tego potrzeba trzech faz:

1. **rozgrzewka**: wywołuj funkcję przez ok. 300 ms, żeby JIT zdążył ją zoptymalizować,
2. **kalibracja**: podwajaj rozmiar partii, aż jedna partia trwa ≥ 20 ms,
3. **próbki**: wiele partii, każda daje jedną próbkę „ns na operację”. Z próbek liczysz medianę i percentyle.

```dart
import 'dart:math' as math;

/// „Czarna dziura”: wynik każdego wywołania trafia tutaj, więc kompilator
/// nie może uznać obliczeń za martwy kod.
int ujscie = 0;

class Statystyki {
  final String nazwa;
  final List<double> usNaOperacje; // posortowane rosnąco
  Statystyki(this.nazwa, List<double> probki)
      : usNaOperacje = [...probki]..sort();

  double percentyl(double p) =>
      usNaOperacje[((usNaOperacje.length - 1) * p).round()];
  double get mediana => percentyl(0.5);

  @override
  String toString() =>
      '${nazwa.padRight(16)} mediana ${mediana.toStringAsFixed(1)} µs, '
      'p10 ${percentyl(0.1).toStringAsFixed(1)}, '
      'p90 ${percentyl(0.9).toStringAsFixed(1)}, '
      'max ${usNaOperacje.last.toStringAsFixed(1)} '
      '(${usNaOperacje.length} próbek)';
}

Statystyki zmierz(
  String nazwa,
  int Function() operacja, {
  int probki = 25,
  int minCzasProbkiUs = 20000,
  int rozgrzewkaUs = 300000,
}) {
  final sw = Stopwatch()..start();
  // 1. Rozgrzewka: daj JIT-owi czas na optymalizację.
  while (sw.elapsedMicroseconds < rozgrzewkaUs) {
    ujscie ^= operacja();
  }
  // 2. Kalibracja: ile wywołań trzeba, by próbka trwała >= minCzasProbkiUs.
  var partia = 1;
  while (true) {
    sw
      ..reset()
      ..start();
    for (var i = 0; i < partia; i++) {
      ujscie ^= operacja();
    }
    if (sw.elapsedMicroseconds >= minCzasProbkiUs) break;
    partia *= 2;
  }
  // 3. Właściwe próbki.
  final wyniki = <double>[];
  for (var p = 0; p < probki; p++) {
    sw
      ..reset()
      ..start();
    for (var i = 0; i < partia; i++) {
      ujscie ^= operacja();
    }
    wyniki.add(sw.elapsedMicroseconds / partia);
  }
  return Statystyki(nazwa, wyniki);
}

// --- Badany kod: prostokąt otaczający 10 000 punktów ---
final _los = math.Random(42);
final xs = List<double>.generate(10000, (_) => _los.nextDouble() * 1920);
final ys = List<double>.generate(10000, (_) => _los.nextDouble() * 1080);

int prostokatFunkcyjnie() {
  final minX = xs.reduce(math.min), maxX = xs.reduce(math.max);
  final minY = ys.reduce(math.min), maxY = ys.reduce(math.max);
  return (minX + maxX + minY + maxY).toInt();
}

int prostokatPetla() {
  var minX = double.infinity, maxX = double.negativeInfinity;
  var minY = double.infinity, maxY = double.negativeInfinity;
  for (var i = 0; i < xs.length; i++) {
    final x = xs[i], y = ys[i];
    if (x < minX) minX = x;
    if (x > maxX) maxX = x;
    if (y < minY) minY = y;
    if (y > maxY) maxY = y;
  }
  return (minX + maxX + minY + maxY).toInt();
}

void main() {
  print(zmierz('reduce(min/max)', prostokatFunkcyjnie));
  print(zmierz('pętla for', prostokatPetla));
  if (ujscie == 0x7fffffff) print('(nieistotne)');
}
// Przykładowe wyjście (zależy od maszyny):
// reduce(min/max)  mediana 368.7 µs, p10 302.3, p90 480.2, max 541.2 (25 próbek)
// pętla for        mediana 75.6 µs, p10 63.4, p90 92.4, max 103.6 (25 próbek)
```

Kilka decyzji projektowych, które mają znaczenie:

- **Mediana zamiast średniej.** Pojedyncza próbka zakłócona przez GC albo przełączenie wątku nie przesuwa mediany. Średnią przesuwa.
- **p10 i p90 zamiast odchylenia standardowego.** Rozkład czasów nie jest normalny: ma długi ogon w prawo. Percentyle pokazują ten ogon. Jeśli p90 jest dwa razy większe od mediany, wynik jest niestabilny i trzeba szukać przyczyny (GC, inne procesy, przegrzewanie).
- **Minimum jako ciekawostka.** Najlepszy czas mówi, ile kod *może* trwać w idealnych warunkach. Bywa przydatny do porównań mikrooptymalizacji, ale nie opisuje tego, co zobaczy użytkownik.

Wynik mówi coś konkretnego: `reduce(math.min)` jest tu ok. **4,9 raza** wolniejsze od pętli. Ma to dwie przyczyny. Każdy element przechodzi przez wywołanie domknięcia, a `math.min` jest generyczne (`T extends num`) i obsługuje `NaN` oraz `-0.0`. Dwa kolejne uruchomienia dały stosunki 4,4 i 5,2, a wartości bezwzględne pływały o 30% (mediana pętli: 75,6, 75,8 i 90,3 µs). Rząd wielkości stosunku jest stabilny, dokładna wartość nie.

> **W aplikacji graficznej:** liczy się nie tylko mediana, ale i ogon. Jeśli backend przelicza siatkę co klatkę, p99 = 25 ms przy budżecie 16 ms oznacza zacięcia, nawet gdy mediana wynosi 5 ms. Do budżetu klatki porównuj wysokie percentyle. Policz je z czasów **pojedynczych** wywołań. Próbka w `zmierz` to średnia z całej partii, więc jedno wolne wywołanie rozmywa się w niej i nie widać go nawet w `max`.

---

## 4. `package:benchmark_harness`

Oficjalny harness projektu Dart (`dart pub add dev:benchmark_harness`, tu w wersji **2.4.0**) daje klasę bazową z fazami `setup` → rozgrzewka (≥100 ms) → pomiar (≥2 s) → `teardown`. Z niego korzysta m.in. zbiór benchmarków SDK (golem).

```dart
import 'dart:math' as math;

import 'package:benchmark_harness/benchmark_harness.dart';

class ProstokatBenchmark extends BenchmarkBase {
  ProstokatBenchmark([super.name = 'Prostokat']);

  late List<double> xs, ys;
  double wynik = 0; // ujście

  @override
  void setup() {
    final los = math.Random(42);
    xs = List<double>.generate(10000, (_) => los.nextDouble() * 1920);
    ys = List<double>.generate(10000, (_) => los.nextDouble() * 1080);
  }

  @override
  void run() {
    var minX = double.infinity, maxX = double.negativeInfinity;
    var minY = double.infinity, maxY = double.negativeInfinity;
    for (var i = 0; i < xs.length; i++) {
      final x = xs[i], y = ys[i];
      if (x < minX) minX = x;
      if (x > maxX) maxX = x;
      if (y < minY) minY = y;
      if (y > maxY) maxY = y;
    }
    wynik += minX + maxX + minY + maxY;
  }

  @override
  void teardown() {
    if (wynik.isNaN) print('niemożliwe');
  }
}

class ProstokatJedenRun extends ProstokatBenchmark {
  ProstokatJedenRun() : super('Prostokat(1x run)');

  @override
  void exercise() => run(); // raportuj czas JEDNEGO run(), nie 10
}

void main() {
  ProstokatBenchmark().report();
  ProstokatJedenRun().report();
}
// Przykładowe wyjście (zależy od maszyny):
// Prostokat(RunTime): 426.2456666666667 us.
// Prostokat(1x run)(RunTime): 50.75529195766434 us.
```

> **Pułapka:** `BenchmarkBase` raportuje czas wywołania `exercise()`, które **domyślnie wywołuje `run()` 10 razy**. To zaszłość opisana w README pakietu, zapowiedziana do zmiany w kolejnej wersji głównej. Stąd 426 µs zamiast ~43–50 µs. Nadpisz `exercise()` albo dziel wynik przez 10. `AsyncBenchmarkBase` raportuje już czas jednego `run()`.

Co jeszcze jest w pakiecie (stan dla wersji 2.4.0):

| Element | Do czego |
|---------|----------|
| `BenchmarkBase.measureFor(f, minimumMillis)` | statyczny pomiar dowolnej funkcji, zwraca µs na wywołanie |
| `AsyncBenchmarkBase` | `Future<void> run()`, `setup`/`teardown` asynchroniczne |
| `ScoreEmitter` / `ScoreEmitterV2` | gdzie trafia wynik. `V2` dodaje parametry `metric` i `unit`. Domyślnie `PrintEmitter` drukuje `Nazwa(RunTime): X us.` |
| `PerfBenchmarkBase` (`package:benchmark_harness/perf_benchmark_harness.dart`) | uruchamia linuksowe `perf stat` na czas pomiaru i raportuje cykle procesora i błędy stron na iterację. **Tylko Linux z `perf`**, przykład w kontenerze niżej |
| komenda `bench` | kompiluje i uruchamia ten sam plik w kilku trybach: `jit`, `aot`, `js`, `wasm` |

Własny emiter przydaje się, gdy wyniki mają trafić do pliku zamiast na ekran. Przykład mierzy przy okazji koszt pustego `Isolate.run` (więcej o tym w module [3.5](../03-wydajnosc/05-wspolbieznosc.md)):

```dart
import 'dart:isolate';

import 'package:benchmark_harness/benchmark_harness.dart';

/// Ile kosztuje `Isolate.run` z pustą funkcją?
class IsolateRunBenchmark extends AsyncBenchmarkBase {
  IsolateRunBenchmark({ScoreEmitter emitter = const PrintEmitter()})
      : super('Isolate.run(pusta)', emitter: emitter);

  @override
  Future<void> run() async {
    await Isolate.run(() => 0);
  }
}

/// Emiter zbierający wyniki zamiast je drukować (np. do zapisania w JSON).
class ZbieraczWynikow implements ScoreEmitterV2 {
  final wyniki = <String, double>{};

  @override
  void emit(String testName, double value,
      {String metric = 'RunTime', String unit = 'us'}) {
    wyniki['$testName/$metric'] = value;
  }
}

Future<void> main() async {
  await IsolateRunBenchmark().report();

  final zbieracz = ZbieraczWynikow();
  await IsolateRunBenchmark(emitter: zbieracz).report();
  zbieracz.wyniki.forEach((k, v) => print('$k = ${v.toStringAsFixed(1)} µs'));
}
// Przykładowe wyjście (zależy od maszyny):
// Isolate.run(pusta)(RunTime): 82.03658736669401 us.
// Isolate.run(pusta)/RunTime = 82.8 µs
```

### `PerfBenchmarkBase` w kontenerze Linux

`PerfBenchmarkBase` rozgrzewa kod przez 100 ms i tworzy dwie kolejki FIFO. Potem uruchamia `perf stat --delay=-1 --control=fifo:... -x\t --pid=<pid>` dla **własnego procesu** i włącza liczniki tylko na czas właściwego pomiaru (co najmniej 2 s). Na koniec emituje czas `run()` oraz cykle (`CpuCycles`) i błędy stron (`MajorPageFaults`) w przeliczeniu na iterację. Wywołuje się go przez `reportPerf()`, a nie `report()`:

<!-- pomin -->
```dart
import 'dart:math' as math;

import 'package:benchmark_harness/perf_benchmark_harness.dart';

/// Ten sam prostokąt otaczający co w `bbox.dart`, ale z licznikami `perf stat`.
class ProstokatPerf extends PerfBenchmarkBase {
  ProstokatPerf() : super('Prostokat');

  late List<double> xs, ys;
  double wynik = 0;

  @override
  void setup() {
    final los = math.Random(42);
    xs = List<double>.generate(10000, (_) => los.nextDouble() * 1920);
    ys = List<double>.generate(10000, (_) => los.nextDouble() * 1080);
  }

  @override
  void run() {
    var minX = double.infinity, maxX = double.negativeInfinity;
    var minY = double.infinity, maxY = double.negativeInfinity;
    for (var i = 0; i < xs.length; i++) {
      final x = xs[i], y = ys[i];
      if (x < minX) minX = x;
      if (x > maxX) maxX = x;
      if (y < minY) minY = y;
      if (y > maxY) maxY = y;
    }
    wynik += minX + maxX + minY + maxY;
  }

  @override
  void exercise() => run(); // czas jednego run(), nie 10

  @override
  void teardown() {
    if (wynik.isNaN) print('niemożliwe');
  }
}

Future<void> main() => ProstokatPerf().reportPerf();
```

Na macOS nie ma `perf`, więc program kończy się wyjątkiem już przy starcie licznika:

```console
$ dart run benchmark/bbox_perf.dart
Unhandled exception:
ProcessException: No such file or directory
  Command: perf stat --delay=-1 --control=fifo:/sciezka/T/fifoI8hEz8/perf_control_fifo,/sciezka/T/fifoI8hEz8/perf_control_ack -x\t --pid=70134
...
```

Program kompilujesz więc dla Linuksa i uruchamiasz w kontenerze z `perf`:

```console
$ dart compile exe --target-os linux --target-arch arm64 benchmark/bbox_perf.dart -o bbox_perf_linux
Generated: /sciezka/bbox_perf_linux
$ podman run --rm --privileged --platform linux/arm64 -v "$PWD":/w:Z -w /w localhost/perf-bookworm ./bbox_perf_linux
Prostokat.totalIterations(Count): 90891.0
Prostokat(RunTime): 21.250942186322266 us.
```

Mechanizm działa: `perf` wystartował, potwierdził polecenia `enable` i `disable` przez kolejkę FIFO, a pomiar objął 90 891 iteracji. **Liczników jednak brak.** Są dwa powody, oba widać po ręcznym uruchomieniu `perf stat -x '\t'`:

- maszyna wirtualna Podmana nie udostępnia liczników sprzętowych, więc w miejscu cykli `perf` wypisuje `<not supported>` (więcej w [2.5](05-profilery-natywne.md#perf-stat-liczniki)),
- zdarzenia mają przyrostek `:u` (`page-faults:u`, bo `perf_event_paranoid` = 2), a `PerfBenchmarkBase` 2.4.0 szuka w wyjściu dokładnie nazw `cycles` i `page-faults`. Błędy stron są więc mierzone, ale nie raportowane.

> **Pułapka:** bez `--privileged` `perf` w kontenerze kończy się od razu błędem `No permission to enable task-clock event.`, a program z `PerfBenchmarkBase` **zawiesza się**. Czeka na otwarcie kolejki FIFO, której nikt już nie czyta. W CI ustaw limit czasu na krok z benchmarkiem.

Na fizycznej maszynie z Linuksem liczniki sprzętowe będą dostępne. Czy nazwy zdarzeń dostaną przyrostek `:u`, zależy od ustawienia `perf_event_paranoid`. Pomiary w tym module nie obejmują Linuksa poza kontenerem, więc sprawdź to na swojej maszynie. Gdy `CpuCycles` się pojawi, liczba cykli na iterację jest metryką znacznie stabilniejszą niż czas.

### Komenda `bench`: ten sam plik w JIT i AOT

Pakiet ma plik wykonywalny `bench`. Kompiluje cel do tymczasowego katalogu, uruchamia go i sprząta:

```console
$ dart run benchmark_harness:bench --flavor jit --flavor aot --target benchmark/bbox.dart

JIT - RUN
/sciezka/dart-sdk/bin/dart benchmark/bbox.dart

Prostokat(RunTime): 657.821 us.
Prostokat(1x run)(RunTime): 41.27102948284195 us.

AOT - COMPILE
/sciezka/dart-sdk/bin/dart compile exe benchmark/bbox.dart -o /sciezka/bench_1796910433614_zN9pmz/out.exe

Generated: /sciezka/bench_1796910433614_zN9pmz/out.exe

AOT - RUN
/sciezka/bench_1796910433614_zN9pmz/out.exe 

Prostokat(RunTime): 273.65030262273035 us.
Prostokat(1x run)(RunTime): 26.532811339858252 us.
```

Pierwsza linia JIT pokazuje 657 µs na 10 wywołań, a chwilę wcześniej to samo dało 426 µs. Między uruchomieniami **tego samego** programu wyszło 50% różnicy, bo maszyna była obciążona. Wyniki z jednego uruchomienia `bench` nie wystarczą do wniosków. Uruchom komendę kilka razy i porównuj wartości z tego samego trybu.

---

## 5. JIT kontra AOT: ten sam kod, różne liczby

Program skompilowany przez `dart compile exe` nie ma rozgrzewki, bo jest od początku skompilowany do kodu maszynowego. Nie ma jednak informacji z działającego programu, z której korzysta JIT. Oto cztery typowe obciążenia backendu obliczeniowego zmierzone w obu trybach:

```dart
import 'dart:convert';

int ujscie = 0;

void mierz(String nazwa, int Function() f) {
  for (var i = 0; i < 5; i++) {
    ujscie ^= f(); // rozgrzewka
  }
  final czasy = <int>[];
  for (var i = 0; i < 9; i++) {
    final sw = Stopwatch()..start();
    ujscie ^= f();
    czasy.add(sw.elapsedMicroseconds);
  }
  czasy.sort();
  print('${nazwa.padRight(20)} ${(czasy[4] / 1000).toStringAsFixed(1).padLeft(6)} ms');
}

abstract class Ksztalt {
  double pole();
}

class Kolo implements Ksztalt {
  final double r;
  Kolo(this.r);
  @override
  double pole() => 3.14159 * r * r;
}

class Kwadrat implements Ksztalt {
  final double a;
  Kwadrat(this.a);
  @override
  double pole() => a * a;
}

class Trojkat implements Ksztalt {
  final double a, h;
  Trojkat(this.a, this.h);
  @override
  double pole() => a * h / 2;
}

final tekst = [for (var i = 0; i < 200000; i++) '${i * 0.25},${i % 1000}'].join('\n');
final json = jsonEncode([
  for (var i = 0; i < 50000; i++) {'x': i * 0.5, 'y': i, 'nazwa': 'p$i'},
]);
final ksztalty = <Ksztalt>[
  for (var i = 0; i < 1000000; i++)
    i % 3 == 0 ? Kolo(1.0 * (i % 10)) : (i % 3 == 1 ? Kwadrat(2.0) : Trojkat(1, 3)),
];
final dynamiczne = <dynamic>[for (var i = 0; i < 1000000; i++) i.isEven ? i : i * 0.5];

int parsujCsv() {
  var s = 0.0;
  for (final linia in LineSplitter.split(tekst)) {
    final p = linia.split(',');
    s += double.parse(p[0]) + int.parse(p[1]);
  }
  return s.toInt();
}

int dekodujJson() => (jsonDecode(json) as List).length;

int sumaPol() {
  var s = 0.0;
  for (final k in ksztalty) {
    s += k.pole();
  }
  return s.toInt();
}

int sumaDynamic() {
  num s = 0;
  for (final d in dynamiczne) {
    s += d;
  }
  return s.toInt();
}

void main() {
  mierz('parsowanie CSV', parsujCsv);
  mierz('jsonDecode', dekodujJson);
  mierz('wywołania wirtualne', sumaPol);
  mierz('dynamic +', sumaDynamic);
}
// Przykładowe wyjście (zależy od maszyny):
// parsowanie CSV         27.1 ms
// jsonDecode             46.7 ms
// wywołania wirtualne     1.5 ms
// dynamic +               5.9 ms
```

Wynik po kompilacji AOT, w tej samej sesji pomiarowej:

```console
$ dart compile exe jit_aot.dart -o jit_aot && ./jit_aot
Generated: /sciezka/jit_aot
parsowanie CSV         41.4 ms
jsonDecode             72.0 ms
wywołania wirtualne     6.8 ms
dynamic +               6.0 ms
```

W kolejnych parach uruchomień (JIT, AOT) wyszło konsekwentnie:

- **parsowanie i JSON**: oba tryby podobnie. Rozrzut między uruchomieniami wynosił 23–83 ms w **obu** trybach, w obie strony. Przy takim szumie nie widać przewagi żadnego z nich.
- **wywołania wirtualne**: JIT 1,4–3,1 ms, AOT 6,4–10,9 ms. JIT widzi w działającym programie tylko trzy klasy pod `Ksztalt`, wstawia ich ciała w pętlę i rozgałęzia po identyfikatorze klasy. AOT wywołuje metodę przez tablicę dyspozycji (*dispatch table*). Szczegóły w modułach [3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md) i [3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md).
- **`dynamic`**: wyniki skaczą w obu trybach (JIT 5,9–19,3 ms, AOT 6,0–9,2 ms). AOT bywa stabilniejsze, ale jednoznacznego zwycięzcy nie ma.

Wniosek praktyczny: **mierz w tym trybie, w którym kod będzie działał w produkcji**. Backend dla aplikacji graficznej zwykle wysyła się jako AOT (`dart compile exe`, biblioteka natywna albo Flutter w trybie release). Optymalizacja „pod JIT” może w AOT nic nie dać albo zaszkodzić.

### Ten sam kod na macOS i na Linuksie

Backend aplikacji graficznej często działa na obu systemach. Ten sam `jit_aot.dart` skompilowany na Macu dla macOS i dla Linuksa arm64, uruchomiony naprzemiennie trzy razy (Linux w kontenerze Podman). Pierwsza para:

```console
$ dart compile exe jit_aot.dart -o jit_aot
Generated: /sciezka/jit_aot
$ dart compile exe --target-os linux --target-arch arm64 jit_aot.dart -o jit_aot_linux
Generated: /sciezka/jit_aot_linux
$ ./jit_aot
parsowanie CSV         13.9 ms
jsonDecode             21.8 ms
wywołania wirtualne     4.7 ms
dynamic +               3.7 ms
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w localhost/perf-bookworm ./jit_aot_linux
parsowanie CSV         18.1 ms
jsonDecode             19.4 ms
wywołania wirtualne     4.0 ms
dynamic +               3.5 ms
```

W trzech parach macOS dał 13,9–15,2 ms (CSV), 17,6–23,9 ms (JSON), 3,6–4,8 ms i 3,2–4,0 ms. Linux dał 15,0–19,5 ms, 18,6–28,9 ms, 3,7–4,6 ms i 3,4–4,1 ms. Wywołania wirtualne i `dynamic` wypadły tak samo. Parsowanie CSV i JSON na Linuksie było w dwóch parach na trzy wolniejsze o 15–30%, a w jednej tak samo szybkie. Przy takim rozrzucie to za mało, żeby mówić o różnicy między systemami. Kod Darta dla obu systemów generuje ten sam kompilator AOT dla tej samej architektury. Różnić się mogą biblioteka C, alokator pamięci systemu i planista. Ta sesja była spokojniejsza niż pomiary z początku sekcji, stąd niższe liczby.

> **Pułapka:** kontener Podmana na Macu działa w maszynie wirtualnej (tu 3 wirtualne procesory). Nie wiesz, czy wirtualny procesor trafił na rdzeń P czy E, a zegar i planista przechodzą przez hipernadzorcę. Takie pomiary mówią „na Linuksie nie jest wyraźnie gorzej”. Rzetelny pomiar wydajności na Linuksie rób na docelowej maszynie z Linuksem.

### Czas startu to osobny pomiar

`dart run plik.dart` przed wykonaniem `main` kompiluje źródło do kernela. Gdy backend jest uruchamiany jako proces potomny aplikacji graficznej, czas startu bywa ważniejszy niż przepustowość.

```dart
import 'dart:io';

/// Mierzy czas uruchomienia procesu (mediana z 7 prób).
int medianaMs(String program, List<String> argumenty) {
  final czasy = <int>[];
  for (var i = 0; i < 7; i++) {
    final sw = Stopwatch()..start();
    final wynik = Process.runSync(program, argumenty);
    sw.stop();
    if (wynik.exitCode != 0) throw StateError('${wynik.stderr}');
    czasy.add(sw.elapsedMilliseconds);
  }
  czasy.sort();
  return czasy[czasy.length ~/ 2];
}

void main() {
  final katalog = Directory.systemTemp.createTempSync('start_');
  final zrodlo = File('${katalog.path}/hello.dart')
    ..writeAsStringSync("void main() => print('cześć');");
  final exe = '${katalog.path}/hello';
  // Platform.resolvedExecutable = prawdziwa binarka VM, bez skryptów opakowujących.
  final dart = Platform.resolvedExecutable;
  Process.runSync(dart, ['compile', 'exe', zrodlo.path, '-o', exe]);
  Process.runSync(dart, ['compile', 'kernel', zrodlo.path, '-o', '$exe.dill']);

  print('dart run hello.dart : ${medianaMs(dart, ['run', zrodlo.path])} ms');
  print('dart hello.dill     : ${medianaMs(dart, ['$exe.dill'])} ms');
  print('./hello (AOT)       : ${medianaMs(exe, [])} ms');
  katalog.deleteSync(recursive: true);
}
// Przykładowe wyjście (zależy od maszyny):
// dart run hello.dart : 376 ms
// dart hello.dill     : 123 ms
// ./hello (AOT)       : 25 ms
```

> **Pułapka:** jeśli Dart pochodzi z instalacji Fluttera (jak w Homebrew: `/opt/homebrew/bin/dart` → `flutter/bin/dart`), polecenie `dart` jest **skryptem powłoki**, który przed uruchomieniem VM sprawdza stan Fluttera. W tym środowisku dodawał ok. 200 ms. Ten sam program wołający `'dart'` z `PATH` pokazywał 585 ms zamiast 376 ms. Mierząc starty, wołaj binarkę bezpośrednio (`Platform.resolvedExecutable` albo `<sdk>/bin/dart`).

---

## 6. Pomiar w CI: baza i próg regresji

Benchmark, którego nikt nie uruchamia, nie chroni przed regresją. Najprostszy wzorzec CI ma trzy elementy:

1. wynik referencyjny (*baseline*) w repozytorium, np. `benchmark/baza.json`,
2. program, który mierzy, porównuje z bazą i kończy się kodem `1` przy przekroczeniu progu,
3. świadoma aktualizacja bazy (osobne polecenie, osobny commit).

<!-- args: --zapisz-baze -->
```dart
import 'dart:convert';
import 'dart:io';

const wolno = bool.fromEnvironment('WOLNO'); // symulacja regresji
const tolerancja = 0.15; // 15%: mniejszy próg na hałaśliwych maszynach CI daje fałszywe alarmy

int ujscie = 0;

int sumaKwadratow(List<int> dane) {
  var s = 0;
  if (wolno) {
    // „Regresja”: to samo, ale przez Iterable i domknięcia.
    s = dane.map((x) => x * x).fold(0, (a, b) => a + b);
  } else {
    for (var i = 0; i < dane.length; i++) {
      s += dane[i] * dane[i];
    }
  }
  return s;
}

/// Mediana czasu (µs) z [probki] pomiarów po rozgrzewce.
double medianaUs(int Function() f, {int probki = 15}) {
  for (var i = 0; i < 20; i++) {
    ujscie ^= f();
  }
  final czasy = <int>[];
  for (var p = 0; p < probki; p++) {
    final sw = Stopwatch()..start();
    for (var i = 0; i < 10; i++) {
      ujscie ^= f();
    }
    czasy.add(sw.elapsedMicroseconds);
  }
  czasy.sort();
  return czasy[probki ~/ 2] / 10;
}

void main(List<String> args) {
  final dane = List<int>.generate(1000000, (i) => i % 1000);
  final wyniki = {'sumaKwadratow': medianaUs(() => sumaKwadratow(dane))};
  final plikBazy = File('benchmark/baza.json');

  if (args.contains('--zapisz-baze')) {
    plikBazy
      ..createSync(recursive: true)
      ..writeAsStringSync(const JsonEncoder.withIndent('  ').convert(wyniki));
    print('zapisano bazę: $wyniki');
    return;
  }

  final baza = (jsonDecode(plikBazy.readAsStringSync()) as Map).cast<String, num>();
  var regresja = false;
  for (final MapEntry(:key, :value) in wyniki.entries) {
    final odniesienie = baza[key]!.toDouble();
    final zmiana = (value - odniesienie) / odniesienie;
    final ok = zmiana <= tolerancja;
    regresja |= !ok;
    print('${ok ? 'OK  ' : 'WOLNIEJ'} $key: ${value.toStringAsFixed(0)} µs '
        '(baza ${odniesienie.toStringAsFixed(0)} µs, ${(zmiana * 100).toStringAsFixed(0)}%)');
  }
  if (ujscie == 42) print('');
  exitCode = regresja ? 1 : 0;
}
// Przykładowe wyjście (zależy od maszyny):
// zapisano bazę: {sumaKwadratow: 524.6}
```

Strażnik ma mierzyć to, co trafia do użytkownika, więc kompilujemy go do AOT. Odpada przy tym rozgrzewka i zmienność kompilacji w tle. Sesja w terminalu: zapis bazy, przebieg bez zmian i przebieg z „regresją” włączoną przez `-DWOLNO=true` (w AOT stałe `-D` podaje się przy kompilacji):

```console
$ mkdir -p build && dart compile exe benchmark/regresja.dart -o build/regresja
Generated: /sciezka/build/regresja
$ build/regresja --zapisz-baze
zapisano bazę: {sumaKwadratow: 524.6}
$ build/regresja; echo "kod wyjścia: $?"
OK   sumaKwadratow: 503 µs (baza 525 µs, -4%)
kod wyjścia: 0
$ dart compile exe -DWOLNO=true benchmark/regresja.dart -o build/regresja_wolno
Generated: /sciezka/build/regresja_wolno
$ build/regresja_wolno; echo "kod wyjścia: $?"
WOLNIEJ sumaKwadratow: 2987 µs (baza 525 µs, 469%)
kod wyjścia: 1
$ cat benchmark/baza.json
{
  "sumaKwadratow": 524.6
}
```

Wersja z `map`/`fold` jest tu prawie **6 razy** wolniejsza, więc próg 15% ją wykrywa. Bezwzględna baza ma jednak słaby punkt. Gdy na tych samych 6 rdzeniach działało obok 14 procesów zajmujących procesor, **niezmieniony** program dał:

```console
$ build/regresja; echo "kod wyjścia: $?"
WOLNIEJ sumaKwadratow: 1213 µs (baza 525 µs, 131%)
kod wyjścia: 1
```

To fałszywy alarm: kod się nie zmienił, zmieniła się maszyna. Współdzielone maszyny CI zachowują się tak samo. Subtelne regresje (5–10%) giną tam w szumie, a grube bywają zgłaszane bez powodu. Są na to lepsze metody:

- **pomiar względny**: w tym samym zadaniu CI zmierz gałąź główną i zmianę, naprzemiennie, i porównaj stosunek (ćwiczenie 4),
- **metryki niezależne od zegara**: liczba alokacji ([2.4](04-pamiec-i-gc.md)), liczba cykli z `perf stat` (`PerfBenchmarkBase`, tylko Linux na maszynie z dostępem do liczników sprzętowych) albo rozmiar wyniku kompilacji.

Przykładowy krok GitHub Actions (szkic jednego kroku: same polecenia działają lokalnie, a resztę workflow dopasuj do swojego repozytorium):

```yaml
- name: Benchmark (AOT) z progiem regresji
  run: |
    mkdir -p build
    dart compile exe benchmark/regresja.dart -o build/regresja
    ./build/regresja
```

Baza musi pochodzić z tego samego trybu i z takiej samej maszyny. Plik zapisany wyżej na laptopie nie nadaje się więc do porównania na maszynie CI: zapisz go tam poleceniem `./build/regresja --zapisz-baze`.

> **Pułapka:** `File('benchmark/baza.json')` jest względne wobec **katalogu roboczego procesu**, nie położenia pliku `.dart` ani binarki. W CI uruchamiaj benchmark z katalogu głównego pakietu.

## Ściągawka

| Problem | Objaw | Lekarstwo |
|---------|-------|-----------|
| rozgrzewka JIT | pierwsze rundy kilka razy wolniejsze | rozgrzewka przed pomiarem albo pomiar AOT |
| martwy kod | „nieprawdopodobnie szybka” wersja | wynik zawsze trafia do „ujścia” (*sink*) |
| rozdzielczość zegara | pomiar trwa mikrosekundy, wynik skacze | mierz partię wywołań trwającą ≥10–20 ms |
| szum systemu, rdzenie P/E | rozrzut 20–50% między uruchomieniami | wiele próbek, mediana i percentyle, kilka procesów |
| `BenchmarkBase` | wynik 10× za duży | pamiętaj o 10 wywołaniach `run()` albo nadpisz `exercise()` |
| start procesu | `dart run` liczy też kompilację źródła | czasy startu mierz osobno, najlepiej na AOT |
| porównanie wariantów | dryf obciążenia między pomiarami | pomiary naprzemienne, ten sam proces, stosunek median |

---

## Podsumowanie

1. Pierwsze wywołania w JIT mierzą kod niezoptymalizowany i kompilację. Rozgrzewaj albo mierz AOT.
2. Wynik mierzonego kodu musi trafić do taniego „ujścia”, inaczej kompilator może usunąć pracę. W przykładzie JIT usunął 90% kosztu.
3. Mierz partie trwające ≥ 10–20 ms i raportuj medianę oraz percentyle (p10/p90, a w budżecie klatki p99), nie średnią ani minimum.
4. Na komputerach z rdzeniami P/E i przy obciążeniu rozrzut 30–50% między uruchomieniami jest normalny. Wnioski wyciągaj ze stosunków, kilku uruchomień i pomiarów naprzemiennych.
5. `BenchmarkBase` domyślnie raportuje czas **10** wywołań `run()`. `AsyncBenchmarkBase` raportuje czas jednego.
6. `dart run benchmark_harness:bench --flavor jit --flavor aot` uruchamia ten sam benchmark w obu trybach. JIT bywa szybszy na kodzie polimorficznym, AOT nie ma rozgrzewki i startuje kilkanaście razy szybciej.
7. Ten sam kod AOT dla macOS i Linuksa arm64 dał w kontenerze zbliżone czasy. Kontener w maszynie wirtualnej nadaje się do sprawdzenia, że nic się nie psuje, a nie do precyzyjnych porównań. `PerfBenchmarkBase` działa tam z `--privileged`, ale bez liczników sprzętowych nic nie raportuje poza czasem.
8. W CI trzymaj bazę w JSON, porównuj z progiem dopasowanym do szumu i kończ proces kodem `1` przy regresji.

---

## Ćwiczenia

### Ćwiczenie 1: Ile trwa `run()`? (Przewidź wynik)

Benchmark dziedziczy po `BenchmarkBase`, nadpisuje tylko `run()` i drukuje:

```text
Siatka(RunTime): 1830.5 us.
```

Ile średnio trwa jedno wywołanie `run()`? A gdyby ta sama logika była w `AsyncBenchmarkBase` i wynik też wynosił 1830,5 µs?

<details><summary>Odpowiedź</summary>

`BenchmarkBase.exercise()` domyślnie woła `run()` 10 razy, a raportowany jest czas jednego `exercise()`. Jedno `run()` trwa więc ok. **183 µs**.

W `AsyncBenchmarkBase` `exercise()` woła `run()` **raz**, więc 1830,5 µs to czas jednego `run()`. Ta asymetria jest opisana w README pakietu 2.4.0 i ma zniknąć w kolejnej wersji głównej. Bezpieczniej nadpisywać `exercise() => run()` jawnie.

</details>

### Ćwiczenie 2: Podejrzanie szybki parser (Znajdź błąd)

Ktoś mierzy parsowanie współrzędnych, dostaje 5 ms na tysiąc linii i wnioskuje, że jedna linia kosztuje 5 µs. Znajdź dwa błędy metodologiczne.

```dart
void main() {
  final linie = [for (var i = 0; i < 1000; i++) '$i.5;${i * 2}.25'];
  final sw = Stopwatch()..start();
  for (final l in linie) {
    final p = l.split(';');
    double.parse(p[0]);
    double.parse(p[1]);
  }
  print('czas: ${sw.elapsedMicroseconds ~/ 1000} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// czas: 5 ms
```

<details><summary>Odpowiedź</summary>

1. **Brak rozgrzewki i za krótki pomiar.** Jedno przejście przez 1000 linii wykonuje się w kodzie niezoptymalizowanym, a pomiar obejmuje też pierwsze wywołania `split` i `double.parse`. Do tego wynik w pełnych milisekundach (`~/ 1000`) ma rozdzielczość 1 ms przy pomiarze trwającym kilka ms.
2. **Wynik jest wyrzucany.** `double.parse` nie ma efektu ubocznego widocznego dla programu. Kompilator optymalizujący może pominąć część pracy, choć sam podział napisu zostaje. Wynik musi trafić do ujścia.

Poprawiona wersja: rozgrzewka, partie, ujście, wynik w µs na linię.

```dart
double ujscie = 0;

void parsuj(List<String> linie) {
  for (final l in linie) {
    final p = l.split(';');
    ujscie += double.parse(p[0]) + double.parse(p[1]);
  }
}

void main() {
  final linie = [for (var i = 0; i < 1000; i++) '$i.5;${i * 2}.25'];
  for (var i = 0; i < 200; i++) {
    parsuj(linie); // rozgrzewka
  }
  final czasy = <double>[];
  for (var p = 0; p < 15; p++) {
    final sw = Stopwatch()..start();
    for (var i = 0; i < 50; i++) {
      parsuj(linie);
    }
    czasy.add(sw.elapsedMicroseconds / (50 * linie.length));
  }
  czasy.sort();
  print('mediana: ${(czasy[7] * 1000).toStringAsFixed(0)} ns na linię');
  print('ujście niezerowe: ${ujscie > 0}');
}
// Przykładowe wyjście (zależy od maszyny):
// mediana: 176 ns na linię
// ujście niezerowe: true
```

Po rozgrzewce linia kosztuje ok. 130–180 ns (trzy uruchomienia: 176, 132, 180 ns), czyli ok. **30 razy** mniej, niż sugerował naiwny pomiar.

</details>

### Ćwiczenie 3: Z ręcznego `Stopwatch` na `BenchmarkBase` (Przepisz idiomatycznie)

Przepisz poniższy pomiar na `BenchmarkBase`: przygotowanie danych w `setup()`, raport czasu **jednego** `run()`, wynik w ujściu.

```dart
void main() {
  final sw = Stopwatch()..start();
  final pixele = List<int>.generate(1920 * 1080, (i) => i & 0xFF);
  var jasnosc = 0;
  for (final p in pixele) {
    jasnosc += p;
  }
  print('${sw.elapsedMicroseconds} µs, średnia ${jasnosc / pixele.length}');
}
// Przykładowe wyjście (zależy od maszyny):
// 47361 µs, średnia 127.5
```

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'package:benchmark_harness/benchmark_harness.dart';

class JasnoscBenchmark extends BenchmarkBase {
  JasnoscBenchmark() : super('Jasnosc');

  late List<int> pixele;
  int ujscie = 0;

  @override
  void setup() {
    // Generowanie danych nie wchodzi do pomiaru (w oryginale było jego częścią).
    pixele = List<int>.generate(1920 * 1080, (i) => i & 0xFF);
  }

  @override
  void run() {
    var jasnosc = 0;
    for (final p in pixele) {
      jasnosc += p;
    }
    ujscie ^= jasnosc;
  }

  @override
  void exercise() => run();

  @override
  void teardown() => print('ujście: ${ujscie != -1}');
}

void main() => JasnoscBenchmark().report();
// Przykładowe wyjście (zależy od maszyny):
// ujście: true
// Jasnosc(RunTime): 3515.5 us.
```

Wersja z ręcznym `Stopwatch` mierzyła głównie `List.generate` (2 mln elementów) i pierwsze, niezoptymalizowane przejście pętli: 39–47 ms w trzech uruchomieniach. Sama pętla sumująca po rozgrzewce trwa 3–4 ms (3515, 2952 i 4152 µs), czyli ponad 10 razy krócej.

</details>

### Ćwiczenie 4: Porównanie naprzemienne (Zadanie)

Napisz funkcję `porownaj(a, b)`, która mierzy dwa warianty **naprzemiennie** (A, B, A, B, …) w jednym procesie i podaje medianę stosunku czasów `B/A` oraz p10/p90 tego stosunku. Pomiary naprzemienne zmniejszają wpływ dryfu: jeśli w połowie pomiaru system zwolni, dotknie to obu wariantów. Porównaj sumowanie `List<int>` pętlą indeksową i przez `fold`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
int ujscie = 0;

double _partia(int Function() f, int n) {
  final sw = Stopwatch()..start();
  for (var i = 0; i < n; i++) {
    ujscie ^= f();
  }
  return sw.elapsedMicroseconds / n;
}

({double mediana, double p10, double p90}) porownaj(
    int Function() a, int Function() b,
    {int pary = 31, int partia = 20}) {
  for (var i = 0; i < 50; i++) {
    ujscie ^= a() ^ b(); // rozgrzewka obu
  }
  final stosunki = <double>[];
  for (var p = 0; p < pary; p++) {
    // Kolejność w parze też naprzemiennie, żeby żaden wariant nie był „zawsze pierwszy”.
    final double ta, tb;
    if (p.isEven) {
      ta = _partia(a, partia);
      tb = _partia(b, partia);
    } else {
      tb = _partia(b, partia);
      ta = _partia(a, partia);
    }
    stosunki.add(tb / ta);
  }
  stosunki.sort();
  double q(double x) => stosunki[((stosunki.length - 1) * x).round()];
  return (mediana: q(0.5), p10: q(0.1), p90: q(0.9));
}

void main() {
  final dane = List<int>.generate(200000, (i) => i % 977);
  int petla() {
    var s = 0;
    for (var i = 0; i < dane.length; i++) {
      s += dane[i];
    }
    return s;
  }

  int fold() => dane.fold(0, (s, x) => s + x);

  final w = porownaj(petla, fold);
  print('fold / pętla: mediana ${w.mediana.toStringAsFixed(2)}×, '
      'p10 ${w.p10.toStringAsFixed(2)}×, p90 ${w.p90.toStringAsFixed(2)}×');
}
// Przykładowe wyjście (zależy od maszyny):
// fold / pętla: mediana 4.49×, p10 3.02×, p90 6.22×
```

Stosunek z jednej pary pomiarów jest mało stabilny: p10 i p90 różnią się dwukrotnie, a przy silnym obciążeniu maszyny nawet ośmiokrotnie (1,38× i 11,30×). Mediana z 31 par jest za to powtarzalna. W trzech uruchomieniach wyszło 4,49×, 4,18× i 4,82×. Ten sam schemat nadaje się do CI: zmierz w jednym zadaniu starą i nową wersję funkcji, a porównuj stosunek z progiem, nie czas bezwzględny.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Debugowanie programów AOT](../01-debugowanie/04-debugowanie-aot.md) · **Następny moduł:** [Profiler CPU](02-profiler-cpu.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
