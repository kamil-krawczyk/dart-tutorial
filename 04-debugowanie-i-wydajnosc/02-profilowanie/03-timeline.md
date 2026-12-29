---
id: "2.3"
title: "Timeline i śledzenie zdarzeń"
difficulty: "advanced"
section: "02-profilowanie"
prerequisites:
  - "Profiler CPU"
  - "Programowe sterowanie VM: package:vm_service"
---

# 2.3 Timeline i śledzenie zdarzeń

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Profiler CPU](02-profiler-cpu.md), [Programowe sterowanie VM: package:vm_service](../01-debugowanie/03-vm-service-programowo.md), [Isolate'y](../../01-jezyk/08-async/04-isolates.md)
- **Cele nauki:**
  1. Instrumentować kod zdarzeniami timeline: `Timeline.timeSync`/`startSync`/`finishSync`/`instantSync`, `TimelineTask` (także między isolate'ami) i `Flow`.
  2. Nagrywać ślady flagami VM (`--timeline-streams`, `--timeline-recorder=file|perfettofile`) i wiedzieć, gdzie trafia plik i w jakim formacie.
  3. Pobierać timeline programowo przez VM Service i nagrywać go w AOT przez `NativeRuntime.streamTimelineTo`.
  4. Znać koszt instrumentacji i czytać ślad: własnym skryptem, w Perfetto i w DevTools.

---

Animacja w aplikacji co kilka sekund przycina, choć średni czas klatki mieści się w budżecie. Profil CPU pokazuje równo rozłożone funkcje i nic podejrzanego, bo jedna wolna klatka na trzysta to ułamek procenta wszystkich próbek. Podobnie jest, gdy odpowiedź na żądanie trwa długo, choć procesor prawie nic nie robi: czas upływa na czekaniu w kolejce, a czekania nie ma w próbkach stosu wątku, który akurat nie pracuje.

Profiler CPU ([2.2](02-profiler-cpu.md)) odpowiada na pytanie, **gdzie** program spędza czas, uśredniając wiele próbek. Timeline odpowiada na pytanie, **kiedy** co się działo. Rejestruje zdarzenia z dokładnym początkiem i końcem: twoje fazy, przerwy GC, kompilację, pracę w innych isolate'ach. Pojedyncza klatka, która trwała 40 ms zamiast 10, zginie w profilu CPU. Na osi czasu widać ją od razu.

Taki ślad nie powstaje sam: trzeba oznaczyć w kodzie fazy, które chcesz zobaczyć, i powiedzieć maszynie wirtualnej, gdzie zapisać wynik. Moduł przechodzi przez zdarzenia synchroniczne i zadania rozciągnięte na kilka isolate'ów, nagrywanie flagami oraz z kodu, koszt samej instrumentacji i sposób na uzyskanie śladu z programu AOT u użytkownika, gdzie DevTools się nie podłączy.

---

## 1. API synchroniczne i `Flow`

`dart:developer` udostępnia trzy rodzaje zdarzeń synchronicznych. Wszystkie dotyczą bieżącego wątku i zagnieżdżają się jak wywołania funkcji:

- `Timeline.timeSync('nazwa', () => ...)` mierzy wywołanie funkcji i zwraca jej wynik,
- `Timeline.startSync('nazwa')` … `Timeline.finishSync()` robi to samo ręcznie, gdy faza obejmuje kilka instrukcji,
- `Timeline.instantSync('nazwa')` stawia znacznik w czasie.

Każde z nich przyjmuje opcjonalne `arguments: Map`. Argumenty trafiają do śladu jako JSON i są widoczne w podglądzie zdarzenia. Zdarzenia synchroniczne mogą mieć też `flow:`, czyli przynależność do łańcucha przyczynowego. W przeglądarce śladów (Perfetto, `chrome://tracing`) zdarzenia z tym samym `Flow.id` łączą strzałki, także między wątkami. W backendzie dla aplikacji graficznej można tak połączyć „żądanie przyszło” z „wynik wysłany”.

Program „backendu graficznego”, na którym pracujemy w tym module:

<!-- uruchom: --timeline-recorder=file:slad.json --timeline-streams=Dart -->
```dart
import 'dart:developer';
import 'dart:isolate';
import 'dart:math' as math;

/// Udawany backend graficzny: wczytuje „model”, liczy klatki,
/// część pracy oddaje do isolate'u.
double siatka(int n) {
  var s = 0.0;
  for (var i = 0; i < n; i++) {
    s += math.sin(i * 0.001);
  }
  return s;
}

Future<void> main() async {
  final model = Timeline.timeSync('wczytaj model', () => siatka(400000),
      arguments: {'plik': 'czajnik.obj'});

  for (var k = 0; k < 3; k++) {
    // Flow łączy strzałką początek klatki z rasteryzacją w przeglądarce śladów.
    final przeplyw = Flow.begin();
    Timeline.startSync('klatka', arguments: {'nr': k}, flow: przeplyw);
    Timeline.timeSync('transformacja', () => siatka(200000));
    Timeline.instantSync('kamera gotowa');
    Timeline.timeSync('rasteryzacja', () => siatka(300000),
        flow: Flow.end(przeplyw.id));
    Timeline.finishSync();
  }

  // Zadanie asynchroniczne, którego część wykonuje się w innym isolate'cie.
  final zadanie = TimelineTask(filterKey: 'eksport')..start('przygotuj eksport');
  zadanie.instant('start workera');
  zadanie.finish(); // pass() wymaga, by nic nie było otwarte
  final id = zadanie.pass();
  final wynik = await Isolate.run(() {
    final t = TimelineTask.withTaskId(id, filterKey: 'eksport')
      ..start('kompresja w workerze');
    final r = siatka(500000);
    t.finish(arguments: {'bajtow': 123456});
    return r;
  });
  print('model: ${model.toStringAsFixed(1)}, eksport: ${wynik.toStringAsFixed(1)}');
}
// Oczekiwane wyjście:
// model: 1525.7, eksport: 1884.1
```

Uruchomiony zwyczajnie, program nic nie nagrywa. Instrumentacja jest wtedy prawie bezczynna, choć nie darmowa (sekcja 5). Ślad zapiszesz flagami:

```console
$ dart run --timeline-recorder=file:slad.json --timeline-streams=Dart scena.dart
model: 1525.7, eksport: 1884.1
$ head -c 330 slad.json
[
{"name":"thread_name","cat":"","tid":11011,"pid":4573,"ts":79131743033,"ph":"M","args":{"name":"DartWorker"}},{"name":"thread_name","cat":"","tid":11779,"pid":4573,"ts":79131783478,"ph":"M","args":{"name":"DartWorker"}},{"name":"thread_name","cat":"","tid":11015,"pid":4573,"ts":79131747683,"ph":"M","args":{"name":"DartWorker"}
```

Te dwie flagi są wyjątkowo na liście `dart run` (widać je w `dart run --help -v`), więc działają w obu formach: `dart run --timeline-…` i `dart --timeline-…`.

Jak wyglądają poszczególne rodzaje zdarzeń w formacie Chrome JSON (fragmenty prawdziwych śladów z dwóch krótkich programów testowych, bez pól `tid`, `pid`, `ts`, `isolateId`):

```text
{"name":"odbierz","ph":"B"}                         początek zdarzenia synchronicznego
{"name":"-2656755925761699751","ph":"s","id":"db214e8fc60f5059"}   Flow.begin
{"name":"odbierz","ph":"E"}                         koniec
{"name":"-2656755925761699751","ph":"t","id":"db214e8fc60f5059"}   Flow.step
{"name":"-2656755925761699751","ph":"f","id":"db214e8fc60f5059"}   Flow.end
{"name":"rodzic","ph":"b","id":"db214e8fc60f505d"}  początek TimelineTask
{"name":"dziecko","ph":"b","id":"db214e8fc60f505e","args":{"parentId":"-24deb17039f0afa3"}}
{"name":"punkt kontrolny","ph":"i","s":"p","args":{"krok":1}}      instantSync
```

> **Pułapka:** `parentId` podrzędnego `TimelineTask` jest zapisywany jako liczba **ze znakiem** w szesnastkowym (`-24deb17039f0afa3`), a `id` rodzica jako liczba bez znaku (`db214e8fc60f505d`). To ta sama wartość 64-bitowa w zapisie U2. DevTools łączy je poprawnie. Jeśli jednak piszesz własne narzędzie do śladów, porównuj je po konwersji, nie jako napisy.

---

## 2. `TimelineTask`: zadania asynchroniczne i między isolate'ami

Zdarzenie synchroniczne musi się skończyć na tym samym wątku i w tej samej kolejności zagnieżdżenia. Operacja `async` przechodzi przez wiele `await`, a po drodze pętla zdarzeń wykonuje inne rzeczy. Do tego służy `TimelineTask`:

- `TimelineTask({parent, filterKey})` tworzy zadanie z nowym identyfikatorem. `parent` dopisuje do zdarzeń argument `parentId`, a `filterKey` argument `filterKey` (po nim DevTools filtruje zdarzenia),
- `start(nazwa)`, `instant(nazwa)` i `finish()` tworzą zagnieżdżone operacje w obrębie zadania,
- `pass()` zwraca identyfikator do przekazania innemu isolate'owi, a `TimelineTask.withTaskId(id)` kontynuuje zadanie po drugiej stronie.

W formacie Chrome JSON zdarzenia zadania mają fazy `b`/`e`/`n` i wspólne `id`. Przeglądarka śladów rysuje je na osobnym torze, niezależnym od wątków. Praca wykonana w workerze ląduje więc na tym samym torze co przygotowanie w głównym isolate'cie.

> **Pułapka:** `pass()` rzuca `StateError` z komunikatem `You cannot pass a TimelineTask without finishing all started operations`, jeśli zadanie ma otwartą operację. Łatwo o to przy naturalnym zapisie: `start('eksport')`, potem `pass()`, a `finish()` dopiero po powrocie z workera. Wzorzec poprawny: zamknij lokalne operacje, wywołaj `pass()`, otwórz nową operację w workerze przez `withTaskId`.

> **W aplikacji graficznej:** jedno żądanie od interfejsu („przelicz siatkę po zmianie parametru”) to dobry kandydat na `TimelineTask`. Przechodzi przez kolejkę, isolate roboczy i serializację wyniku. Na osi czasu widać wtedy, ile z całkowitej latencji to praca, a ile czekanie w kolejce.

---

## 3. Strumienie i rejestratory

VM rejestruje zdarzenia z kilku **strumieni**. Lista z `dart run --help -v`: `API`, `Compiler`, `CompilerVerbose`, `Dart`, `Debugger`, `Embedder`, `GC`, `Isolate`, `Microtask`, `VM` oraz `all`. Twoje zdarzenia z `dart:developer` należą do strumienia `Dart`. `--observe` włącza domyślnie `Compiler, Dart, GC, Microtask`. Strumień `Microtask` jest zapełniany tylko z flagą `--profile-microtasks`.

**Rejestrator** (`--timeline-recorder`) decyduje, gdzie trafiają zdarzenia:

| Rejestrator | Co robi | Przykład w module |
|-------------|---------|------------|
| `ring` (domyślny) | bufor pierścieniowy w pamięci, odczyt przez VM Service (DevTools) | tak, sekcja 4 |
| `endless` | bufor w pamięci bez limitu | nie |
| `startup` | zapisuje tylko początek działania | nie |
| `file` / `file:ścieżka` | plik w formacie Chrome JSON, domyślnie `dart-timeline.json` w katalogu roboczym | tak |
| `perfettofile` / `perfettofile:ścieżka` | plik w formacie Perfetto (protobuf), domyślnie `dart.perfetto-trace` | tak |
| `systrace` | systemowy mechanizm śledzenia (na macOS: *signposts*) | nie |
| `callback` | przekazywanie zdarzeń do embeddera (C API) | nie |

```console
$ dart --timeline-streams=Dart,GC --timeline-recorder=perfettofile scena.dart
model: 1525.7, eksport: 1884.1
$ dart --timeline-streams=Dart --timeline-recorder=perfettofile:moja.pftrace scena.dart
model: 1525.7, eksport: 1884.1
$ dart --timeline-streams=Dart --timeline-recorder=file scena.dart
model: 1525.7, eksport: 1884.1
$ ls -la
-rw-r--r--@  1 user   wheel   9424 Dec 11 06:23 dart-timeline.json
-rw-r--r--@  1 user   wheel  31270 Dec 11 06:23 dart.perfetto-trace
-rw-r--r--@  1 user   wheel   6022 Dec 11 06:23 moja.pftrace
-rw-r--r--@  1 user   wheel   1531 Dec 11 06:23 scena.dart
$ strings moja.pftrace | grep -E "wczytaj|klatka|worker|eksport|kamera" | sort -u
Dart ArgumentsJ'{"bajtow":123456,"filterKey":"eksport"}"&R
kamera gotowa"
klatka
kompresja w workerze")R
przygotuj eksport")R
start workera")R
wczytaj model"(R
{"filterKey":"eksport"}"&R
```

Plik Perfetto jest binarny (protobuf), więc do szybkiego zajrzenia do środka służy tu `strings`. Flaga `--timeline_dir` z listy `dart --print-flags` według swojego opisu jest **ignorowana** przez rejestratory `file` i `perfettofile`.

> **Pułapka:** `dart run plik.dart` kompiluje źródło w osobnym isolate'cie serwisu kernela, a jego zdarzenia też należą do strumienia `Dart`. W śladzie z `dart run` zobaczysz więc `IncrementalCompiler.compile` czy `BinaryBuilder.readComponent`, często dłuższe niż cały twój program (tabela w sekcji 6). Uruchamiaj gotowy `.dill` albo filtruj po `isolateId`.

### Gdzie obejrzeć ślad

> Kroki poniżej dotyczą interfejsów graficznych i są opisane na podstawie dokumentacji. Formaty plików i ich zawartość pokazujemy na prawdziwych przykładach.

- **Perfetto UI** (`https://ui.perfetto.dev`): *Open trace file* wczytuje zarówno `.perfetto-trace`, jak i Chrome JSON. Ślad jest przetwarzany lokalnie w przeglądarce. Tory odpowiadają wątkom (`DartWorker`), zadania `TimelineTask` mają osobne tory, a `Flow` rysuje się strzałkami. Zaznaczenie zakresu pokazuje sumy czasów zdarzeń.
- **DevTools → Performance → Timeline Events**: ten sam ślad pobierany na żywo z VM (rejestrator `ring`), wyświetlany osadzonym Perfetto. Działa z programem uruchomionym przez `--observe`.
- **`chrome://tracing`** (Catapult) w Chrome wczyta plik JSON.

---

## 4. Timeline programowo: VM Service

DevTools pobiera ślad z VM Service. Możesz to zrobić sam, np. w teście wydajności, który ma zapisać ślad tylko wtedy, gdy przekroczono budżet. Potrzebne metody `package:vm_service` (wersja 15.4.0):

| Metoda | Co robi |
|--------|---------|
| `setVMTimelineFlags(['Dart', 'GC'])` | ustawia nagrywane strumienie (bez flag wiersza poleceń) |
| `clearVMTimeline()` | czyści bufor |
| `getVMTimelineMicros()` | bieżący czas zegara timeline (do wyznaczania okien) |
| `getVMTimeline({timeOriginMicros, timeExtentMicros})` | zdarzenia jako lista `TimelineEvent` (`json` w formacie Chrome) |
| `getPerfettoVMTimeline(...)` | ten sam ślad jako protobuf Perfetto zakodowany Base64 |

```dart
import 'dart:convert';
import 'dart:developer';
import 'dart:io';

import 'package:vm_service/vm_service_io.dart';

/// Nagrywa timeline fragmentu programu przez VM Service (tylko JIT)
/// i zapisuje go w dwóch formatach: Chrome JSON i Perfetto.
Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  await serwis.setVMTimelineFlags(['Dart', 'GC']); // które strumienie nagrywać
  await serwis.clearVMTimeline(); // zacznij od czystego bufora

  final napisy = Timeline.timeSync('generuj etykiety', () {
    return [for (var i = 0; i < 2000000; i++) 'wierzchołek $i'];
  });
  Timeline.timeSync('sortuj', () => napisy.sort());

  final slad = await serwis.getVMTimeline();
  final zdarzenia = [for (final e in slad.traceEvents!) e.json!];

  // Czas trwania par B/E według nazwy, osobno Dart i GC.
  final otwarte = <String, int>{};
  final suma = <String, int>{};
  final ile = <String, int>{};
  for (final e in zdarzenia) {
    final klucz = '${e['cat']}: ${e['name']}';
    if (e['ph'] == 'B') otwarte['$klucz/${e['tid']}'] = e['ts'] as int;
    if (e['ph'] == 'E') {
      final t0 = otwarte.remove('$klucz/${e['tid']}');
      if (t0 == null) continue;
      suma.update(klucz, (v) => v + (e['ts'] as int) - t0,
          ifAbsent: () => (e['ts'] as int) - t0);
      ile.update(klucz, (v) => v + 1, ifAbsent: () => 1);
    }
  }
  for (final k in ['Dart: generuj etykiety', 'Dart: sortuj', 'GC: Scavenge',
      'GC: CollectOldGeneration', 'GC: ConcurrentMark']) {
    print('${k.padRight(26)} ${(ile[k] ?? 0).toString().padLeft(3)}× '
        '${((suma[k] ?? 0) / 1000).toStringAsFixed(1).padLeft(7)} ms');
  }

  File('slad_vm.json').writeAsStringSync(jsonEncode({'traceEvents': zdarzenia}));
  final perfetto = await serwis.getPerfettoVMTimeline();
  File('slad_vm.perfetto-trace').writeAsBytesSync(base64Decode(perfetto.trace!));
  print('zapisano: slad_vm.json (${zdarzenia.length} zdarzeń), slad_vm.perfetto-trace');

  await serwis.dispose();
  await Service.controlWebServer(enable: false, silenceOutput: true);
}
// Przykładowe wyjście (zależy od maszyny):
// Dart: generuj etykiety       1×   334.7 ms
// Dart: sortuj                 1×   856.6 ms
// GC: Scavenge                24×   101.6 ms
// GC: CollectOldGeneration     5×     7.6 ms
// GC: ConcurrentMark          15×   146.3 ms
// zapisano: slad_vm.json (940 zdarzeń), slad_vm.perfetto-trace
```

Ze śladu widać to, czego nie pokaże `Stopwatch`:

- **Scavenge** (odśmiecanie nowej generacji, [2.4](04-pamiec-i-gc.md)) zatrzymało program 24 razy, łącznie na ok. 100 ms. To niemała część z 335 ms generowania 2 mln napisów.
- **ConcurrentMark** trwało dłużej niż scavenge (146 ms), ale wykonywało się **na wątkach w tle**, równolegle z programem. Sumę czasów zdarzeń GC czytaj razem z wątkiem (`tid`), na którym zaszły: zdarzenia na wątkach w tle nie są pauzami.
- Strumień GC zawiera też liczniki (`ph: "C"`, nazwa `RSS`), które Perfetto rysuje jako wykres zużycia pamięci.

---

## 5. Koszt instrumentacji

Instrumentację dodaje się po to, żeby została w kodzie na stałe i była pod ręką, gdy pojawi się problem. To rozsądne tylko wtedy, gdy znasz jej cenę przy wyłączonym nagrywaniu.

Ile kosztuje `Timeline.timeSync`, gdy nic nie nagrywamy? Program mierzy milion wywołań małej funkcji bez instrumentacji i z nią:

```dart
import 'dart:developer';

int ujscie = 0;

@pragma('vm:never-inline')
int krok(int i) => (i * 31) ^ (i >> 3);

void main() {
  const n = 1000000;
  for (var proba = 0; proba < 3; proba++) {
    final sw = Stopwatch()..start();
    for (var i = 0; i < n; i++) {
      ujscie ^= krok(i);
    }
    final bez = sw.elapsedMicroseconds;
    sw.reset();
    for (var i = 0; i < n; i++) {
      ujscie ^= Timeline.timeSync('krok', () => krok(i));
    }
    final z = sw.elapsedMicroseconds;
    print('bez: ${(bez * 1000 / n).toStringAsFixed(1)} ns/wywołanie, '
        'z timeSync: ${(z * 1000 / n).toStringAsFixed(1)} ns/wywołanie');
  }
  if (ujscie == 42) print('');
}
// Przykładowe wyjście (zależy od maszyny):
// bez: 3.1 ns/wywołanie, z timeSync: 96.8 ns/wywołanie
// bez: 2.4 ns/wywołanie, z timeSync: 89.9 ns/wywołanie
// bez: 2.4 ns/wywołanie, z timeSync: 88.8 ns/wywołanie
```

Wyniki dla tego samego programu w innych konfiguracjach:

| Konfiguracja | ns na `timeSync` |
|--------------|------------------|
| JIT, nagrywanie wyłączone | 89–97 |
| JIT, `--timeline-streams=Dart` (rejestrator `ring`) | 344–371 |
| AOT, nagrywanie wyłączone | 110–126 |
| AOT, `startSync`/`finishSync` zamiast `timeSync` (bez domknięcia) | 71–81 |
| AOT skompilowany z `-Ddart.developer.timeline=false` | 72–77 (bez zmian!) |

Wnioski:

- Wyłączona instrumentacja **nie jest darmowa**: kosztuje 70–100 ns na zdarzenie. `startSync` sprawdza flagę strumienia wywołaniem natywnym i odkłada wpis na stos. Przy 10 zdarzeniach na klatkę to nieistotne. Przy zdarzeniu na każdy wierzchołek siatki (milion na klatkę) daje 0,1 s.
- Włączone nagrywanie kosztuje ok. 350 ns na zdarzenie.
- `-Ddart.developer.timeline=false` **nie usuwa** wywołań. W źródłach `dart:developer` istnieje stała `bool.fromEnvironment("dart.developer.timeline")`, ale biblioteki platformy są wstępnie skompilowane, więc twoje `-D` ich nie zmienia (ani w JIT, ani w AOT). Jeśli potrzebujesz zerowego kosztu, użyj własnej stałej: `const sledz = bool.fromEnvironment('SLEDZ'); if (sledz) Timeline.startSync(...)`.

---

## 6. Ślad bez VM Service: `NativeRuntime.streamTimelineTo` (także AOT)

Program skompilowany przez `dart compile exe` nie ma VM Service, więc DevTools ani `getVMTimeline` nie zadziałają. Od Darta 3.11 `dart:developer` ma jednak `NativeRuntime.streamTimelineTo`, które włącza nagrywanie **z wnętrza programu**, do pliku:

```dart
import 'dart:developer';
import 'dart:io';

int praca(int n) {
  var s = 0;
  for (var i = 0; i < n; i++) {
    s = (s + i * i) % 1000003;
  }
  return s;
}

void main() {
  NativeRuntime.streamTimelineTo(
    TimelineRecorder.perfetto,
    path: 'aot.perfetto-trace',
    streams: [TimelineStream.dart, TimelineStream.gc],
    enableProfiler: true, // próbki CPU w tym samym pliku
    samplingInterval: const Duration(microseconds: 500),
  );
  var w = 0;
  for (var k = 0; k < 5; k++) {
    w ^= Timeline.timeSync('klatka $k', () => praca(5000000));
  }
  NativeRuntime.stopStreamingTimeline();
  print('wynik: $w, plik: ${File('aot.perfetto-trace').lengthSync()} B');
}
// Przykładowe wyjście (zależy od maszyny):
// wynik: 998763, plik: 51353 B
```

To samo w AOT:

```console
$ dart compile exe strumien.dart -o strumien
Generated: /sciezka/strumien
$ ./strumien
wynik: 998763, plik: 6317 B
$ strings aot.perfetto-trace | grep -E "klatka|praca" | sort -u
klatka 0
klatka 1
klatka 2
klatka 3
klatka 4
praca
```

W pliku z programu AOT są zdarzenia `klatka N` i nazwa funkcji `praca` z próbek profilera. To jedyny wbudowany sposób na profil CPU z nazwami funkcji Darta w programie AOT bez narzędzi systemowych ([2.5](05-profilery-natywne.md)).

Format Chrome JSON (`TimelineRecorder.chrome`) też działa w AOT. Przetworzony skryptem z ćwiczenia 4:

```console
$ dart compile exe strumien_chrome.dart -o sc && ./sc
Generated: /sciezka/sc
wynik: 998763, plik: 2433 B
$ dart run podsumuj_slad.dart aot.json
zdarzenie                          ile    suma ms   max ms
klatka 0                             1     26.48    26.48
klatka 4                             1     25.98    25.98
klatka 3                             1     20.18    20.18
klatka 1                             1     19.93    19.93
klatka 2                             1     18.88    18.88
zdarzeń chwilowych: 0
```

`klatka 0` jest najdłuższa także w AOT, choć tu nie ma rozgrzewki JIT. Różnice między klatkami wynikają z szumu systemu, nie z kompilacji.

> **Pułapka:** `TimelineRecorder.chrome` nie obsługuje próbek profilera. Wywołanie z `enableProfiler: true` kończy się wyjątkiem `Invalid argument (enableProfiler): TimelineRecorder.chrome does not support encoding profiling data, disable profiler or switch to TimelineRecorder.perfetto: true`. Profil CPU zapiszesz tylko w formacie Perfetto.

> **W aplikacji graficznej:** backend AOT może mieć ukryty przełącznik (zmienna środowiskowa, komenda z UI), który wywołuje `streamTimelineTo` na kilka sekund i oddaje plik `.perfetto-trace` do zgłoszenia błędu. Dostajesz oś czasu i profil z maszyny użytkownika bez instalowania czegokolwiek. W śladzie są też argumenty zdarzeń, np. nazwa pliku z sekcji 1, więc przed wysłaniem powiedz użytkownikowi, co plik zawiera.

## Ściągawka

| Element | W Darcie | Na co uważać |
|---------|--------|--------------|
| zdarzenie synchroniczne | `Timeline.timeSync(nazwa, f)` / `startSync` + `finishSync` | pary muszą się domykać, inaczej `StateError` |
| zdarzenie chwilowe | `Timeline.instantSync(nazwa)` | bez czasu trwania, tylko znacznik |
| zadanie asynchroniczne | `TimelineTask()..start(..)..finish()` | może trwać przez wiele `await` |
| między isolate'ami | `pass()` → `TimelineTask.withTaskId(id)` | `pass()` wymaga zamknięcia wszystkich operacji zadania |
| strzałki przyczynowe | `Flow.begin()` / `Flow.step(id)` / `Flow.end(id)` | przypinane do zdarzeń synchronicznych (`flow:`) |
| strumienie | `--timeline-streams=Dart,GC,Compiler,...` | bez strumienia `Dart` twoje zdarzenia nie są nagrywane |
| zapis do pliku | `--timeline-recorder=file[:ścieżka]` (Chrome JSON), `perfettofile[:ścieżka]` (Perfetto) | domyślne nazwy: `dart-timeline.json`, `dart.perfetto-trace` w katalogu roboczym |
| programowo (JIT) | `getVMTimeline`, `getPerfettoVMTimeline`, `setVMTimelineFlags` | wymaga VM Service |
| programowo (także AOT) | `NativeRuntime.streamTimelineTo(...)` (od Darta 3.11) | profil CPU w śladzie tylko dla formatu Perfetto |
| koszt | ok. 70–100 ns na parę zdarzeń, **nawet gdy nic nie nagrywa** | instrumentuj fazy, nie każdy element |

---

## Podsumowanie

1. Timeline rejestruje **kiedy** coś się działo: fazy, pauzy GC, kompilację, pracę innych isolate'ów. Profil CPU mówi **gdzie** jest czas. Używaj obu.
2. `Timeline.timeSync`/`startSync`/`finishSync`/`instantSync` służą do faz synchronicznych, `TimelineTask` do operacji asynchronicznych i międzyisolate'owych (`pass()` + `withTaskId`), a `Flow` łączy zdarzenia strzałkami.
3. Bez strumienia `Dart` twoje zdarzenia nie są nagrywane. `--timeline-recorder=file[:ścieżka]` daje Chrome JSON (domyślnie `dart-timeline.json`), `perfettofile[:ścieżka]` daje Perfetto (domyślnie `dart.perfetto-trace`).
4. Programowo w JIT służą do tego `setVMTimelineFlags`, `clearVMTimeline`, `getVMTimeline` i `getPerfettoVMTimeline`. W AOT: `NativeRuntime.streamTimelineTo`, z próbkami CPU tylko w formacie Perfetto.
5. Zdarzenie kosztuje 70–100 ns nawet przy wyłączonym nagrywaniu, a `-Ddart.developer.timeline=false` tego nie zmienia. Instrumentuj fazy, nie elementy.
6. W śladzie z `dart run` są zdarzenia kompilatora kernela. Zdarzenia GC na wątkach w tle nie są pauzami programu.

---

## Ćwiczenia

### Ćwiczenie 1: Niedomknięte pary (Przewidź wynik)

Co wypisze program uruchomiony zwykłym `dart run`, a co z `--timeline-streams=Dart`?

```dart
import 'dart:developer';

void main() {
  Timeline.startSync('a');
  Timeline.startSync('b');
  Timeline.finishSync();
  Timeline.finishSync();
  print('para domknięta');
  try {
    Timeline.finishSync();
  } on StateError catch (e) {
    print('błąd: ${e.message}');
  }
  final t = TimelineTask()..start('zadanie');
  try {
    t.pass();
  } on StateError catch (e) {
    print('błąd: ${e.message}');
  }
}
```

<details><summary>Odpowiedź</summary>

W obu przypadkach to samo:

```text
para domknięta
błąd: Uneven calls to startSync and finishSync
błąd: You cannot pass a TimelineTask without finishing all started operations
```

Stos zdarzeń synchronicznych jest prowadzony **zawsze**, także gdy strumień `Dart` jest wyłączony: wtedy `startSync` odkłada pusty wpis. Dzięki temu błąd parowania wychodzi od razu, a nie dopiero w sesji profilowania. Ten sam stos jest też źródłem kosztu z sekcji 5.

</details>

### Ćwiczenie 2: Zadanie, które nie przeszło do workera (Znajdź błąd)

Poniższy kod kończy się wyjątkiem. Znajdź przyczynę i popraw tak, żeby oś czasu pokazywała przygotowanie w `main` i kompresję w workerze na jednym torze zadania.

```dart
import 'dart:developer';
import 'dart:isolate';

Future<void> main() async {
  final zadanie = TimelineTask()..start('eksport');
  final id = zadanie.pass();
  await Isolate.run(() {
    final t = TimelineTask.withTaskId(id)..start('kompresja');
    t.finish();
  });
  zadanie.finish();
  print('gotowe');
}
```

<details><summary>Odpowiedź</summary>

`pass()` zostało wywołane, gdy operacja `eksport` była otwarta. Rzuca wtedy `Bad state: You cannot pass a TimelineTask without finishing all started operations`. Zadanie przekazuje się między isolate'ami w stanie „bez otwartych operacji”. Każda strona otwiera i zamyka swoje operacje sama, a wspólny jest identyfikator zadania:

<!-- uruchom: --timeline-streams=Dart -->
```dart
import 'dart:developer';
import 'dart:isolate';

Future<void> main() async {
  final zadanie = TimelineTask()..start('przygotuj eksport');
  zadanie.finish();
  final id = zadanie.pass();
  await Isolate.run(() {
    final t = TimelineTask.withTaskId(id)..start('kompresja');
    t.finish();
  });
  final koniec = TimelineTask.withTaskId(id)..start('zapis wyniku');
  koniec.finish();
  print('gotowe');
}
// Oczekiwane wyjście:
// gotowe
```

</details>

### Ćwiczenie 3: Z logów `Stopwatch` na timeline (Przepisz idiomatycznie)

Przepisz program tak, żeby fazy były zdarzeniami timeline (z liczbą elementów w argumentach), a wypisywanie czasów zniknęło z kodu produkcyjnego.

```dart
void main() {
  final sw = Stopwatch()..start();
  final punkty = [for (var i = 0; i < 300000; i++) (i * 0.5, i * 0.25)];
  print('generowanie: ${sw.elapsedMilliseconds} ms');
  sw.reset();
  punkty.sort((a, b) => b.$1.compareTo(a.$1));
  print('sortowanie: ${sw.elapsedMilliseconds} ms');
  print('pierwszy: ${punkty.first}');
}
// Przykładowe wyjście (zależy od maszyny):
// generowanie: 16 ms
// sortowanie: 50 ms
// pierwszy: (149999.5, 74999.75)
```

<details><summary>Rozwiązanie referencyjne</summary>

<!-- uruchom: --timeline-recorder=file:slad_cw3.json --timeline-streams=Dart -->
```dart
import 'dart:developer';

void main() {
  final punkty = Timeline.timeSync('generuj punkty',
      () => [for (var i = 0; i < 300000; i++) (i * 0.5, i * 0.25)],
      arguments: {'n': 300000});
  Timeline.timeSync('sortuj punkty',
      () => punkty.sort((a, b) => b.$1.compareTo(a.$1)),
      arguments: {'n': punkty.length});
  print('pierwszy: ${punkty.first}');
}
// Oczekiwane wyjście:
// pierwszy: (149999.5, 74999.75)
```

Czasy odczytasz ze śladu, a nie z wyjścia programu:

```console
$ dart run --timeline-recorder=file:slad_cw3.json --timeline-streams=Dart cw3.dart
pierwszy: (149999.5, 74999.75)
$ dart run podsumuj_slad.dart slad_cw3.json | grep punkty
sortuj punkty                        1     52.36    52.36
generuj punkty                       1     16.40    16.40
```

Zaleta: instrumentacja zostaje w kodzie na stałe, a koszt ok. 100 ns na fazę jest pomijalny. Pomiar włączasz flagą, bez zmiany programu.

</details>

### Ćwiczenie 4: Podsumowanie śladu (Zadanie)

Napisz narzędzie `podsumuj_slad.dart`, które czyta plik Chrome JSON z `--timeline-recorder=file` i dla każdej nazwy zdarzenia ze strumienia `Dart` wypisuje liczbę wystąpień, sumę i maksimum czasu. Uwzględnij zdarzenia synchroniczne (`B`/`E`, parowane na stosie osobno dla każdego wątku), asynchroniczne (`b`/`e`, parowane po `id` i nazwie) i policz chwilowe (`i`, `n`). Sprawdź je na śladzie z sekcji 1.

<details><summary>Rozwiązanie referencyjne</summary>

<!-- args: slad.json -->
```dart
import 'dart:convert';
import 'dart:io';

/// Czyta ślad w formacie Chrome JSON (--timeline-recorder=file) i liczy
/// dla każdej nazwy zdarzenia: liczbę wystąpień, sumę i maksimum czasu.
void main(List<String> args) {
  final plik = args.isEmpty ? 'slad.json' : args.first;
  final zdarzenia = (jsonDecode(File(plik).readAsStringSync()) as List)
      .cast<Map<String, Object?>>()
      .where((e) => e['cat'] == 'Dart');

  final otwarteSync = <Object?, List<Map<String, Object?>>>{}; // stos na wątek
  final otwarteAsync = <String, Map<String, Object?>>{}; // po id + nazwie
  final statystyki = <String, List<int>>{}; // nazwa -> czasy w µs
  var chwilowe = 0;

  void dodaj(String nazwa, int us) => (statystyki[nazwa] ??= []).add(us);

  for (final e in zdarzenia) {
    final ts = e['ts'] as int;
    switch (e['ph']) {
      case 'B':
        (otwarteSync[e['tid']] ??= []).add(e);
      case 'E':
        final poczatek = otwarteSync[e['tid']]!.removeLast();
        dodaj(e['name'] as String, ts - (poczatek['ts'] as int));
      case 'b':
        otwarteAsync['${e['id']}/${e['name']}'] = e;
      case 'e':
        final poczatek = otwarteAsync.remove('${e['id']}/${e['name']}')!;
        dodaj('${e['name']} (async)', ts - (poczatek['ts'] as int));
      case 'i' || 'n':
        chwilowe++;
    }
  }

  print('${'zdarzenie'.padRight(34)} ile    suma ms   max ms');
  final wiersze = statystyki.entries.toList()
    ..sort((a, b) => b.value
        .fold(0, (x, y) => x + y)
        .compareTo(a.value.fold(0, (x, y) => x + y)));
  for (final MapEntry(key: nazwa, value: czasy) in wiersze) {
    final suma = czasy.fold(0, (a, b) => a + b);
    final max = czasy.reduce((a, b) => a > b ? a : b);
    print('${nazwa.padRight(34)} ${czasy.length.toString().padLeft(3)} '
        '${(suma / 1000).toStringAsFixed(2).padLeft(9)} ${(max / 1000).toStringAsFixed(2).padLeft(8)}');
  }
  print('zdarzeń chwilowych: $chwilowe');
}
// Przykładowe wyjście (zależy od maszyny):
// zdarzenie                          ile    suma ms   max ms
// IncrementalCompiler.compile (async)   1    129.28   129.28
// BinaryBuilder.readComponent          1    105.44   105.44
// kompresja w workerze (async)         1      8.94     8.94
// klatka                               3      8.89     3.59
// wczytaj model                        1      5.51     5.51
// rasteryzacja                         3      4.65     2.24
// transformacja                        3      4.15     2.21
// BinaryPrinter.writeComponentFile     1      0.53     0.53
// przygotuj eksport (async)            1      0.27     0.27
// zdarzeń chwilowych: 4
```

Co widać w wyniku:

- Dwa pierwsze wiersze to kompilacja `scena.dart` przez serwis kernela (zob. pułapka w sekcji 3). Trwała ok. 15 razy dłużej niż cała praca programu.
- `klatka` (3 wystąpienia, łącznie 8,9 ms) zawiera w sobie `transformacja` i `rasteryzacja`. Suma zagnieżdżonych zdarzeń nie jest czasem „własnym”.
- Zdarzenia chwilowe to 3× `kamera gotowa` (`i`) i `start workera` (`n`, chwilowe zdarzenie zadania).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Profiler CPU](02-profiler-cpu.md) · **Następny moduł:** [Pamięć i odśmiecanie (GC)](04-pamiec-i-gc.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
