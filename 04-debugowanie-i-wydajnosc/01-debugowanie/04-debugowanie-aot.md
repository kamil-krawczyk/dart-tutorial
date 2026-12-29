---
id: "1.4"
title: "Debugowanie programów AOT"
difficulty: "advanced"
section: "01-debugowanie"
prerequisites:
  - "Programowe sterowanie VM: package:vm_service"
  - "dart compile — kompilacja"
---

# 1.4 Debugowanie programów AOT

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Programowe sterowanie VM](03-vm-service-programowo.md), [dart compile](../../02-cli/03-uruchamianie-kompilacja/02-dart-compile.md), [dart:ffi w skrócie](../../01-jezyk/10-standard-library/06-dart-math-typed.md#7-dartffi-w-skrócie)
- **Cele nauki:**
  1. Wiedzieć, których narzędzi z modułów 1.1–1.3 brakuje w pliku wykonywalnym AOT i czym je zastąpić.
  2. Czytać stosy z programu AOT, oddzielać informacje debugowe (`-S`) i odtwarzać z nich stos symboliczny przez `package:native_stack_traces`.
  3. Wiązać raport awarii z konkretną kompilacją przez `NativeRuntime.buildId`.
  4. Diagnozować awarię w kodzie natywnym (FFI) przez komunikat `===== CRASH =====` i debuger natywny: `lldb` na macOS, `gdb` na Linuksie.

> **Środowisko:** macOS: `clang` i `lldb` z Xcode Command Line Tools, pakiet `native_stack_traces`. Linux: programy kompilowane na Macu przez `dart compile exe --target-os linux --target-arch arm64`, biblioteka C przez `zig cc` z `nix-shell -p zig`. Uruchamiane są w kontenerze Podman Linux arm64 (`debian:bookworm`, a dla `gdb` obraz `localhost/perf-bookworm` z modułu [2.5](../02-profilowanie/05-profilery-natywne.md#program-i-kontener)). Dekodowanie stosów z Linuksa odbywa się na Macu.

---

Zgłoszenie od użytkownika brzmi: „program się zamknął”. W najlepszym razie dołączony jest tekst z konsoli, a w nim nazwy funkcji bez numerów linii albo same adresy. Nie można podłączyć debugera, nie można włączyć `--observe`, a u ciebie wszystko działa. O tym, czy z takiego raportu da się coś odczytać, decyduje to, co zrobiono przed wydaniem: czy zachowano informacje debugowe i czy program zapisał, z której kompilacji pochodzi.

Są przy tym dwa różne rodzaje awarii. Błąd w kodzie Darta kończy się wyjątkiem ze stosem. Błąd w bibliotece C wywołanej przez FFI zabija cały proces sygnałem, zanim jakikolwiek `catch` zdąży zareagować, i wymaga debugera systemowego. Moduł przechodzi przez oba: co zostaje w pliku AOT, jak czytać jego stosy, jak przechowywać symbole osobno i dopasować je do raportu oraz jak diagnozować awarię natywną na macOS i Linuksie.

Plik wykonywalny z `dart compile exe` zawiera skompilowany kod maszynowy i środowisko uruchomieniowe w wersji *product*. **Nie ma** w nim VM Service, kompilatora JIT ani ewaluacji wyrażeń. Debuger się do niego nie podłączy. Zostają stosy wywołań, informacje DWARF i debugery natywne.

---

## 1. Czego nie ma w AOT i co zostaje

Na produkcji backend działa zwykle jako plik AOT, a tam nie wszystkie nawyki z pracy w edytorze się sprawdzają. Lepiej wiedzieć to przed awarią niż w jej trakcie.

Mały program sprawdza, co z narzędzi diagnostycznych jest dostępne w bieżącym trybie:

<!-- plik: aot/argi.dart -->
```dart
import 'dart:developer';

Future<void> main(List<String> args) async {
  print('args: $args');
  final info = await Service.getInfo();
  print('VM Service: ${info.serverUri}');
  try {
    NativeRuntime.writeHeapSnapshotToFile('x.heap');
    print('heap snapshot OK');
  } catch (e) {
    print('writeHeapSnapshotToFile: ${e.runtimeType}');
  }
}
// Przykładowe wyjście (JIT, `dart run aot/argi.dart`):
// args: []
// VM Service: null
// heap snapshot OK
```

W JIT bez `--observe` usługa jest wyłączona (`null`), ale zrzut sterty działa. Ten sam program skompilowany AOT:

```console
$ dart compile exe aot/argi.dart -o aot/argi
$ ./aot/argi --observe --enable-vm-service
args: [--observe, --enable-vm-service]
VM Service: null
writeHeapSnapshotToFile: UnsupportedError
$ DART_VM_OPTIONS=--enable-vm-service ./aot/argi
Setting VM flags failed: Unrecognized flags: enable_vm_service
```

Flag VM nie da się już podać w wierszu poleceń, bo wszystko po nazwie programu trafia do `main`. Środowisko uruchomieniowe AOT czyta je ze zmiennej **`DART_VM_OPTIONS`**, ale z kilkoma zastrzeżeniami:

```console
$ DART_VM_OPTIONS="--old_gen_heap_size=256 --print-flags" ./aot/argi 2>&1 | head -1
Ignoring flag: 256 --print-flags is an invalid value for flag old_gen_heap_size
$ DART_VM_OPTIONS="--old_gen_heap_size=256,--print-flags" ./aot/argi 2>&1 | grep old_gen_heap_size:
old_gen_heap_size: 256 (Max size of old gen heap size in MB, or 0 for unlimited,e.g: --old_gen_heap_size=1024 allows up to 1024MB old gen heap)
$ DART_VM_OPTIONS=--enable-asserts ./aot/asercje
args: []
asercje włączone: false
```

- Kilka flag rozdziela się **przecinkiem**, nie spacją.
- Flagi czysto deweloperskie (`--enable-vm-service`) są w wersji product nierozpoznane, a próba ich użycia kończy się błędem.
- Flagi zmieniające **kompilację** nie działają po fakcie. Kod jest już skompilowany, więc `--enable-asserts` zostaje przyjęte bez błędu, ale asercji nie włącza. Asercje w AOT włączasz przy kompilacji: `dart compile exe --enable-asserts`.
- Flagi środowiska uruchomieniowego (sterta, GC, profiler, timeline) działają. Korzystają z tego moduły [2.3](../02-profilowanie/03-timeline.md) i [2.5](../02-profilowanie/05-profilery-natywne.md).

> **W aplikacji graficznej:** w JIT debugujesz logikę, w AOT diagnozujesz **objawy**: stos, dane wejściowe i log. Błąd z produkcji (AOT) odtwórz w JIT na tych samych danych wejściowych i dopiero tam podłącz debuger. Dlatego backend powinien umieć zapisać dane wejściowe, które spowodowały awarię. Jeśli mogą zawierać dane użytkownika, zapis powinien wymagać jego zgody.

---

## 2. Stosy w AOT: symbole, inlining, brak kolumn

Po błędzie u użytkownika ślad stosu z logu bywa jedyną wskazówką. Trzeba więc wiedzieć, czym różni się od tego, który widać podczas pracy w JIT, i czego w nim nie szukać.

Program z błędem w parserze wierzchołków OBJ:

<!-- plik: aot/parser.dart -->
<!-- exit -->
```dart
import 'dart:developer';

class Wierzcholek {
  final double x, y, z;
  Wierzcholek(this.x, this.y, this.z);
}

@pragma('vm:never-inline')
Wierzcholek parsujWierzcholek(String linia) {
  final p = linia.split(' ');
  return Wierzcholek(double.parse(p[1]), double.parse(p[2]), double.parse(p[3]));
}

@pragma('vm:never-inline')
List<Wierzcholek> parsujObj(List<String> linie) =>
    [for (final l in linie) if (l.startsWith('v ')) parsujWierzcholek(l)];

void main() {
  print('buildId: ${NativeRuntime.buildId}');
  final w = parsujObj(['v 0 0 0', 'v 1 0 0', 'v 1 1']); // brak współrzędnej z
  print(w.length);
}
// Przykładowe wyjście (JIT, ścieżki skrócone do /sciezka):
// buildId: null
// Unhandled exception:
// RangeError (length): Invalid value: Not in inclusive range 0..2: 3
// #0      List.[] (dart:core-patch/growable_array.dart)
// #1      parsujWierzcholek (file:///sciezka/aot/parser.dart:11:76)
// #2      parsujObj (file:///sciezka/aot/parser.dart:16:53)
// #3      main (file:///sciezka/aot/parser.dart:20:13)
// #4      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:313:19)
// #5      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
```

`@pragma('vm:never-inline')` jest tu tylko po to, żeby obie funkcje były widoczne na stosie w AOT. Bez tej pragmy kompilator AOT wkleiłby je w miejsce wywołania. Ten sam program po `dart compile exe`:

```console
$ dart compile exe aot/parser.dart -o aot/parser
$ ./aot/parser
buildId: 898d31537ad9e2975ca3bf6456faa364
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
#0      parsujWierzcholek (file:///sciezka/aot/parser.dart)
#1      parsujObj (file:///sciezka/aot/parser.dart:16)
#2      main (file:///sciezka/aot/parser.dart:20)
#3      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:313)
#4      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192)
```

Różnice względem JIT:

1. Ramki `List.[]` **nie ma**. Operator został wklejony w `parsujWierzcholek`, a stos zapisany w samym programie nie odtwarza ramek inline'owanych.
2. `parsujWierzcholek` nie ma numeru linii. Miejsce błędu leży w kodzie wklejonej funkcji, a tablica linii zapisana w programie nie opisuje go z perspektywy wywołującego (tak wynika z obserwacji; DWARF z sekcji 3 też nie odzyskał tej linii).
3. Brak kolumn: AOT przechowuje w pliku wykonywalnym tylko numery linii.
4. `buildId` ma wartość, bo to kompilacja AOT.

> **Pułapka:** w AOT linia z ramki `#0` nie musi być miejscem błędu. Przy wklejonych funkcjach to tylko funkcja, *w której* nastąpił błąd. Tu widać `parsujWierzcholek` bez linii, a błąd jest w indeksowaniu listy `p[3]`. Więcej ramek odzyskasz z informacji DWARF (sekcja 3).

---

## 3. `-S`: informacje debugowe osobno, stos do zdekodowania

`dart compile exe -S <plik>` (`--save-debugging-info`) zapisuje informacje debugowe (DWARF) do osobnego pliku i usuwa je z pliku wykonywalnego. Klient dostaje mniejszy program bez nazw, a ty zachowujesz plik `.debug` do dekodowania stosów.

```console
$ dart compile exe -S aot/parser.debug aot/parser.dart -o aot/parser_s
Generated: /sciezka/aot/parser_s
$ stat -f "%z %N" aot/parser aot/parser_s aot/parser.debug
5715664 aot/parser
5502256 aot/parser_s
313203 aot/parser.debug
$ file aot/parser.debug
aot/parser.debug: Mach-O 64-bit dSYM companion file arm64
$ ./aot/parser_s 2> aot/stos.txt; cat aot/stos.txt
buildId: e48b66fd67e41410506cc536776a4f92
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 41112, tid: 8642073344, name Dart_Initialize
os: macos arch: arm64 comp: no sim: no
build_id: 'e48b66fd67e41410506cc536776a4f92'
isolate_dso_base: 100f18000, vm_dso_base: 0
isolate_instructions: 100f1c000, vm_instructions: 0
    #00 abs 0000000100f4e98f virt 000000000003698f _kDartSnapshotText+0x3298f
    #01 abs 0000000100f4e7c3 virt 00000000000367c3 _kDartSnapshotText+0x327c3
    #02 abs 0000000100f4e6ef virt 00000000000366ef _kDartSnapshotText+0x326ef
    #03 abs 0000000100f4f277 virt 0000000000037277 _kDartSnapshotText+0x33277
    #04 abs 0000000100f5855f virt 000000000004055f _kDartSnapshotText+0x3c55f
    #05 abs 0000000100f4f6a7 virt 00000000000376a7 _kDartSnapshotText+0x336a7
    #06 abs 0000000100f57f2f virt 000000000003ff2f _kDartSnapshotText+0x3bf2f
    #07 abs 0000000100f50f9f virt 0000000000038f9f _kDartSnapshotText+0x34f9f
```

Na macOS plik `.debug` to towarzyszący plik dSYM. Stos jest teraz **niesymboliczny**: zawiera adresy względne (`virt`) i `build_id`, czyli odcisk tej konkretnej kompilacji. Odczytanie go wymaga pakietu `native_stack_traces` (`native_stack_traces: ^0.7.2` jako zależność albo `dart pub global activate native_stack_traces`):

```console
$ dart run native_stack_traces:decode translate -d aot/parser.debug -i aot/stos.txt
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 41112, tid: 8642073344, name Dart_Initialize
os: macos arch: arm64 comp: no sim: no
build_id: 'e48b66fd67e41410506cc536776a4f92'
isolate_dso_base: 100f18000, vm_dso_base: 0
isolate_instructions: 100f1c000, vm_instructions: 0
#0      parsujWierzcholek (file:///sciezka/aot/parser.dart)
#1      parsujObj (file:///sciezka/aot/parser.dart:16:53)
#2      main (file:///sciezka/aot/parser.dart:20:13)
#3      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:313:19)
#4      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
```

(Linię `buildId: ...` program wypisał na stdout, więc nie trafiła do `stos.txt`.)

Zdekodowany stos ma **kolumny** (`16:53`), których nie było w stosie symbolicznym z sekcji 2. DWARF zawiera pełną tablicę linii. Opcja `-v` pokazuje też ramki wewnętrzne (np. `_Closure.call`). Podkomendy `decode`:

| Polecenie | Do czego |
|-----------|----------|
| `decode translate -d plik.debug [-i wejście] [-o wyjście] [-v]` | zamienia stos niesymboliczny w symboliczny, resztę tekstu przepisuje bez zmian |
| `decode find -d plik.debug -l <PC>` | pojedynczy adres → funkcja, plik i linia |
| `decode dump plik.debug` | zrzut nagłówków i informacji o pliku debug |

### Program dla Linuksa: ten sam przepis

Backend często trafia też na Linuksa. Kompilacja skrośna z Maca i `-S` działają tak samo. Plik `.debug` jest wtedy plikiem ELF:

```console
$ dart compile exe --target-os linux --target-arch arm64 -S aot/parser_linux.debug aot/parser.dart -o aot/parser_linux_s
Generated: /sciezka/aot/parser_linux_s
$ file aot/parser_linux.debug
aot/parser_linux.debug: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[md5/uuid]=fd0d196f086bc6cec8982ec49d60e113, with debug_info, not stripped
```

Program uruchomiony w kontenerze Linux arm64 (Podman, `debian:bookworm`):

```console
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm \
    sh -c './aot/parser_linux_s 2> aot/stos_linux.txt'
buildId: fd0d196f086bc6cec8982ec49d60e113
$ cat aot/stos_linux.txt
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 5, tid: 281473512509472, name Dart_Initialize
os: linux arch: arm64 comp: no sim: no
build_id: 'fd0d196f086bc6cec8982ec49d60e113'
isolate_dso_base: ffffa886f000, vm_dso_base: 0
isolate_instructions: ffffa88af000, vm_instructions: 0
    #00 abs 0000ffffa88e198f virt 000000000007298f _kDartSnapshotText+0x3298f
    #01 abs 0000ffffa88e17c3 virt 00000000000727c3 _kDartSnapshotText+0x327c3
    #02 abs 0000ffffa88e16ef virt 00000000000726ef _kDartSnapshotText+0x326ef
    #03 abs 0000ffffa88e2277 virt 0000000000073277 _kDartSnapshotText+0x33277
    #04 abs 0000ffffa88eb55b virt 000000000007c55b _kDartSnapshotText+0x3c55b
    #05 abs 0000ffffa88e26a7 virt 00000000000736a7 _kDartSnapshotText+0x336a7
    #06 abs 0000ffffa88eaf2b virt 000000000007bf2b _kDartSnapshotText+0x3bf2b
    #07 abs 0000ffffa88e3f9f virt 0000000000074f9f _kDartSnapshotText+0x34f9f
```

Dekodowanie robisz na Macu, tym samym poleceniem co wcześniej:

```console
$ dart run native_stack_traces:decode translate -d aot/parser_linux.debug -i aot/stos_linux.txt
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 5, tid: 281473512509472, name Dart_Initialize
os: linux arch: arm64 comp: no sim: no
build_id: 'fd0d196f086bc6cec8982ec49d60e113'
isolate_dso_base: ffffa886f000, vm_dso_base: 0
isolate_instructions: ffffa88af000, vm_instructions: 0
#0      parsujWierzcholek (file:///sciezka/aot/parser.dart)
#1      parsujObj (file:///sciezka/aot/parser.dart:16:53)
#2      main (file:///sciezka/aot/parser.dart:20:13)
#3      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:313:19)
#4      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
```

Wynik jest identyczny jak dla macOS. Kilka obserwacji:

- Przesunięcia względem `_kDartSnapshotText` są takie same jak na macOS (`+0x3298f`, `+0x327c3`…), bo kod generuje ten sam kompilator dla tej samej architektury. Różni się adres `virt`: w ELF kod zaczyna się pod `0x40000`, w Mach-O pod `0x4000`. Do dekodowania potrzebny jest więc plik `.debug` dla właściwego systemu, a nie tylko architektury.
- `build_id` jest wpisany do pliku ELF jako `BuildID[md5/uuid]`. `file` pokazuje go bez uruchamiania programu.
- Kompilacja dla Linuksa też jest deterministyczna: druga kompilacja dała bajt w bajt ten sam plik (`cmp`).
- Ścieżki w stosie to ścieżki z maszyny, na której kompilowano (`file:///sciezka/...` z Maca), a nie z kontenera.
- Nieobsłużony wyjątek kończy program kodem wyjścia `255`, tak samo na obu systemach.

### `build_id` — który plik `.debug` pasuje do stosu

`build_id` to skrót zawartości skompilowanego programu. Ma dwie przydatne cechy:

- Jest **deterministyczny**: ponowna kompilacja tego samego źródła tym samym SDK dała ten sam `e48b66fd...`.
- Każda zmiana kodu zmienia `build_id`. Program może go odczytać w czasie działania (`NativeRuntime.buildId`) i dołączyć do raportu.

`decode translate` **nie sprawdza** zgodności `build_id` stosu i pliku `.debug`. Skutki pokazuje ćwiczenie 2. Archiwizuj pliki `.debug` pod nazwą `<build_id>.debug` (ćwiczenie 4).

### Zaciemnianie nazw (*obfuscation*)

`dart compile exe` nie ma w `--help` opcji zaciemniania, ale przekazuje opcje do generatora snapshotu przez **ukrytą** opcję `--extra-gen-snapshot-options`:

```console
$ dart compile exe --extra-gen-snapshot-options=--obfuscate --extra-gen-snapshot-options=--save-obfuscation-map=aot/mapa.json aot/parser.dart -o aot/parser_obf
Generated: /sciezka/aot/parser_obf
$ ./aot/parser_obf 2>&1 | head -5
buildId: 36d1683f8db6a977c42b276609e6205a
Unhandled exception:
RangeError (length): Invalid value: Not in inclusive range 0..2: 3
#0      xG (vP)
#1      zG (vP:16)
```

`mapa.json` to płaska lista JSON par `[oryginał, zaciemniona, ...]`. Odczytane z niej: `parsujWierzcholek → xG`, `parsujObj → zG`, `Wierzcholek → Vj`. Mapę trzeba archiwizować razem z plikiem `.debug`. Ponieważ opcja nie jest udokumentowana w `--help`, w kolejnych wersjach SDK może się zmienić.

---

## 4. Awaria w kodzie natywnym (FFI)

Wyjątek Darta zawsze daje stos. Błąd w kodzie C wywołanym przez FFI kończy proces **sygnałem**. Przykład: filtr rozjaśniający bufor RGBA, napisany w C, bez sprawdzenia `NULL`.

```c
#include <stdint.h>
#include <stddef.h>

// Rozjaśnia bufor pikseli RGBA. Błąd: brak sprawdzenia NULL.
int32_t rozjasnij(uint8_t *piksele, int32_t dlugosc, int32_t o) {
  int32_t suma = 0;
  for (int32_t i = 0; i < dlugosc; i++) {
    int32_t v = piksele[i] + o;
    piksele[i] = (uint8_t)(v > 255 ? 255 : v);
    suma += piksele[i];
  }
  return suma;
}
```

Program Darta (zależność `ffi: ^2.2.0` dla `calloc`) ładuje bibliotekę z katalogu pliku wykonywalnego, z nazwą właściwą dla systemu:

<!-- pomin -->
```dart
import 'dart:ffi';
import 'dart:io';

import 'package:ffi/ffi.dart';

typedef RozjasnijC = Int32 Function(Pointer<Uint8>, Int32, Int32);
typedef RozjasnijDart = int Function(Pointer<Uint8>, int, int);

void main(List<String> args) {
  final nazwa = Platform.isMacOS ? 'libfiltr.dylib' : 'libfiltr.so';
  final lib = DynamicLibrary.open('${File(Platform.resolvedExecutable).parent.path}/$nazwa');
  final rozjasnij = lib.lookupFunction<RozjasnijC, RozjasnijDart>('rozjasnij');

  final bufor = calloc<Uint8>(16);
  print('suma: ${rozjasnij(bufor, 16, 10)}');
  calloc.free(bufor);

  // Błąd: przekazujemy nullptr (np. bufor, którego nie udało się zaalokować).
  print('suma: ${rozjasnij(nullptr, 16, 10)}');
}
```

Kompilacja (`-g` dodaje informacje debugowe do biblioteki C) i uruchomienie:

```console
$ clang -g -O0 -shared -o libfiltr.dylib filtr.c
$ dart compile exe filtr.dart -o filtr
Generated: /sciezka/ffi/filtr
$ ./filtr; echo "exit=$?"
suma: 160

===== CRASH =====
si_signo=Segmentation fault: 11(11), si_code=SEGV_ACCERR(2), si_addr=0x0
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_arm64"
pid=75216, thread=9235, isolate_group=main(0x104cc0330), isolate=main(0x75ed094200)
os=macos, arch=arm64, comp=no, sim=no
isolate_instructions=10458c000, vm_instructions=0
fp=16c1324d0, sp=16c1324a0, pc=1046d8310
  pc 0x00000001046d8310 fp 0x000000016c1324d0 rozjasnij+0x38
  pc 0x00000001045c6a3c fp 0x000000016c1324e0 Unknown symbol
  pc 0x00000001045c59d4 fp 0x000000016c132528 Unknown symbol
  ... (dalsze ramki natywne VM)
-- End of DumpStackTrace
  pc 0x0000000000000000 fp 0x000000016c1324d0 sp 0x0000000000000000 [Stub] Exit frame
  pc 0x00000001045c6a3c fp 0x000000016c1324e0 sp 0x000000016c1324e0 [Optimized] main.#ffiClosure0+0x74
  pc 0x00000001045c59d4 fp 0x000000016c132528 sp 0x000000016c1324f0 [Optimized] main+0x1d0
  pc 0x00000001045c6b44 fp 0x000000016c132538 sp 0x000000016c132538 [Optimized] main+0x1c
  ...
  pc 0x00000001045d0320 fp 0x000000016c132770 sp 0x000000016c1326a8 [Stub] Entry frame
exit=134
```

Raport `===== CRASH =====` wypisuje sama VM, w obsłudze sygnału. Czytaj go od góry:

- `si_signo=Segmentation fault`, `si_addr=0x0`: odczyt spod adresu zero, czyli dereferencja `NULL`.
- Pierwsza część („DumpStackTrace”) to stos **natywny**: `rozjasnij+0x38` to funkcja C i przesunięcie w niej. Ramki kodu Darta są tu `Unknown symbol`, bo kod AOT nie ma symboli w tablicy symboli systemu.
- Druga część to ramki **Darta**, które VM rozpoznaje sama: `main.#ffiClosure0` (trampolina wywołania FFI) i `main+0x1d0`. Wiadomo więc, z którego miejsca w Darcie poszło wywołanie.
- `exit=134` = 128 + 6 (`SIGABRT`): po wypisaniu raportu VM przerywa proces.

### `lldb` w trybie wsadowym

Żeby zobaczyć linię C i wartości zmiennych, uruchom program pod `lldb`. W trybie wsadowym nie potrzebujesz interaktywnej sesji. Opcje `-k` wykonują się dopiero po awarii (*on crash*), w przeciwieństwie do `-o`:

```console
$ lldb --batch -o run -k "bt 8" -k "frame variable" -k quit -- ./filtr
(lldb) target create "./filtr"
Current executable set to '/sciezka/ffi/filtr' (arm64).
(lldb) run
suma: 160
Process 75224 launched: '/sciezka/ffi/filtr' (arm64)
Process 75224 stopped
* thread #6, name = 'DartWorker', stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
      frame #0: 0x0000000100570310 libfiltr.dylib`rozjasnij(piksele=0x0000000000000000, dlugosc=16, o=10) at filtr.c:8:17
   5   	int32_t rozjasnij(uint8_t *piksele, int32_t dlugosc, int32_t o) {
   6   	  int32_t suma = 0;
   7   	  for (int32_t i = 0; i < dlugosc; i++) {
-> 8   	    int32_t v = piksele[i] + o;
    	                ^
   9   	    piksele[i] = (uint8_t)(v > 255 ? 255 : v);
   10  	    suma += piksele[i];
   11  	  }
Target 0: (filtr) stopped.
(lldb) bt 8
* thread #6, name = 'DartWorker', stop reason = EXC_BAD_ACCESS (code=1, address=0x0)
  * frame #0: 0x0000000100570310 libfiltr.dylib`rozjasnij(piksele=0x0000000000000000, dlugosc=16, o=10) at filtr.c:8:17
    frame #1: 0x0000000104f45c84
    frame #2: 0x0000000104f3ea3c
    frame #3: 0x0000000104f3d9d4
    frame #4: 0x0000000104f3eb44
    frame #5: 0x0000000104f3fec8
    frame #6: 0x0000000104f191fc
    frame #7: 0x0000000104f3fec8
(lldb) frame variable
(uint8_t *) piksele = 0x0000000000000000
(int32_t) dlugosc = 16
(int32_t) o = 10
(int32_t) suma = 0
(int32_t) i = 0
(int32_t) v = 119
(lldb) quit
```

(Zmienna `v` nie została jeszcze przypisana w chwili awarii, więc `119` to przypadkowa zawartość rejestru.)

Podział pracy jest jasny: **lldb** zna kod C (linia 8, `piksele = NULL`), a ramek Darta nie zna (`frame #1` i dalsze to gołe adresy). **Raport VM** zna ramki Darta. Korzystaj z obu. Kod Darta wykonuje się na wątku `DartWorker` z puli VM, więc numer wątku w lldb może się zmieniać między uruchomieniami.

### Linux: ta sama awaria, `gdb` zamiast `lldb`

Program Darta jest ten sam (wybiera `libfiltr.so` na Linuksie). Trzeba skompilować bibliotekę C dla Linuksa. Na Macu najprościej zrobić to przez `zig cc`, który ma wbudowane nagłówki i biblioteki glibc dla wielu celów:

```console
$ nix-shell -p zig --run 'zig version'
0.17.1
$ nix-shell -p zig --run 'zig cc -target aarch64-linux-gnu -g -O0 -fno-sanitize=undefined -shared -o libfiltr.so filtr.c'
$ dart compile exe --target-os linux --target-arch arm64 filtr.dart -o filtr_linux
Generated: /sciezka/ffi/filtr_linux
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w docker.io/library/debian:bookworm \
    sh -c './filtr_linux; echo "exit=$?"'
suma: 160

===== CRASH =====
si_signo=Segmentation fault(11), si_code=SEGV_MAPERR(1), si_addr=(nil)
version=3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "linux_arm64"
pid=2, thread=4, isolate_group=main(0xaaaae1121970), isolate=main(0xaaaae111c0d0)
os=linux, arch=arm64, comp=no, sim=no
isolate_instructions=ffff9bb7f000, vm_instructions=0
fp=ffff9b77ddb0, sp=ffff9b77dd90, pc=ffff9b9602f4
  pc 0x0000ffff9b9602f4 fp 0x0000ffff9b77ddb0 rozjasnij+0x38
  pc 0x0000ffff9bbb9a2c fp 0x0000ffff9b77ddc0 Unknown symbol
  pc 0x0000ffff9bbb89d4 fp 0x0000ffff9b77de08 Unknown symbol
  ...
  pc 0x0000aaaac49970f0 fp 0x0000ffff9b77e090 ./filtr_linux+0x3f70f0
  ...
  pc 0x0000ffff9bc62030 fp 0x0000ffff9b77e9f0 /lib/aarch64-linux-gnu/libc.so.6+0x82030
-- End of DumpStackTrace
  pc 0x0000000000000000 fp 0x0000ffff9b77ddb0 sp 0x0000000000000000 [Stub] Exit frame
  pc 0x0000ffff9bbb9a2c fp 0x0000ffff9b77ddc0 sp 0x0000ffff9b77ddc0 [Optimized] main.#ffiClosure0+0x70
  pc 0x0000ffff9bbb89d4 fp 0x0000ffff9b77de08 sp 0x0000ffff9b77ddd0 [Optimized] main+0x1d0
  pc 0x0000ffff9bbb9b34 fp 0x0000ffff9b77de18 sp 0x0000ffff9b77de18 [Optimized] main+0x1c
  ...
  pc 0x0000ffff9bbcf320 fp 0x0000ffff9b77e050 sp 0x0000ffff9b77df88 [Stub] Entry frame
exit=134
Aborted (core dumped)
```

Raport ma tę samą budowę co na macOS. Różnice są kosmetyczne: `SEGV_MAPERR` zamiast `SEGV_ACCERR` (pod adresem 0 nic nie jest odwzorowane), `si_addr=(nil)`, a ramki runtime'u C++ to `./filtr_linux+<przesunięcie>` zamiast `Dart_...+<przesunięcie>`. Kod wyjścia to znów 134 (`SIGABRT`).

> **Pułapka:** `zig cc` z `-O0` (tryb debug) **domyślnie włącza UBSan**. Bez `-fno-sanitize=undefined` dereferencja `NULL` nie kończy się sygnałem, który obsługuje VM. Zatrzymuje ją wcześniej środowisko zig, z innym komunikatem i bez raportu `===== CRASH =====`:
>
> ```text
> thread 4 panic: load of null pointer of type 'uint8_t' (aka 'unsigned char')
> /sciezka/ffi/filtr.c:8:17: 0xffffb95d1653 in rozjasnij (filtr.c)
> ???:?:?: 0xffffb9bfcc73 in ??? (???)
> Unwind error at address `???:0xffffb9bfcc73` (unwind info unavailable), remaining frames may be incorrect
> ```
>
> Wskazuje to od razu linię w C, co bywa wygodne. Pamiętaj jednak, że biblioteka zachowuje się wtedy inaczej niż w wydaniu.

Na Linuksie debugerem natywnym jest `gdb`. W kontenerze z obrazem `localhost/perf-bookworm` z modułu 2.5 (ma `gdb`; wystarczy zwykłe `podman run`, bez `--privileged`):

```console
$ podman run --rm --platform linux/arm64 -v "$PWD":/w:Z -w /w localhost/perf-bookworm \
    gdb --batch -ex run -ex "bt 4" -ex "info locals" -ex "info args" ./filtr_linux
warning: Error disabling address space randomization: Function not implemented
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/aarch64-linux-gnu/libthread_db.so.1".
[New Thread 0xffff940de160 (LWP 9)]
[New Thread 0xffff93cff160 (LWP 10)]
suma: 160

Thread 3 "DartWorker" received signal SIGSEGV, Segmentation fault.
[Switching to Thread 0xffff93cff160 (LWP 10)]
0x0000ffff93fa02f4 in rozjasnij (piksele=0x0, dlugosc=16, o=10) at filtr.c:8
8	    int32_t v = piksele[i] + o;
#0  0x0000ffff93fa02f4 in rozjasnij (piksele=0x0, dlugosc=16, o=10) at filtr.c:8
#1  0x0000ffff9417cc74 in ?? ()
#2  0x0000ffff941689d4 in ?? ()
#3  0x0000ffff9416aeb8 in ?? ()
v = 65535
i = 0
suma = 0
piksele = 0x0
dlugosc = 16
o = 10
```

`gdb --batch -ex ...` to odpowiednik `lldb --batch -o ... -k ...`. `gdb` zatrzymuje się na sygnale sam, więc polecenia po `run` wykonują się po awarii. Widać to samo co w `lldb`: linię 8 w C, `piksele=0x0`, ramki Darta jako `?? ()`. Ostrzeżenie o ASLR najpewniej wynika z filtra wywołań systemowych kontenera i nie przeszkadza.

> **Pułapka:** biblioteki C kompiluj na czas debugowania z `-g -O0`. Z `-O2` lldb i gdb często pokażą `<optimized out>` zamiast wartości, a linie mogą się „przesuwać”. Nie wysyłaj też do C wskaźników bez kontroli: `nullptr` i zwolniona pamięć to typowe przyczyny `EXC_BAD_ACCESS` (macOS) i `SIGSEGV` (Linux). W kodzie Darta sprawdzaj `ptr == nullptr` przed wywołaniem natywnym. Zwolnionej pamięci tak nie wykryjesz: wskaźnik nadal ma zwykły adres, a odczyt może się nawet udać i zwrócić cudze dane.

> **W aplikacji graficznej:** jeśli backend Darta używa natywnych bibliotek (dekodery obrazów, rasteryzacja na GPU przez C), awaria w C zabija **cały proces** backendu. Nie zabezpieczy cię przed tym ani `try`/`catch`, ani isolate. Aplikacja graficzna powinna wykrywać zakończenie procesu backendu i zapisywać jego stderr z raportem `===== CRASH =====`.

## Ściągawka

| Element | JIT (`dart run`) | AOT (`dart compile exe`) |
|---------|------------------|--------------------------|
| VM Service, DevTools, `attach` | tak | **nie** (`Service.getInfo().serverUri == null`) |
| `--observe`, `--enable-vm-service` po nazwie pliku | flagi VM | trafiają do `main(args)` jako zwykłe argumenty |
| flagi VM | przed `run` | zmienna `DART_VM_OPTIONS`, flagi **rozdzielone przecinkami** |
| `debugger()` | pauza | no-op, zwraca `when` |
| `NativeRuntime.buildId` | `null` | identyfikator kompilacji (hex) |
| `NativeRuntime.writeHeapSnapshotToFile` | działa | `UnsupportedError` |
| asercje | `--enable-asserts` przy uruchomieniu | tylko `dart compile exe --enable-asserts` |
| stos wyjątku | funkcja, plik, linia, kolumna | funkcja, plik, linia, **bez kolumny**; ramki inline'owane znikają |
| stos z `-S` | — | niesymboliczny: adresy + `build_id`, do zdekodowania |
| plik `-S` | — | macOS: Mach-O (dSYM), Linux: ELF; oba dekoduje ten sam `native_stack_traces` |

---

## Podsumowanie

1. Plik AOT nie ma VM Service ani ewaluacji wyrażeń. Debugera Darta do niego nie podłączysz. Diagnozuj przez stosy, logi i debugery natywne, a logikę odtwarzaj w JIT.
2. Flagi środowiska uruchomieniowego podasz przez `DART_VM_OPTIONS` (rozdzielone przecinkami). Flagi kompilacji (asercje) działają tylko przy `dart compile exe`.
3. Stos symboliczny w AOT nie ma kolumn ani ramek inline'owanych. Ramka `#0` wskazuje funkcję, w której wystąpił błąd, a nie zawsze dokładne miejsce.
4. `-S plik.debug` usuwa DWARF z programu i zapisuje go osobno. Stos niesymboliczny dekodujesz przez `dart run native_stack_traces:decode translate -d plik.debug -i stos.txt` i dostajesz przy tym kolumny.
5. `build_id` (w stosie i w `NativeRuntime.buildId`) łączy awarię z kompilacją. Narzędzie dekodujące nie sprawdza zgodności, więc archiwizuj pliki `.debug` pod ich `build_id`.
6. Awaria w FFI: raport `===== CRASH =====` z VM pokazuje sygnał oraz ramki C i Darta, tak samo na macOS i na Linuksie. `lldb --batch -o run -k bt -k "frame variable"` (macOS) i `gdb --batch -ex run -ex bt -ex "info locals"` (Linux) pokazują linię i zmienne w C.
7. Program dla Linuksa kompilujesz na Macu (`--target-os linux`), a jego stos z `-S` dekodujesz na Macu tym samym `native_stack_traces` z plikiem `.debug` w formacie ELF.

---

## Ćwiczenia

### Ćwiczenie 1: Asercje w pliku wykonywalnym (Przewidź wynik)

Program skompilowano poleceniem `dart compile exe aot/asercje.dart -o aot/asercje`. Co wypisze każde z trzech uruchomień?

<!-- plik: aot/asercje.dart -->
```dart
void main(List<String> args) {
  print('args: $args');
  var sprawdzone = false;
  assert(sprawdzone = true);
  print('asercje włączone: $sprawdzone');
}
// Oczekiwane wyjście:
// args: []
// asercje włączone: false
```

```console
$ ./aot/asercje --enable-asserts
$ DART_VM_OPTIONS=--enable-asserts ./aot/asercje
$ dart compile exe --enable-asserts aot/asercje.dart -o aot/asercje2 && ./aot/asercje2
```

<details><summary>Odpowiedź</summary>

```console
$ ./aot/asercje --enable-asserts
args: [--enable-asserts]
asercje włączone: false
$ DART_VM_OPTIONS=--enable-asserts ./aot/asercje
args: []
asercje włączone: false
$ dart compile exe --enable-asserts aot/asercje.dart -o aot/asercje2 && ./aot/asercje2
args: []
asercje włączone: true
```

1. Argument po nazwie programu trafia do `main`, a nie do VM.
2. `DART_VM_OPTIONS` przekazuje flagę do VM bez błędu, ale kod jest już skompilowany bez asercji, więc nic się nie zmienia.
3. Dopiero kompilacja z `--enable-asserts` zostawia `assert` w kodzie maszynowym.

Przypisanie w `assert(sprawdzone = true)` wykonuje się tylko przy włączonych asercjach, więc program może po nim sprawdzić, czy są aktywne.

</details>

### Ćwiczenie 2: Stos „z innej bajki” (Znajdź błąd)

Zespół zarchiwizował tylko jeden plik `parser.debug`, nadpisywany przy każdym wydaniu. Klient przysłał stos (`stos.txt` z sekcji 3, `build_id: 'e48b66fd...'`). Dekodowanie daje:

```console
$ dart run native_stack_traces:decode translate -d aot/parser3.debug -i aot/stos.txt
...
build_id: 'e48b66fd67e41410506cc536776a4f92'
isolate_dso_base: 100f18000, vm_dso_base: 0
isolate_instructions: 100f1c000, vm_instructions: 0
#0      _setWorkingDirectory (dart:_builtin:525:10)
#1      double._tryParseDouble (dart:core-patch/double_patch.dart:75:34)
#2      ThreadLocal.value (dart:_vm)
#3      _FinalizerImpl._runFinalizers (dart:core-patch/finalizer_patch.dart:73:20)
```

Co poszło nie tak i jak temu zapobiec?

<details><summary>Odpowiedź</summary>

`parser3.debug` pochodzi z **innej** kompilacji (nowsza wersja parsera z dwiema dodatkowymi funkcjami). Adresy ze stosu wskazują więc w inne miejsca kodu i dekoder zwraca przypadkowe funkcje. Robi to bez żadnego ostrzeżenia, choć `build_id` w nagłówku stosu nie zgadza się z plikiem. Gorzej jest przy drobnej różnicy. Dla wersji ze zmienionym komentarzem i jednym dodatkowym `print` wynik wyglądał **wiarygodnie**: nazwy funkcji były poprawne, a linie przesunięte.

Zapobieganie:

1. Archiwizuj każdy plik `.debug` pod nazwą `<build_id>.debug`. `build_id` odczytasz z pliku przez `Dwarf.fromFile(p)!.buildId()` z `package:native_stack_traces` albo z wyjścia programu (`NativeRuntime.buildId`).
2. Przed dekodowaniem porównuj `build_id` ze stosu z `build_id` pliku (rozwiązanie ćwiczenia 4).

</details>

### Ćwiczenie 3: Raport awarii, który da się zdekodować (Przepisz idiomatycznie)

Backend AOT obsługuje błędy tak:

<!-- pomin -->
```dart
void main() {
  try {
    print(histogram([0, 12, 255, 256]).where((n) => n > 0).length);
  } catch (e) {
    stderr.writeln('błąd: $e');
    exit(1);
  }
}
```

Na produkcji zostaje tylko `błąd: RangeError ...`, bez stosu i bez informacji, która to była wersja. Przepisz obsługę tak, żeby raport w pliku zawierał `build_id` i stos nadający się do `decode translate`. Obsługa ma łapać także błędy asynchroniczne.

<details><summary>Rozwiązanie referencyjne</summary>

<!-- plik: aot/raport.dart -->
<!-- exit -->
```dart
import 'dart:async';
import 'dart:developer';
import 'dart:io';

@pragma('vm:never-inline')
List<int> histogram(List<int> piksele) {
  final h = List<int>.filled(256, 0);
  for (final p in piksele) {
    h[p]++; // piksel spoza 0..255 rzuci RangeError
  }
  return h;
}

void zapiszRaport(Object e, StackTrace st) {
  final plik = File('awaria.txt');
  plik.writeAsStringSync('build_id aplikacji: ${NativeRuntime.buildId}\n'
      'wyjątek: $e\n$st\n');
  stderr.writeln('Awaria zapisana w ${plik.path}');
}

void main() {
  runZonedGuarded(() {
    print(histogram([0, 12, 255, 256]).where((n) => n > 0).length);
  }, (e, st) {
    zapiszRaport(e, st);
    exitCode = 70;
  });
}
// Przykładowe wyjście (JIT; w JIT build_id jest null, a stos symboliczny):
// Awaria zapisana w awaria.txt
```

W AOT z `-S`:

```console
$ dart compile exe -S raport.debug raport.dart -o raport && ./raport; echo "exit=$?"
Awaria zapisana w awaria.txt
exit=70
$ cat awaria.txt
build_id aplikacji: 92f9d5f95affe5bf253e65abab7a7f46
wyjątek: RangeError (length): Invalid value: Not in inclusive range 0..255: 256
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 98699, tid: 6165164032, name DartWorker
os: macos arch: arm64 comp: no sim: no
build_id: '92f9d5f95affe5bf253e65abab7a7f46'
isolate_dso_base: 100ea0000, vm_dso_base: 0
isolate_instructions: 100ea4000, vm_instructions: 0
    #00 abs 0000000100eda8fb virt 000000000003a8fb _kDartSnapshotText+0x368fb
    #01 abs 0000000100eda51f virt 000000000003a51f _kDartSnapshotText+0x3651f
    ...
$ dart run native_stack_traces:decode translate -d raport.debug -i awaria.txt | tail -7
#0      histogram (file:///sciezka/raport.dart)
#1      main.<anonymous closure> (file:///sciezka/raport.dart:23:11)
#2      _runZoned (dart:async/zone_api.dart:162:18)
#3      runZonedGuarded (dart:async/zone_api.dart:147:12)
#4      main (file:///sciezka/raport.dart:22:3)
#5      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:313:19)
#6      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
```

- `catch (e, st)` lub `runZonedGuarded`: bez `st` stosu nie ma. Strefa łapie też błędy z `Future` i `Timer`.
- `StackTrace.toString()` w programie z `-S` daje format niesymboliczny, który rozumie `decode translate`, a pozostałe linie pliku dekoder przepisuje bez zmian.
- `exitCode = 70` zamiast `exit(1)` pozwala dokończyć zapis i zamknąć zasoby. Kod 70 (`EX_SOFTWARE` z `sysexits.h`) jest tu przykładową konwencją.

</details>

### Ćwiczenie 4: Symbolizator z archiwum plików debug (Zadanie)

Napisz narzędzie, które:

1. kompiluje mały program z `-S` i zapisuje plik debug jako `debugi/<build_id>.debug`,
2. uruchamia program i zbiera stos z jego stderr,
3. wybiera plik debug po `build_id` ze stosu, sprawdza zgodność i dekoduje stos przez API `package:native_stack_traces` (bez wywoływania `decode` z wiersza poleceń),
4. wypisuje ramki z pliku programu.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:io';

import 'package:native_stack_traces/native_stack_traces.dart';

/// Symbolizuje log awarii: wybiera plik debug po build_id z katalogu [debugi].
Future<List<String>> symbolizuj(String log, Directory debugi) async {
  final buildId = RegExp(r"build_id: '([0-9a-f]+)'").firstMatch(log)?[1];
  if (buildId == null) return ['(brak build_id: stos już symboliczny?)'];
  final plik = File('${debugi.path}/$buildId.debug');
  if (!plik.existsSync())
    return ['(brak informacji debug dla build_id $buildId)'];
  final dwarf = Dwarf.fromFile(plik.path)!;
  if (dwarf.buildId() != buildId)
    return ['(plik ${plik.path} ma inny build_id!)'];
  return Stream.fromIterable(LineSplitter.split(log))
      .transform(DwarfStackTraceDecoder(dwarf))
      .toList();
}

const program = r'''
@pragma('vm:never-inline')
int dziel(int a, int b) => a ~/ b;

void main() {
  print(dziel(10, 0));
}
''';

Future<void> main() async {
  final tmp = await Directory.systemTemp.createTemp('symb');
  File('${tmp.path}/app.dart').writeAsStringSync(program);
  final debugi = await Directory('${tmp.path}/debugi').create();

  // 1. Kompilacja z -S do pliku tymczasowego, potem zmiana nazwy na <build_id>.debug.
  final k = await Process.run(Platform.resolvedExecutable, [
    'compile',
    'exe',
    '-S',
    '${tmp.path}/app.debug',
    '-o',
    '${tmp.path}/app',
    '${tmp.path}/app.dart',
  ]);
  if (k.exitCode != 0) throw StateError(k.stderr as String);
  final id = Dwarf.fromFile('${tmp.path}/app.debug')!.buildId()!;
  File('${tmp.path}/app.debug').renameSync('${debugi.path}/$id.debug');

  // 2. Awaria „u klienta”: log z niesymbolicznym stosem.
  final r = await Process.run('${tmp.path}/app', []);
  final log = r.stderr as String;
  print(
    'kod wyjścia: ${r.exitCode}, ramki surowe: '
    '${RegExp(r'^\s+#\d+ abs', multiLine: true).allMatches(log).length}',
  );

  // 3. Symbolizacja: pokaż tylko ramki z naszego pliku.
  for (final linia in await symbolizuj(log, debugi)) {
    final m = RegExp(r'#\d+\s+(\S+) \(file:///.*/(app\.dart(?::\d+)*)\)')
        .firstMatch(linia);
    if (m != null) print('${m[1]} — ${m[2]}');
    if (linia.startsWith('Unhandled')) print(linia);
  }
  await tmp.delete(recursive: true);
}
// Oczekiwane wyjście:
// kod wyjścia: 255, ramki surowe: 7
// Unhandled exception:
// dziel — app.dart
// main — app.dart:5:9
```

- `Dwarf.fromFile(ścieżka)` czyta plik dSYM (macOS) lub ELF (Linux), a `buildId()` zwraca jego identyfikator.
- `DwarfStackTraceDecoder(dwarf)` to `StreamTransformer<String, String>`: linie, które nie są ramkami, przechodzą bez zmian.
- `dziel` znowu nie ma linii, tak samo jak `parsujWierzcholek` w sekcji 2: wyjątek powstaje w kodzie wklejonym w jej ciało (operator `~/` z kontrolą dzielenia przez zero).

W CI zachowaj katalog `debugi/` jako artefakt wydania. Kompilacja jest deterministyczna, ale na odtworzenie pliku z commita lepiej nie liczyć: potrzebne byłyby to samo SDK, te same wersje pakietów i te same opcje kompilacji.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Programowe sterowanie VM: package:vm_service](03-vm-service-programowo.md) · **Następny moduł:** [Rzetelny pomiar wydajności](../02-profilowanie/01-rzetelny-pomiar.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
