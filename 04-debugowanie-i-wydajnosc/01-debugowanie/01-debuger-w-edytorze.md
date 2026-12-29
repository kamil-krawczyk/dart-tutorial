---
id: "1.1"
title: "Debuger w edytorze (Antigravity / VS Code)"
difficulty: "intermediate"
section: "01-debugowanie"
prerequisites:
  - "Debugowanie i wydajność w pigułce"
  - "dart run — uruchamianie programów"
---

# 1.1 Debuger w edytorze (Antigravity / VS Code)

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Debugowanie i wydajność w pigułce](../00-start/01-mapa-narzedzi.md), [dart run — uruchamianie programów](../../02-cli/03-uruchamianie-kompilacja/01-dart-run.md)
- **Cele nauki:**
  1. Rozumieć łańcuch edytor → adapter DAP → VM Service, żeby wiedzieć, która warstwa odpowiada za dane zachowanie debugera.
  2. Pisać `.vscode/launch.json` dla programów, testów i podłączania się do działającego procesu, z poprawnie rozmieszczonymi argumentami (`args`, `toolArgs`, `vmAdditionalArgs`).
  3. Świadomie używać breakpointów warunkowych, logpointów i pauzy na wyjątkach, łącznie z ich kosztem.
  4. Debugować kilka isolate'ów naraz oraz wchodzić do kodu SDK i pakietów.

> Konfiguracje dotyczą rozszerzenia **Dart-Code 3.148.0** i Dart SDK 3.14.2. Nazwy kluczy pochodzą z `package.json` rozszerzenia (`contributes.debuggers`). Wygląd okien edytora opisujemy na podstawie dokumentacji. Zachowanie debugera pokazujemy na prawdziwych sesjach adaptera `dart debug-adapter`, sterowanego przez protokół DAP tak samo, jak robi to edytor (`launch`, `setBreakpoints`, `stackTrace`, `evaluate`). Dzięki temu widać, co edytor dostaje od debugera.

---

Gdy wynik jest zły, pierwszym odruchem bywa dopisanie `print`. Działa to, dopóki wiesz, którą zmienną chcesz zobaczyć. Każde następne pytanie oznacza zmianę w kodzie, ponowne uruchomienie i sprzątanie po sobie. Debuger odwraca kolejność: zatrzymujesz program w wybranym miejscu i dopiero wtedy decydujesz, co obejrzeć.

Ma też własne zachowania, które bez wyjaśnienia wyglądają jak błędy. Breakpoint z warunkiem potrafi spowolnić pętlę o kilka rzędów wielkości. Samo rozwinięcie obiektu w panelu zmiennych może zmienić wynik programu. Przy kilku isolate'ach zatrzymuje się tylko jeden, a reszta biegnie dalej i uderza w limity czasu. Wszystkie trzy rzeczy wynikają z tego, jak debuger jest zbudowany, więc moduł zaczyna od tej budowy, a potem przechodzi przez konfigurację uruchamiania, breakpointy, wyjątki, isolate'y i wchodzenie do cudzego kodu.

Antigravity to fork VS Code, więc debugowanie Darta działa w nim tak samo jak w VS Code: rozszerzenie Dart-Code uruchamia **adapter DAP** (*Debug Adapter Protocol*) z SDK (`dart debug-adapter`), a ten rozmawia z maszyną wirtualną przez **VM Service** (protokół JSON-RPC po WebSockecie).

---

## 1. Trzy warstwy: edytor, adapter, VM

Gdy wciskasz F5, dzieje się to:

```text
Antigravity / VS Code ──DAP──▶ dart debug-adapter ──VM Service (WebSocket)──▶ dartvm (twój program)
   (GUI, launch.json)          (z SDK, w Darcie)         (przez DDS)               (JIT, --enable-vm-service)
```

- **Edytor** zna tylko DAP: „ustaw breakpoint w pliku X, linia 23”, „pokaż zmienne ramki 1”.
- **Adapter** tłumaczy DAP na wywołania VM Service. Implementuje też funkcje, których VM nie ma: warunki breakpointów, logpointy, „Just My Code”.
- **VM** udostępnia surowe operacje: `addBreakpointWithScriptUri`, `getStack`, `evaluateInFrame`, `resume`. Bezpośrednio z tej warstwy skorzystasz w module [1.3](03-vm-service-programowo.md).

Adapter uruchamia program z dodatkowymi flagami. Widać je w `ps` w trakcie sesji:

```console
$ ps -o args= -p <PID>
/sciezka/dart-sdk/bin/dartvm --no-serve-devtools --enable-vm-service=0 -DSILENT_VM_SERVICE=true --write-service-info=file:///var/folders/.../vm.json --pause_isolates_on_exit --pause_isolates_on_start --timeline_streams=Dart,Embedder,GC,Microtask --resolved_executable_name=/sciezka/dart-sdk/bin/dart --executable_name=/sciezka/dart-sdk/bin/dart dbg/workery.dart
```

Wynikają z tego trzy rzeczy:

1. `--pause_isolates_on_start`: każdy isolate startuje zatrzymany, żeby adapter zdążył wysłać breakpointy. Dlatego breakpoint w pierwszej linii `main` działa.
2. `--pause_isolates_on_exit`: adapter może jeszcze odczytać stan po zakończeniu `main`.
3. `--enable-vm-service=0`: losowy port. Adres trafia do pliku `--write-service-info`, a nie na konsolę.

Jeśli sam podasz w konfiguracji `--pause-isolates-on-start` albo `--pause-isolates-on-exit`, adapter nie doda ich drugi raz i nie będzie automatycznie wznawiał takich pauz. Zatrzymanie zostawia wtedy tobie.

---

## 2. `launch.json` — anatomia konfiguracji

Dopóki program nie potrzebuje argumentów, zmiennych środowiskowych ani specjalnych flag, wystarcza nacisnąć F5. Backend zwykle potrzebuje przynajmniej jednego z nich, a uruchamianie go z terminala oznacza pracę bez debugera. Plik `launch.json` zapisuje sposób uruchomienia w repozytorium, więc cały zespół debuguje w tych samych warunkach i nikt nie odtwarza ich z pamięci.

Najpierw program, na którym będziemy ćwiczyć: liczenie średniej jasności kafelków 4×4 obrazu w odcieniach szarości. To typowy fragment backendu graficznego.

<!-- plik: dbg/kafelki.dart -->
```dart
import 'dart:io';

/// Liczy średnią jasność kafelka 4x4 w obrazie w odcieniach szarości.
double jasnoscKafelka(List<int> piksele, int szer, int kx, int ky) {
  var suma = 0;
  for (var y = ky * 4; y < ky * 4 + 4; y++) {
    for (var x = kx * 4; x < kx * 4 + 4; x++) {
      suma += piksele[y * szer + x];
    }
  }
  return suma / 16;
}

void main(List<String> args) {
  final szer = int.parse(args.isEmpty ? '64' : args[0]);
  final tryb = Platform.environment['TRYB'] ?? 'brak';
  final piksele = List<int>.generate(szer * szer, (i) => (i * 7) % 256);
  var najjasniejszy = -1.0;
  var ile = 0;
  for (var ky = 0; ky < szer ~/ 4; ky++) {
    for (var kx = 0; kx < szer ~/ 4; kx++) {
      final j = jasnoscKafelka(piksele, szer, kx, ky);
      ile++;
      if (j > najjasniejszy) najjasniejszy = j;
    }
  }
  print('tryb=$tryb, kafelków=$ile, max=$najjasniejszy');
}
// Oczekiwane wyjście:
// tryb=brak, kafelków=256, max=146.5
```

W dalszej części numery linii odnoszą się do tego pliku: linia 23 to `ile++;`, linia 24 to `if (j > najjasniejszy) ...`.

Plik `.vscode/launch.json` w katalogu projektu (Antigravity czyta go tak samo jak VS Code; komentarze `//` są dozwolone):

```jsonc
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Kafelki (32 px, debug)",
      "type": "dart",
      "request": "launch",
      "program": "dbg/kafelki.dart",
      "cwd": "${workspaceFolder}",
      "args": ["32"],                              // -> main(args)
      "env": { "TRYB": "debug" },                  // -> Platform.environment
      "toolArgs": ["--enable-asserts"],            // dart run <TU> program
      "vmAdditionalArgs": ["--old_gen_heap_size=512"], // dart <TU> run program
      "console": "debugConsole"                    // albo "terminal", gdy program czyta stdin
    },
    {
      "name": "Kafelki bez debugera",
      "type": "dart",
      "request": "launch",
      "program": "dbg/kafelki.dart",
      "noDebug": true                              // bez VM Service: pełna szybkość
    }
  ]
}
```

Dokumentacja rozszerzenia podaje kolejność argumentów:

```text
dart (vmAdditionalArgs) run (toolArgs) bin/main.dart (args)
```

To rozróżnienie jest potrzebne, bo `dart run` przyjmuje tylko **swoje** opcje (`--enable-asserts`, `--observe`, `--pause-isolates-on-*`, `--timeline-*`, `-D` i kilka innych). Każdą inną flagę VM odrzuca:

```console
$ dart run --old_gen_heap_size=100 bin/prosty.dart
Could not find an option named "--old_gen_heap_size".
$ dart --old_gen_heap_size=100 run bin/czekaj.dart
gotowe
```

Takie flagi trzeba więc umieścić w `vmAdditionalArgs`, a nie w `toolArgs`. Pełną listę opcji `dart run` wypisuje `dart help -v run`. Wszystkie flagi VM, łącznie z bieżącymi wartościami, pokazuje `dart --print-flags plik.dart`.

Sesja z pierwszą konfiguracją została przeprowadzona przez DAP z breakpointem warunkowym w linii 23 (`kx == 3 && ky == 2`). Program zatrzymał się raz, a zmienne ramki wyglądały tak:

```text
STOP: reason=breakpoint, main:23
zmienne: args=List (1 item), ile=19, j=78.5, kx=3, ky=2, najjasniejszy=186.5,
         piksele=List (1024 items), szer=32, tryb="debug"
watch "piksele.length + kx" => 1027
[stdout] tryb=debug, kafelków=64, max=186.5
```

`szer=32` pochodzi z `args`, a `tryb="debug"` ze zmiennej `env`. Konfiguracja działa zgodnie z opisem.

### Pozostałe przydatne klucze

| Klucz | Typ / wartości | Do czego |
|-------|----------------|----------|
| `program` | ścieżka | plik `.dart`; może też wskazywać plik lub katalog testów |
| `cwd` | ścieżka | katalog roboczy procesu (względne ścieżki w `File(...)`) |
| `console` | `debugConsole`, `terminal`, `externalTerminal` | w Debug Console nie ma `stdin` |
| `enableAsserts` | bool | wygodny skrót: włącza asercje |
| `noDebug` | bool | uruchamia bez debugera (brak VM Service, brak pauz) |
| `openDevTools` | `cpu-profiler`, `memory`, `performance`, `network`, `logging` | otwiera wybraną stronę DevTools po starcie |
| `templateFor` | ścieżka (lub `""`) | ta konfiguracja jest szablonem dla „Run/Debug” z CodeLens i testów w danej ścieżce |
| `codeLens` | obiekt (`for`, `title`, `path`) | dodatkowy link CodeLens nad `main`/testami |
| `debuggerType` | `dart`, `dartTest`, ... | ręczne wymuszenie typu debugera (zwykle niepotrzebne) |
| `customTool`, `customToolReplacesArgs` | ścieżka, liczba | uruchamianie przez własny skrypt zamiast `dart` |

Adapter przyjmuje też w konfiguracji opcje widoków debugera (`debugSdkLibraries`, `debugExternalPackageLibraries`, `evaluateGettersInDebugViews`, `evaluateToStringInDebugViews`, `showGettersInDebugViews`). Zwykle ustawia się je globalnie w `settings.json` jako `dart.<nazwa>` (sekcja 7).

### Debugowanie testów

Plik `*_test.dart` w katalogu `test/` Dart-Code uruchamia przez adapter testów (`dart debug-adapter --test`). Breakpointy działają w treści testu tak samo jak w programie. Konfiguracja dla jednego testu wybranego po nazwie:

```jsonc
{
  "name": "Test: średnia jasność",
  "type": "dart",
  "request": "launch",
  "program": "test/jasnosc_test.dart",
  "args": ["--plain-name", "średnia jasność"],   // argumenty dla dart test
  "templateFor": "test"                          // także dla CodeLens „Debug” nad testami w test/
}
```

Test do sprawdzenia tej konfiguracji:

<!-- plik: test/jasnosc_test.dart -->
<!-- pomin -->
```dart
import 'package:test/test.dart';

double srednia(List<int> l) => l.reduce((a, b) => a + b) / l.length;

void main() {
  test('średnia jasność', () {
    final wynik = srednia([10, 20, 30, 41]);
    expect(wynik, 25.25);
  });
}
```

Sesja DAP z breakpointem w linii 8 (`expect`) zatrzymała się w domknięciu testu. Wyrażenie `wynik` zwróciło `25.25`, a po wznowieniu runner wypisał `00:01 +1: ✓ średnia jasność` i `All tests passed!`. Uruchomiony zwykłym poleceniem test przechodzi:

```console
$ dart test test/jasnosc_test.dart
00:00 +1: All tests passed!
```

> **Pułapka:** debugowany test ma domyślny limit czasu `package:test` (30 s). Gdy stoisz dłużej na breakpoincie, test może zakończyć się przekroczeniem czasu. Ustaw limit w samym teście (`timeout: Timeout.none`) albo dodaj do `args` flagę `--timeout=none`.

### Podłączanie się do działającego procesu (`attach`)

Backend obliczeniowy często uruchamia aplikacja graficzna (proces potomny), a nie edytor. Wtedy proces startuje z VM Service, a edytor się do niego **podłącza**. Są dwa sposoby przekazania adresu:

```jsonc
{
  "name": "Podłącz do backendu (URI)",
  "type": "dart",
  "request": "attach",
  "vmServiceUri": "${command:dart.promptForVmService}"   // edytor zapyta o adres
},
{
  "name": "Podłącz do backendu (plik z adresem)",
  "type": "dart",
  "request": "attach",
  "vmServiceInfoFile": "${workspaceFolder}/build/vm.json",
  "deleteServiceInfoFile": true
}
```

Drugi wariant jest wygodniejszy w automatyzacji: proces sam zapisuje adres do pliku, a adres zmienia się przy każdym uruchomieniu:

```console
$ dart run --observe=0 --pause-isolates-on-start --write-service-info=info.json dbg/kafelki.dart 32
vm-service: isolate(6517568085282715) 'main' has no debugger attached and is paused at start.  Connect to the Dart VM service to debug.
The Dart VM service is listening on http://127.0.0.1:51054/PSrNlZcOF_0=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:51054/PSrNlZcOF_0=/devtools/?uri=ws://127.0.0.1:51054/PSrNlZcOF_0=/ws
$ cat info.json
{"uri":"http://127.0.0.1:51054/PSrNlZcOF_0=/"}
```

Po `attach` z `vmServiceInfoFile` adapter wznowił isolate zatrzymany na starcie, zatrzymał się na breakpoincie warunkowym `ile == 10` (`ile = 10`) i doprowadził program do końca. `${command:dart.promptForVmService}` to polecenie rozszerzenia Dart-Code, które pyta o adres w oknie edytora.

> **W aplikacji graficznej:** jeśli aplikacja (np. w C++ lub Swifcie) uruchamia `dart run backend.dart` jako proces potomny, dodaj w trybie deweloperskim `--enable-vm-service=0 --write-service-info=<plik>`. Przy `--pause-isolates-on-start` backend poczeka, aż się podłączysz. Plik z adresem zastępuje wtedy parsowanie standardowego wyjścia. Adres traktuj jak hasło: kto się podłączy, może ewaluować w procesie dowolny kod. Dlatego VM Service zostaje na `127.0.0.1` i tylko w trybie deweloperskim.

---

## 3. Breakpointy warunkowe i logpointy — kto je liczy?

VM Service **nie zna** warunków. `addBreakpointWithScriptUri(isolateId, scriptUri, line, {column})` nie ma parametru `condition`. Warunki i logpointy implementuje adapter (`dds/src/dap/isolate_manager.dart`):

1. VM zatrzymuje isolate przy **każdym** przejściu przez linię z breakpointem (`PauseBreakpoint`).
2. Adapter wywołuje `evaluateInFrame` z warunkiem. Prawdą jest `true` albo niezerowa liczba.
3. Gdy warunek jest fałszywy, adapter wznawia isolate (`resume`), a edytor niczego nie widzi.

Logpoint (komunikat z `{wyrażeniami}`) działa tak samo: pauza, ewaluacja napisu z interpolacją, wypisanie na konsolę debugowania, wznowienie. Sesja z logpointem `kafelek ({kx},{ky}) j={j}` w linii 24:

```text
kafelek (0,0) j=154.5
kafelek (1,0) j=134.5
kafelek (2,0) j=114.5
...
```

Nie da się ustawić warunku na liczbę trafień (*hit count*). Adapter nie deklaruje `supportsHitConditionalBreakpoints`, deklaruje tylko `supportsConditionalBreakpoints` i `supportsLogPoints`. Licznik trafień napiszesz sam, w warunku albo w kodzie (sekcja 4).

### Ile to kosztuje

Porównajmy dwa przebiegi dla obrazu 256×256 (4096 kafelków): bez breakpointów i z breakpointem w linii 23 z warunkiem, który nigdy nie jest prawdziwy (`ile == -1`). Czas mierzony jest od startu isolate'u do jego zakończenia:

```text
bez breakpointów: 0.02 s
warunek zawsze fałszywy: 59.35 s
```

To ok. **14,5 ms na trafienie**. Za każdym razem VM pauzuje, adapter wysyła RPC, kompilator wyrażeń kompiluje warunek, a na końcu następuje wznowienie. Przy podłączeniu przez `--observe` widać to nawet w logu procesu: każde trafienie fałszywego warunku wypisało komunikat `vm-service: isolate (...) 'main' has no debugger attached and is paused.`.

> **Pułapka:** breakpoint warunkowy w gorącej pętli (piksele, wierzchołki, tokeny parsera) potrafi zamienić milisekundy w minuty. Program nie jest wtedy zawieszony, tylko każde przejście pętli płaci za pauzę. W takiej pętli zamiast warunku w edytorze użyj warunku w kodzie (`debugger(when: ...)`, sekcja 4).

---

## 4. Warunek w kodzie: `debugger(when: ...)`

`debugger()` z `dart:developer` to „breakpoint w kodzie”. Warunek liczy twój skompilowany kod, więc fałszywy warunek kosztuje tyle co zwykły `if`:

<!-- pomin -->
```dart
import 'dart:developer';
// ... reszta jak w dbg/kafelki.dart ...
      final j = jasnoscKafelka(piksele, szer, kx, ky);
      debugger(when: kx == 3 && ky == 2);
      ile++;
```

Ten sam przebieg 256×256 pod debugerem: jedna pauza i **0,62 s** zamiast 59 s. Adapter zgłasza ją jako `reason: step` w linii **po** wywołaniu `debugger`:

```text
STOP step main 24
[stdout] tryb=brak, kafelków=4096, max=242.5
czas: 0.62 s
```

> **Pułapka:** `debugger()` bez podłączonego debugera **nie** jest bezpieczne w JIT: zatrzymuje isolate na zawsze, bez żadnego komunikatu (szczegóły i dowód w [1.2](02-debugowanie-z-kodu-i-cli.md)). Nie zostawiaj go w kodzie, który ktoś uruchomi przez zwykłe `dart run`.

---

## 5. Pauza na wyjątkach

Po nieobsłużonym wyjątku zostaje ślad stosu: wiadomo, gdzie program padł, ale nie wiadomo, jakie miał wtedy dane. Pauza na wyjątku zatrzymuje go w chwili rzucenia, kiedy zmienne lokalne jeszcze istnieją. Nie trzeba przy tym zgadywać zawczasu, w której linii postawić breakpoint.

W panelu Breakpoints są dwa przełączniki od adaptera: **Uncaught Exceptions** (domyślnie włączony) i **All Exceptions**. Domyślny stan dla nowych przestrzeni roboczych ustawia `dart.defaultExceptionPauseMode` (wartość domyślna: `unhandled`).

Program testowy:

<!-- plik: dbg/wyjatki.dart -->
```dart
int? sprobujParsowac(String s) {
  try {
    return int.parse(s); // wyjątek złapany lokalnie
  } on FormatException {
    return null;
  }
}

// Wyjątek złapany, ale debuger potraktuje go jak nieobsłużony.
@pragma('vm:notify-debugger-on-exception')
void bezpiecznyKrok(void Function() krok) {
  try {
    krok();
  } catch (e) {
    print('krok nie powiódł się: $e');
  }
}

void main() {
  print(sprobujParsowac('12x'));
  bezpiecznyKrok(() => throw StateError('pusty bufor'));
  print('koniec main');
}
// Oczekiwane wyjście:
// null
// krok nie powiódł się: Bad state: pusty bufor
// koniec main
```

Wyniki trzech sesji DAP z różnymi filtrami `setExceptionBreakpoints`:

```text
=== filtry: ['Unhandled']
 STOP: exception StateError (Bad state: pusty bufor) @ main.<anonymous closure> 21
=== filtry: ['All']
 STOP: exception FormatException (FormatException: Invalid radix-10 number ...) @ int._handleFormatError 150
 STOP: exception StateError (Bad state: pusty bufor) @ main.<anonymous closure> 21
=== filtry: []
 (brak zatrzymań)
```

Wnioski:

- „Uncaught” **nie** zatrzymał się na `FormatException`, bo `sprobujParsowac` go łapie. Zatrzymał się natomiast na `StateError`, mimo że ten też jest złapany. Powodem jest pragma `vm:notify-debugger-on-exception` (oficjalna, z `runtime/docs/pragmas.md`): VM traktuje wyjątki łapane w tak oznaczonej funkcji jak nieobsłużone, ale **tylko dla debugera**. Bez debugera program działa normalnie. Przydaje się w pętli zdarzeń backendu, która łapie wszystko, żeby nie paść, a mimo to chcesz, żeby debuger się zatrzymał.
- „All” zatrzymuje się na każdym `throw`, także wewnątrz SDK (`int._handleFormatError`), nawet przy `debugSdkLibraries: false`. W parserze, który używa wyjątków do sterowania przepływem, „All” zatrzymuje się tak często, że trudno z nim pracować.

---

## 6. Wiele isolate'ów

Obliczenia w backendzie trafiają zwykle do osobnych isolate'ów, żeby nie blokować obsługi żądań. Dla debugera oznacza to kilka niezależnych miejsc wykonania jednocześnie, a każde ma własny stos i własne zmienne.

Każdy isolate jest dla debugera osobnym **wątkiem** (DAP *thread*). Breakpoint zatrzymuje **tylko** isolate, który go trafił. Pozostałe działają dalej.

<!-- plik: dbg/workery.dart -->
```dart
import 'dart:async';
import 'dart:isolate';

int policzCzesc(int nr) {
  var suma = 0;
  for (var i = 0; i < 1000; i++) {
    suma += i * nr;
  }
  return suma; // breakpoint tutaj zatrzyma tylko isolate, który go trafił
}

Future<void> main() async {
  var tik = 0;
  final zegar = Timer.periodic(const Duration(milliseconds: 200), (_) {
    print('main żyje: tik ${++tik}');
  });
  final wyniki = await Future.wait([
    Isolate.run(() => policzCzesc(1), debugName: 'worker-1'),
    Isolate.run(() => policzCzesc(2), debugName: 'worker-2'),
  ]);
  zegar.cancel();
  print('wyniki: $wyniki');
}
// Oczekiwane wyjście:
// wyniki: [499500, 999000]
```

Sesja z breakpointem warunkowym `nr == 2` w linii 9. Między zatrzymaniem a wznowieniem minęło 0,7 s:

```text
wątek: {'reason': 'started', 'threadId': 1}
wątek: {'reason': 'started', 'threadId': 2}
wątek: {'reason': 'started', 'threadId': 3}
stopped: {'allThreadsStopped': False, 'reason': 'breakpoint', 'threadId': 3}
 wątki DAP: [(1, 'main'), (2, 'worker-1'), (3, 'worker-2')]
 nr = 2 , suma = 999000
wątek: {'reason': 'exited', 'threadId': 2}
[stdout] main żyje: tik 1
[stdout] main żyje: tik 2
[stdout] main żyje: tik 3
[stdout] main żyje: tik 4
[stdout] wyniki: [499500, 999000]
```

- `debugName` z `Isolate.run`/`Isolate.spawn` staje się nazwą wątku w panelu Call Stack. Nadawaj nazwy workerom, bo inaczej zobaczysz kilka identycznych wpisów.
- `allThreadsStopped: False`: `worker-1` skończył pracę, a `main` dalej obsługiwał timer, gdy `worker-2` stał na breakpoincie.
- Breakpointy są w VM ustawiane **osobno dla każdego isolate'u**. Adapter rozsyła je do każdego nowego isolate'u, więc działają także w workerach tworzonych w trakcie działania programu.

> **Pułapka:** jeśli `main` ma limit czasu na odpowiedź workera (np. `future.timeout(...)`), to stanie na breakpoincie w workerze wywoła timeout w `main`, bo `main` nie został zatrzymany. Na czas debugowania wydłuż limity albo zatrzymuj też `main` (przycisk Pause na jego wątku).

---

## 7. Kod SDK i pakietów, panel Variables

### Wchodzenie do SDK i pakietów

Domyślnie „Step Into” traktuje kod `dart:*` i pakietów z pub jak czarną skrzynkę („Just My Code”). Przełączają to ustawienia (`settings.json`) lub klucze konfiguracji o tych samych nazwach bez prefiksu `dart.`:

| Ustawienie | Domyślnie | Działanie |
|------------|-----------|-----------|
| `dart.debugSdkLibraries` | `false` | biblioteki `dart:*` stają się debugowalne |
| `dart.debugExternalPackageLibraries` | `false` | pakiety spoza projektu (z `~/.pub-cache`) stają się debugowalne |

Program testowy (`dbg/krok.dart`, zależność `path` w `pubspec.yaml`):

<!-- plik: dbg/krok.dart -->
```dart
import 'package:path/path.dart' as p;

void main() {
  final l = [3, 1, 2];
  final sciezka = p.join('assets', 'tekstury', 'kafel.png'); // krok do pakietu?
  l.sort(); // krok do SDK?
  print('$l $sciezka');
}
// Oczekiwane wyjście:
// [1, 2, 3] assets/tekstury/kafel.png
```

Cztery kolejne „Step Into” od breakpointu w linii 5:

```text
=== debugSdkLibraries=False debugExternalPackageLibraries=False
 step -> krok.dart:5 (main)
 step -> krok.dart:6 (main)
 step -> krok.dart:7 (main)
=== debugSdkLibraries=True debugExternalPackageLibraries=True
 step -> krok.dart:5 (main)
 step -> path.dart:283 (join)
 step -> path.dart:284 (join)
 step -> path.dart:58 (context)
```

Włączaj te opcje doraźnie: przy wyłączonych oszczędzasz czas na krokach, a stos wywołań jest krótszy.

### Panel Variables wywołuje twój kod

Domyślnie `dart.evaluateGettersInDebugViews` i `dart.evaluateToStringInDebugViews` mają wartość `true`. Rozwinięcie obiektu w panelu Variables lub Watch **wywołuje gettery** i `toString()`.

<!-- plik: dbg/gettery.dart -->
```dart
class Strumien {
  int _pozycja = 0;
  // Getter z efektem ubocznym: każdy odczyt przesuwa pozycję.
  int get nastepny => _pozycja++;
}

void main() {
  final s = Strumien();
  print('start'); // breakpoint
  print('pierwszy odczyt w programie: ${s.nastepny}');
}
// Oczekiwane wyjście:
// start
// pierwszy odczyt w programie: 0
```

Pod debugerem, z breakpointem w linii 9 i dwukrotnym rozwinięciem `s` w panelu:

```text
=== evaluateGettersInDebugViews = True
 panel: [('_pozycja', '0'), ('hashCode', '1156568726'), ('nastepny', '0'), ('runtimeType', 'Type (Strumien)')]
 panel: [('_pozycja', '1'), ('hashCode', '1156568726'), ('nastepny', '1'), ('runtimeType', 'Type (Strumien)')]
[stdout] start
[stdout] pierwszy odczyt w programie: 2
=== evaluateGettersInDebugViews = False
 panel: [('_pozycja', '0')]
 panel: [('_pozycja', '0')]
[stdout] start
[stdout] pierwszy odczyt w programie: 0
```

Samo **patrzenie** na zmienną zmieniło wynik programu z `0` na `2`.

> **Pułapka:** parsery, iteratory, leniwe pola (`late final x = drogieObliczenie()`) i obiekty z buforami odczytu często mają gettery z efektami ubocznymi. Jeśli pod debugerem program zachowuje się inaczej niż bez niego, najpierw ustaw `"dart.evaluateGettersInDebugViews": false`. Gettery będą wtedy dostępne „na żądanie”, po kliknięciu.

## Ściągawka

| Konstrukcja | W Darcie / Dart-Code | Na co uważać |
|-------------|--------------------|--------------|
| konfiguracja | `.vscode/launch.json`, `"type": "dart"` | `request`: `launch` albo `attach` |
| argumenty programu | `args` | trafiają do `main(args)` |
| flagi `dart run` | `toolArgs` | `dart run` odrzuca nieznane flagi VM |
| flagi VM | `vmAdditionalArgs` | stoją między `dart` a `run` |
| breakpoint warunkowy | warunek liczy **adapter**, nie VM | VM i tak pauzuje przy każdym trafieniu: ok. 14 ms na trafienie |
| logpoint | `{wyrażenie}` w komunikacie | jak wyżej: to pauza + ewaluacja + wznowienie |
| pauza na wyjątkach | „Uncaught Exceptions” (domyślnie) / „All Exceptions” | „All” zatrzymuje też w kodzie SDK, np. w `int.parse` |
| wiele isolate'ów | każdy isolate to osobny wątek w panelu Call Stack | pauza jednego **nie zatrzymuje** pozostałych |
| kod SDK i pakietów | `dart.debugSdkLibraries`, `dart.debugExternalPackageLibraries` | domyślnie `false`: „Step Into” przeskakuje taki kod |
| panel Variables | domyślnie **wywołuje gettery** i `toString()` | gettery z efektami ubocznymi zmieniają stan programu |

---

## Podsumowanie

1. Debuger edytora to trzy warstwy: edytor (DAP) → `dart debug-adapter` → VM Service. Adapter uruchamia program z `--enable-vm-service=0 --pause_isolates_on_start --pause_isolates_on_exit`.
2. W `launch.json`: `args` trafiają do `main`, `toolArgs` do `dart run`, a `vmAdditionalArgs` do VM. `dart run` odrzuca nieznane flagi VM.
3. `attach` przez `vmServiceUri` albo `vmServiceInfoFile`. Ten drugi sposób współpracuje z `--write-service-info` i najlepiej sprawdza się dla backendu uruchamianego przez aplikację graficzną.
4. Warunki breakpointów i logpointy liczy adapter. VM pauzuje przy każdym trafieniu, co kosztuje ok. 14 ms. W gorącej pętli użyj `debugger(when: ...)`.
5. „Uncaught Exceptions” pomija wyjątki złapane, chyba że funkcja łapiąca ma `@pragma('vm:notify-debugger-on-exception')`. „All” zatrzymuje się także w SDK.
6. Każdy isolate to osobny wątek. Breakpoint zatrzymuje tylko jego, reszta (w tym `main`) działa dalej. Nadawaj workerom `debugName`.
7. Panel Variables domyślnie wywołuje gettery i `toString()`, więc gettery z efektami ubocznymi zmieniają stan programu.

---

## Ćwiczenia

### Ćwiczenie 1: Co pokaże panel? (Przewidź wynik)

Debugujesz program z sekcji 7 (`Strumien`) z ustawieniami domyślnymi. Na breakpoincie w linii 9 dodajesz do panelu **Watch** wyrażenie `s.nastepny`, a potem dwukrotnie klikasz „Step Over”. Panel Watch odświeża się po każdym kroku. Co wypisze program w ostatniej linii?

<details><summary>Odpowiedź</summary>

Wyrażenie Watch jest ewaluowane przy każdym zatrzymaniu: na breakpoincie w linii 9 zwraca `0`, po pierwszym kroku (pauza w linii 10) zwraca `1`. Drugi krok wykonuje `s.nastepny` w programie, który dostaje już `2`. Program wypisze `pierwszy odczyt w programie: 2`.

Tak wygląda to przez DAP (`evaluate` z `context: "watch"` przy każdej pauzie):

```text
pauza linia 9 watch s.nastepny = 0
[stdout] start
pauza linia 10 watch s.nastepny = 1
pauza linia 10 watch s.nastepny = 3
[stdout] pierwszy odczyt w programie: 2
```

Linia 10 zatrzymała się dwa razy: „Step Over” może zatrzymać się kilka razy w jednej linii, jeśli ta zawiera kilka wywołań (tu getter i interpolacja). Trzecia ewaluacja Watch dała `3`, bo program zdążył już odczytać `2`. Watch łatwiej przeoczyć niż panel Variables, bo ewaluuje wyrażenie **przy każdej pauzie**, a nie tylko przy rozwinięciu. Ustawienie `dart.evaluateGettersInDebugViews` nie ma tu znaczenia: jawnie wpisane wyrażenie jest zawsze wykonywane.

</details>

### Ćwiczenie 2: Flagi nie tam, gdzie trzeba (Znajdź błąd)

Konfiguracja ma uruchomić backend z asercjami, z limitem starej generacji 256 MB i z argumentem `--szybko` dla programu. Sesja nie startuje. Co jest źle?

```jsonc
{
  "name": "Backend",
  "type": "dart",
  "request": "launch",
  "program": "bin/backend.dart",
  "args": ["--enable-asserts", "--szybko"],
  "toolArgs": ["--old_gen_heap_size=256"]
}
```

<details><summary>Odpowiedź</summary>

Proces uruchamiany jest jako `dart (vmAdditionalArgs) run (toolArgs) program (args)`:

- `--old_gen_heap_size=256` ląduje w `toolArgs`, czyli po `dart run`. `dart run` go nie zna i kończy się błędem `Could not find an option named "--old_gen_heap_size".` (widać to w sekcji 2). To jest powód, dla którego sesja nie startuje.
- `--enable-asserts` w `args` trafia do `main(args)` jako zwykły napis. Asercje pozostają wyłączone, a program dostaje nieoczekiwany argument.

Poprawnie:

```jsonc
{
  "name": "Backend",
  "type": "dart",
  "request": "launch",
  "program": "bin/backend.dart",
  "args": ["--szybko"],
  "toolArgs": ["--enable-asserts"],
  "vmAdditionalArgs": ["--old_gen_heap_size=256"]
}
```

</details>

### Ćwiczenie 3: Breakpoint, który „zawiesza” program (Przepisz idiomatycznie)

Kolega ustawił w edytorze breakpoint warunkowy `kx == 3 && ky == 2` w linii 23 programu `kafelki.dart` uruchomionego dla obrazu 256×256 i twierdzi, że „debuger się zawiesił”. Wyjaśnij, co się dzieje, i zaproponuj rozwiązanie, które zatrzyma program w tym samym miejscu w ułamku sekundy.

<details><summary>Rozwiązanie referencyjne</summary>

Warunek liczy adapter DAP, a nie VM. VM zatrzymuje isolate przy każdym z 4096 przejść przez linię 23, a adapter za każdym razem ewaluuje wyrażenie i wznawia isolate. Zmierzony koszt to ok. 14,5 ms na trafienie, czyli ok. 59 s zamiast 0,02 s. Program nie jest zawieszony, tylko bardzo wolny.

Warunek trzeba przenieść do kodu:

```dart
import 'dart:developer';
import 'dart:io';

double jasnoscKafelka(List<int> piksele, int szer, int kx, int ky) {
  var suma = 0;
  for (var y = ky * 4; y < ky * 4 + 4; y++) {
    for (var x = kx * 4; x < kx * 4 + 4; x++) {
      suma += piksele[y * szer + x];
    }
  }
  return suma / 16;
}

void main(List<String> args) {
  final szer = int.parse(args.isEmpty ? '64' : args[0]);
  final tryb = Platform.environment['TRYB'] ?? 'brak';
  final piksele = List<int>.generate(szer * szer, (i) => (i * 7) % 256);
  var najjasniejszy = -1.0;
  var ile = 0;
  // Zatrzymuj się tylko pod debugerem, sterowane -DDEBUG_KAFEL=true.
  const zatrzymaj = bool.fromEnvironment('DEBUG_KAFEL');
  for (var ky = 0; ky < szer ~/ 4; ky++) {
    for (var kx = 0; kx < szer ~/ 4; kx++) {
      final j = jasnoscKafelka(piksele, szer, kx, ky);
      if (zatrzymaj) debugger(when: kx == 3 && ky == 2);
      ile++;
      if (j > najjasniejszy) najjasniejszy = j;
    }
  }
  print('tryb=$tryb, kafelków=$ile, max=$najjasniejszy');
}
// Oczekiwane wyjście:
// tryb=brak, kafelków=256, max=146.5
```

Pod debugerem z `"toolArgs": ["-DDEBUG_KAFEL=true"]` program zatrzymuje się raz (zmierzone: cały przebieg 256×256 trwał 0,62 s). Bez tej stałej `debugger` w ogóle nie jest wywoływany. To ważne, bo `debugger()` bez podłączonego debugera zatrzymuje isolate w JIT na zawsze (moduł 1.2). Stała `const` sprawia, że kompilator usuwa całą gałąź.

</details>

### Ćwiczenie 4: Konfiguracja dla backendu uruchamianego przez aplikację (Zadanie)

Aplikacja graficzna uruchamia twój backend poleceniem `dart run bin/backend.dart`. Przygotuj:

1. polecenie, którym aplikacja w trybie deweloperskim uruchomi backend tak, żeby czekał na debuger i zapisał adres VM Service do `build/vm.json`,
2. konfigurację `attach` w `launch.json`, która użyje tego pliku i po podłączeniu go usunie,
3. konfigurację `launch` dla testów w katalogu `test/`, używaną także przez CodeLens, z asercjami i bez limitu czasu testów.

<details><summary>Rozwiązanie referencyjne</summary>

1. Polecenie (flagi `--enable-vm-service`, `--pause-isolates-on-start` i `--write-service-info` przyjmuje `dart run`, zob. `dart help -v run`):

```console
$ dart run --enable-vm-service=0 --pause-isolates-on-start --write-service-info=build/vm.json bin/backend.dart
```

Port `0` oznacza losowy wolny port, a adres trafia do pliku. Bez `--observe` nie są włączone `--warn-on-pause-with-no-debugger` ani serwowanie DevTools, co wystarcza do pracy z edytorem.

2. i 3. `launch.json`:

```jsonc
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Podłącz do backendu",
      "type": "dart",
      "request": "attach",
      "vmServiceInfoFile": "${workspaceFolder}/build/vm.json",
      "deleteServiceInfoFile": true
    },
    {
      "name": "Testy (domyślne dla test/)",
      "type": "dart",
      "request": "launch",
      "program": "test/",
      "templateFor": "test",
      "toolArgs": ["--enable-asserts"],
      "args": ["--timeout=none"]
    }
  ]
}
```

Scenariusz z punktów 1 i 2 można przejść bez edytora: proces startuje z `--write-service-info=info.json` i `--pause-isolates-on-start`, a potem adapter wykonuje `attach` z `vmServiceInfoFile`. W takiej sesji adapter wznowił isolate, zatrzymał się na breakpoincie i doprowadził program do końca. Klucze `deleteServiceInfoFile` i `templateFor` pochodzą ze schematu Dart-Code 3.148.0, a ich działanie w edytorze opisujemy na podstawie tego schematu.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Debugowanie i wydajność w pigułce](../00-start/01-mapa-narzedzi.md) · **Następny moduł:** [Debugowanie z kodu i z wiersza poleceń](02-debugowanie-z-kodu-i-cli.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
