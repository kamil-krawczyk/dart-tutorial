---
id: "0.1"
title: "Debugowanie i wydajność w pigułce"
difficulty: "intermediate"
section: "00-start"
prerequisites:
  - "Isolate'y — prawdziwa równoległość"
  - "dart run — uruchamianie programów"
  - "dart compile — kompilacja"
---

# 0.1 Debugowanie i wydajność w pigułce

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Isolate'y](../../01-jezyk/08-async/04-isolates.md), [dart run](../../02-cli/03-uruchamianie-kompilacja/01-dart-run.md), [dart compile](../../02-cli/03-uruchamianie-kompilacja/02-dart-compile.md), [dart devtools](../../02-cli/06-narzedzia-deweloperskie/02-dart-info-devtools.md)
- **Cele nauki:**
  1. Zbudować mapę narzędzi diagnostycznych Darta: VM Service, DevTools, debuger edytora, `package:vm_service`, `dart:developer`, profilery systemowe.
  2. Wiedzieć, które narzędzie działa w JIT, a które w AOT, i dlaczego ma to znaczenie dla backendu aplikacji graficznej.
  3. Dobrać narzędzie do objawu: zły wynik, zawieszenie, awaria, powolność, rosnąca pamięć.
  4. Wiedzieć, gdzie w tej części szukać szczegółów.

> **Środowisko:** narzędzia z tej mapy, które nie są częścią Darta, pochodzą z trzech źródeł. Na macOS: Xcode Command Line Tools (`lldb`, `xcrun xctrace`, `sample`, `atos`, `nm`, `clang`). Doraźnie: `nix-shell -p <pakiet>` (np. `llvm` dla `llvm-symbolizer`, `flamegraph`, `zig`). Dla Linuksa: kontener Podman Linux arm64 (`perf`, `gdb`), do którego trafiają programy skompilowane na Macu przez `dart compile exe --target-os linux`. Szczegóły w [README](../../README.md#część-4-debugowanie-profilowanie-i-wydajność) (sekcja „Środowisko”) i w modułach [1.4](../01-debugowanie/04-debugowanie-aot.md) i [2.5](../02-profilowanie/05-profilery-natywne.md).

Backend aplikacji graficznej potrafi zepsuć się na wiele sposobów: liczy zły obraz, przestaje odpowiadać, znika z błędem pamięci albo po godzinie pracy zajmuje dwa razy więcej RAM niż na początku. Każdy z tych objawów wymaga innego narzędzia, a niektóre narzędzia w ogóle nie działają na programie, który trafił do użytkownika. Kto tego nie wie, traci czas na rzeczy, które nie mają prawa się udać: próbuje podłączyć debuger do skompilowanego pliku, profiluje w trybie deweloperskim kod, który w wydaniu zachowuje się inaczej, albo dokłada kolejne `print`, choć stan programu dałoby się po prostu obejrzeć.

Ten moduł nie uczy żadnego narzędzia do końca. Daje mapę, z której wynika, skąd narzędzia Darta biorą informacje o działającym programie, które z tych źródeł znikają po kompilacji i od czego zacząć przy konkretnym objawie. Warto ją mieć przed lekturą dalszych modułów, a potem wracać do niej wtedy, gdy coś się zepsuje i trzeba szybko wybrać pierwszy krok.

---

## Najważniejsze w jednej tabeli

Prawie wszystkie narzędzia Darta do debugowania i profilowania korzystają z jednego mechanizmu: **VM Service**, czyli protokołu JSON-RPC po WebSockecie, który udostępnia maszyna wirtualna w trybie JIT. Edytor, DevTools i twoje skrypty to tylko różni klienci tego protokołu. Plik wykonywalny AOT tej usługi nie ma, więc tam zostają narzędzia „z zewnątrz”: stosy, DWARF, profilery i debugery systemowe.

| Narzędzie | Co to jest | Działa w | Moduł |
|-----------|-----------|----------|-------|
| debuger edytora (Antigravity / VS Code + Dart-Code) | klient DAP → `dart debug-adapter` → VM Service | JIT | [1.1](../01-debugowanie/01-debuger-w-edytorze.md) |
| `dart:developer` | `debugger`, `log`, `postEvent`, `registerExtension`, `Timeline`, `UserTag` | JIT (część także AOT) | [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md), [2.3](../02-profilowanie/03-timeline.md) |
| flagi VM | `--observe`, `--pause-isolates-on-*`, `--timeline-*`, `--old_gen_heap_size`, ... | JIT; część w AOT przez `DART_VM_OPTIONS` | [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md), [1.4](../01-debugowanie/04-debugowanie-aot.md) |
| `package:vm_service` | biblioteka klienta VM Service: breakpointy, stosy, profil CPU, sterta | JIT | [1.3](../01-debugowanie/03-vm-service-programowo.md), [2.2](../02-profilowanie/02-profiler-cpu.md), [2.4](../02-profilowanie/04-pamiec-i-gc.md) |
| DevTools | aplikacja webowa: debuger, CPU profiler, Memory, Performance, Logging | JIT | [2.2](../02-profilowanie/02-profiler-cpu.md), [2.3](../02-profilowanie/03-timeline.md), [2.4](../02-profilowanie/04-pamiec-i-gc.md) |
| `benchmark_harness`, `Stopwatch` | pomiar czasu z rozgrzewką | JIT i AOT | [2.1](../02-profilowanie/01-rzetelny-pomiar.md) |
| `native_stack_traces` | dekodowanie stosów z AOT (`-S`) | AOT | [1.4](../01-debugowanie/04-debugowanie-aot.md) |
| `lldb`, `xctrace`/Instruments, `sample` (macOS); `gdb`, `perf` (Linux) | debugery i profilery systemowe | AOT; JIT bez nazw funkcji, chyba że z mapą symboli `perf` na Linuksie | [1.4](../01-debugowanie/04-debugowanie-aot.md), [2.5](../02-profilowanie/05-profilery-natywne.md) |
| IL i asembler (`--print-flow-graph-optimized`, `--disassemble-optimized`) | podgląd kodu wygenerowanego przez kompilator | JIT; AOT przez `gen_snapshot` | [3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md) |

Wynika z tego podział pracy: **logikę debugujesz w JIT, wydajność ostatecznie mierzysz w AOT**. Kod, który trafi do użytkownika jako plik wykonywalny, ma inny profil wydajności niż ten sam kod pod `dart run`. Moduły [2.1](../02-profilowanie/01-rzetelny-pomiar.md) i [3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md) pokazują to na liczbach.

---

## 1. Jeden protokół, wielu klientów

```text
                    ┌──────────── Antigravity / VS Code (DAP → dart debug-adapter)
                    ├──────────── DevTools (przeglądarka)
twój program ── VM Service ──┤
(dart run --observe) (DDS)   ├──────────── skrypt na package:vm_service
                    └──────────── curl (HTTP GET /metoda?parametry)
```

- **VM Service** włączasz flagą `--observe` lub `--enable-vm-service` (szczegóły i pułapki w [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md)), a także z kodu, przez `Service.controlWebServer`.
- **DDS** (*Dart Development Service*) to pośrednik, który `dart run` uruchamia przed usługą. Pozwala podłączyć kilku klientów naraz, np. edytor i DevTools.
- Usługa działa **osobno dla każdego isolate'u**: breakpointy, pauzy, stosy i rozszerzenia dotyczą konkretnego z nich. Debuger pokazuje każdy isolate jako osobny wątek ([1.1](../01-debugowanie/01-debuger-w-edytorze.md#6-wiele-isolateów)).

Znajomość tego układu pomaga ustalić, gdzie szukać przyczyny problemu. „Breakpoint warunkowy jest wolny” to właściwość adaptera DAP, a nie VM ([1.1](../01-debugowanie/01-debuger-w-edytorze.md#3-breakpointy-warunkowe-i-logpointy--kto-je-liczy)). „DevTools nie widzi programu” oznacza, że brakuje VM Service. „Profil AOT bez nazw funkcji” to sprawa symboli, a nie profilera.

---

## 2. JIT kontra AOT: co działa gdzie

Ten sam kod Darta działa w dwóch postaciach. W JIT maszyna wirtualna kompiluje go w trakcie działania i może przy tym odpowiadać na pytania o jego stan. W AOT dostajesz gotowy kod maszynowy, który startuje szybciej, ale większości tych pytań nie przyjmuje. Błąd zgłoszony przez użytkownika dotyczy zwykle tej drugiej postaci, a wygodne narzędzia działają w pierwszej, więc trzeba wiedzieć, gdzie dokładnie przebiega granica.

Poniższy program sprawdza, czy działa jako AOT, czy ma VM Service i czy działają asercje. Uruchomimy go w różnych trybach:

```dart
import 'dart:developer';
import 'dart:io';

Future<void> main() async {
  const product = bool.fromEnvironment('dart.vm.product');
  final aot = NativeRuntime.buildId != null;
  final usluga = (await Service.getInfo()).serverUri;
  var asercje = false;
  assert(asercje = true);
  print('tryb: ${aot ? 'AOT' : 'JIT'}, dart.vm.product=$product');
  print('VM Service: ${usluga ?? 'wyłączone'}');
  print('asercje: $asercje, rdzenie: ${Platform.numberOfProcessors}');
}
// Przykładowe wyjście (zależy od maszyny):
// tryb: JIT, dart.vm.product=false
// VM Service: wyłączone
// asercje: false, rdzenie: 6
```

```console
$ dart run --observe=0 bin/tryb.dart
The Dart VM service is listening on http://127.0.0.1:<PORT>/<TOKEN>=/
tryb: JIT, dart.vm.product=false
VM Service: http://127.0.0.1:<PORT>/<TOKEN>=/
asercje: false, rdzenie: 6
vm-service: isolate(619269017735927)  'main' has no debugger attached and is paused at exit.  Connect to the Dart VM service at http://127.0.0.1:<PORT>/<TOKEN>=/ to debug.
$ dart compile exe bin/tryb.dart -o tryb_exe && ./tryb_exe
Generated: /sciezka/tryb_exe
tryb: AOT, dart.vm.product=true
VM Service: wyłączone
asercje: false, rdzenie: 6
```

Zestawienie (szczegóły do każdego wiersza są w modułach, do których prowadzą linki):

| Możliwość | `dart run` | `dart run --observe` | AOT (`dart compile exe`) |
|-----------|-----------|----------------------|--------------------------|
| breakpointy, krokowanie, ewaluacja | — | tak | **nie** |
| `debugger()` | zatrzymuje isolate bez komunikatu; bez VM Service nie ma jak go wznowić | pauza + ostrzeżenie | no-op |
| `log`, `postEvent`, rozszerzenia serwisu | bez odbiorcy | tak | bez odbiorcy |
| profiler CPU (próbkowanie VM) | — | tak (DevTools, `getCpuSamples`) | przez `NativeRuntime.streamTimelineTo` lub profiler systemowy ([2.3](../02-profilowanie/03-timeline.md), [2.5](../02-profilowanie/05-profilery-natywne.md)) |
| zrzut sterty, ścieżki zatrzymania | `NativeRuntime.writeHeapSnapshotToFile` | tak | **nie** (`UnsupportedError`) |
| `Timeline` | z `--timeline-streams` | tak | z flagami przez `DART_VM_OPTIONS` |
| stos wyjątku | pełny (z kolumnami) | pełny | bez kolumn i ramek inline'owanych, z `-S` niesymboliczny |
| szybkość „gorącego” kodu | po rozgrzewce JIT | jak JIT, ale z usługą | od razu, często inna niż JIT |
| profilery systemowe (`xctrace`, `perf`) | kod JIT bez symboli; na Linuksie `dart --generate-perf-events-symbols plik.dart` daje mapę dla `perf` | jw. | widzą kod AOT, nazwy Darta z pliku `-S`; szczegóły w [2.5](../02-profilowanie/05-profilery-natywne.md) |

> **W aplikacji graficznej:** backend obliczeniowy uruchamiany przez aplikację graficzną (proces potomny, potok stdin/stdout, porty) warto przygotować od początku na oba tryby. W trybie deweloperskim aplikacja uruchamia `dart run --enable-vm-service=0 --write-service-info=<plik> backend.dart`, więc możesz się podłączyć w dowolnej chwili ([1.1](../01-debugowanie/01-debuger-w-edytorze.md#podłączanie-się-do-działającego-procesu-attach)). W wydaniu uruchamia plik AOT i zbiera jego stderr, a do tego archiwizujesz pliki `.debug` ([1.4](../01-debugowanie/04-debugowanie-aot.md)).

---

## 3. Od objawu do narzędzia

Zaczynając od objawu, nie trzeba pamiętać, co potrafi każde narzędzie z osobna. Tabela podaje pierwszy krok, czyli ten, który najtaniej zawęża przyczynę. Jeśli nic nie wyjaśni, przechodzisz do narzędzia droższego w użyciu.

| Objaw | Pierwszy krok | Gdzie szczegóły |
|-------|---------------|-----------------|
| zły wynik obliczeń | breakpoint w edytorze, Watch; w gorącej pętli `debugger(when: ...)` | [1.1](../01-debugowanie/01-debuger-w-edytorze.md) |
| wyjątek gdzieś głęboko w kodzie async | stos z `<asynchronous suspension>`, `Chain.capture` | [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md#5-stosy-asynchroniczne) |
| awaria trudna do odtworzenia | `--pause-isolates-on-unhandled-exceptions` + `attach`, strażnik wyjątków | [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md), [1.3](../01-debugowanie/03-vm-service-programowo.md#ćwiczenie-4-strażnik-wyjątków-zadanie) |
| „zawiesiło się” | zrzut stosów wszystkich isolate'ów przez `vm_service` | [1.3](../01-debugowanie/03-vm-service-programowo.md#3-zrzut-stosów-zawieszonego-procesu) |
| awaria w pliku AOT | stos + `build_id`, `native_stack_traces decode` | [1.4](../01-debugowanie/04-debugowanie-aot.md) |
| `Segmentation fault` w FFI | raport `===== CRASH =====`, `lldb --batch` / `gdb --batch` | [1.4](../01-debugowanie/04-debugowanie-aot.md#4-awaria-w-kodzie-natywnym-ffi) |
| „jest wolno” | najpierw rzetelny pomiar, potem profil CPU | [2.1](../02-profilowanie/01-rzetelny-pomiar.md), [2.2](../02-profilowanie/02-profiler-cpu.md) |
| przycięcia, nierówne klatki | timeline: zdarzenia, GC, przepływy między isolate'ami | [2.3](../02-profilowanie/03-timeline.md) |
| rosnąca pamięć | profil alokacji, diff zrzutów sterty, ścieżki zatrzymania | [2.4](../02-profilowanie/04-pamiec-i-gc.md) |
| wolno tylko w AOT | profiler systemowy na pliku wykonywalnym | [2.5](../02-profilowanie/05-profilery-natywne.md) |
| hot spot znaleziony, co dalej | model wykonania VM, pragmy, IL i asembler | [3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md), [3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md) |
| dużo alokacji w pętli | typowane listy, SoA, unikanie domknięć i iteratorów | [3.3](../03-wydajnosc/03-struktury-danych.md) |
| obliczenia na pikselach i wektorach | `Float32x4`, `Int32x4` | [3.4](../03-wydajnosc/04-simd.md) |
| równoległość nie przyspiesza | koszt kopiowania, `TransferableTypedData`, granulacja | [3.5](../03-wydajnosc/05-wspolbieznosc.md) |

Cały proces (pomiar → profil → hipoteza → poprawka → ponowny pomiar → AOT → test regresji) przechodzi od początku do końca [projekt końcowy 4.1](../04-projekt/01-projekt-koncowy.md).

---

## 4. Jak korzystać z tej części

- Przykłady i wyniki pochodzą z **Dart SDK 3.14.2** (macOS arm64, Apple A18 Pro: 2 rdzenie wydajnościowe + 4 energooszczędne, 8 GB RAM). Części linuksowe uruchomiono w kontenerze Podman Linux arm64 (opis w [README](../../README.md#część-4-debugowanie-profilowanie-i-wydajność), sekcja „Środowisko”). Pakiety: `vm_service ^15.4.0`, `benchmark_harness ^2.4.0`, `stack_trace ^1.12.2`, `native_stack_traces ^0.7.2`.
- `// Oczekiwane wyjście:` oznacza dokładny wynik. `// Przykładowe wyjście (zależy od maszyny):` oznacza wynik z prawdziwego uruchomienia na maszynie opisanej wyżej: czasy, adresy, liczby próbek.
- Wnioski o wydajności opieraj na **stosunkach** czasów, a nie na wartościach bezwzględnych. Twoja maszyna będzie inna.
- Opisy interfejsów graficznych (edytor, DevTools) pochodzą z dokumentacji i są oznaczone. Zachowanie, które za nimi stoi, pokazujemy na prawdziwych sesjach protokołów DAP i VM Service.

---

## Podsumowanie

1. Edytor, DevTools i skrypty to klienci jednego protokołu: VM Service. Włączają go `--observe`/`--enable-vm-service` (lub `Service.controlWebServer` w JIT).
2. VM Service istnieje tylko w JIT. W AOT zostają stosy (`-S` + `native_stack_traces`), `DART_VM_OPTIONS`, timeline do pliku i narzędzia systemowe.
3. Logikę debuguj w JIT. Wydajność potwierdzaj w AOT, bo ten sam kod potrafi zachowywać się inaczej.
4. Tryb rozpoznasz po `NativeRuntime.buildId != null` (AOT) i `bool.fromEnvironment('dart.vm.product')`.
5. Dobieraj narzędzie do objawu (tabela w sekcji 3) i zaczynaj od najtańszego: stos, log, potem debuger, na końcu profiler.

---

## Ćwiczenia

### Ćwiczenie 1: Dwa uruchomienia (Przewidź wynik)

Program `bin/tryb.dart` z sekcji 2 uruchamiasz poleceniami `dart run --enable-asserts bin/tryb.dart` oraz `dart compile exe --enable-asserts bin/tryb.dart -o t && ./t`. Co wypisze każde z nich (pomiń liczbę rdzeni)?

<details><summary>Odpowiedź</summary>

```console
$ dart run --enable-asserts bin/tryb.dart
tryb: JIT, dart.vm.product=false
VM Service: wyłączone
asercje: true, rdzenie: 6
```

W drugim przypadku: `tryb: AOT, dart.vm.product=true`, `VM Service: wyłączone`, `asercje: true`. Asercje w AOT działają, jeśli włączono je przy kompilacji ([1.4, ćwiczenie 1](../01-debugowanie/04-debugowanie-aot.md#ćwiczenie-1-asercje-w-pliku-wykonywalnym-przewidź-wynik)). `--enable-asserts` nie włącza VM Service: do tego służą `--observe` i `--enable-vm-service`, a w AOT usługi nie ma wcale.

</details>

### Ćwiczenie 2: DevTools dla pliku wykonywalnego (Znajdź błąd)

Kolega chce sprawdzić profil CPU wersji produkcyjnej i uruchamia:

```console
$ dart compile exe bin/backend.dart -o backend
$ ./backend --observe
```

Potem czeka na adres DevTools, który się nie pojawia. Co jest nie tak i co może zrobić zamiast tego?

<details><summary>Odpowiedź</summary>

W pliku AOT wszystko po nazwie programu trafia do `main(args)`, więc `--observe` to dla programu zwykły argument (pokazuje to [1.4](../01-debugowanie/04-debugowanie-aot.md#1-czego-nie-ma-w-aot-i-co-zostaje): `args: [--observe, --enable-vm-service]`). Nawet przez `DART_VM_OPTIONS=--enable-vm-service` nie da się włączyć usługi: wersja product zwraca `Unrecognized flags: enable_vm_service`. AOT nie ma VM Service.

Zamiast tego:

- profiler systemowy na pliku wykonywalnym (`xctrace`/Instruments, `sample`, na Linuksie `perf`), opisany w [2.5](../02-profilowanie/05-profilery-natywne.md),
- zapis timeline'u do pliku (`NativeRuntime.streamTimelineTo`, flagi `--timeline-recorder`/`--timeline-streams` przez `DART_VM_OPTIONS`), opisany w [2.3](../02-profilowanie/03-timeline.md),
- profil w JIT z `--observe`, z zastrzeżeniem, że JIT ma inny profil wydajności niż AOT ([3.1](../03-wydajnosc/01-jak-vm-wykonuje-kod.md)).

</details>

### Ćwiczenie 3: Wykrywanie AOT (Przepisz idiomatycznie)

Backend wykrywa, czy działa jako plik AOT, po nazwie pliku wykonywalnego. Przepisz to na sposób, który nie zależy od nazw plików, i pokaż przypadek, w którym stara wersja się myli.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:developer';
import 'dart:io';

/// Kruche: zależy od nazwy pliku wykonywalnego.
bool czyAotKruche() => !Platform.resolvedExecutable.endsWith('dart') &&
    !Platform.resolvedExecutable.endsWith('dartvm');

/// Pewne: build_id istnieje tylko w programie AOT.
bool czyAot() => NativeRuntime.buildId != null;

void main() {
  print('resolvedExecutable: ${Platform.resolvedExecutable.split('/').last}');
  print('kruche: ${czyAotKruche()}, pewne: ${czyAot()}');
}
// Oczekiwane wyjście:
// resolvedExecutable: dart
// kruche: false, pewne: false
```

Stara wersja myli się, gdy plik wykonywalny nazywa się `dart`:

```console
$ dart compile exe bin/ex3t.dart -o dart && ./dart
resolvedExecutable: dart
kruche: false, pewne: true
```

Wersja „krucha” uznała program AOT za JIT. `NativeRuntime.buildId` (od Darta 3.1) nie zależy od nazw. Alternatywą jest stała `bool.fromEnvironment('dart.vm.product')`, którą kompilator zamienia na wartość, więc nieużywana gałąź znika z programu. Ciekawostka: pod `dart run` proces to w rzeczywistości `dartvm` (widać w `ps`, [1.1](../01-debugowanie/01-debuger-w-edytorze.md#1-trzy-warstwy-edytor-adapter-vm)), ale `Platform.resolvedExecutable` i tak zwraca ścieżkę do `dart`, bo VM dostaje ją flagą `--resolved_executable_name`.

</details>

### Ćwiczenie 4: Plan diagnozy (Zadanie)

Dla każdego zgłoszenia wskaż pierwsze narzędzie, tryb uruchomienia (JIT/AOT, flagi) i moduł tej części:

1. „Po godzinie pracy backend zajmuje 3 GB RAM.”
2. „Raz na kilka dni backend u klienta kończy się `RangeError`; mamy tylko log stderr.”
3. „Rasteryzacja klatki trwa 40 ms zamiast 10 ms, ale tylko w wersji wydanej.”
4. „Worker liczący siatki przestaje odpowiadać, main działa.”

<details><summary>Rozwiązanie referencyjne</summary>

1. **Pamięć**: JIT z `--observe`, a następnie DevTools Memory albo programowo `getAllocationProfile`, dwa zrzuty sterty, diff i `getRetainingPath` dla rosnącej klasy. Moduł [2.4](../02-profilowanie/04-pamiec-i-gc.md). Doraźny limit `--old_gen_heap_size` sprawi, że błąd pojawi się szybciej i powtarzalnie.
2. **Awaria AOT**: stos z stderr + `build_id` → odpowiedni plik `.debug` z archiwum → `native_stack_traces decode translate`. Potem odtworzenie w JIT na danych z raportu, z `--pause-isolates-on-unhandled-exceptions`. Moduły [1.4](../01-debugowanie/04-debugowanie-aot.md), [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md).
3. **Wydajność AOT**: najpierw powtarzalny benchmark w AOT ([2.1](../02-profilowanie/01-rzetelny-pomiar.md)), potem profiler systemowy na pliku wykonywalnym ([2.5](../02-profilowanie/05-profilery-natywne.md)). Gdy hot spot jest znany, przyczynę pomogą zrozumieć IL i asembler ([3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md)).
4. **Zawieszenie**: zrzut stosów wszystkich isolate'ów przez `vm_service` (`pause` + `getStack`), a następnie `evaluateInFrame` na zmiennych pętli ([1.3](../01-debugowanie/03-vm-service-programowo.md#3-zrzut-stosów-zawieszonego-procesu)). Warunek: backend działa z `--enable-vm-service`, dlatego w trybie deweloperskim warto uruchamiać go z tą flagą od razu.

</details>

<!-- nawigacja -->

---

**Poprzednia część:** [3. Backend dla aplikacji Flutter](../../03-backend/10-next/01-co-dalej.md) · **Następny moduł:** [Debuger w edytorze (Antigravity / VS Code)](../01-debugowanie/01-debuger-w-edytorze.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
