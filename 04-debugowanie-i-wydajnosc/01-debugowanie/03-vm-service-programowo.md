---
id: "1.3"
title: "Programowe sterowanie VM: package:vm_service"
difficulty: "advanced"
section: "01-debugowanie"
prerequisites:
  - "Debugowanie z kodu i z wiersza poleceń"
  - "Isolate'y — prawdziwa równoległość"
---

# 1.3 Programowe sterowanie VM: package:vm_service

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Debugowanie z kodu i z wiersza poleceń](02-debugowanie-z-kodu-i-cli.md), [Isolate'y](../../01-jezyk/08-async/04-isolates.md)
- **Cele nauki:**
  1. Łączyć się z VM Service z własnego programu i poruszać się po jego modelu: VM → grupy isolate'ów → isolate'y → biblioteki, skrypty, ramki, obiekty.
  2. Napisać działający „mini-debuger”: uruchomienie celu, breakpoint, oczekiwanie na pauzę, odczyt stosu i zmiennych, ewaluacja wyrażeń, krokowanie, wznowienie.
  3. Budować narzędzia diagnostyczne: zrzut stosów wszystkich isolate'ów zawieszonego procesu i „strażnika” wyjątków.
  4. Unikać typowych wyścigów między zdarzeniami a wywołaniami RPC.

> Wszystkie programy z tego modułu używają `vm_service: ^15.4.0` (wersja 15.4.0, protokół VM Service 4.21) i Dart SDK 3.14.2. Sygnatury metod pochodzą ze źródeł pakietu (`lib/src/vm_service.dart`).

---

Ręczne debugowanie przestaje wystarczać, gdy błąd pojawia się raz na sto uruchomień albo na maszynie, przy której nikt nie siedzi. Nie da się czekać z otwartym edytorem na zawieszenie, które przyjdzie w nocy, ani klikać tych samych kroków przy każdym podejrzanym przebiegu testów. Skoro jednak edytor tylko wysyła polecenia przez protokół, te same polecenia może wysłać twój program.

W praktyce oznacza to małe narzędzia pisane pod konkretny problem: skrypt, który po zgłoszeniu „nie odpowiada” wypisuje stosy wszystkich isolate'ów bez restartowania procesu, albo strażnik, który przy pierwszym nieobsłużonym wyjątku zapisuje zmienne. Żeby je pisać, trzeba poznać model obiektów, po którym porusza się klient, oraz kolejność: najpierw subskrypcja zdarzeń, potem akcja. Pomylenie jej daje programy, które działają u autora i zawieszają się u innych. Moduł buduje to na trzech przykładach: oględzinach modelu, mini-debugerze i zrzucie stosów.

`package:vm_service` to klient tego samego protokołu, którego używają edytor ([1.1](01-debuger-w-edytorze.md)) i DevTools. Wszystko, co one robią, możesz zautomatyzować: w teście, w CI, w narzędziu dołączonym do aplikacji graficznej.

---

## 1. Połączenie i model obiektów

Program może połączyć się z własną usługą: `Service.controlWebServer` włącza ją z kodu (tylko w JIT), a `Service.getIsolateId(Isolate.current)` daje identyfikator bieżącego isolate'u. Bez drugiego procesu można w ten sposób obejrzeć model:

<!-- plik: bin/wersja.dart -->
```dart
import 'dart:developer' as dev;

import 'package:vm_service/vm_service_io.dart';

Future<void> main() async {
  final info = await dev.Service.controlWebServer(
    enable: true,
    silenceOutput: true,
  );
  final vm = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  final wersja = await vm.getVersion();
  print('protokół VM Service: ${wersja.major}.${wersja.minor}');
  final maszyna = await vm.getVM();
  print(
    'VM: ${maszyna.version!.split(' ').first}, ${maszyna.targetCPU}, '
    'isolate\'y: ${maszyna.isolates!.map((i) => i.name).toList()}, '
    'grupy: ${maszyna.isolateGroups!.length}',
  );
  final iso = await vm.getIsolate(maszyna.isolates!.first.id!);
  print(
    'rootLib: ${iso.rootLib!.uri!.split('/').last}, pauza: ${iso.pauseEvent!.kind}, '
    'bibliotek: ${iso.libraries!.length > 50 ? '> 50' : iso.libraries!.length}',
  );
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// protokół VM Service: 4.21
// VM: 3.14.2, arm64, isolate'y: [main], grupy: 1
// rootLib: wersja.dart, pauza: Resume, bibliotek: 28
```

Hierarchia, po której się poruszasz:

```text
VM (getVM)
 ├─ isolateGroups: [IsolateGroupRef]      ← isolate'y jednej grupy współdzielą kod i stertę
 └─ isolates: [IsolateRef {id, name}]
      └─ Isolate (getIsolate)  pauseEvent, rootLib, libraries, breakpoints, exceptionPauseMode
           ├─ Library → scripts → Script (uri, źródło, tablica tokenów → linie)
           └─ Stack (getStack): frames[Frame{function, location{line,column}, vars[BoundVariable]}]
                                 ObjectRef/InstanceRef {id, classRef, kind, valueAsString, length}
```

- Metody zwracają **referencje** (`...Ref`) z `id`. Pełny obiekt pobierasz przez `getObject(isolateId, objectId)`.
- `InstanceRef.valueAsString` jest wypełnione tylko dla typów prostych (liczby, `bool`, `null`, krótkie `String`). Dla list masz `kind == InstanceKind.kList` i `length`, a dla innych obiektów `classRef.name`.
- Wynik ewaluacji może być `ErrorRef`, np. gdy wyrażenie rzuciło wyjątek albo się nie kompiluje. Dlatego przed użyciem wyniku sprawdzaj jego typ. Programy poniżej pomijają to dla krótkości i rzutują od razu na `InstanceRef`.

### Adres usługi

Proces uruchomiony z `--write-service-info=plik` zapisuje `{"uri":"http://127.0.0.1:PORT/TOKEN=/"}`. Klient WebSocket potrzebuje `ws://127.0.0.1:PORT/TOKEN=/ws`:

<!-- pomin -->
```dart
final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
final ws = http.replace(scheme: 'ws', path: '${http.path}ws');
```

Ten fragment występuje w każdym programie poniżej. Cel uruchamiany jest bezpośrednio przez `Platform.resolvedExecutable` (czyli `dart plik.dart`, bez `run`), więc flagi VM można podawać bez ograniczeń `dart run` ([1.2](02-debugowanie-z-kodu-i-cli.md#gdzie-wstawić-flagę-vm)).

---

## 2. Mini-debuger

Pełny cykl debugowania w jednym pliku. Program zapisuje cel (mały parser punktów `x,y`) do katalogu tymczasowego i uruchamia go z `--pause-isolates-on-start` i `--pause-isolates-on-exit`. Potem ustawia breakpoint w linii 7 i realizuje **po stronie klienta** warunek `x < 0`, tak jak robi to adapter DAP. W miejscu zatrzymania czyta zmienne, ewaluuje wyrażenie i robi „Step Over”, aż wykonanie przejdzie do następnej linii.

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

// Program-cel: parser punktów „x,y” liczący prostokąt otaczający.
const celZrodlo = r'''
void main() {
  final linie = ['1,2', '5,-3', '4,8', '-2,0'];
  var minX = 1 << 30, maxX = -(1 << 30);
  for (var i = 0; i < linie.length; i++) {
    final pola = linie[i].split(',');
    final x = int.parse(pola[0]);
    minX = x < minX ? x : minX; // linia 7 — tu stawiamy breakpoint
    maxX = x > maxX ? x : maxX;
  }
  print('cel: minX=$minX maxX=$maxX');
}
''';

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('mini_dbg');
  final cel = File('${katalog.path}/cel.dart')..writeAsStringSync(celZrodlo);
  final info = File('${katalog.path}/vm.json');

  // 1. Uruchom cel z VM Service na losowym porcie i pauzą na starcie.
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0',
    '--pause-isolates-on-start',
    '--pause-isolates-on-exit',
    '--write-service-info=${info.uri}',
    cel.path,
  ]);
  final wyjscieCelu = <String>[];
  proces.stdout
      .transform(utf8.decoder)
      .transform(const LineSplitter())
      .where((l) => l.startsWith('cel:'))
      .listen(wyjscieCelu.add);
  proces.stderr.drain<void>();

  // 2. Poczekaj na plik z adresem i połącz się przez WebSocket.
  while (!info.existsSync() || info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
  final ws = http.replace(scheme: 'ws', path: '${http.path}ws');
  final vm = await vmServiceConnectUri(ws.toString());
  await vm.streamListen(EventStreams.kDebug);
  final pauzy = StreamIterator(
    vm.onDebugEvent.where((e) => e.kind!.startsWith('Pause')),
  );

  // 3. Znajdź isolate main i poczekaj, aż będzie zatrzymany na starcie.
  IsolateRef? main;
  while (main == null) {
    main = (await vm.getVM()).isolates!
        .where((i) => i.name == 'main')
        .firstOrNull;
  }
  final id = main.id!;
  while ((await vm.getIsolate(id)).pauseEvent?.kind != EventKind.kPauseStart) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  print('isolate „${main.name}” zatrzymany: PauseStart');

  // 4. Breakpoint w linii 7 i wznowienie.
  final bp = await vm.addBreakpointWithScriptUri(id, cel.uri.toString(), 7);
  print('breakpoint #${bp.breakpointNumber}, rozwiązany: ${bp.resolved}');
  await vm.resume(id);

  // 5. Obsługa pauz: „warunkowy breakpoint” zrealizowany po stronie klienta.
  var trafienia = 0;
  while (await pauzy.moveNext()) {
    final e = pauzy.current;
    if (e.kind == EventKind.kPauseExit) break;
    if (e.kind != EventKind.kPauseBreakpoint) {
      await vm.resume(id);
      continue;
    }
    trafienia++;
    final warunek = await vm.evaluateInFrame(id, 0, 'x < 0') as InstanceRef;
    if (warunek.valueAsString != 'true') {
      await vm.resume(id); // warunek fałszywy — jedziemy dalej
      continue;
    }
    final stos = await vm.getStack(id);
    final ramka = stos.frames!.first;
    print(
      'STOP w ${ramka.function!.name}(), linia ${ramka.location!.line} '
      '(trafienie nr $trafienia)',
    );
    for (final v in ramka.vars!) {
      final wartosc = v.value;
      if (wartosc is! InstanceRef) continue;
      final opis =
          wartosc.valueAsString ??
          '${wartosc.classRef!.name} (length: ${wartosc.length})';
      print('  ${v.name} = $opis');
    }
    final wyr =
        await vm.evaluateInFrame(id, 0, 'pola.join(" | ")') as InstanceRef;
    print('  evaluate pola.join(" | ") => ${wyr.valueAsString}');
    // Kroki „over”, aż wykonanie przejdzie do następnej linii.
    var poKroku = ramka;
    var kroki = 0;
    while (poKroku.location!.line == ramka.location!.line) {
      await vm.resume(id, step: StepOption.kOver);
      await pauzy.moveNext();
      kroki++;
      poKroku = (await vm.getStack(id)).frames!.first;
    }
    print('po $kroki krokach over: linia ${poKroku.location!.line}');
    final minX = await vm.evaluateInFrame(id, 0, 'minX') as InstanceRef;
    print('  minX = ${minX.valueAsString}');
    await vm.removeBreakpoint(id, bp.id!);
    await vm.resume(id);
  }
  print('PauseExit — trafień breakpointu: $trafienia');
  await vm.resume(id);
  await proces.exitCode;
  await vm.dispose();
  print('wyjście celu: ${wyjscieCelu.join()}');
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// isolate „main” zatrzymany: PauseStart
// breakpoint #1, rozwiązany: true
// STOP w main(), linia 7 (trafienie nr 4)
//   linie = _GrowableList (length: 4)
//   minX = 1
//   maxX = 5
//   i = 3
//   pola = _GrowableList (length: 2)
//   x = -2
//   evaluate pola.join(" | ") => -2 | 0
// po 2 krokach over: linia 8
//   minX = -2
// PauseExit — trafień breakpointu: 4
// wyjście celu: cel: minX=-2 maxX=5
```

Co wynika z tego przebiegu:

1. **Kolejność: subskrypcja → akcja.** `streamListen(kDebug)` i `StreamIterator` powstają, zanim wywołamy `resume`. Inaczej pauza mogłaby nastąpić przed subskrypcją i zdarzenie by przepadło (ćwiczenie 2).
2. **Breakpoint jest rozwiązany już na `PauseStart`.** Biblioteka główna jest załadowana, zanim isolate ruszy, więc `resolved: true`. Breakpointy w bibliotekach ładowanych później (`deferred`) VM rozwiązuje, gdy biblioteka się pojawi. Dostajesz wtedy zdarzenie `BreakpointResolved`.
3. **Warunek kosztuje pełny cykl pauza → RPC → wznowienie.** Trzy fałszywe trafienia to trzy takie cykle. Ten sam mechanizm i ten sam koszt mierzyliśmy w [1.1](01-debuger-w-edytorze.md#3-breakpointy-warunkowe-i-logpointy--kto-je-liczy).
4. **Krok to nie linia.** `StepOption.kOver` zatrzymuje się w kolejnym *punkcie przerwania* (*debugger stop point*). W linii `minX = x < minX ? x : minX;` są dwa takie punkty, więc dopiero drugi krok trafił do linii 8.
5. `ramka.vars` to zmienne **widoczne** w tej ramce, łącznie z przechwyconymi przez domknięcia. Zmiennych, które już wyszły z zakresu, nie ma.

> **Pułapka:** po `addBreakpointWithScriptUri` VM może przesunąć breakpoint w obrębie linii. Linii bez kodu (pusta, komentarz) nie przesuwa na następną, tylko zwraca `RPCError 102: Cannot add breakpoint` (ćwiczenie 1). Edytory ukrywają to, bo adapter sam próbuje sąsiednich miejsc.

---

## 3. Zrzut stosów zawieszonego procesu

Backend przestał odpowiadać. Edytor nie był podłączony, ale proces działa z `--enable-vm-service` (np. zawsze w trybie deweloperskim). Poniższe narzędzie działa jak `jstack` z JVM: przerywa po kolei każdy isolate, wypisuje jego stos i go wznawia.

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

// Cel: main czeka na worker, który utknął w pętli (np. zły warunek końca).
const celZrodlo = r'''
import 'dart:isolate';

int znajdzPierwiastek(double cel) {
  var x = 1.0;
  var iteracje = 0;
  while ((x * x - cel).abs() > 0) { // błąd: dokładna równość dla double
    x = (x + cel / x) / 2;
    iteracje++;
  }
  return iteracje;
}

Future<void> main() async {
  print('start');
  print(await Isolate.run(() => znajdzPierwiastek(2), debugName: 'solver'));
}
''';

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('zrzut');
  final cel = File('${katalog.path}/cel.dart')..writeAsStringSync(celZrodlo);
  final info = File('${katalog.path}/vm.json');
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0',
    '--write-service-info=${info.uri}',
    cel.path,
  ]);
  proces.stdout.drain<void>();
  proces.stderr.drain<void>();
  while (!info.existsSync() || info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  await Future<void>.delayed(const Duration(seconds: 1)); // niech „utknie”
  final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );
  await vm.streamListen(EventStreams.kDebug);

  // Zrzut stosów wszystkich isolate'ów — jak jstack w świecie JVM.
  final isolaty = (await vm.getVM()).isolates!
    ..sort((a, b) => a.name!.compareTo(b.name!));
  for (final iso in isolaty) {
    final pauza = vm.onDebugEvent.firstWhere(
      (e) => e.isolate!.id == iso.id && e.kind == EventKind.kPauseInterrupted,
    );
    await vm.pause(iso.id!); // przerwij w najbliższym bezpiecznym punkcie
    await pauza;
    final stos = await vm.getStack(iso.id!, limit: 4);
    print('isolate „${iso.name}”:');
    for (final r in stos.frames!) {
      print(
        '  ${r.kind?.padRight(17)} ${r.function?.name ?? '-'}'
        '${r.location?.line != null ? ' (linia ${r.location!.line})' : ''}',
      );
    }
    if (stos.frames!.isEmpty)
      print('  (brak ramek: isolate czeka w pętli zdarzeń)');
    await vm.resume(iso.id!);
  }
  // Ponowna pauza solvera i odczyt zmiennej lokalnej.
  final solver = isolaty.firstWhere((i) => i.name == 'solver').id!;
  final pauza = vm.onDebugEvent.firstWhere(
    (e) => e.kind == EventKind.kPauseInterrupted,
  );
  await vm.pause(solver);
  await pauza;
  final x = await vm.evaluateInFrame(solver, 0, 'iteracje') as InstanceRef;
  print(
    'solver: iteracje = ${int.parse(x.valueAsString!) > 1000 ? '> 1000' : x.valueAsString}',
  );
  proces.kill();
  await vm.dispose();
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// isolate „main”:
//   (brak ramek: isolate czeka w pętli zdarzeń)
// isolate „solver”:
//   Regular           znajdzPierwiastek (linia 6)
//   Regular           <anonymous closure> (linia 15)
//   Regular           _run (linia 1116)
//   Regular           _remoteExecute (linia 1110)
// solver: iteracje = > 1000
```

Diagnoza z wyniku: `main` nic nie robi, bo czeka na `Future` z `Isolate.run`. Problem siedzi w isolate'cie `solver`, w pętli w linii 6: warunek `> 0` dla `double` nigdy nie bywa fałszywy, bo iteracja Newtona utyka na wartości, dla której `x * x - 2` nie jest dokładnie zerem. Poprawny warunek to tolerancja, np. `> 1e-12`.

- `vm.pause(id)` wysyła żądanie przerwania. VM zatrzymuje isolate w najbliższym **bezpiecznym punkcie**: sprawdzenie przepełnienia stosu na początku funkcji lub w nagłówku pętli. Potwierdzeniem jest zdarzenie `PauseInterrupted`.
- Isolate bezczynny (czekający w pętli zdarzeń) też przyjmie pauzę, ale jego stos jest pusty. Z pustego stosu wynika, że isolate na coś czeka, a nie liczy.
- Ostatnie dwie ramki (`_run`, `_remoteExecute`) to kod SDK z `dart:isolate`. Numery ich linii zależą od wersji SDK.

W 3.14.2 `getStack` i `evaluateInFrame` działają także na isolate'cie, który **nie** jest zatrzymany. Dla działającego isolate'u z nieskończoną pętlą (`pauseEvent: Resume`) zwróciły stos `[main:3, <anonymous closure>:313, _handleMessage:192]` i wartość zmiennej. VM obsługuje takie żądanie w bezpiecznym punkcie i od razu wznawia isolate. To migawka: zanim ją przeczytasz, stan może się zmienić. Do spójnej analizy kilku wartości zatrzymaj isolate (`pause`), jak w programie powyżej.

> **W aplikacji graficznej:** jeśli aplikacja zawsze uruchamia backend w trybie deweloperskim z `--enable-vm-service=0 --write-service-info=...`, to po zgłoszeniu „zawiesiło się” możesz zrobić zrzut stosów bez restartu i bez odtwarzania błędu. Stan, który do niego doprowadził, nadal jest w pamięci.

---

## 4. Pozostałe przydatne wywołania

Mini-debuger i zrzut stosów korzystają z niewielkiej części protokołu. Tabela zbiera metody, po które sięga się przy kolejnych narzędziach, żeby było wiadomo, czego szukać w dokumentacji pakietu.

| Metoda | Do czego |
|--------|----------|
| `getIsolate(id).pauseEvent` | bieżący stan: `PauseStart`, `PauseBreakpoint`, `PauseException`, `PauseExit`, `PauseInterrupted`, `Resume` |
| `setIsolatePauseMode(id, exceptionPauseMode: ExceptionPauseMode.kUnhandled / kAll / kNone)` | to samo co przełączniki wyjątków w edytorze |
| `evaluate(id, targetId, wyrażenie)` | ewaluacja w zakresie biblioteki (`targetId = rootLib.id`) lub obiektu, np. odczyt zmiennej globalnej |
| `invoke(id, targetId, 'metoda', [argIds])` | wywołanie metody na obiekcie, np. `toString` na wyjątku |
| `getObject(id, objectId)` | pełny obiekt: pola instancji, elementy listy (`offset`/`count`), źródło skryptu |
| `addBreakpointAtEntry(id, functionId)` | breakpoint na wejściu do funkcji |
| `removeBreakpoint(id, breakpointId)` | usunięcie |
| `getSourceReport(id, [SourceReportKind.kCoverage])` | które linie się wykonały, czyli pokrycie bez instrumentacji |
| `callServiceExtension('ext....', isolateId:, args:)` | twoje rozszerzenia z [1.2](02-debugowanie-z-kodu-i-cli.md#3-rozszerzenia-serwisu--zdalne-api-do-stanu-backendu) |

Metody profilujące (`getCpuSamples`, `getAllocationProfile`, `getRetainingPath`, `requestHeapSnapshot`, `getVMTimeline`) omawiają moduły [2.2](../02-profilowanie/02-profiler-cpu.md), [2.3](../02-profilowanie/03-timeline.md) i [2.4](../02-profilowanie/04-pamiec-i-gc.md).

## Ściągawka

| Konstrukcja | W `package:vm_service` | Na co uważać |
|-------------|------------------------|--------------|
| połączenie | `vmServiceConnectUri('ws://.../TOKEN=/ws')` | z adresu `http://.../TOKEN=/` zrób `ws://.../TOKEN=/ws` |
| identyfikatory | `isolateId` (`isolates/123...`), `objectId` | id obiektów są tymczasowe (strefy id, *id zones*) |
| zdarzenia | `streamListen('Debug')` + `onDebugEvent` | **najpierw** subskrypcja, potem `resume`, inaczej zgubisz pauzę |
| breakpoint | `addBreakpointWithScriptUri(id, uri, linia)` | brak warunków; pusta linia lub komentarz → `RPCError 102` |
| stos | `getStack(id)` → `frames`, `vars` | działa też na **działającym** isolate'cie (migawka z bezpiecznego punktu) |
| ewaluacja | `evaluateInFrame(id, nrRamki, 'wyrażenie')`, `evaluate(id, targetId, ...)` | wynik to `InstanceRef` lub `ErrorRef` |
| sterowanie | `pause`, `resume(step: StepOption.kOver/kInto/kOut)` | jeden „krok” nie musi oznaczać następnej linii |
| wyjątki | `setIsolatePauseMode(id, exceptionPauseMode: ...)` lub flaga | `PauseException` + `event.exception` |
| martwy isolate | `SentinelException` (`Collected`) | isolate mógł się już zakończyć |

---

## Podsumowanie

1. `vmServiceConnectUri` łączy się z adresem `ws://.../TOKEN=/ws`. Adres najpewniej zdobyć z `--write-service-info`.
2. API zwraca referencje (`IsolateRef`, `InstanceRef`, ...). `valueAsString` mają tylko typy proste, a wynik ewaluacji może być `ErrorRef`.
3. Debuger to pętla: subskrypcja `Debug` → `resume` → zdarzenie `Pause*` → `getStack`/`evaluateInFrame` → `resume(step: ...)`.
4. Warunki breakpointów realizuje klient. Każde trafienie to pełny cykl pauzy.
5. `pause` + `getStack` dla każdego isolate'u daje zrzut stosów zawieszonego procesu. Pusty stos oznacza isolate czekający w pętli zdarzeń.
6. Najpierw subskrybuj, potem wywołuj akcję, a przy czekaniu na stan sprawdź też stan bieżący.

---

## Ćwiczenia

### Ćwiczenie 1: Które breakpointy się ustawią? (Przewidź wynik)

Cel ma takie źródło (numery linii po lewej):

```text
1  void main() {
2    var suma = 0;
3
4    // komentarz
5    for (var i = 0; i < 3; i++) {
6      suma += i;
7    }
8    print(suma);
9  }
```

Klient na `PauseStart` wywołuje `addBreakpointWithScriptUri` dla linii 3, 4, 5, 9 i 20. Co dostanie?

<details><summary>Odpowiedź</summary>

Wynik uruchomienia (`bin/t4.dart`, wersja 15.4.0 pakietu):

```text
linia 3 -> RPCError 102: Cannot add breakpoint
linia 4 -> RPCError 102: Cannot add breakpoint
linia 5 -> SourceLocation resolved=true line=5
linia 9 -> SourceLocation resolved=true line=9
linia 20 -> RPCError 102: Cannot add breakpoint
```

VM **nie przesuwa** breakpointu z linii pustej lub z komentarzem na następną linię z kodem. Klamra zamykająca `main` (linia 9) ma punkt przerwania, bo to miejsce powrotu z funkcji. Jeśli twoje narzędzie przyjmuje numery linii od użytkownika, przy błędzie 102 spróbuj kolejnych linii, tak jak robią to edytory.

</details>

### Ćwiczenie 2: Debuger, który czasem nie widzi breakpointu (Znajdź błąd)

Klient ustawia breakpoint w linii 3 celu `void main() { final wynik = 6 * 7; print(wynik); }` (rozpisanego na linie) i czeka na pauzę. Program wypisuje „nie doczekano się zdarzenia”, choć isolate **stoi** na breakpoincie. Dlaczego?

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

const celZrodlo = r'''
void main() {
  final wynik = 6 * 7;
  print(wynik);
}
''';

Future<void> main(List<String> args) async {
  final poprawnie = args.contains('--poprawnie');
  final katalog = await Directory.systemTemp.createTemp('t6');
  final cel = File('${katalog.path}/cel.dart')..writeAsStringSync(celZrodlo);
  final info = File('${katalog.path}/vm.json');
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0',
    '--pause-isolates-on-start',
    '--write-service-info=${info.uri}',
    cel.path,
  ]);
  proces.stdout.drain<void>();
  proces.stderr.drain<void>();
  while (!info.existsSync() || info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );
  IsolateRef? main;
  while (main == null) {
    main = (await vm.getVM()).isolates!.firstOrNull;
  }
  final id = main.id!;
  while ((await vm.getIsolate(id)).pauseEvent?.kind != EventKind.kPauseStart) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  await vm.addBreakpointWithScriptUri(id, cel.uri.toString(), 3);
  if (poprawnie) await vm.streamListen(EventStreams.kDebug);
  await vm.resume(id);
  if (!poprawnie) await vm.streamListen(EventStreams.kDebug); // ❌ za późno
  try {
    final e = await vm.onDebugEvent
        .firstWhere((e) => e.kind == EventKind.kPauseBreakpoint)
        .timeout(const Duration(seconds: 3));
    print('zatrzymano w linii ${e.topFrame!.location!.line}');
  } on TimeoutException {
    final stan = (await vm.getIsolate(id)).pauseEvent!.kind;
    print('nie doczekano się zdarzenia; stan isolate\'u: $stan');
  }
  proces.kill();
  await vm.dispose();
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// nie doczekano się zdarzenia; stan isolate'u: PauseBreakpoint
```

<details><summary>Odpowiedź</summary>

`streamListen(EventStreams.kDebug)` jest wywoływane **po** `resume`. Breakpoint w linii 3 trafia się w ciągu mikrosekund od wznowienia, czyli zanim usługa zarejestruje subskrypcję. Zdarzenie `PauseBreakpoint` zostaje wysłane do nikogo, a VM go nie powtarza. Isolate stoi na breakpoincie (`getIsolate` to potwierdza), ale klient czeka na zdarzenie, które już było.

Poprawka: subskrybuj strumień przed jakąkolwiek akcją, która może wywołać zdarzenie. Ten sam program z argumentem `--poprawnie` (subskrypcja przed `resume`) wypisuje:

```text
zatrzymano w linii 3
```

Dodatkowe zabezpieczenie: przy czekaniu na stan najpierw sprawdź `getIsolate(id).pauseEvent`, a dopiero potem czekaj na zdarzenie (ćwiczenie 3).

</details>

### Ćwiczenie 3: Pomocnicy zamiast pętli odpytujących (Przepisz idiomatycznie)

W programach z sekcji 2 i 3 powtarzają się trzy kawałki: odpytywanie pliku z adresem co 20 ms, odpytywanie listy isolate'ów aż pojawi się `main` i odpytywanie `pauseEvent` aż będzie `PauseStart`. Wydziel je do funkcji pomocniczych, które opierają się na zdarzeniach (`Isolate`, `Debug`), są odporne na wyścig z ćwiczenia 2 i nadają się do ponownego użycia.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

/// Uruchamia [plik] z VM Service i zwraca połączenie oraz proces.
/// Strumień Debug jest subskrybowany, ZANIM cokolwiek zostanie wznowione.
Future<(VmService, Process)> uruchomPodDebugerem(
  String plik,
  Directory tmp,
) async {
  final info = File('${tmp.path}/vm.json');
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0',
    '--pause-isolates-on-start',
    '--write-service-info=${info.uri}',
    plik,
  ]);
  // Zamiast odpytywać plik: poczekaj na sygnał z systemu plików.
  final zapisano = tmp.watch().firstWhere((e) => e.path == info.path);
  if (!info.existsSync() || info.lengthSync() == 0) await zapisano;
  while (info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 5));
  }
  final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );
  await vm.streamListen(EventStreams.kDebug);
  await vm.streamListen(EventStreams.kIsolate);
  return (vm, proces);
}

/// Czeka, aż isolate [id] znajdzie się w pauzie [rodzaj]. Najpierw sprawdza
/// stan bieżący (pauza mogła nastąpić wcześniej), potem czeka na zdarzenie.
Future<Event> czekajNaPauze(VmService vm, String id, String rodzaj) async {
  final zdarzenie = vm.onDebugEvent.firstWhere(
    (e) => e.isolate?.id == id && e.kind == rodzaj,
  );
  final teraz = (await vm.getIsolate(id)).pauseEvent!;
  if (teraz.kind == rodzaj) return teraz;
  return zdarzenie;
}

/// Zwraca isolate `main` — z listy VM albo z pierwszego zdarzenia IsolateRunnable.
Future<IsolateRef> isolateMain(VmService vm) async {
  final zdarzenie = vm.onIsolateEvent.firstWhere(
    (e) => e.kind == EventKind.kIsolateRunnable,
  );
  final lista = (await vm.getVM()).isolates!;
  return lista.isNotEmpty ? lista.first : (await zdarzenie).isolate!;
}

const celZrodlo = r'''
void main() {
  final wynik = 6 * 7;
  print(wynik);
}
''';

Future<void> main() async {
  final tmp = await Directory.systemTemp.createTemp('ex3');
  final cel = File('${tmp.path}/cel.dart')..writeAsStringSync(celZrodlo);
  final (vm, proces) = await uruchomPodDebugerem(cel.path, tmp);
  final id = (await isolateMain(vm)).id!;
  await czekajNaPauze(vm, id, EventKind.kPauseStart);
  await vm.addBreakpointWithScriptUri(id, cel.uri.toString(), 3);
  await vm.resume(id);
  final e = await czekajNaPauze(vm, id, EventKind.kPauseBreakpoint);
  final wynik = await vm.evaluateInFrame(id, 0, 'wynik') as InstanceRef;
  print('linia ${e.topFrame!.location!.line}: wynik = ${wynik.valueAsString}');
  await vm.resume(id);
  print('kod wyjścia celu: ${await proces.exitCode}');
  await vm.dispose();
  await tmp.delete(recursive: true);
}
// Oczekiwane wyjście:
// linia 3: wynik = 42
// kod wyjścia celu: 0
```

- `czekajNaPauze` najpierw tworzy `Future` ze zdarzenia (subskrypcja), **potem** sprawdza stan bieżący i zwraca go, jeśli pauza już nastąpiła. To zamyka okno wyścigu z obu stron.
- `isolateMain` łączy listę z `getVM` ze zdarzeniem `IsolateRunnable` z tych samych powodów.
- Na plik z adresem trzeba poczekać aż do zakończenia zapisu (`lengthSync() > 0`). Sam fakt, że plik istnieje, nie oznacza jeszcze, że jest kompletny.

</details>

### Ćwiczenie 4: Strażnik wyjątków (Zadanie)

Napisz narzędzie, które uruchamia cel z `--pause-isolates-on-unhandled-exceptions`, a gdy cel padnie, wypisuje:

1. treść wyjątku (przez `invoke(..., 'toString', [])`),
2. trzy górne ramki stosu,
3. zmienne ramki funkcji użytkownika, w której nastąpił błąd,
4. wartości dwóch wyrażeń ewaluowanych w tej ramce, pomocnych w diagnozie.

Cel: funkcja liczy pole trójkąta z listy współrzędnych `xy`, a jeden trójkąt ma indeks wierzchołka spoza zakresu.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

// Cel: backend, który pada na uszkodzonej siatce.
const celZrodlo = r'''
class Trojkat {
  final int a, b, c;
  Trojkat(this.a, this.b, this.c);
}

double polePowierzchni(List<double> xy, Trojkat t) {
  final ax = xy[2 * t.a], ay = xy[2 * t.a + 1];
  final bx = xy[2 * t.b], by = xy[2 * t.b + 1];
  final cx = xy[2 * t.c], cy = xy[2 * t.c + 1];
  return ((bx - ax) * (cy - ay) - (cx - ax) * (by - ay)).abs() / 2;
}

void main() {
  final xy = [0.0, 0.0, 4.0, 0.0, 0.0, 3.0];
  final trojkaty = [Trojkat(0, 1, 2), Trojkat(0, 2, 3)]; // indeks 3 nie istnieje
  var suma = 0.0;
  for (final t in trojkaty) {
    suma += polePowierzchni(xy, t);
  }
  print('pole: $suma');
}
''';

Future<void> main() async {
  final katalog = await Directory.systemTemp.createTemp('straznik');
  final cel = File('${katalog.path}/cel.dart')..writeAsStringSync(celZrodlo);
  final info = File('${katalog.path}/vm.json');
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0',
    '--pause-isolates-on-start',
    '--pause-isolates-on-unhandled-exceptions',
    '--write-service-info=${info.uri}',
    cel.path,
  ]);
  proces.stdout.drain<void>();
  proces.stderr.drain<void>();
  while (!info.existsSync() || info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  final http = Uri.parse(jsonDecode(info.readAsStringSync())['uri'] as String);
  final vm = await vmServiceConnectUri(
    http.replace(scheme: 'ws', path: '${http.path}ws').toString(),
  );
  await vm.streamListen(EventStreams.kDebug); // najpierw subskrypcja!
  final wyjatek = vm.onDebugEvent.firstWhere(
    (e) => e.kind == EventKind.kPauseException,
  );

  IsolateRef? main;
  while (main == null) {
    main = (await vm.getVM()).isolates!.firstOrNull;
  }
  final id = main.id!;
  while ((await vm.getIsolate(id)).pauseEvent?.kind != EventKind.kPauseStart) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  await vm.resume(id);

  final e = await wyjatek.timeout(const Duration(seconds: 10));
  final opis =
      await vm.invoke(id, e.exception!.id!, 'toString', []) as InstanceRef;
  print('WYJĄTEK: ${opis.valueAsString}');
  final stos = await vm.getStack(id);
  for (final (i, r) in stos.frames!.take(3).indexed) {
    print('#$i ${r.function?.name} (linia ${r.location?.line})');
  }
  // Zmienne ramki, w której naprawdę jest błąd (pomijamy ramki SDK).
  final nr = stos.frames!.indexWhere(
    (r) => r.function?.name == 'polePowierzchni',
  );
  for (final v in stos.frames![nr].vars!) {
    final w = v.value;
    if (w is InstanceRef) {
      final opis =
          w.valueAsString ??
          (w.kind == InstanceKind.kList
              ? 'lista(${w.length})'
              : w.classRef!.name);
      print('  ${v.name} = $opis');
    }
  }
  for (final wyr in ['[t.a, t.b, t.c]', 'xy.length ~/ 2']) {
    final r =
        await vm.evaluateInFrame(id, nr, '($wyr).toString()') as InstanceRef;
    print('  $wyr => ${r.valueAsString}');
  }
  proces.kill();
  await vm.dispose();
  await katalog.delete(recursive: true);
}
// Oczekiwane wyjście:
// WYJĄTEK: RangeError (length): Invalid value: Not in inclusive range 0..5: 6
// #0 polePowierzchni (linia 9)
// #1 main (linia 18)
// #2 <anonymous closure> (linia 313)
//   xy = lista(6)
//   t = Trojkat
//   ax = 0.0
//   ay = 0.0
//   bx = 0.0
//   by = 3.0
//   [t.a, t.b, t.c] => [0, 2, 3]
//   xy.length ~/ 2 => 3
```

Wynik od razu pokazuje przyczynę: trójkąt odwołuje się do wierzchołka nr 3, a siatka ma tylko 3 wierzchołki (0–2). Zmiennych `cx`, `cy` nie ma na liście, bo linia 9 nie zdążyła ich przypisać. W prawdziwym narzędziu zamiast `proces.kill()` możesz zapisać ten raport do pliku i dopiero wtedy zakończyć proces. Isolate czeka na pauzie z kompletnym stanem tak długo, jak potrzebujesz.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Debugowanie z kodu i z wiersza poleceń](02-debugowanie-z-kodu-i-cli.md) · **Następny moduł:** [Debugowanie programów AOT](04-debugowanie-aot.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
