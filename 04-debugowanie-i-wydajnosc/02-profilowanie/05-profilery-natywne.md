---
id: "2.5"
title: "Profilowanie AOT narzędziami systemowymi"
difficulty: "advanced"
section: "02-profilowanie"
prerequisites:
  - "Profiler CPU"
  - "Debugowanie programów AOT"
---

# 2.5 Profilowanie AOT narzędziami systemowymi

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Profiler CPU](02-profiler-cpu.md), [Timeline i śledzenie zdarzeń](03-timeline.md), [Debugowanie programów AOT](../01-debugowanie/04-debugowanie-aot.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego profiler systemowy widzi kod Darta w programie AOT jako „gołe” adresy i gdzie są potrzebne symbole.
  2. Profilować program z `dart compile exe` przez macOS `sample` i `xctrace` (Time Profiler) i zamieniać adresy na nazwy funkcji przez `atos` z plikiem `-S`.
  3. Profilować program AOT dla Linuksa przez `perf stat`, `perf record` i `perf report`, odzyskiwać nazwy funkcji Darta z pliku `-S` i rysować flame graph.
  4. Znać ograniczenia i alternatywy: mapy symboli `perf` w JIT, `NativeRuntime.streamTimelineTo` z profilerem.

> **Środowisko:** część macOS używa `sample`, `atos`, `nm` (Xcode Command Line Tools) i `xcrun xctrace`. Część linuksowa: program kompilowany na Macu przez `dart compile exe --target-os linux --target-arch arm64`, `perf` w kontenerze Podman Linux arm64 (`debian:bookworm` z pakietem `linux-perf`, uruchamiany z `--privileged`). Do tego `llvm-symbolizer` z `nix-shell -p llvm` i skrypty FlameGraph z `nix-shell -p flamegraph`, oba na Macu. Wszystkie wyniki z Linuksa pochodzą z tego kontenera.

---

To, co trafia do użytkownika, to plik skompilowany z góry, i zdarza się, że jest on wolny tam, gdzie wersja deweloperska była szybka. Profil z `dart run` opisuje wtedy inny kod niż ten, który sprawia kłopot. Uruchomienie profilera systemowego na pliku wykonywalnym daje z kolei długą listę adresów szesnastkowych i ani jednej nazwy funkcji, więc na pierwszy rzut oka wygląda, że narzędzie nie działa.

Program AOT nie ma VM Service, więc DevTools i `getCpuSamples` ([2.2](02-profiler-cpu.md)) odpadają. Zostają profilery systemu operacyjnego: macOS `sample` i Instruments/`xctrace`, Linux `perf`. Widzą każdy wątek procesu, także kod C/C++ wołany przez FFI, i nie wymagają niczego od programu. Kod Darta leży jednak w **snapshocie** dołączonym do pliku wykonywalnego i ładowanym przez runtime. Profiler systemowy nie ma do niego symboli.

Działa, tylko trzeba mu dostarczyć to, czego nie ma w samym programie: osobny plik z symbolami i adres, pod który załadowano kod. Moduł pokazuje, jak je zdobyć i połączyć w trzech narzędziach na macOS i Linuksie, jak z próbek `perf` zrobić flame graph, co w tej sprawie potrafi JIT i jaka jest droga bez narzędzi systemowych. Przyda się to szczególnie wtedy, gdy program woła biblioteki natywne, bo tylko profiler systemowy widzi naraz kod Darta i C.

---

## 1. Program i symbole

Celem jest wariant `indeksy` parsera OBJ z modułu [2.2](02-profiler-cpu.md), z pętlą wydłużoną do 6 s. Dodatkowo program na żądanie (argument `stos`) wypisuje bieżący ślad stosu. W jego nagłówku jest adres potrzebny do odzyskania nazw funkcji.

```console
$ dart compile exe obj.dart -o obj_exe
Generated: /sciezka/obj_exe
$ dart compile exe -S obj.debug obj.dart -o obj_strip
Generated: /sciezka/obj_strip
$ ls -la obj_exe obj_strip obj.debug
-rw-r--r--@ 1 user   wheel   317095 Dec 11 06:29 obj.debug
-rwxr-xr-x@ 1 user   wheel  5748496 Dec 11 06:29 obj_exe
-rwxr-xr-x@ 1 user   wheel  5518672 Dec 11 06:29 obj_strip
$ file obj_exe obj.debug
obj_exe:   Mach-O 64-bit executable arm64
obj.debug: Mach-O 64-bit dSYM companion file arm64
$ nm obj_exe | grep -c -i parsuj
0
$ nm obj.debug | grep -i parsuj
00000000000396ac t parsujIndeksy
00000000000396dc t parsujIndeksy
0000000000038874 t parsujRegExp
00000000000388a4 t parsujRegExp
00000000000393a4 t parsujSplit
00000000000393d4 t parsujSplit
```

W pliku wykonywalnym nie ma ani jednego symbolu funkcji Darta. Zarówno z `-S`, jak i bez: `nm obj_strip` też daje 610 symboli runtime'u. Snapshot z kodem Darta jest dla systemu danymi. Plik z `-S` jest za to zwykłym plikiem Mach-O z 1509 symbolami lokalnymi (`t`) funkcji Darta. Adresy w nim są liczone od początku snapshotu (`_kDartSnapshotText` jest pod `0x4000`), a nie od adresu w procesie. Każda funkcja ma dwa symbole (np. `parsujIndeksy` pod `0x396ac` i `0x396dc`). To prawdopodobnie dwa punkty wejścia funkcji. Dla profilowania nie ma to znaczenia.

W sekcjach 2–4 korzystamy z kopii `obj.dart` o nazwie `obj2.dart` z dwiema zmianami w `main`: pętla trwa 6000 ms zamiast 2000, a tuż przed nią dochodzi wiersz `if (args.contains('stos')) print(StackTrace.current);`. Uruchamiamy ją z argumentami `indeksy` i `stos`. Kompilujesz ją tak samo jak `obj.dart`, co daje `obj2_strip` i `obj2.debug`.

Jak `-S` zmienia ślady stosu i jak je dekodować `package:native_stack_traces`, opisuje moduł [1.4](../01-debugowanie/04-debugowanie-aot.md). Tu potrzebna jest jedna informacja z nagłówka takiego śladu:

```console
$ ./obj2_strip indeksy stos | head -6
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 12882, tid: 6160920576, name DartWorker
os: macos arch: arm64 comp: no sim: no
build_id: 'f900c5cd12fd348dae252616e3a830dc'
isolate_dso_base: 1012ac000, vm_dso_base: 0
isolate_instructions: 1012b0000, vm_instructions: 0
```

`isolate_dso_base` to adres, pod który runtime załadował snapshot. **Adres w procesie − `isolate_dso_base` = adres w pliku `.debug`.** Baza zmienia się przy każdym uruchomieniu (ASLR), więc trzeba ją odczytać z tego samego procesu, który profilujesz. `vmmap <pid>` jej nie pokazuje: snapshot nie jest odwzorowany jako nazwany plik.

---

## 2. `sample`: najprostszy profil

`sample <pid> <sekundy>` zatrzymuje proces co 1 ms i zapisuje stosy wszystkich wątków. Nie wymaga uprawnień administratora dla własnych procesów.

```console
$ ./obj2_strip indeksy stos > run2.txt &
$ sample $! 2 -file sample2.txt
$ grep isolate_dso_base run2.txt
isolate_dso_base: 102fd8000, vm_dso_base: 0
```

Fragment raportu (wcześniejsze uruchomienie `obj_exe`, wątek główny i wątek isolate'u):

```text
Call graph:
    1719 Thread_720409   DispatchQueue_1: com.apple.main-thread  (serial)
    + 1719 start  (in dyld) + 6652  [0x195e3cd7c]
    +   1719 ???  (in obj_exe)  load address 0x100284000 + 0x2b914  [0x1002af914]
    ...
    +         1719 Dart_RunLoop  (in obj_exe) + 280  [0x100545538]
    +           1719 ???  (in obj_exe)  load address 0x100284000 + 0x304d4  [0x1002b44d4]
    +             1719 _pthread_cond_wait  (in libsystem_pthread.dylib) + 980  [0x195f111b4]
    +               1719 __psynch_cvwait  (in libsystem_kernel.dylib) + 8  [0x195ecf50c]
    ...
    1719 Thread_720415: DartWorker
    + 1719 thread_start  (in libsystem_pthread.dylib) + 8  [0x195f0bcd0]
    +   1719 _pthread_start  (in libsystem_pthread.dylib) + 136  [0x195f10ce4]
    +     1719 ???  (in obj_exe)  load address 0x100284000 + 0x23478c  [0x1004b878c]
...
Sort by top of stack, same collapsed (when >= 5):
        __psynch_cvwait  (in libsystem_kernel.dylib)        3438
        __workq_kernreturn  (in libsystem_kernel.dylib)        3438
        kevent  (in libsystem_kernel.dylib)        1719
        ???  (in <unknown binary>)  [0x1007c1a5c]        248
        ???  (in <unknown binary>)  [0x1007c1a34]        235
        ???  (in <unknown binary>)  [0x100799240]        48
```

Jak to czytać:

- **Wątek główny stoi w `Dart_RunLoop` → `__psynch_cvwait`.** W programie AOT kod `main` nie wykonuje się na wątku głównym procesu, tylko na wątku z puli `DartWorker`. Wątek główny czeka.
- **Runtime C++ nie ma symboli** (`???  (in obj_exe)`), poza nielicznymi eksportowanymi (`Dart_RunLoop`).
- **Kod Darta to `???  (in <unknown binary>)`** z adresami spoza zakresu `obj_exe`: tam właśnie leży snapshot.
- Sekcja *Sort by top of stack* pokazuje tylko adresy z co najmniej 5 próbkami (*when >= 5*).

Pojedynczy adres zamienisz na nazwę przez `atos` z plikiem `.debug` i bazą tego procesu:

```console
$ atos -o obj2.debug -l 0x102fd8000 0x10300acb0 0x10300acd8 0x103005c44
String.indexOf (in obj2.debug) (string_patch.dart:0)
String.indexOf (in obj2.debug) (string_patch.dart:0)
StringBase.lastIndexOf (in obj2.debug) (string_patch.dart:0)
```

`atos` obcina jeden początkowy znak podkreślenia (konwencja symboli Mach-O), stąd `StringBase` zamiast `_StringBase`. Nazwy w AOT mogą się też różnić od JIT. Wywołanie `indexOf` w gorącej pętli JIT przypisał do `_OneByteString.indexOf`, a symbol AOT nazywa się `String.indexOf`. Kompilatory inaczej wybierają i wstawiają implementacje. Agregację całego raportu `sample` robi narzędzie z ćwiczenia 4.

---

## 3. `xctrace` i Time Profiler

`xctrace` to wiersz poleceń Instruments (tu w wersji 27.2). Nagrywa ślad, który można otworzyć w Instruments albo wyeksportować do XML:

```console
$ xcrun xctrace record --template 'Time Profiler' --output prof.trace --time-limit 4s \
    --target-stdout wyjscie.txt --launch -- ./obj2_strip indeksy stos
Starting recording with the Time Profiler template. Launching process: obj2_strip. Time limit: 4.0 s
Ctrl-C to stop the recording
Reached specified time limit, ending recording...
Recording completed. Saving output file...
Output file saved as: prof.trace
$ grep isolate_dso_base wyjscie.txt
isolate_dso_base: 102af0000, vm_dso_base: 0
$ xcrun xctrace export --input prof.trace \
    --xpath '/trace-toc/run[@number="1"]/data/table[@schema="time-profile"]' > tp.xml
```

Opcja `--target-stdout` jest potrzebna: bez niej wyjście uruchomionego procesu, a z nim `isolate_dso_base`, przepada. `xctrace export --toc` wypisuje spis tabel śladu (`time-profile`, `time-sample`, `thread-info`, `os-signpost`…). Wiersz tabeli `time-profile` to jedna próbka: czas, wątek, rdzeń (z rodzajem: `CPU 0 (E Core)`, `CPU 4 (P Core)`) i stos. Pierwsza ramka to szczyt stosu. Ramki i stosy powtarzające się są zapisywane raz z `id`, a potem przywoływane przez `ref`:

```text
<row><sample-time id="1" fmt="00:00.859.671">859671208</sample-time><thread id="2" fmt="Main Thread (0xb0978) (obj2_strip, pid: 13607)">…</thread>…<core id="7" fmt="CPU 0 (E Core)">0</core>…<weight id="9" fmt="1.00 ms">1000000</weight><tagged-backtrace id="10"><frame id="11" name="0x10315f225" addr="0x10315f225"/><frame id="12" name="0x10315ddbf" addr="0x10315ddbf"/>…</tagged-backtrace></row>
```

Ramki Darta mają za nazwę sam adres. Poniższe narzędzie liczy próbki według ramki na szczycie stosu i nazywa adresy z zakresu snapshotu przez `atos`:

<!-- pomin -->
```dart
import 'dart:io';

/// Użycie: dart run symbolizuj.dart <time-profile.xml> <plik.debug> <isolate_dso_base>
/// Liczy, ile próbek Time Profilera miało dany adres na szczycie stosu,
/// i zamienia adresy kodu Darta na nazwy funkcji przez `atos`.
void main(List<String> args) {
  final xml = File(args[0]).readAsStringSync();
  final debug = args[1];
  final baza = int.parse(args[2], radix: 16);

  final adresRamki = <String, int>{}; // id ramki -> adres
  final lisc = <String, int>{}; // id stosu -> adres ramki na szczycie
  final probki = <int, int>{}; // adres -> liczba próbek
  final wiersz = RegExp(r'<row>.*?</row>', dotAll: true);
  final ramka = RegExp(r'<frame (?:id="(\d+)"[^>]*addr="0x([0-9a-f]+)"|ref="(\d+)")');
  final slad = RegExp(r'<tagged-backtrace (?:id="(\d+)"|ref="(\d+)")');

  for (final w in wiersz.allMatches(xml)) {
    final tekst = w[0]!;
    // Definicje ramek mogą pojawić się w dowolnym wierszu: zapamiętaj wszystkie.
    for (final r in ramka.allMatches(tekst)) {
      if (r[1] != null) adresRamki[r[1]!] = int.parse(r[2]!, radix: 16);
    }
    final s = slad.firstMatch(tekst);
    if (s == null) continue;
    int? adres;
    if (s[1] != null) {
      final pierwsza = ramka.firstMatch(tekst.substring(s.end));
      if (pierwsza == null) continue;
      adres = pierwsza[1] != null
          ? int.parse(pierwsza[2]!, radix: 16)
          : adresRamki[pierwsza[3]];
      if (adres != null) lisc[s[1]!] = adres;
    } else {
      adres = lisc[s[2]];
    }
    if (adres != null) probki.update(adres, (v) => v + 1, ifAbsent: () => 1);
  }

  // Tylko adresy z obrazu snapshotu Darta (powyżej isolate_dso_base).
  final dart = probki.keys.where((a) => a >= baza && a < baza + (64 << 20)).toList();
  final atos = Process.runSync('atos', [
    '-o', debug, '-l', '0x${baza.toRadixString(16)}',
    for (final a in dart) '0x${a.toRadixString(16)}',
  ]);
  final nazwy = (atos.stdout as String).trim().split('\n');
  final naFunkcje = <String, int>{};
  for (var i = 0; i < dart.length; i++) {
    final nazwa = nazwy[i].split(' (in ').first;
    naFunkcje.update(nazwa, (v) => v + probki[dart[i]]!, ifAbsent: () => probki[dart[i]]!);
  }
  final razem = probki.values.fold(0, (a, b) => a + b);
  final wDarcie = naFunkcje.values.fold(0, (a, b) => a + b);
  print('próbek: $razem, w kodzie Darta: $wDarcie');
  final top = naFunkcje.entries.toList()..sort((a, b) => b.value.compareTo(a.value));
  for (final e in top.take(8)) {
    print('  ${(100 * e.value / wDarcie).toStringAsFixed(1).padLeft(5)}%  ${e.key}');
  }
}
```

```console
$ dart run symbolizuj.dart tp.xml obj2.debug 102af0000
próbek: 3955, w kodzie Darta: 3890
   33.3%  String.indexOf
   14.3%  StringBase._substringMatches
   14.0%  double._tryParseDouble
    8.2%  StringBase.lastIndexOf
    7.1%  parsujIndeksy
    5.4%  String._substringUncheckedNative
    3.5%  StringBase._firstNonWhitespace
    3.4%  StringBase._substringUnchecked
```

To ten sam obraz co profil JIT z modułu [2.2](02-profiler-cpu.md): szukanie końca linii, porównywanie podnapisów w `lastIndexOf`, parsowanie liczby. Rozkład jest podobny, ale nie identyczny. W AOT `indexOf` zajmuje większy udział, bo reszta pętli jest szybsza: przebieg trwał tu 9,6 ms, w JIT 15–40 ms. Time Profiler próbkuje tylko wątki wykonujące się na procesorze. 3890 z 3955 próbek przypadło na kod Darta, a czekające wątki pomocnicze w ogóle nie trafiły do tabeli. To różnica względem `sample`, który zapisuje stos każdego wątku, także czekającego.

> **Pułapka:** program trwa 6 s, a `--time-limit 4s` kończy nagranie **zabiciem procesu** (`termination-reason="SIGKILL"` w spisie śladu). Program nie zdąży niczego zapisać przy wyjściu. Jeśli potrzebujesz pełnego przebiegu, ustaw limit dłuższy niż program albo użyj `--attach <pid>`.

### Instruments (GUI)

> **Uwaga:** tego, co opisano tu o interfejsie Instruments, nie pokazujemy na przykładzie. Plik `prof.trace` otwiera się w Instruments (`open prof.trace`). Widok *Call Tree* pokaże te same adresy bez nazw. Instruments symbolizuje obrazy Mach-O załadowane przez `dyld` na podstawie ich UUID. Snapshot Darta takim obrazem nie jest, więc samo wskazanie pliku `.debug` w ustawieniach symboli najpewniej nie wystarczy. Pewna droga to eksport i `atos`, jak wyżej.

---

## 4. Linux: `perf`

Na Linuksie standardowym profilerem jest `perf`. Program dla Linuksa kompilujesz skrośnie na Macu, a `perf` uruchamiasz tam, gdzie program ma działać. Tutaj jest to kontener Podman Linux arm64. Wszystkie wyniki w tej sekcji pochodzą z takiego kontenera.

### Program i kontener

`dart compile exe` przyjmuje `--target-os` i `--target-arch`. Przy pierwszej kompilacji dla danego celu pobiera do `~/.dart/dartdev/sdk_cache/3.14.2/` kompilator snapshotu i runtime dla Linuksa (`gen_snapshot_macos_arm64_linux_arm64`, `dartaotruntime_linux_arm64`):

```console
$ dart compile exe --target-os linux --target-arch arm64 -S obj2_linux.debug obj2.dart -o obj2_linux_strip
Generated: /sciezka/obj2_linux_strip
$ file obj2_linux_strip obj2_linux.debug
obj2_linux_strip: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, BuildID[sha1]=06f6dc9fe13603fb884cbe0a55da4c331eaa51c5, stripped
obj2_linux.debug: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[md5/uuid]=984bf7641d1cde3e125687de9e8a44e3, with debug_info, not stripped
$ nm obj2_linux.debug | grep parsujIndeksy
00000000000756dc t parsujIndeksy
000000000007570c t parsujIndeksy
```

Plik `-S` jest na Linuksie zwykłym plikiem ELF z tablicą symboli (1509 symboli `t`, jak na macOS) i informacjami DWARF. `nm` z macOS czyta go bez problemu. Obraz z `perf` (i `gdb` z modułu [1.4](../01-debugowanie/04-debugowanie-aot.md)) budujesz raz:

```dockerfile
FROM docker.io/library/debian:bookworm
RUN apt-get update && apt-get install -y --no-install-recommends linux-perf gdb binutils file && rm -rf /var/lib/apt/lists/*
```

```console
$ podman build --platform linux/arm64 -t localhost/perf-bookworm .
...
Successfully tagged localhost/perf-bookworm:latest
$ podman run --rm -it --privileged --platform linux/arm64 -v "$PWD":/w:Z -w /w localhost/perf-bookworm bash
```

Dalej polecenia z prefiksem `[linux] $` wykonują się w tym kontenerze. `--privileged` jest potrzebne, bo bez niego `perf` kończy się błędem `No permission to enable task-clock event.`. Katalog roboczy Maca jest zamontowany jako `/w`. `--privileged` zdejmuje większość izolacji kontenera, więc używaj go tylko z własnym obrazem i na maszynie deweloperskiej, a nie dla usługi na produkcji.

### `perf stat`: liczniki

```console
[linux] $ perf --version
perf version 6.1.194
[linux] $ perf stat ./obj2_linux_strip indeksy
(sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
9.8 ms na przebieg

 Performance counter stats for './obj2_linux_strip indeksy':

           6119.92 msec task-clock:u                     #    1.000 CPUs utilized          
                 0      context-switches:u               #    0.000 /sec                   
                 0      cpu-migrations:u                 #    0.000 /sec                   
             17165      page-faults:u                    #    2.805 K/sec                  
   <not supported>      cycles:u                                                    
   <not supported>      instructions:u                                              
   <not supported>      branches:u                                                  
   <not supported>      branch-misses:u                                             

       6.118816963 seconds time elapsed

       6.059560000 seconds user
       0.045535000 seconds sys
```

Liczniki programowe działają: czas procesora, przełączenia kontekstu, błędy stron. **Liczniki sprzętowe (cykle, instrukcje, gałęzie) są `<not supported>`.** Kontener działa w maszynie wirtualnej Podmana, a ta nie udostępnia jednostki PMU procesora (`/sys/bus/event_source/devices/` ma tylko `software`, `tracepoint`, `kprobe`, `uprobe` i `breakpoint`). Na fizycznej maszynie z Linuksem zobaczysz tu liczby. Przyrostek `:u` oznacza, że liczony jest tylko kod użytkownika (`perf_event_paranoid` = 2). Przebieg trwał 9,8 ms, tyle samo co na macOS (9,6 ms w sekcji 3).

### `perf record` i `perf report`: adresy zamiast nazw

```console
[linux] $ perf record -g -o perf2.data ./obj2_linux_strip indeksy stos > run_linux.txt
[ perf record: Woken up 22 times to write data ]
[ perf record: Captured and wrote 5.392 MB perf2.data (24259 samples) ]
[linux] $ perf report -i perf2.data --stdio --no-children --sort dso,sym -g none | head -18
# To display the perf.data header info, please use --header/--header-only options.
#
#
# Total Lost Samples: 0
#
# Samples: 24K of event 'cpu-clock:upppH'
# Event count (approx.): 6064750000
#
# Overhead  Shared Object     Symbol                      
# ........  ................  ............................
#
     8.08%  obj2_linux_strip  [.] 0x00000000005aecb0
     6.40%  obj2_linux_strip  [.] 0x00000000005aecc4
     6.30%  obj2_linux_strip  [.] 0x00000000005aecd8
     2.29%  obj2_linux_strip  [.] 0x000000000058b930
     2.27%  obj2_linux_strip  [.] 0x000000000058b984
     2.01%  obj2_linux_strip  [.] 0x00000000005aece4
     1.93%  obj2_linux_strip  [.] 0x00000000005b4ee4
```

Bez sprzętowych liczników `perf record` próbkuje zdarzeniem programowym `cpu-clock` (domyślnie 4000 razy na sekundę: 24 259 próbek w 6 s). Obraz jest podobny jak w `sample`: **kod Darta nie ma nazw**. Jest jedna różnica na korzyść Linuksa. `perf` przypisuje próbki do pliku `obj2_linux_strip` i podaje **przesunięcie w tym pliku** (`0x5aecb0`), a nie adres w procesie. Snapshot jest bowiem odwzorowany prosto z pliku wykonywalnego. Widać to w zdarzeniach `mmap` zapisanych przez `perf`:

```console
[linux] $ perf script -i perf2.data --show-mmap-events | grep MMAP | grep obj2
obj2_linux_stri     3 45039.193749: PERF_RECORD_MMAP2 3/3: [0xaaaaca770000(0x2be000) @ 0x250000 00:2d 21 1]: r-xp /w/obj2_linux_strip
...
obj2_linux_stri     3 45039.196688: PERF_RECORD_MMAP2 3/3: [0xffffa3e4f000(0x56000) @ 0x580000 00:2d 21 1]: r-xp /w/obj2_linux_strip
[linux] $ head -6 run_linux.txt
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
pid: 3, tid: 281473427960160, name DartWorker
os: linux arch: arm64 comp: no sim: no
build_id: '984bf7641d1cde3e125687de9e8a44e3'
isolate_dso_base: ffffa3e0f000, vm_dso_base: 0
isolate_instructions: ffffa3e4f000, vm_instructions: 0
```

Pierwsze odwzorowanie wykonywalne to runtime C++ (sekcja `.text` pliku ELF). Drugie, pod adresem `0xffffa3e4f000`, to kod Darta: ten sam adres co `isolate_instructions` w nagłówku śladu stosu. Leży w pliku od przesunięcia `0x580000`. W pliku `.debug` początek kodu (`_kDartSnapshotText`) ma adres `0x40000`:

```console
$ nm obj2_linux.debug | grep _kDartSnapshotText
0000000000040000 T _kDartSnapshotText
```

Snapshot zaczyna się więc w pliku wykonywalnym od `0x580000 − 0x40000 = 0x540000`. **Przesunięcie z `perf` − `0x540000` = adres w `.debug`.** W przeciwieństwie do `isolate_dso_base` z macOS ta wartość nie zależy od uruchomienia (ASLR jej nie zmienia). Może się zmienić dopiero przy innej kompilacji.

### Nazwy funkcji: `llvm-symbolizer`

Odpowiednikiem `atos` jest `llvm-symbolizer`. Opcja `--adjust-vma` przesuwa adresy z pliku `.debug` o podaną wartość, więc przesunięcia z `perf report` podajesz bez przeliczania:

```console
$ nix-shell -p llvm --run 'llvm-symbolizer --obj=obj2_linux.debug --adjust-vma=0x540000 0x5aecb0 0x58b930 0x5b4ee4'
String.indexOf
dart:core-patch/string_patch.dart:0:0

_StringBase._substringMatches
dart:core-patch/string_patch.dart:356:15

double._tryParseDouble
dart:core-patch/double_patch.dart:75:34

```

`llvm-symbolizer` podaje też plik i linię z DWARF. W przeciwieństwie do `atos` nie obcina początkowego podkreślenia (`_StringBase`). `addr2line` z binutils (w kontenerze) na tym samym pliku zwrócił `??`, a `gdb` (`info symbol`) nie znalazł symbolu. Najpewniej przeszkadzają im puste (`NOBITS`) sekcje kodu w pliku `-S`. Numer linii `gdb` jednak znalazł (`info line *0x6ecb0`).

> **Pułapka:** `perf` działa na **tym samym pliku**, który skompilowano z `-S`. Program skompilowany bez `-S` ma inny układ snapshotu (zawiera tablice pozycji w kodzie źródłowym). Plik `.debug` z innej kompilacji da nazwy wiarygodne z wyglądu, ale fałszywe (ćwiczenie 5).

### Cały profil i flame graph

Pełny profil wymaga nazw we wszystkich próbkach, nie tylko w kilku adresach. `perf script` wypisuje każdą próbkę z pełnym stosem. Ramki Darta mają postać `<przesunięcie> [unknown] (/w/obj2_linux_strip)`:

```console
[linux] $ perf script -i perf2.data > perf2.script
```

Poniższe narzędzie (na Macu) zamienia takie ramki na nazwy z pliku `.debug`. Tablicę symboli bierze z `nm -n`. Przepisany `perf script` wypisuje na stdout, a ranking funkcji na szczycie stosu na stderr:

<!-- pomin -->
```dart
import 'dart:io';

/// Użycie: dart run symbolizuj_perf.dart <perf.script> <plik.debug> <przesuniecie_hex> <nazwa_programu>
/// Zamienia ramki `[unknown] (…/program)` z obszaru snapshotu na nazwy funkcji
/// Darta z pliku `-S`. Przepisany `perf script` idzie na stdout (np. do FlameGraph),
/// podsumowanie szczytów stosu na stderr.
void main(List<String> args) {
  final przesuniecie = int.parse(args[2], radix: 16);
  final program = args[3];

  // Tablica symboli z pliku .debug, posortowana po adresie (nm działa na ELF także na macOS).
  final nm = Process.runSync('nm', ['-n', args[1]]).stdout as String;
  final adresy = <int>[];
  final nazwy = <String>[];
  for (final l in nm.split('\n')) {
    final c = l.split(' ');
    if (c.length < 3 || (c[1] != 't' && c[1] != 'T')) continue;
    adresy.add(int.parse(c[0], radix: 16));
    nazwy.add(c.sublist(2).join(' '));
  }

  String? nazwa(int adres) {
    // Ostatni symbol o adresie <= adres (wyszukiwanie binarne).
    var lo = 0, hi = adresy.length - 1, wynik = -1;
    while (lo <= hi) {
      final s = (lo + hi) >> 1;
      if (adresy[s] <= adres) {
        wynik = s;
        lo = s + 1;
      } else {
        hi = s - 1;
      }
    }
    return wynik < 0 ? null : nazwy[wynik];
  }

  final ramka = RegExp(r'^(\s+)([0-9a-f]+) \[unknown\] \((\S+)\)$');
  final szczyty = <String, int>{};
  var probki = 0;
  var pierwszaRamka = false;
  final wyjscie = StringBuffer();
  for (final l in File(args[0]).readAsLinesSync()) {
    var linia = l;
    final m = ramka.firstMatch(l);
    if (m != null && m[3]!.endsWith('/$program')) {
      final offset = int.parse(m[2]!, radix: 16);
      if (offset >= przesuniecie) {
        final n = nazwa(offset - przesuniecie);
        if (n != null) linia = '${m[1]}${m[2]} $n (${m[3]})';
      }
    }
    if (l.isEmpty) {
      pierwszaRamka = false;
    } else if (!l.startsWith(RegExp(r'\s'))) {
      pierwszaRamka = true; // nagłówek próbki: następna linia to szczyt stosu
      probki++;
    } else if (pierwszaRamka) {
      pierwszaRamka = false;
      final t = linia.trim();
      final sym = t.substring(t.indexOf(' ') + 1, t.lastIndexOf(' ('));
      szczyty.update(sym, (v) => v + 1, ifAbsent: () => 1);
    }
    wyjscie.writeln(linia);
  }
  stdout.write(wyjscie);
  stderr.writeln('próbek: $probki');
  final top = szczyty.entries.toList()..sort((a, b) => b.value - a.value);
  for (final e in top.take(8)) {
    stderr.writeln('  ${(100 * e.value / probki).toStringAsFixed(1).padLeft(5)}%  ${e.key}');
  }
}
```

```console
$ dart run symbolizuj_perf.dart perf2.script obj2_linux.debug 540000 obj2_linux_strip > perf2_dart.script
próbek: 24259
   34.0%  String.indexOf
   13.5%  double._tryParseDouble
   13.0%  _StringBase._substringMatches
    8.3%  _StringBase.lastIndexOf
    6.4%  parsujIndeksy
    5.5%  String._substringUncheckedNative
    3.7%  _StringBase._lastNonWhitespace
    3.6%  RangeError.checkValidRange
```

To ten sam rozkład co z Time Profilera na macOS w sekcji 3 (33,3% `String.indexOf`, 14% `_tryParseDouble`, 14,3% `_substringMatches`). Kod AOT dla obu systemów jest generowany przez ten sam kompilator dla tej samej architektury. Fragment przepisanego stosu:

```text
	          5d2cb4 stub CallBootstrapNative (/w/obj2_linux_strip)
	          5bb31c double._toString (/w/obj2_linux_strip)
	          5a19ec double.toString (/w/obj2_linux_strip)
	          5807f0 _StringBase._interpolate (/w/obj2_linux_strip)
	          5b443c generujObj (/w/obj2_linux_strip)
	          5b3a64 main (/w/obj2_linux_strip)
	          5b59ec main (/w/obj2_linux_strip)
	          5be564 _Closure.call (/w/obj2_linux_strip)
	          5b5df8 _delayEntrypointInvocation.<anonymous closure> (/w/obj2_linux_strip)
	          5be564 _Closure.call (/w/obj2_linux_strip)
	          5b7330 _RawReceivePort._handleMessage (/w/obj2_linux_strip)
	          5d29bc stub InvokeDartCode (/w/obj2_linux_strip)
	          3e70f0 [unknown] (/w/obj2_linux_strip)
	          3e8960 [unknown] (/w/obj2_linux_strip)
```

Stosy są pełne: `perf record -g` rozwija stos po wskaźnikach ramek, a kod AOT Darta na arm64 je utrzymuje. Ramki poniżej `stub InvokeDartCode` należą do runtime'u C++ (przesunięcia poniżej `0x540000`). Runtime nie ma symboli, poza eksportowanymi funkcjami `Dart_*` (`nm -D obj2_linux_strip` wypisuje 557 symboli dynamicznych). W stosach zdarzają się podwójne ramki tej samej funkcji z adresami różniącymi się o 1 (np. `5b57b3` i `5b57b4` w `parsujIndeksy`). To artefakt rozwijania stosu, a nie rekurencja.

Przepisany `perf script` ma format, który czytają skrypty FlameGraph Brendana Gregga:

```console
$ nix-shell -p flamegraph --run 'stackcollapse-perf.pl perf2_dart.script > perf2.folded && flamegraph.pl --title "obj2 indeksy (AOT, Linux arm64)" perf2.folded > perf2.svg'
$ wc -l perf2.folded
     123 perf2.folded
```

`perf2.folded` to 123 unikalne stosy z wagami, a `perf2.svg` to interaktywny wykres do otwarcia w przeglądarce. Najszersza wieża to `main;main;parsujIndeksy;…;String.indexOf`. Obok stoją `_StringBase.lastIndexOf;_StringBase._substringMatches` i `double._parse;double._tryParseDouble`.

### JIT: mapa symboli dla `perf`

W VM JIT dla Linuksa istnieją flagi, których nie ma w buildzie dla macOS: `--generate-perf-events-symbols` i `--generate-perf-jitdump`. Oto one na liście `dart --print-flags` w obrazie `dart:stable` (Dart 3.14.3, linux_arm64):

```text
generate_perf_events_symbols: false (Generate events symbols for profiling with perf (disables dual code mapping))
generate_perf_jitdump: false (Generate jitdump file to use with perf-inject (disables dual code mapping))
```

Pierwsza flaga zapisuje plik `/tmp/perf-<pid>.map` z adresem i nazwą każdej skompilowanej funkcji. `perf report` czyta go sam. Obraz to `dart:stable` z doinstalowanym `linux-perf` (`localhost/dart-perf`):

```console
[linux] $ perf record -g -o perf_jit.data dart --generate-perf-events-symbols obj2.dart indeksy
(sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
8.7 ms na przebieg
[ perf record: Woken up 23 times to write data ]
[ perf record: Captured and wrote 5.665 MB perf_jit.data (25183 samples) ]
[linux] $ ls -la /tmp
...
-rw-r--r--. 1 root root 1702552 Dec 11 19:17 perf-3.map
[linux] $ perf report -i perf_jit.data --stdio --no-children --sort dso,sym -g none | grep -v "^#" | head -8
    35.68%  [JIT] tid 3                            [.] *dart.core__OneByteString@0150898_indexOf
    12.62%  [JIT] tid 3                            [.] *dart.core__StringBase@0150898_lastIndexOf
    11.64%  [JIT] tid 3                            [.] *dart.core_double__tryParseDouble@0150898
    11.44%  [JIT] tid 3                            [.] dart.core__StringBase@0150898__substringMatches@0150898
     9.02%  [JIT] tid 3                            [.] *::_parsujIndeksy
     5.38%  [JIT] tid 3                            [.] dart.core__OneByteString@0150898__substringUncheckedNative@0150898
     4.75%  [JIT] tid 3                            [.] *dart.core_double__parse@0150898
     4.38%  [JIT] tid 3                            [.] *dart.core_RangeError_checkValidRange
```

Nazwy mają format wewnętrzny VM: biblioteka, klasa, nazwa i sufiks prywatności (`@0150898`). Gwiazdka oznacza kod zoptymalizowany. To jedyna droga do profilu z nazwami bez żadnych plików `.debug`, ale dotyczy **JIT**, a nie programu, który wysyłasz.

> **Pułapka:** plik mapy leży w `/tmp` procesu. W kontenerze z `--rm` znika razem z kontenerem. `perf report` uruchomiony w nowym kontenerze pokazał te same próbki jako gołe adresy `[JIT] tid 3 [.] 0x0000ffff98845064`. Raport rób w tej samej sesji albo zamontuj `/tmp` z zewnątrz.

**W programie AOT ta flaga nie działa.** Runtime AOT dla Linuksa jej nie zna: uruchomienie programu AOT dla Linuksa z `DART_VM_OPTIONS=--generate-perf-events-symbols` kończy się komunikatem `Setting VM flags failed: Unrecognized flags: generate_perf_events_symbols`. Nie jest też potrzebna: kod AOT nie powstaje w czasie działania, tylko leży w pliku, a jego symbole są w `.debug`. Ponadto `perf` szuka mapy `perf-<pid>.map` dla anonimowych obszarów pamięci (tam JIT umieszcza kod), a snapshot AOT jest odwzorowany z pliku. Flagę `--generate-perf-jitdump` (format `jitdump` dla `perf inject`) widać na liście flag, ale tutaj z niej nie korzystamy.

---

## 5. Bez narzędzi systemowych

**`NativeRuntime.streamTimelineTo` z `enableProfiler: true`** ([2.3](03-timeline.md), sekcja 6) to jedyny sposób na profil z nazwami funkcji Darta w AOT bez plików `.debug` i bez narzędzi systemowych. W pliku Perfetto z programu AOT była nazwa funkcji `praca`. Ograniczenia: widać tylko kod Darta (bez C/C++ z FFI i bez wątków systemowych), a program musi sam włączyć nagrywanie.

> **W aplikacji graficznej:** profiler systemowy jest jedynym, który widzi naraz backend Darta, bibliotekę natywną wołaną przez FFI (np. dekoder obrazów w C) i resztę procesu. Użyj go, gdy podejrzewasz, że czas ginie na granicy Dart–C. Na Linuksie dodatkowo `perf` sam podaje przesunięcia niezależne od ASLR, a flame graph pokazuje cały proces na jednym obrazku. Profil samego Darta lepiej zbierać w JIT ([2.2](02-profiler-cpu.md)) albo przez `streamTimelineTo`.

## Ściągawka

| Narzędzie | Co daje dla AOT | Na co uważać |
|-----------|-----------------|--------------|
| `nm program` | tylko symbole runtime'u C++ (610 w przykładzie) | funkcji Darta tam nie ma |
| `dart compile exe -S plik.debug` | plik Mach-O („dSYM companion”), a dla Linuksa ELF, z symbolami funkcji Darta | adresy względem początku snapshotu |
| `isolate_dso_base` | adres, pod który runtime załadował snapshot | znany tylko w działającym procesie: z nagłówka śladu stosu DWARF |
| `sample <pid> <s>` | drzewo wywołań i „top of stack” | ramki Darta jako `??? (in <unknown binary>)` |
| `xctrace record --template 'Time Profiler'` | ślad Instruments, eksport do XML | ramki Darta jako adresy |
| `atos -o plik.debug -l <baza> <adresy>` | nazwy funkcji Darta dla adresów | zła baza → adresy bez nazw |
| `NativeRuntime.streamTimelineTo(..., enableProfiler: true)` | próbki z nazwami Darta w pliku Perfetto, bez narzędzi zewnętrznych | tylko wątki Darta ([2.3](03-timeline.md)) |
| `perf stat` (Linux) | czas, przełączenia, błędy stron, liczniki sprzętowe | w maszynie wirtualnej liczniki sprzętowe są `<not supported>` |
| `perf record -g` + `perf report` (Linux) | próbki ze stosami | kod Darta jako przesunięcia w pliku programu, bez nazw |
| `llvm-symbolizer --adjust-vma=<przesunięcie snapshotu>` | nazwy funkcji Darta dla przesunięć z `perf` | plik `.debug` musi pochodzić z **tej samej** kompilacji |
| `dart --generate-perf-events-symbols` (Linux, JIT) | mapa `/tmp/perf-<pid>.map`, `perf` sam nazywa funkcje | tylko VM JIT dla Linuksa; runtime AOT tej flagi nie zna |

---

## Podsumowanie

1. W programie z `dart compile exe` kod Darta leży w snapshocie, którego system nie zna. `nm` pliku wykonywalnego nie pokazuje funkcji Darta, a `sample` i Time Profiler pokazują je jako `???`/adresy.
2. `dart compile exe -S plik.debug` daje plik Mach-O z symbolami funkcji Darta, z adresami względem początku snapshotu.
3. Adres w procesie − `isolate_dso_base` = adres w `.debug`. Bazę odczytasz z nagłówka śladu stosu DWARF (program z `-S`), osobno dla każdego uruchomienia.
4. `atos -o plik.debug -l <baza> <adresy>` zamienia adresy na nazwy. Agregacja raportu `sample` albo tabeli `time-profile` z `xctrace export` to kilkadziesiąt linii Darta.
5. `xctrace record --template 'Time Profiler' --target-stdout … --launch -- program` nagrywa ślad z wyjściem programu. `--time-limit` kończy go `SIGKILL`.
6. Linux: `perf stat` daje liczniki (sprzętowe tylko poza maszyną wirtualną), `perf record -g` i `perf report` dają próbki ze stosami. Kod Darta widać jako przesunięcia w pliku programu. Odejmij od nich początek snapshotu w pliku (z `perf script --show-mmap-events` i `_kDartSnapshotText`) albo podaj go jako `llvm-symbolizer --adjust-vma`.
7. Przepisany `perf script` z nazwami Darta to wejście dla `stackcollapse-perf.pl` i `flamegraph.pl`. Plik `.debug` musi pochodzić z tej samej kompilacji co profilowany program.
8. `--generate-perf-events-symbols` działa tylko w VM JIT dla Linuksa (mapa `/tmp/perf-<pid>.map`). Runtime AOT i build dla macOS tej flagi nie mają. Bez narzędzi systemowych zostaje `NativeRuntime.streamTimelineTo(enableProfiler: true)`.

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie są symbole? (Przewidź wynik)

Program `app.dart` ma funkcję `renderujKafelek`. Kompilujesz go dwa razy: `dart compile exe app.dart -o a` i `dart compile exe -S app.debug app.dart -o b`. Ile wyników da każde z poleceń: `nm a | grep -c renderujKafelek`, `nm b | grep -c renderujKafelek`, `nm app.debug | grep -c renderujKafelek`? Czy coś się zmieni, gdy obie kompilacje dostaną `--target-os linux --target-arch arm64`?

<details><summary>Odpowiedź</summary>

`0`, `0` i (zwykle) `2`. Ani plik wykonywalny z symbolami śladów stosu (`a`), ani bez nich (`b`) nie ma symboli funkcji Darta w tablicy symboli Mach-O: kod Darta jest w snapshocie traktowanym jak dane. Symbole są tylko w pliku `-S`. Dla `parsujIndeksy` w sekcji 1 były to dwa wpisy pod różnymi adresami. Jeśli funkcja zostanie w całości wstawiona w wywołującego albo usunięta przez *tree shaking* (bo nigdzie nie jest używana), nie będzie jej nawet w `.debug`.

Dla Linuksa wynik jest ten sam: `0`, `0`, `2`. Plik wykonywalny ELF jest pozbawiony tablicy symboli (`nm obj2_linux_strip` wypisuje `no symbols`, zostają tylko symbole dynamiczne runtime'u widoczne przez `nm -D`), a plik `-S` jest plikiem ELF z symbolami funkcji Darta (sekcja 4).

</details>

### Ćwiczenie 2: `atos` milczy (Znajdź błąd)

Ktoś odczytał bazę z `vmmap`:

```console
$ vmmap 12982 | grep obj2_strip
__TEXT                      102ad4000-102f2c000    [ 4448K  1424K     0K     0K] r-x/r-x SM=COW          /sciezka/obj2_strip
$ atos -o obj2.debug -l 0x102ad4000 0x10300acb0 0x10300acd8 0x10300acc4
0x10300acb0
0x10300acd8
0x10300acc4
```

`atos` oddaje adresy bez nazw. Co jest nie tak?

<details><summary>Odpowiedź</summary>

`0x102ad4000` to adres załadowania pliku wykonywalnego (segment `__TEXT` runtime'u C++), a nie snapshotu Darta. Symbole w `obj2.debug` są względne wobec początku snapshotu. Z tą bazą adresy wypadają poza zakres symboli i `atos` nie ma czego wypisać. Właściwa baza to `isolate_dso_base` z nagłówka śladu stosu **tego samego procesu**:

```console
$ grep isolate_dso_base run2.txt
isolate_dso_base: 102fd8000, vm_dso_base: 0
$ atos -o obj2.debug -l 0x102fd8000 0x10300acb0 0x10300acd8 0x10300acc4
String.indexOf (in obj2.debug) (string_patch.dart:0)
String.indexOf (in obj2.debug) (string_patch.dart:0)
String.indexOf (in obj2.debug) (string_patch.dart:0)
```

</details>

### Ćwiczenie 3: Baza na żądanie (Przepisz idiomatycznie)

W sekcjach 1–3 program wypisywał cały ślad stosu (`print(StackTrace.current)`) na standardowe wyjście, żeby ujawnić `isolate_dso_base`. To zaśmieca wyjście programu. Przepisz to tak, żeby baza była wypisywana na `stderr` tylko przy ustawionej zmiennej środowiskowej `POKAZ_BAZE` i żeby kod działał też w JIT i w AOT bez `-S`.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:io';

/// Zwraca adres bazowy snapshotu Darta (isolate_dso_base) albo null.
/// Dostępny tylko w programie AOT skompilowanym z -S (ślady DWARF).
String? bazaSnapshotu() {
  for (final linia in StackTrace.current.toString().split('\n')) {
    final m = RegExp(r'isolate_dso_base: ([0-9a-f]+)').firstMatch(linia);
    if (m != null) return m[1];
  }
  return null;
}

void main() {
  if (Platform.environment.containsKey('POKAZ_BAZE')) {
    stderr.writeln('isolate_dso_base: ${bazaSnapshotu() ?? 'brak (JIT albo AOT bez -S)'}');
  }
  print('praca...');
}
// Oczekiwane wyjście:
// praca...
```

```console
$ POKAZ_BAZE=1 dart run baza.dart
isolate_dso_base: brak (JIT albo AOT bez -S)
praca...
$ dart compile exe -S baza.debug baza.dart -o baza
Generated: /sciezka/baza
$ POKAZ_BAZE=1 ./baza
isolate_dso_base: 104938000
praca...
$ ./baza
praca...
$ dart compile exe baza.dart -o baza_bez
Generated: /sciezka/baza_bez
$ POKAZ_BAZE=1 ./baza_bez
isolate_dso_base: brak (JIT albo AOT bez -S)
praca...
```

Bez `-S` program AOT wypisuje ślady stosu z nazwami funkcji (symbolizowane przez runtime), więc nagłówka z bazą nie ma. Wtedy jednak i tak nie masz pliku `.debug` do `atos`.

</details>

### Ćwiczenie 4: Symbolizacja raportu `sample` (Zadanie)

Napisz narzędzie, które czyta raport `sample` (sekcję *Sort by top of stack*), zamienia adresy z zakresu snapshotu na nazwy przez jedno wywołanie `atos`, sumuje próbki według funkcji i osobno wypisuje najczęstsze ramki natywne.

<details><summary>Rozwiązanie referencyjne</summary>

<!-- pomin -->
```dart
import 'dart:io';

/// Użycie: dart run symbolizuj_sample.dart <wynik-sample.txt> <plik.debug> <isolate_dso_base>
/// Czyta sekcję „Sort by top of stack” raportu `sample` i nazywa adresy Darta.
void main(List<String> args) {
  final linie = File(args[0]).readAsLinesSync();
  final baza = int.parse(args[2], radix: 16);
  final start = linie.indexWhere((l) => l.startsWith('Sort by top of stack'));
  final wpis = RegExp(r'^\s+(.*?)\s+(?:\[0x([0-9a-f]+)\])?\s+(\d+)$');

  final probki = <int, int>{}; // adres Darta -> próbki
  final inne = <String, int>{}; // symbol natywny -> próbki
  for (final l in linie.skip(start + 1)) {
    final m = wpis.firstMatch(l);
    if (m == null) break; // koniec sekcji
    final ile = int.parse(m[3]!);
    final adres = m[2] == null ? null : int.parse(m[2]!, radix: 16);
    if (adres != null && adres >= baza) {
      probki[adres] = ile;
    } else {
      inne[m[1]!.split('  (in').first] = ile;
    }
  }
  final adresy = probki.keys.toList();
  final wynik = Process.runSync('atos', [
    '-o', args[1], '-l', '0x${args[2]}',
    for (final a in adresy) '0x${a.toRadixString(16)}',
  ]);
  final nazwy = (wynik.stdout as String).trim().split('\n');
  final funkcje = <String, int>{};
  for (var i = 0; i < adresy.length; i++) {
    final n = nazwy[i].split(' (in ').first;
    funkcje.update(n, (v) => v + probki[adresy[i]]!, ifAbsent: () => probki[adresy[i]]!);
  }
  final razem = funkcje.values.fold(0, (a, b) => a + b);
  print('próbek w kodzie Darta: $razem (adresów: ${adresy.length})');
  for (final e in (funkcje.entries.toList()..sort((a, b) => b.value - a.value)).take(6)) {
    print('  ${(100 * e.value / razem).toStringAsFixed(1).padLeft(5)}%  ${e.key}');
  }
  print('najczęstsze ramki natywne (czekanie wątków pomocniczych):');
  for (final e in (inne.entries.toList()..sort((a, b) => b.value - a.value)).take(2)) {
    print('  ${e.value.toString().padLeft(5)}  ${e.key}');
  }
}
```

```console
$ dart run symbolizuj_sample.dart sample2.txt obj2.debug 102fd8000
próbek w kodzie Darta: 1538 (adresów: 87)
   39.3%  String.indexOf
   15.0%  double._tryParseDouble
   14.0%  StringBase._substringMatches
    7.0%  StringBase.lastIndexOf
    5.9%  parsujIndeksy
    5.1%  String._substringUncheckedNative
najczęstsze ramki natywne (czekanie wątków pomocniczych):
   3434  __psynch_cvwait
   3434  __workq_kernreturn
```

Wynik zgadza się z Time Profilerem z sekcji 3. Liczba próbek w Darcie (1538) jest mniejsza niż czas trwania (2 s × 1 próbka/ms) z dwóch powodów: sekcja *Sort by top of stack* pomija adresy z mniej niż 5 próbkami, a `sample` na obciążonej maszynie nie zawsze trafia w swój okres.

</details>

### Ćwiczenie 5: Nazwy, które kłamią (Znajdź błąd)

Ktoś profiluje w kontenerze Linux arm64 program `obj2_linux` skompilowany **bez** `-S`. Plik `.debug` ma z innej kompilacji tego samego źródła, wykonanej z `-S obj2_linux.debug`:

```console
[linux] $ perf report -i perf.data --stdio --no-children --sort dso,sym -g none | grep obj2
    14.68%  obj2_linux        [.] 0x00000000005c5a34
    12.97%  obj2_linux        [.] 0x00000000005c5a5c
     2.72%  obj2_linux        [.] 0x000000000059d1d4
...
$ nix-shell -p llvm --run 'llvm-symbolizer --obj=obj2_linux.debug --adjust-vma=0x540000 0x5c5a34 0x5c5a5c 0x59d1d4'
stub FfiCallbackTrampoline
dart:core-patch/object_patch.dart:0:0

stub FfiCallbackTrampoline
dart:core-patch/object_patch.dart:0:0

_iterablePartsToStrings
dart:core/iterable.dart:1003:24

```

Wychodzi, że 28% czasu parser OBJ spędza w trampolinie FFI, której nie używa. Co jest nie tak i jak tego uniknąć?

<details><summary>Odpowiedź</summary>

Plik `.debug` nie pasuje do profilowanego programu. Kompilacja bez `-S` zostawia w snapshocie tablice pozycji w kodzie źródłowym (stąd symboliczne ślady stosu) i ma inny układ kodu: `obj2_linux` ma 6,4 MB, a `obj2_linux_strip` 6,2 MB. Te same przesunięcia trafiają więc w inne funkcje. `llvm-symbolizer` nie ma jak tego wykryć: każdy adres w zakresie snapshotu ma *jakiś* najbliższy symbol.

Profiluj ten plik, który powstał razem z `.debug`. Zgodność sprawdzisz po identyfikatorze: `build_id` z nagłówka śladu stosu programu (z `-S`) jest równy identyfikatorowi ELF pliku `.debug`:

```console
$ file obj2_linux.debug
obj2_linux.debug: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, BuildID[md5/uuid]=984bf7641d1cde3e125687de9e8a44e3, with debug_info, not stripped
$ grep build_id run_linux.txt
build_id: '984bf7641d1cde3e125687de9e8a44e3'
```

Po profilowaniu `obj2_linux_strip` te same narzędzia dają `String.indexOf`, `_StringBase._substringMatches` i `double._tryParseDouble`, jak w sekcji 4.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Pamięć i odśmiecanie (GC)](04-pamiec-i-gc.md) · **Następny moduł:** [Jak VM wykonuje kod](../03-wydajnosc/01-jak-vm-wykonuje-kod.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
