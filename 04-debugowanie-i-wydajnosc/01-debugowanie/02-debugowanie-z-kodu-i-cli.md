---
id: "1.2"
title: "Debugowanie z kodu i z wiersza poleceń"
difficulty: "advanced"
section: "01-debugowanie"
prerequisites:
  - "Debuger w edytorze (Antigravity / VS Code)"
  - "Błędy w kodzie asynchronicznym"
---

# 1.2 Debugowanie z kodu i z wiersza poleceń

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Debuger w edytorze](01-debuger-w-edytorze.md), [Błędy w kodzie asynchronicznym](../../01-jezyk/08-async/03-async-errors.md)
- **Cele nauki:**
  1. Używać `dart:developer` (`debugger`, `log`, `inspect`, `postEvent`, `registerExtension`) i wiedzieć, jak każde z tych wywołań zachowuje się bez debugera, w JIT i w AOT.
  2. Budować **rozszerzenia serwisu** (*service extensions*), czyli zdalny podgląd i sterowanie stanem backendu obliczeniowego.
  3. Dobierać flagi VM do debugowania i wiedzieć, gdzie je umieścić w wierszu poleceń.
  4. Czytać stosy asynchroniczne (`<asynchronous suspension>`) i uzupełniać je przez `package:stack_trace`, gdy VM ich nie odtwarza.

---

Breakpoint klikany w edytorze zakłada, że to ty uruchamiasz program i siedzisz przy nim, gdy błąd się pojawia. Backend uruchamiany przez aplikację graficzną, skrypt w CI albo proces, który psuje się po godzinie, tego warunku nie spełniają. Potrzebne są wtedy rzeczy przygotowane wcześniej: miejsca w kodzie, które same zatrzymają program, komunikaty, które nie psują standardowego wyjścia, i sposób na zapytanie działającego procesu o jego stan.

Łatwo przy tym zrobić sobie krzywdę. Zapomniane wywołanie zatrzymujące potrafi zawiesić program bez żadnego komunikatu, a flaga wpisana w niewłaściwym miejscu polecenia zostaje odrzucona albo nie działa. Dlatego przy każdym mechanizmie ważne jest to, jak zachowuje się bez podłączonego debugera. Moduł omawia kolejno zatrzymanie z kodu, kanały diagnostyczne, własne metody dodawane do VM Service, flagi wiersza poleceń i stosy asynchroniczne.

Edytor nie jest jedynym klientem VM Service. Program może sam zostawiać ślady dla debugera, a z wiersza poleceń sterujesz pauzami i dostępem do usługi.

---

## 1. `debugger()` — breakpoint zapisany w kodzie

Breakpoint ustawiony w edytorze żyje tylko w tym edytorze i przesuwa się razem z linią, do której go przypięto. Gdy miejsce zatrzymania zależy od złożonego warunku albo ma działać także przy `attach` do cudzego procesu, można je zapisać w samym programie.

```text
external bool debugger({bool when = true, String? message});   // sygnatura z dart:developer
```

Gdy `when == true` i do isolate'u jest podłączony debuger, wykonanie zatrzymuje się w miejscu wywołania. Działanie pod edytorem pokazuje [1.1](01-debuger-w-edytorze.md#4-warunek-w-kodzie-debuggerwhen-). Tu sprawdzimy, co dzieje się **bez** debugera:

<!-- pomin -->
```dart
import 'dart:developer';

void main() {
  for (var i = 0; i < 3; i++) {
    final wynik = debugger(when: i == 1, message: 'i == 1');
    print('i=$i debugger() zwrócił $wynik');
  }
}
```

```console
$ timeout 5 dart run bin/dbgr.dart; echo "exit=$?"
i=0 debugger() zwrócił false
exit=124
$ dart compile exe bin/dbgr.dart -o dbgr_exe && ./dbgr_exe
Generated: /sciezka/dbgr_exe
i=0 debugger() zwrócił false
i=1 debugger() zwrócił true
i=2 debugger() zwrócił false
$ timeout 5 dart run --observe=0 bin/dbgr.dart
i=0 debugger() zwrócił false
vm-service: isolate (8634116591593723) 'main' has no debugger attached and is paused.  Connect to the Dart VM service to debug.
The Dart VM service is listening on http://127.0.0.1:<PORT>/<TOKEN>=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:<PORT>/<TOKEN>=/devtools/?uri=ws://...
```

Trzy różne zachowania tej samej linii:

| Tryb | Co się dzieje przy `when == true` |
|------|-----------------------------------|
| `dart run` (JIT, bez VM Service) | isolate **pauzuje na zawsze**, bez żadnego komunikatu (`exit=124` to `timeout`) |
| `dart run --observe` | isolate pauzuje i wypisuje ostrzeżenie (to `--warn-on-pause-with-no-debugger`, które włącza `--observe`) |
| plik wykonywalny AOT | no-op: wywołanie zwraca wartość `when` i program działa dalej |

> **Pułapka:** `debugger()` zapomniane w kodzie zawiesza program uruchomiony zwykłym `dart run`, a w AOT nic nie robi. W obu przypadkach nie dostajesz żadnego sygnału. Owiń wywołanie stałą kompilacji (`const bool.fromEnvironment('DEBUG_X')`, jak w ćwiczeniu 3 modułu 1.1). Możesz też dodać lint w CI, który szuka `debugger(`.

---

## 2. Kanały diagnostyczne: `log`, `postEvent`, `inspect`

Te trzy funkcje nie piszą nic na standardowe wyjście. Wysyłają zdarzenia do strumieni VM Service, które czytają IDE (Debug Console), DevTools (zakładka Logging) albo twój własny klient. Poniższy program jest jednocześnie nadawcą i odbiorcą: włącza VM Service z kodu (`Service.controlWebServer`, działa tylko w JIT) i subskrybuje strumienie przez `package:vm_service` (`vm_service: ^15.4.0` w `pubspec.yaml`).

```dart
import 'dart:async';
import 'dart:developer' as dev;

import 'package:vm_service/vm_service.dart' show EventStreams, VmService;
import 'package:vm_service/vm_service_io.dart';

Future<void> main() async {
  final info = await dev.Service.controlWebServer(enable: true, silenceOutput: true);
  final VmService vm = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  for (final s in [EventStreams.kLogging, EventStreams.kExtension, EventStreams.kDebug]) {
    await vm.streamListen(s);
  }
  vm.onLoggingEvent.listen((e) {
    final r = e.logRecord!;
    print('[Logging] ${r.loggerName!.valueAsString} poziom=${r.level} '
        '${r.message!.valueAsString}');
  });
  vm.onExtensionEvent.listen((e) {
    print('[Extension] ${e.extensionKind} ${e.extensionData!.data}');
  });
  vm.onDebugEvent.where((e) => e.kind == 'Inspect').listen((e) {
    print('[Debug/Inspect] ${e.inspectee!.classRef!.name}, długość ${e.inspectee!.length}');
  });

  // To NIE trafia na stdout — tylko do klientów VM Service (IDE, DevTools).
  dev.log('wczytano 128 tekstur', name: 'raster.zasoby', level: 800);
  dev.postEvent('raster.klatka', {'nr': 17, 'ms': 4.2});
  dev.inspect([1, 2, 3]);
  print('extensionStreamHasListener: ${dev.extensionStreamHasListener}');

  await Future<void>.delayed(const Duration(milliseconds: 300));
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// extensionStreamHasListener: true
// [Logging] raster.zasoby poziom=800 wczytano 128 tekstur
// [Extension] raster.klatka {nr: 17, ms: 4.2}
// [Debug/Inspect] _GrowableList, długość 3
```

- `log` ma pola `name` (nazwa loggera, po której filtrujesz w DevTools), `level` (liczba: konwencja z `package:logging`, 800 = INFO, 900 = WARNING, 1000 = SEVERE), `error`, `stackTrace`, `sequenceNumber`, `time` i `zone`.
- `postEvent(rodzaj, mapa)` wysyła zdarzenie na strumień `Extension`. Tak backend może powiadamiać własne narzędzie (np. panel DevTools albo skrypt) o skończonej klatce. Gdy nikt nie słucha, `extensionStreamHasListener` ma wartość `false`, a wywołanie jest pustą operacją, więc możesz sprawdzić tę flagę, zanim zbudujesz kosztowną mapę.
- `inspect(obiekt)` każe DevTools pokazać obiekt w inspektorze. Zwraca swój argument, więc możesz go wstawić w środek wyrażenia.

> **W aplikacji graficznej:** `print` z backendu miesza się ze stdout, który aplikacja graficzna często używa jako kanału danych (np. JSON linia po linii). `log` z `dart:developer` nie dotyka stdout, więc protokół nie psuje się od komunikatów diagnostycznych. Działa to jednak tylko pod VM Service (JIT). W AOT potrzebujesz zwykłego logowania do pliku lub stderr.

---

## 3. Rozszerzenia serwisu — zdalne API do stanu backendu

`registerExtension(metoda, handler)` dodaje do VM Service **twoją własną metodę RPC**. Każdy klient może ją wywołać: IDE, DevTools, skrypt na `vm_service`, a nawet `curl`. Dzięki temu backend obliczeniowy może pokazać swój stan (kolejki zadań, liczniki, cache) bez zatrzymywania programu i bez dopisywania mu protokołu.

```dart
import 'dart:convert';
import 'dart:developer' as dev;
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' show RPCError;
import 'package:vm_service/vm_service_io.dart';

// Stan „backendu obliczeniowego”, który chcemy podglądać z zewnątrz.
var wyrenderowaneKlatki = 0;
final kolejka = <String>['kafel 0', 'kafel 1', 'kafel 2'];

Future<void> main() async {
  dev.registerExtension('ext.raster.stan', (method, params) async {
    final szczegoly = params['szczegoly'] == 'true';
    return dev.ServiceExtensionResponse.result(jsonEncode({
      'klatki': wyrenderowaneKlatki,
      'wKolejce': kolejka.length,
      if (szczegoly) 'kolejka': kolejka,
    }));
  });
  dev.registerExtension('ext.raster.blad', (method, params) async {
    return dev.ServiceExtensionResponse.error(
        dev.ServiceExtensionResponse.extensionError, 'brak GPU');
  });

  // Włączamy VM Service z poziomu kodu (tylko JIT) i łączymy się z nim.
  final info = await dev.Service.controlWebServer(enable: true, silenceOutput: true);
  final ws = info.serverWebSocketUri!;
  final vm = await vmServiceConnectUri(ws.toString());
  final isolateId = dev.Service.getIsolateId(Isolate.current)!;
  wyrenderowaneKlatki = 42;

  final r = await vm.callServiceExtension('ext.raster.stan',
      isolateId: isolateId, args: {'szczegoly': 'true'});
  print('odpowiedź: ${r.json}');
  try {
    await vm.callServiceExtension('ext.raster.blad', isolateId: isolateId);
  } on RPCError catch (e) {
    print('RPCError ${e.code}: ${e.details}');
  }
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// odpowiedź: {klatki: 42, wKolejce: 3, kolejka: [kafel 0, kafel 1, kafel 2]}
// RPCError -32000: brak GPU
```

Zasady (stan dla SDK 3.14.2):

- Nazwa musi zaczynać się od `ext.`. Inaczej dostaniesz `Invalid argument (method): Must begin with ext.: "raster.stan"`. Konwencja to `ext.<pakiet>.<komenda>`.
- Drugie zarejestrowanie tej samej nazwy rzuca `Invalid argument(s): Extension already registered: ext.a`.
- Parametry przychodzą jako `Map<String, String>`. Liczby i wartości logiczne parsujesz sam.
- Rozszerzenie należy do **konkretnego isolate'u**: klient podaje `isolateId`, a handler wykonuje się w pętli zdarzeń tego isolate'u, między innymi zadaniami. Długa synchroniczna pętla obliczeń opóźni odpowiedź do swojego końca.
- Wyjątek rzucony w handlerze klient dostaje jako `RPCError -32000` z treścią i stosem. Lepiej zwracać `ServiceExtensionResponse.error(kod, opis)` z kodem `invalidParams` (-32602) lub `extensionError` (-32000).

### Wywołanie z zewnątrz, nawet `curl`em

VM Service przyjmuje także zwykłe żądania HTTP GET: `/<metoda>?parametry`. Program `tmp/serwer.dart` rejestruje `ext.raster.stan` i co 100 ms zwiększa licznik klatek:

<!-- pomin -->
```dart
import 'dart:convert';
import 'dart:developer' as dev;

var klatki = 0;

Future<void> main() async {
  dev.registerExtension('ext.raster.stan', (method, params) async =>
      dev.ServiceExtensionResponse.result(jsonEncode({'klatki': klatki})));
  // Symulacja pętli renderującej, która działa długo.
  for (var i = 0; i < 100; i++) {
    klatki++;
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
}
```

```console
$ dart run --enable-vm-service=0 --write-service-info=tmp/vm.json tmp/serwer.dart &
$ cat tmp/vm.json
{"uri":"http://127.0.0.1:57299/HcJCXBH35dQ=/"}
$ curl -s 'http://127.0.0.1:57299/HcJCXBH35dQ=/getVM'      # (wynik skrócony)
{"result":{"type":"VM", ... "isolates":[{"type":"@Isolate","id":"isolates/1180075768372731","name":"main", ...}] ...}}
$ curl -s 'http://127.0.0.1:57299/HcJCXBH35dQ=/ext.raster.stan?isolateId=isolates/1180075768372731'
{"result":{"klatki":27}}
$ curl -s 'http://127.0.0.1:57299/HcJCXBH35dQ=/ext.raster.stan?isolateId=isolates/1180075768372731'
{"result":{"klatki":37}}
```

Token w adresie (`HcJCXBH35dQ=`) to kod uwierzytelniający. Bez niego serwer nie odpowie. W sekcji 4 zobaczysz, jak go wyłączyć i dlaczego zwykle nie należy tego robić.

> **W aplikacji graficznej:** rozszerzenia serwisu dają ci „panel deweloperski” backendu bez pisania własnego protokołu. Przykładowe komendy to `ext.raster.stan` (liczniki, rozmiar cache), `ext.raster.ustawJakosc` (zmiana parametru bez restartu) czy `ext.raster.zrzucBufor` (zapis bufora do pliku PNG). Wywołasz je z DevTools, ze skryptu w CI albo z aplikacji graficznej w trybie debug.

---

## 4. Flagi debugowania w wierszu poleceń

Flagi decydują o dwóch rzeczach: czy do procesu w ogóle da się podłączyć i kiedy sam się zatrzyma, żeby na to poczekać. Zły dobór daje jeden z dwóch objawów, które trudno odróżnić od błędu w programie: brak możliwości podłączenia albo ciche zawieszenie.

Wszystkie poniższe flagi wypisuje `dart help -v run`.

| Flaga | Działanie | Uwagi |
|-------|-----------|----------------|
| `--observe[=<port>[/<adres>]]` | skrót: `--enable-vm-service`, `--serve-devtools`, `--pause-isolates-on-exit`, `--pause-isolates-on-unhandled-exceptions`, `--warn-on-pause-with-no-debugger`, `--timeline-streams=Compiler,Dart,GC,Microtask` | `--observe=0` = losowy port |
| `--enable-vm-service[=<port>[/<adres>]]` | sama usługa, bez pauz | domyślnie port 8181, tylko `localhost` |
| `--pause-isolates-on-start` | każdy isolate startuje zatrzymany | bez VM Service program **wisi po cichu** |
| `--pause-isolates-on-exit` | pauza po zakończeniu isolate'u | jak wyżej |
| `--pause-isolates-on-unhandled-exceptions` | pauza w miejscu nieobsłużonego wyjątku, z zachowanym stosem i zmiennymi | pozwala obejrzeć stan programu już po awarii (*post mortem*) |
| `--warn-on-pause-with-no-debugger` | przy pauzie bez klienta wypisuje ostrzeżenie | bez niej pauza jest niewidoczna |
| `--write-service-info=<plik>` | zapisuje `{"uri": ...}` do pliku | do automatyzacji i `attach` |
| `--disable-service-auth-codes` | adres bez tokenu | tylko na zaufanej maszynie: bez tokenu każdy lokalny proces, a także strona otwarta w przeglądarce, może próbować wykonać kod w twoim programie |
| `--enable-service-port-fallback` | gdy port zajęty, użyj losowego bez komunikatu o błędzie | patrz niżej |
| `--[no-]serve-devtools`, `--[no-]dds` | DevTools pod adresem usługi; DDS (pośrednik dla wielu klientów) | wyłączenie DDS psuje część funkcji IDE |
| `--enable-asserts` | włącza `assert` | omówione w [dart run](../../02-cli/03-uruchamianie-kompilacja/01-dart-run.md) |

### Pauza bez usługi = zawieszenie

```console
$ timeout 5 dart run --pause-isolates-on-start bin/prosty.dart; echo "exit=$?"
exit=124
$ timeout 5 dart run --pause-isolates-on-exit bin/prosty.dart; echo "exit=$?"
obliczenia...
exit=124
```

`bin/prosty.dart` wypisuje `obliczenia...` i rzuca `StateError`. W pierwszym przypadku program nie wypisał nawet pierwszej linii. W drugim **nie wypisał wyjątku**, bo zawisł na pauzie przy wyjściu, zanim VM zgłosiła błąd. Dodaj `--enable-vm-service` (i najlepiej `--warn-on-pause-with-no-debugger`), a zobaczysz, co się dzieje:

```console
$ dart run --enable-vm-service=0 --pause-isolates-on-unhandled-exceptions --warn-on-pause-with-no-debugger bin/prosty.dart
obliczenia...
vm-service: isolate (6779453489950051) 'main' has no debugger attached and is paused due to exception.  Connect to the Dart VM service to debug.
The Dart VM service is listening on http://127.0.0.1:51568/ooFOkyctoqE=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:51568/ooFOkyctoqE=/devtools/?uri=ws://127.0.0.1:51568/ooFOkyctoqE=/ws
```

Proces czeka teraz z całym stanem w miejscu wyjątku. Podłączasz edytor (`attach`) albo DevTools i oglądasz zmienne w ramce, która rzuciła wyjątek.

### Token, plik z adresem, zajęty port

```console
$ dart run --observe=8199 --disable-service-auth-codes bin/czekaj.dart
The Dart VM service is listening on http://127.0.0.1:8199/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8199/devtools/?uri=ws://127.0.0.1:8199/ws
gotowe
vm-service: isolate(4685749633002699)  'main' has no debugger attached and is paused at exit.  Connect to the Dart VM service at http://127.0.0.1:8199/ to debug.
$ dart run --enable-vm-service=0 --write-service-info=svc.json bin/czekaj.dart
The Dart VM service is listening on http://127.0.0.1:51643/ILagMY7OYNg=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:51643/ILagMY7OYNg=/devtools/?uri=ws://127.0.0.1:51643/ILagMY7OYNg=/ws
gotowe
$ cat svc.json
{"uri":"http://127.0.0.1:51643/ILagMY7OYNg=/"}
```

Gdy port 8211 był zajęty przez inny proces, wynik w SDK 3.14.2 wyglądał tak:

```console
$ dart run --enable-vm-service=8211 bin/czekaj.dart
Could not start the VM service: Failed to create server socket (Address already in use): 127.0.0.1:8211
The Dart VM service is listening on http://127.0.0.1:51657/a17ycjcwLko=/
gotowe
$ dart run --enable-vm-service=8212 --enable-service-port-fallback bin/czekaj.dart
The Dart VM service is listening on http://127.0.0.1:51676/j_Dd-wTFmk0=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:51676/j_Dd-wTFmk0=/devtools/?uri=ws://127.0.0.1:51676/j_Dd-wTFmk0=/ws
gotowe
```

Bez flagi zapasowej usługa i tak wstała na losowym porcie, ale z komunikatem o błędzie i **bez** DevTools. Z `--enable-service-port-fallback` przełączenie odbyło się bez komunikatu o błędzie. W skryptach nie polegaj na stałym porcie. Używaj `=0` i `--write-service-info`.

### Gdzie wstawić flagę VM

`dart run` przyjmuje tylko opcje z listy `dart help -v run`. Pozostałe flagi VM (z `dart --print-flags plik.dart`) muszą stać **przed** podkomendą `run`, albo uruchamiasz plik bez `run`:

```console
$ dart run --old_gen_heap_size=100 bin/prosty.dart
Could not find an option named "--old_gen_heap_size".
$ dart --old_gen_heap_size=100 run bin/czekaj.dart
gotowe
$ dart --old_gen_heap_size=100 bin/czekaj.dart
gotowe
```

To ta sama reguła co `vmAdditionalArgs` kontra `toolArgs` w `launch.json` ([1.1](01-debuger-w-edytorze.md#2-launchjson--anatomia-konfiguracji)).

---

## 5. Stosy asynchroniczne

W kodzie synchronicznym stos mówi, kto kogo wywołał. Po `await` funkcja jest wznawiana przez pętlę zdarzeń, więc zwykły stos kończyłby się na tym wznowieniu i nie zdradzał, która część programu w ogóle zleciła pracę. Wiedząc, co VM potrafi z tego odtworzyć, a czego nie, nie szukasz w stosie informacji, której tam nie ma.

Od Darta 2.x VM odtwarza **łańcuch oczekujących** (*awaiter chain*): gdy funkcja `async` rzuca wyjątek po `await`, stos pokazuje także funkcje, które na nią czekają. Granice zawieszenia oznacza `<asynchronous suspension>`.

<!-- plik: bin/stos_async.dart -->
```dart
Future<String> wczytajPlik(String nazwa) async {
  await Future<void>.delayed(const Duration(milliseconds: 1));
  return 'v 0 0\nv 1 x\n';
}

Future<List<double>> parsujSiatke(String nazwa) async {
  final tekst = await wczytajPlik(nazwa);
  return [
    for (final linia in tekst.trim().split('\n'))
      for (final pole in linia.split(' ').skip(1)) double.parse(pole),
  ];
}

Future<void> zbudujScene() async {
  final wierzcholki = await parsujSiatke('kubek.obj');
  print(wierzcholki.length);
}

Future<void> main() async {
  try {
    await zbudujScene();
  } catch (e, st) {
    print(e);
    print(st);
  }
}
// Przykładowe wyjście (ścieżki skrócone do /sciezka):
// FormatException: Invalid double
// x
// #0      double.parse (dart:core-patch/double_patch.dart:111:7)
// #1      parsujSiatke (file:///sciezka/bin/stos_async.dart:10:59)
// <asynchronous suspension>
// #2      zbudujScene (file:///sciezka/bin/stos_async.dart:15:23)
// <asynchronous suspension>
// #3      main (file:///sciezka/bin/stos_async.dart:21:5)
// <asynchronous suspension>
```

Jak to czytać:

- `#0`–`#1` to prawdziwy stos synchroniczny w chwili wyjątku. `parsujSiatke` wykonuje się po wznowieniu z `await`.
- `<asynchronous suspension>` oznacza, że `zbudujScene` (`#2`) nie wywołała `parsujSiatke` w tej chwili, tylko **czeka** na jej `Future` w linii 15. VM odtworzyła to z łańcucha oczekujących.
- Ramek `wczytajPlik` nie ma, bo ta funkcja zakończyła się wcześniej z powodzeniem.

VM potrafi iść po powiązanych ze sobą obiektach `Future`, więc przechodzi przez `await`, a w 3.14.2 także przez `Future.then`. Gdy kod przekazuje pracę przez `Timer`, `scheduleMicrotask`, nasłuchiwanie `Stream` czy port, takiego powiązania nie ma i łańcuch się urywa. Dla takich miejsc służy `package:stack_trace` (`stack_trace: ^1.12.2`):

<!-- plik: bin/stos_chain.dart -->
```dart
import 'dart:async';

import 'package:stack_trace/stack_trace.dart';

void zaplanujRender(void Function() klatka) {
  Timer(Duration.zero, klatka); // stos „urywa się” na granicy Timera
}

void renderujKlatke() {
  final bufor = <int>[];
  bufor[3] = 255; // RangeError
}

void main() {
  // 1) Bez Chain: widać tylko stos od Timera w górę.
  runZonedGuarded(() => zaplanujRender(renderujKlatke), (e, st) {
    print('--- bez Chain:\n${Trace.from(st).terse}');

    // 2) Z Chain.capture: łańcuch obejmuje miejsce zaplanowania.
    Chain.capture(() => zaplanujRender(renderujKlatke), onError: (e, chain) {
      print('--- Chain.capture:\n${chain.terse}');
    });
  });
}
// Oczekiwane wyjście:
// --- bez Chain:
// dart:core                 List.[]=
// bin/stos_chain.dart 11:8  renderujKlatke
//
// --- Chain.capture:
// dart:core                  List.[]=
// bin/stos_chain.dart 11:8   renderujKlatke
// ===== asynchronous gap ===========================
// dart:async                 new Timer
// bin/stos_chain.dart 6:3    zaplanujRender
// bin/stos_chain.dart 20:25  main.<fn>.<fn>
// package:stack_trace        Chain.capture
// bin/stos_chain.dart 20:11  main.<fn>
```

- `Trace.from(st).terse` skraca stos: ramki SDK zwija do nazwy biblioteki, a ścieżki pokazuje względem bieżącego katalogu. Format jest czytelniejszy niż surowy `StackTrace.toString()`.
- `Chain.capture(f, onError:)` uruchamia `f` w strefie (*zone*), która przy każdym zaplanowaniu callbacku (`Timer`, `then`, mikrozadanie) zapisuje bieżący stos. Wyjątek dostaje potem cały łańcuch, łącznie z `zaplanujRender` po drugiej stronie „asynchronous gap”.
- Koszt: zrzut stosu przy **każdym** callbacku. W kodzie, który planuje tysiące mikrozadań na klatkę, to wyraźne spowolnienie, więc włączaj to w trybie diagnostycznym (np. przez zmienną środowiskową), a nie na stałe. Domyślne stosy VM powstają dopiero przy wyjątku.

## Ściągawka

| Konstrukcja | W Darcie | Na co uważać |
|-------------|--------|--------------|
| breakpoint w kodzie | `debugger(when: warunek)` | w JIT **bez** debugera zatrzymuje isolate na zawsze, po cichu |
| logowanie dla narzędzi | `log(msg, name:, level:, error:, stackTrace:)` | **nie** pisze na stdout, trafia tylko do klientów VM Service |
| zdarzenie dla narzędzi | `postEvent('rodzaj', {...})` | bez słuchacza to no-op (`extensionStreamHasListener`) |
| podgląd obiektu | `inspect(obiekt)` | wysyła zdarzenie `Inspect`, a DevTools je pokazuje |
| zdalne API backendu | `registerExtension('ext.pakiet.komenda', handler)` | nazwa **musi** zaczynać się od `ext.`, a odpowiedź musi być poprawnym JSON-em |
| pauzy z CLI | `--pause-isolates-on-start/-exit/-unhandled-exceptions` | bez `--enable-vm-service` program wisi bez komunikatu |
| dostęp do VM Service | `--enable-vm-service=0`, `--write-service-info=plik` | port `0` = losowy, adres w pliku |
| flagi VM a `dart run` | `dart <flagi VM> run plik.dart` | `dart run --flaga-vm` → `Could not find an option` |
| stos async | `<asynchronous suspension>` | VM łączy łańcuch `await` i `then`, ale nie łączy przejść przez `Timer` ani strumień |
| pełny łańcuch | `Chain.capture` z `package:stack_trace` | kosztuje: używaj w trybie diagnostycznym |

---

## Podsumowanie

1. `debugger()` w JIT bez debugera zatrzymuje isolate na zawsze i nic nie wypisuje. W AOT jest no-op. Owijaj je stałą kompilacji.
2. `log`, `postEvent` i `inspect` piszą do strumieni VM Service (`Logging`, `Extension`, `Debug`), nie na stdout. Bez klienta nic nie robią.
3. `registerExtension('ext.pakiet.komenda', ...)` daje zdalne API do stanu backendu, dostępne z IDE, DevTools, `vm_service` i `curl`. Odpowiedź musi być poprawnym JSON-em (`jsonEncode`).
4. Flagi `--pause-isolates-on-*` bez `--enable-vm-service` zawieszają program po cichu. `--pause-isolates-on-unhandled-exceptions` z usługą pozwala obejrzeć stan w miejscu awarii.
5. `--enable-vm-service=0` z `--write-service-info` to niezawodny sposób na adres usługi. `--disable-service-auth-codes` stosuj tylko na zaufanej maszynie.
6. Flagi VM spoza `dart help -v run` stawiaj przed `run`: `dart --flaga run plik.dart`.
7. VM odtwarza łańcuch `await` i `then` (`<asynchronous suspension>`). Przez `Timer`, `scheduleMicrotask` i strumienie przeprowadzi cię dopiero `Chain.capture`.

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie się zatrzyma? (Przewidź wynik)

Program uruchomiono poleceniem `dart run --enable-vm-service=0 --pause-isolates-on-exit bin/zadanie.dart`. Nikt się nie podłącza. Co zobaczysz w terminalu i czy proces się zakończy?

<!-- pomin -->
```dart
import 'dart:developer';

void main() {
  print('start');
  log('to jest log');
  debugger(when: false);
  print('koniec');
}
```

<details><summary>Odpowiedź</summary>

```console
$ timeout 5 dart run --enable-vm-service=0 --pause-isolates-on-exit bin/zadanie.dart; echo "exit=$?"
start
koniec
The Dart VM service is listening on http://127.0.0.1:57470/aRirWigGfxs=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:57470/aRirWigGfxs=/devtools/?uri=ws://127.0.0.1:57470/aRirWigGfxs=/ws
exit=124
```

(Kolejność linii wynika z buforowania: komunikaty usługi mogą pojawić się po wyjściu programu.)

Proces **nie kończy się** (`exit=124` to przerwanie przez `timeout`). `log` niczego nie wypisuje na stdout, a `debugger(when: false)` nie pauzuje. Ostatnią pauzę powoduje `--pause-isolates-on-exit`: isolate czeka po zakończeniu `main`. Bez `--warn-on-pause-with-no-debugger` (które włącza dopiero `--observe`) VM nie wypisuje żadnego ostrzeżenia, więc proces wygląda na zawieszony. Zakończysz go, podłączając klienta i wznawiając isolate, albo przez Ctrl+C.

</details>

### Ćwiczenie 2: Rozszerzenie, które wyłącza debugowanie (Znajdź błąd)

Ten program ma udostępniać ustawienia backendu. Po pierwszym wywołaniu rozszerzenia przestaje działać cała usługa: DevTools i edytor tracą połączenie. Dlaczego?

<!-- plik: bin/ex2b.dart -->
```dart
import 'dart:async';
import 'dart:convert';
import 'dart:developer' as dev;
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' show RPCError;
import 'package:vm_service/vm_service_io.dart';

final ustawienia = <String, Object>{'jakosc': 'wysoka', 'probki': 4};

Future<void> main(List<String> args) async {
  final poprawnie = args.contains('--poprawnie');
  dev.registerExtension('ext.raster.ustawienia', (method, params) async {
    // ❌ Map.toString() to nie JSON: {jakosc: wysoka, probki: 4}
    return dev.ServiceExtensionResponse.result(
        poprawnie ? jsonEncode(ustawienia) : ustawienia.toString());
  });
  final info = await dev.Service.controlWebServer(enable: true, silenceOutput: true);
  final vm = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  final id = dev.Service.getIsolateId(Isolate.current)!;
  for (var i = 1; i <= 2; i++) {
    try {
      final r = await vm.callServiceExtension('ext.raster.ustawienia', isolateId: id);
      print('wywołanie $i: ${r.json}');
    } on RPCError catch (e) {
      print('wywołanie $i: RPCError ${e.code}: ${e.message}');
    }
  }
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// wywołanie 1: RPCError 112: Service has disappeared
// wywołanie 2: RPCError -32000: Service connection disposed
```

<details><summary>Odpowiedź</summary>

`ServiceExtensionResponse.result` przyjmuje **napis z JSON-em**, a `Map.toString()` daje `{jakosc: wysoka, probki: 4}` bez cudzysłowów. Konstruktor tego nie sprawdza. Usługa wkleja napis do odpowiedzi JSON-RPC i próbuje ją sparsować. Na stderr widać, że pada przy tym cały **isolate usługi** (nie twój program):

```text
vm-service: Isolate Error: Unhandled exception:
FormatException: Unexpected character (at character 28)
{"jsonrpc":"2.0","result":{jakosc: wysoka, probki: 4},"id":-1}
                           ^
```

Pierwsze wywołanie kończy się kodem 112 (`Service has disappeared`), a każde następne błędem połączenia. Program dalej działa, ale nie da się go już debugować. Poprawka to `jsonEncode(ustawienia)`. Z argumentem `--poprawnie` ten sam program wypisuje:

```text
wywołanie 1: {jakosc: wysoka, probki: 4}
wywołanie 2: {jakosc: wysoka, probki: 4}
```

(To jest wynik `r.json` po zdekodowaniu, czyli mapa Darta, a nie surowy JSON.)

</details>

### Ćwiczenie 3: `print` w parserze (Przepisz idiomatycznie)

Parser współrzędnych wypisuje błędy przez `print('BŁĄD w linii $nr: $e')`, co psuje protokół stdout między backendem a aplikacją graficzną. Przepisz to tak, żeby informacja trafiała do narzędzi deweloperskich razem z wyjątkiem i stosem, z nazwą loggera `raster.obj` i poziomem WARNING. Pokaż, co dostaje klient VM Service.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:developer' as dev;

import 'package:vm_service/vm_service.dart' show EventStreams;
import 'package:vm_service/vm_service_io.dart';

double? parsujWspolrzedna(String pole, int nrLinii) {
  try {
    return double.parse(pole);
  } on FormatException catch (e, st) {
    dev.log('linia $nrLinii: zła współrzędna „$pole”',
        name: 'raster.obj', level: 900, error: e, stackTrace: st);
    return null;
  }
}

Future<void> main() async {
  final info = await dev.Service.controlWebServer(enable: true, silenceOutput: true);
  final vm = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  await vm.streamListen(EventStreams.kLogging);
  vm.onLoggingEvent.listen((e) {
    final r = e.logRecord!;
    print('[${r.loggerName!.valueAsString}/${r.level}] ${r.message!.valueAsString}');
    print('  error: ${r.error!.classRef!.name}');
    print('  stackTrace: ${r.stackTrace!.classRef!.name}');
  });
  print([parsujWspolrzedna('1.5', 1), parsujWspolrzedna('1,5', 2)]);
  await Future<void>.delayed(const Duration(milliseconds: 300));
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// [1.5, null]
// [raster.obj/900] linia 2: zła współrzędna „1,5”
//   error: FormatException
//   stackTrace: _StackTrace
```

Na stdout trafia tylko wynik programu. Komunikat, wyjątek i stos dostaje klient VM Service jako referencje do obiektów (`InstanceRef`). DevTools (zakładka Logging) i Debug Console edytora pokazują je z możliwością rozwinięcia. W AOT `log` nie ma odbiorcy. Jeśli backend działa produkcyjnie jako plik wykonywalny, potrzebujesz drugiego kanału (stderr lub plik).

</details>

### Ćwiczenie 4: Panel sterowania backendu (Zadanie)

Napisz program, który:

1. rejestruje `ext.raster.ustawProbki` z parametrem `probki` (liczba 1–16; dla złej wartości zwraca błąd `invalidParams`),
2. po każdej zmianie wysyła `postEvent('raster.ustawienia', {...})`,
3. w tym samym programie (jak w sekcji 3) łączy się z własną usługą, nasłuchuje strumienia `Extension` i wywołuje rozszerzenie z wartościami `8` i `99`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:async';
import 'dart:convert';
import 'dart:developer' as dev;
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' show EventStreams, RPCError;
import 'package:vm_service/vm_service_io.dart';

var probki = 4;

Future<dev.ServiceExtensionResponse> ustawProbki(
    String method, Map<String, String> params) async {
  final n = int.tryParse(params['probki'] ?? '');
  if (n == null || n < 1 || n > 16) {
    return dev.ServiceExtensionResponse.error(
        dev.ServiceExtensionResponse.invalidParams, 'probki: oczekiwano 1..16');
  }
  final stare = probki;
  probki = n;
  dev.postEvent('raster.ustawienia', {'probki': probki, 'poprzednio': stare});
  return dev.ServiceExtensionResponse.result(jsonEncode({'probki': probki}));
}

Future<void> main() async {
  dev.registerExtension('ext.raster.ustawProbki', ustawProbki);

  final info = await dev.Service.controlWebServer(enable: true, silenceOutput: true);
  final vm = await vmServiceConnectUri(info.serverWebSocketUri.toString());
  await vm.streamListen(EventStreams.kExtension);
  vm.onExtensionEvent.listen(
      (e) => print('zdarzenie ${e.extensionKind}: ${e.extensionData!.data}'));
  final id = dev.Service.getIsolateId(Isolate.current)!;

  for (final wartosc in ['8', '99']) {
    try {
      final r = await vm.callServiceExtension('ext.raster.ustawProbki',
          isolateId: id, args: {'probki': wartosc});
      print('ustawProbki($wartosc) -> ${r.json}');
    } on RPCError catch (e) {
      print('ustawProbki($wartosc) -> błąd ${e.code}: ${e.details}');
    }
  }
  await Future<void>.delayed(const Duration(milliseconds: 200));
  await vm.dispose();
  await dev.Service.controlWebServer(enable: false, silenceOutput: true);
}
// Oczekiwane wyjście:
// zdarzenie raster.ustawienia: {probki: 8, poprzednio: 4}
// ustawProbki(8) -> {probki: 8}
// ustawProbki(99) -> błąd -32602: probki: oczekiwano 1..16
```

W pokazanym wyniku zdarzenie dotarło przed odpowiedzią RPC (`postEvent` wywołano przed `return`). To jednak dwa osobne kanały: strumień `Extension` i odpowiedź na wywołanie. Klient nie powinien zakładać kolejności między nimi. Jeśli potrzebujesz pewności, umieść pełny stan w odpowiedzi.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Debuger w edytorze (Antigravity / VS Code)](01-debuger-w-edytorze.md) · **Następny moduł:** [Programowe sterowanie VM: package:vm_service](03-vm-service-programowo.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
