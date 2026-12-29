---
id: "3.2"
title: "Pragmy i inspekcja kodu maszynowego"
difficulty: "advanced"
section: "03-wydajnosc"
prerequisites:
  - "Jak VM wykonuje kod"
---

# 3.2 Pragmy i inspekcja kodu maszynowego

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Jak VM wykonuje kod](01-jak-vm-wykonuje-kod.md) (czytanie IL, potok AOT `aotil.sh`), adnotacje z [9.1, część 1](../../01-jezyk/09-libraries/01-libraries-packages.md)
- **Cele nauki:**
  1. Wiedzieć, które pragmy VM istnieją w Darcie 3.14.2, które są przeznaczone dla zwykłego kodu, a które są wewnętrzne — i że literówka w pragmie przechodzi bez ostrzeżenia.
  2. Sterować wbudowywaniem (`vm:prefer-inline`, `vm:never-inline`) i sprawdzać efekt w `--print-inlining-tree` oraz pomiarem.
  3. Rozumieć koszt i ryzyko pragm niebezpiecznych: `vm:unsafe:no-bounds-checks` i `vm:unsafe:no-interrupts`.
  4. Używać pragm „semantycznych” (`vm:keep-name`, `vm:invisible`, `vm:notify-debugger-on-exception`, `vm:isolate-unsendable`, `vm:deeply-immutable`) i weryfikować je na żywo.
  5. Czytać kod maszynowy z `--disassemble-optimized` w JIT i w AOT, także dla Linuksa x86_64 bez maszyny z tym procesorem.

> **Środowisko:** Dart SDK 3.14.2 z Homebrew na macOS arm64. Wydruki IL i asemblera AOT pochodzą z ręcznego potoku `gen_kernel_aot` + `gen_snapshot` (skrypt `aotil.sh` z [3.1](01-jak-vm-wykonuje-kod.md#jak-zobaczyć-il-w-aot)). Kod dla Linuksa (arm64 i x86_64) pokazują kompilatory skrośne `gen_snapshot_macos_arm64_linux_*`, które `dart compile exe --target-os linux` pobiera do `~/.dart/dartdev/sdk_cache/3.14.2/`. Nie potrzeba do tego ani Linuksa, ani procesora x86_64.

---

Po lekturze wydruku IL zwykle chce się coś z nim zrobić: zmusić kompilator do wbudowania funkcji, pozbyć się sprawdzenia zakresu w pętli albo zachować nazwę klasy, którą zniszczyłoby zaciemnianie. Do tego służą pragmy. Dopisuje się je jedną linią i łatwo uznać, że skoro kod się kompiluje, to działają. Tymczasem literówka nie daje żadnego ostrzeżenia, część pragm działa tylko w AOT, a te „niebezpieczne” zamieniają czytelny wyjątek w uszkodzoną pamięć albo wątek, którego nie da się zatrzymać.

`@pragma('nazwa')` to zwykła adnotacja z `dart:core`. Język jej nie interpretuje; czytają ją konkretne narzędzia — tu: kompilator VM. Lista pragm VM jest w źródłach SDK, w pliku `runtime/docs/pragmas.md` (wersja dla tagu 3.14.2 jest źródłem wszystkich informacji w tym module).

Dlatego każdą pragmę w tym module sprawdzamy dwa razy: pomiarem i tym, co widać w wygenerowanym kodzie. Kolejno są to wbudowywanie, dwie pragmy wyłączające zabezpieczenia, wyrównanie pętli, pragmy zmieniające zachowanie programu widziane przez debuger, stosy i isolate'y, a na końcu czytanie samego asemblera, także dla procesora, którego nie masz.

---

## 1. Pragmy w ogóle — i pułapka literówki

Pełna lista z `runtime/docs/pragmas.md` (Dart 3.14.2) dzieli pragmy na cztery grupy:

- **Do ogólnego użytku:** `vm:entry-point`, `vm:never-inline`, `vm:prefer-inline`, `vm:notify-debugger-on-exception`, `vm:keep-name`, `vm:external-name`, `vm:invisible`, `vm:always-consider-inlining`, `vm:platform-const`, `vm:platform-const-if`, `weak-tearoff-reference`, `vm:isolate-unsendable`, `vm:awaiter-link`, `vm:deeply-immutable`, `vm:align-loops`, `vm:no-sanitize-thread`, `external-effect`, `track-creation-locations`.
- **Niebezpieczne, ale dostępne:** `vm:unsafe:no-interrupts`, `vm:unsafe:no-bounds-checks`, `vm:shared` (eksperymentalne pole statyczne wspólne dla isolate'ów jednej grupy, bez synchronizacji).
- **Wewnętrzne (tylko biblioteki SDK):** `vm:exact-result-type`, `vm:recognized`, `vm:idempotent`, `vm:cachable-idempotent`, `vm:force-optimze` (sic — z literówką w nazwie).
- **Testowe:** `vm:testing.*`, wymagają flagi `--enable-testing-pragmas`.

Ten moduł omawia te, których działanie da się zmierzyć albo zobaczyć. Pragmy są wskazówkami dla konkretnej VM, a nie częścią języka, więc po aktualizacji SDK sprawdź ich efekt ponownie. `vm:awaiter-link` dotyczy asynchronicznych stosów wywołań (moduł [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md)), a `vm:platform-const` pozwala kompilatorowi AOT potraktować np. getter oparty na `Platform.isMacOS` jako stałą, gdy system docelowy jest znany.

> **Pułapka:** pragma to tylko napis. `@pragma('vm:prefer_inline')` (podkreślnik zamiast myślnika) albo `@pragma('vm:prefer-inlinee')` kompiluje się bez ostrzeżenia analizatora i kompilatora — i nic nie robi. To samo dotyczy pragm wewnętrznych: `@pragma('vm:exact-result-type', 'dart:core#_Smi')` w zwykłym kodzie przechodzi kompilację bez słowa. Efekt pragmy potwierdzaj: wydrukiem (`--print-inlining-tree`, `--print-flow-graph-optimized`) albo pomiarem.

---

## 2. Wbudowywanie: `vm:prefer-inline` i `vm:never-inline`

Wbudowanie (*inlining*) usuwa koszt wywołania, ale ważniejsze jest co innego: po wbudowaniu kompilator widzi kod wywoływanej funkcji **w kontekście** — może usunąć alokacje domknięć, rozpakować liczby, wyeliminować powtarzające się sprawdzenia. Inliner VM ma heurystyki (flagi `inlining_*` w `dart --print-flags`), które czasem odmawiają.

Przykład: wygładzanie sygnału jądrem 5-elementowym z obsługą brzegów. Funkcja `probka` ma lokalne domknięcie `at` i pętlę — trzy identyczne kopie różnią się tylko pragmą:

```dart
import 'dart:typed_data';

// Wygładzanie 1D jądrem 5-elementowym z obsługą brzegów.
double probka(Float64List s, int i) {
  double at(int j) => s[j < 0 ? 0 : (j >= s.length ? s.length - 1 : j)];
  var acc = 0.0;
  acc += at(i - 2) * 0.0625;
  acc += at(i - 1) * 0.25;
  acc += at(i) * 0.375;
  acc += at(i + 1) * 0.25;
  acc += at(i + 2) * 0.0625;
  for (var k = 0; k < 3; k++) {
    acc = acc * 0.999 + at(i + k) * 0.001;
  }
  return acc;
}

@pragma('vm:prefer-inline')
double probkaWbudowana(Float64List s, int i) {
  double at(int j) => s[j < 0 ? 0 : (j >= s.length ? s.length - 1 : j)];
  var acc = 0.0;
  acc += at(i - 2) * 0.0625;
  acc += at(i - 1) * 0.25;
  acc += at(i) * 0.375;
  acc += at(i + 1) * 0.25;
  acc += at(i + 2) * 0.0625;
  for (var k = 0; k < 3; k++) {
    acc = acc * 0.999 + at(i + k) * 0.001;
  }
  return acc;
}

@pragma('vm:never-inline')
double probkaNigdy(Float64List s, int i) {
  double at(int j) => s[j < 0 ? 0 : (j >= s.length ? s.length - 1 : j)];
  var acc = 0.0;
  acc += at(i - 2) * 0.0625;
  acc += at(i - 1) * 0.25;
  acc += at(i) * 0.375;
  acc += at(i + 1) * 0.25;
  acc += at(i + 2) * 0.0625;
  for (var k = 0; k < 3; k++) {
    acc = acc * 0.999 + at(i + k) * 0.001;
  }
  return acc;
}

double petla(Float64List s) {
  var w = 0.0;
  for (var i = 0; i < s.length; i++) {
    w += probka(s, i);
  }
  return w;
}

double petlaWbudowana(Float64List s) {
  var w = 0.0;
  for (var i = 0; i < s.length; i++) {
    w += probkaWbudowana(s, i);
  }
  return w;
}

double petlaNigdy(Float64List s) {
  var w = 0.0;
  for (var i = 0; i < s.length; i++) {
    w += probkaNigdy(s, i);
  }
  return w;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  final s = Float64List.fromList([
    for (var i = 0; i < 1000000; i++) (i % 17) / 17,
  ]);
  pomiar('domyślnie', () => petla(s));
  pomiar('vm:prefer-inline', () => petlaWbudowana(s));
  pomiar('vm:never-inline', () => petlaNigdy(s));
}
// Przykładowe wyjście (zależy od maszyny):
// domyślnie                34.02 ms  (470586.11899932206)
// vm:prefer-inline         4.46 ms  (470586.11899932206)
// vm:never-inline          30.61 ms  (470586.11899932206)
```

```console
$ dart compile exe inline.dart -o inline && ./inline
domyślnie                13.32 ms  (470586.11899932206)
vm:prefer-inline         6.61 ms  (470586.11899932206)
vm:never-inline          14.64 ms  (470586.11899932206)
```

W JIT pragma dała **7,6×**, w AOT **2×**. Dlaczego heurystyka odmówiła i co się zmieniło, pokazuje `--print-inlining-tree` (flaga VM — wypisuje dla każdej optymalizowanej funkcji drzewo decyzji; tu wybrane linie):

```console
$ dart --print-inlining-tree inline.dart
...
Inlining into: 'file:///sciezka/inline.dart_::_petla'
    growth: 0.083333 (24 -> 2)
  16 _TypedListBase@8027147.get_length
  NO 30 ::.probka - Early heuristic
...
Inlining into: 'file:///sciezka/inline.dart_::_petlaWbudowana'
    growth: 11.375000 (24 -> 273)
  30 ::.probkaWbudowana
    88 ::.probkaWbudowana_at
      22 _TypedListBase@8027147.get_length
...
Inlining into: 'file:///sciezka/inline.dart_::_petlaNigdy'
  NO 30 ::.probkaNigdy - vm:never-inline
```

`probka` odrzucona już we wczesnej heurystyce (ma pętlę i domknięcie). Bez wbudowania każde wywołanie `probka` **alokuje kontekst i obiekt domknięcia** `at`. Po wbudowaniu domknięcie też zostaje wbudowane (`probkaWbudowana_at`), więc alokacje znikają, a kod pętli rośnie z 24 do 273 instrukcji IL. W AOT ta sama flaga też działa (`./aotil.sh inline.dart --print-inlining-tree`); tam domyślnie `probka` odpada z powodem `Heuristic fail`.

> **Pułapka:** `vm:prefer-inline` na funkcji wywoływanej z wielu miejsc powiela jej kod w każdym. Większy kod to gorsze wykorzystanie pamięci podręcznej instrukcji i dłuższa kompilacja. Stosuj punktowo, w gorących pętlach wskazanych przez profiler ([2.2](../02-profilowanie/02-profiler-cpu.md)), i mierz.

`vm:never-inline` ma dwa praktyczne zastosowania: w benchmarkach (żeby kompilator nie „przejrzał” mierzonej funkcji i nie złożył jej ze stałymi) i przy czytaniu IL — funkcja zostaje osobnym bytem, który da się odfiltrować. W samym kodzie produkcyjnym przydaje się rzadko, np. dla zimnej ścieżki błędu w gorącej funkcji.

`vm:always-consider-inlining` to łagodniejsza wersja: nie wymusza wbudowania, ale sprawia, że inliner nie zniechęca się po pierwszej nieudanej próbie i ponawia ją w kolejnych miejscach wywołań (np. gdy w danym kontekście typy argumentów są znane i funkcja się „kurczy”). Przeznaczona dla funkcji ogólnych, które dopiero po specjalizacji stają się małe.

---

## 3. `vm:unsafe:no-bounds-checks`

Każdy dostęp `lista[i]` sprawdza, czy `0 <= i < length`. Kompilator usuwa sprawdzenia, które potrafi udowodnić jako zbędne (np. `i` w pętli `for (i = 0; i < l.length; i++)` dla tej samej listy), ale nie wie nic o wartościach **odczytanych z innej tablicy**. Typowy przypadek graficzny — obraz z paletą:

```dart
import 'dart:typed_data';

@pragma('vm:never-inline')
void zPalety(Uint8List indeksy, Uint32List paleta, Uint32List wynik) {
  for (var i = 0; i < indeksy.length; i++) {
    wynik[i] = paleta[indeksy[i]];
  }
}

@pragma('vm:never-inline')
@pragma('vm:unsafe:no-bounds-checks')
void zPaletyBezSprawdzen(Uint8List indeksy, Uint32List paleta, Uint32List wynik) {
  for (var i = 0; i < indeksy.length; i++) {
    wynik[i] = paleta[indeksy[i]];
  }
}

void main() {
  final w = Uint32List(4);
  zPalety(Uint8List.fromList([0, 1, 2, 3]), Uint32List.fromList([5, 6, 7, 8]), w);
  zPaletyBezSprawdzen(Uint8List.fromList([3, 2, 1, 0]), Uint32List.fromList([5, 6, 7, 8]), w);
  print(w);
}
// Oczekiwane wyjście:
// [8, 7, 6, 5]
```

IL w AOT — wnętrze pętli:

```console
$ ./aotil.sh paleta.dart --print-flow-graph-optimized --print-flow-graph-filter=zPalety
==== file:///sciezka/paleta.dart_::_zPaletyBezSprawdzen (RegularFunction)
...
 18:     v38 <- LoadIndexed:24([_Uint8List] v2, v6 T{<:int}) [0, 255] int64
 20:     v39 <- LoadIndexed:26([_Uint32List] v3, v38 T{_Smi}) [0, 4294967295] uint32
 22:     StoreIndexed:28([_Uint32List] v4, v6 T{<:int}, v39 T{_Smi}, NoStoreBarrier)
==== file:///sciezka/paleta.dart_::_zPalety (RegularFunction)
...
 26:     v38 <- LoadIndexed:24([_Uint8List] v2, v6 T{<:int}) [0, 255] int64
 28:     GenericCheckBound:26(v33 T{_Smi}, v38 T{_Smi}) [0, 255] int64
 30:     v39 <- LoadIndexed:26([_Uint32List] v3, v38 T{_Smi}) [0, 4294967295] uint32
 32:     GenericCheckBound:28(v35 T{_Smi}, v6 T{<:int}) [0, v30-1] int64
 34:     StoreIndexed:28([_Uint32List] v4, v6 T{<:int}, v39 T{_Smi}, NoStoreBarrier)
```

Odczyt `indeksy[i]` nie ma sprawdzenia w żadnej wersji (pętla idzie po `indeksy.length`). W wersji domyślnej zostały dwa: indeks do palety (nieznana wartość z zakresu 0–255 względem nieznanej długości palety) i zapis `wynik[i]` (pętla jest po długości *innej* listy). W kodzie maszynowym `--disassemble-optimized` każde `GenericCheckBound` to `cmp` + `bcs` (skok do rzucenia `RangeError`) — pętla domyślna ma 22 instrukcje, bez sprawdzeń 14.

Pomiar dla obrazu 4 Mpx (tu bez `vm:never-inline` — funkcje wbudowują się w domknięcia pomiaru, a pragma `no-bounds-checks` działa także po wbudowaniu):

```dart
import 'dart:typed_data';

// Pobieranie kolorów z palety według indeksów (typowe dla obrazów z paletą).
void zPalety(Uint8List indeksy, Uint32List paleta, Uint32List wynik) {
  for (var i = 0; i < indeksy.length; i++) {
    wynik[i] = paleta[indeksy[i]];
  }
}

@pragma('vm:unsafe:no-bounds-checks')
void zPaletyBezSprawdzen(
  Uint8List indeksy,
  Uint32List paleta,
  Uint32List wynik,
) {
  for (var i = 0; i < indeksy.length; i++) {
    wynik[i] = paleta[indeksy[i]];
  }
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  const n = 1 << 22;
  final indeksy = Uint8List.fromList([
    for (var i = 0; i < n; i++) (i * 7) & 255,
  ]);
  final paleta = Uint32List.fromList([
    for (var i = 0; i < 256; i++) 0xff000000 | i,
  ]);
  final wynik = Uint32List(n);
  pomiar('ze sprawdzeniami', () {
    zPalety(indeksy, paleta, wynik);
    return wynik[12345];
  });
  pomiar('no-bounds-checks', () {
    zPaletyBezSprawdzen(indeksy, paleta, wynik);
    return wynik[12345];
  });
}
// Przykładowe wyjście (zależy od maszyny):
// ze sprawdzeniami         4.44 ms  (4278190223)
// no-bounds-checks         4.52 ms  (4278190223)
```

```console
$ dart run bounds.dart
ze sprawdzeniami         4.44 ms  (4278190223)
no-bounds-checks         4.52 ms  (4278190223)
$ dart compile exe bounds.dart -o bounds && ./bounds
ze sprawdzeniami         3.50 ms  (4278190223)
no-bounds-checks         2.70 ms  (4278190223)
```

W JIT bez różnicy — pragma działa **tylko w AOT**, zgodnie z dokumentacją. W AOT zysk ok. 25% (w innych uruchomieniach 3,87 → 2,38 ms). To dużo jak na trzy instrukcje, bo pętla jest bardzo krótka.

> **Pułapka:** bez sprawdzeń `paleta[300]` nie rzuci `RangeError`, tylko odczyta cudzą pamięć (albo zapisze — przy `wynik[i]`), co kończy się błędnym wynikiem, uszkodzeniem sterty albo awarią procesu daleko od miejsca błędu. Używaj wyłącznie w funkcjach, w których poprawność indeksów gwarantujesz **przed** pętlą — np. sprawdzając raz `paleta.length == 256` i `wynik.length >= indeksy.length` i rzucając wyjątek, jeśli nie. Najpierw spróbuj bezpiecznych metod: pętla po długości tej samej listy, do której piszesz, i stała długość tablic znana kompilatorowi.

---

## 4. `vm:unsafe:no-interrupts`

W każdej pętli zoptymalizowanego kodu jest `CheckStackOverflow` — dwie instrukcje porównujące wskaźnik stosu z limitem w strukturze wątku. VM wykorzystuje tę samą komórkę do **przerywania** isolate'u: żądanie GC (*safepoint*), wiadomości o wysokim priorytecie (np. `Isolate.kill(priority: Isolate.immediate)`), pauza debugera, próbkowanie profilera. Pragma usuwa te sprawdzenia z pętli funkcji.

```dart
import 'dart:typed_data';

int sumaKwadratow(Int32List l) {
  var s = 0;
  for (var i = 0; i < l.length; i++) {
    s += l[i] * l[i];
  }
  return s;
}

@pragma('vm:unsafe:no-interrupts')
int sumaKwadratowBezPrzerwan(Int32List l) {
  var s = 0;
  for (var i = 0; i < l.length; i++) {
    s += l[i] * l[i];
  }
  return s;
}

void pomiar(String nazwa, Object? Function() f, {int powtorzen = 15}) {
  for (var i = 0; i < 3; i++) f(); // rozgrzewka (JIT)
  var najlepszy = 1 << 62;
  Object? wynik;
  for (var r = 0; r < powtorzen; r++) {
    final sw = Stopwatch()..start();
    wynik = f();
    if (sw.elapsedMicroseconds < najlepszy) najlepszy = sw.elapsedMicroseconds;
  }
  final ms = (najlepszy / 1000).toStringAsFixed(2);
  print('${nazwa.padRight(24)} $ms ms  ($wynik)');
}

void main() {
  final l = Int32List.fromList([for (var i = 0; i < 1 << 22; i++) i & 1023]);
  pomiar('domyślnie', () => sumaKwadratow(l));
  pomiar('vm:unsafe:no-interrupts', () => sumaKwadratowBezPrzerwan(l));
}
// Przykładowe wyjście (zależy od maszyny):
// domyślnie                5.12 ms  (1463868719104)
// vm:unsafe:no-interrupts  3.73 ms  (1463868719104)
```

```console
$ dart compile exe interrupts.dart -o interrupts && ./interrupts
domyślnie                2.46 ms  (1463868719104)
vm:unsafe:no-interrupts  2.20 ms  (1463868719104)
```

W AOT zysk ~10%, w JIT wyniki skakały między uruchomieniami w obie strony (3,7–6,0 ms dla obu wersji) — nie traktuj ich jako dowodu. Kosztem jest utrata możliwości przerwania:

```dart
import 'dart:io';
import 'dart:isolate';

int licz(int n) {
  var s = 0;
  for (var i = 0; i < n; i++) {
    s = (s + i) & 0xffff;
  }
  return s;
}

@pragma('vm:unsafe:no-interrupts')
int liczBezPrzerwan(int n) {
  var s = 0;
  for (var i = 0; i < n; i++) {
    s = (s + i) & 0xffff;
  }
  return s;
}

void worker(bool bezPrzerwan) {
  // kilka sekund liczenia
  final w = bezPrzerwan ? liczBezPrzerwan(1 << 31) : licz(1 << 31);
  print('worker skończył: $w');
}

Future<void> main(List<String> args) async {
  final bezPrzerwan = args.contains('bez');
  final sw = Stopwatch()..start();
  final wyjscie = ReceivePort();
  final iso = await Isolate.spawn(worker, bezPrzerwan, onExit: wyjscie.sendPort);
  await Future<void>.delayed(const Duration(milliseconds: 200));
  iso.kill(priority: Isolate.immediate);
  await wyjscie.first;
  print('${bezPrzerwan ? 'no-interrupts' : 'domyślnie'}: isolate zakończony po ${sw.elapsedMilliseconds} ms');
  exit(0);
}
// Przykładowe wyjście (zależy od maszyny):
// domyślnie: isolate zakończony po 219 ms
```

```console
$ dart compile exe kill.dart -o kill
$ ./kill
domyślnie: isolate zakończony po 203 ms
$ ./kill bez
no-interrupts: isolate zakończony po 5545 ms
```

W AOT worker z pragmą **nie dał się zabić**, dopóki pętla się nie skończyła (5,5 s zamiast 0,2 s; „worker skończył” się nie wypisało, bo `kill` zadziałał przy pierwszym sprawdzeniu po wyjściu z funkcji). Tak samo zachowałby się wobec żądania GC innego isolate'u z tej samej grupy — wszystkie czekałyby na niego. W JIT (`dart run kill.dart bez`) isolate zginął po 222 ms: funkcja wywołana raz wykonuje się w kodzie nieoptymalizowanym/OSR, w którym sprawdzenia zostają.

> **W aplikacji graficznej:** backend liczący w isolate'ach musi dać się anulować, gdy użytkownik zmieni parametry w połowie obliczeń. `vm:unsafe:no-interrupts` stosuj tylko na krótkich funkcjach-liściach (mikrosekundy), nigdy na pętli przetwarzającej cały obraz.

---

## 5. `vm:align-loops` na Apple Silicon

Dokumentacja mówi: wyrównuje nagłówki pętli do 32 bajtów na x64 i arm64, **z wyjątkiem Apple Silicon**, gdzie Apple odradza wyrównywanie celów skoków. Potwierdza to porównanie kodu maszynowego AOT tej samej funkcji z pragmą i bez niej na macOS arm64: poza adresami wydruki `--disassemble-optimized` są identyczne (25 linii, te same instrukcje). Na Macu z Apple Silicon ta pragma nic nie robi; na Linuksie x64 może pomóc pętlom, których wydajność skacze w zależności od położenia w pamięci — ale to sprawdzaj pomiarem na docelowej maszynie.

---

## 6. Pragmy semantyczne

Poprzednie pragmy miały przyspieszać. Te zmieniają to, co program pokazuje i na co pozwala: jakie nazwy zostają w skompilowanym pliku, które ramki widać w stosie, kiedy zatrzyma się debuger i które obiekty wolno wysłać do innego isolate'u. Ich efekt widać więc w zachowaniu, a nie w czasie wykonania.

### `vm:keep-name` — nazwy po obfuskacji

```dart
class Wezel {}

@pragma('vm:keep-name')
class WezelSceny {}

void main() {
  print(Wezel().runtimeType);
  print(WezelSceny().runtimeType);
}
```

```console
$ dart run nazwy.dart
Wezel
WezelSceny
$ dart compile exe --extra-gen-snapshot-options=--obfuscate nazwy.dart -o nazwy && ./nazwy
Tj
WezelSceny
```

Obfuskacja (ukryta opcja `--extra-gen-snapshot-options=--obfuscate`; mapę nazw zapisuje dodatkowo `--extra-gen-snapshot-options=--save-obfuscation-map=mapa.json`) zamienia nazwy na krótkie ciągi. Jeśli twój kod używa `runtimeType.toString()` do serializacji, logów albo jako klucza — pragma `vm:keep-name` zachowuje nazwę tej jednej klasy.

### `vm:invisible` — ukrycie ramki w stosie

```dart
// Pomocnik techniczny, którego nie chcemy widzieć w stosach wywołań.
@pragma('vm:invisible')
void zPomiarem(void Function() f) => f();

void obsluzKlatke() {
  // Wypisz nazwy funkcji z dwóch pierwszych ramek stosu.
  final ramki = StackTrace.current.toString().split('\n').take(2);
  for (final r in ramki) {
    print(r.split(' (').first);
  }
}

void main() {
  zPomiarem(obsluzKlatke);
}
// Oczekiwane wyjście:
// #0      obsluzKlatke
// #1      main
```

Bez pragmy druga ramka to `#1      zPomiarem`. Tak samo w AOT. Przydatne w opakowaniach (logowanie, pomiar czasu, strefy), które zaśmiecają każdy stos.

### `vm:notify-debugger-on-exception` — połknięte wyjątki widoczne dla debugera

```dart
@pragma('vm:notify-debugger-on-exception')
int bezpieczneParsowanie(String s) {
  try {
    return int.parse(s);
  } on FormatException {
    return 0; // błąd połknięty — ale debuger się o nim dowie
  }
}

void main() {
  print(bezpieczneParsowanie('12') + bezpieczneParsowanie('x'));
}
```

Zwykłe uruchomienie wypisuje `12`. Z VM Service i pauzą na nieobsłużonych wyjątkach (moduł [1.2](../01-debugowanie/02-debugowanie-z-kodu-i-cli.md)) isolate **zatrzymuje się** na złapanym `FormatException`:

```console
$ dart run --enable-vm-service=0 --pause-isolates-on-unhandled-exceptions --warn-on-pause-with-no-debugger notify.dart
vm-service: isolate (4695007006682771) 'main' has no debugger attached and is paused due to exception.  Connect to the Dart VM service to debug.
The Dart VM service is listening on http://127.0.0.1:57354/<TOKEN>=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:57354/<TOKEN>=/devtools/?uri=ws://127.0.0.1:57354/<TOKEN>=/ws
```

Bez pragmy ten sam program wypisuje `12` i kończy działanie. Zastosowanie: biblioteki, które łapią wszystkie wyjątki (np. pętla obsługi zadań w workerze), a mimo to chcesz, żeby debuger zatrzymał się w miejscu błędu.

### `vm:isolate-unsendable` — zakaz wysyłania

```dart
import 'dart:isolate';

// Uchwyt do zasobu, który ma sens tylko w isolate'cie, który go utworzył.
@pragma('vm:isolate-unsendable')
class UchwytTekstury {
  final int id;
  UchwytTekstury(this.id);
}

Future<void> main() async {
  final uchwyt = UchwytTekstury(42);
  try {
    await Isolate.run(() => uchwyt.id);
  } on ArgumentError catch (e) {
    print((e.message as String).split(':').first);
    print(e.toString().contains('UchwytTekstury'));
  }
}
// Oczekiwane wyjście:
// Illegal argument in isolate message
// true
```

Bez pragmy obiekt zostałby po cichu skopiowany, a kopia uchwytu w innym isolate'cie wskazywałaby zasób, który nie jest jej (np. teksturę w kontekście GPU wątku UI).

### `vm:deeply-immutable` — współdzielenie zamiast kopiowania

Instancje klasy głęboko niezmiennej mogą być **współdzielone** przez isolate'y jednej grupy, bez kopiowania. Kompilator pilnuje warunków: klasa `final` (albo `sealed`), wszystkie pola `final` i typów głęboko niezmiennych:

```dart
// ❌ BŁĄD KOMPILACJI
@pragma('vm:deeply-immutable')
final class Zly {
  final List<int> l;
  Zly(this.l);
}

void main() {}
```

```console
$ dart run zly.dart
zly.dart:4:19: Error: Deeply immutable classes must only have deeply immutable instance fields. Deeply immutable types include 'int', 'double', 'bool', 'String', 'Pointer', 'Float32x4', 'Float64x2', 'Int32x4', function types and classes annotated with `@pragma('vm:deeply-immutable')`.
Try changing the type of this field to a deeply immutable type or mark the type of this field as deeply immutable.
  final List<int> l;
                  ^
```

Ten błąd zgłasza kompilator (CFE), a nie analizator — `dart analyze` pokazuje „No issues found!”. Ile daje współdzielenie, zmierzysz w ćwiczeniu 3.

---

## 7. Kod maszynowy: `--disassemble-optimized`

IL pokazuje zamiar kompilatora, ale nie to, ile instrukcji z niego powstało. Asembler odpowiada na to ostatnie i jest ostatecznym sprawdzianem, czy pętla robi tylko to, co powinna.

Flaga VM `--disassemble-optimized` (z filtrem `--print-flow-graph-filter=`) wypisuje kod maszynowy zoptymalizowanych funkcji; w JIT z komentarzami, z której instrukcji IL pochodzi dany fragment. Działa w SDK z dystrybucji (produktowa VM), w JIT i — przez ręczny potok `gen_snapshot` — w AOT. Ta sama mała funkcja:

```dart
@pragma('vm:never-inline')
int mnoz(int a, int b) => a * b;

void main(List<String> args) {
  var m = args.length;
  for (var k = 0; k < 200000; k++) {
    m ^= mnoz(k, k + m);
  }
  print(m);
}
// Oczekiwane wyjście:
// 5098845911242618017
```

JIT (arm64):

```console
$ dart --disassemble-optimized --print-flow-graph-filter=mnoz mnoz.dart
Code for optimized function 'file:///sciezka/mnoz.dart_::_mnoz' (RegularFunction) {
        ;; B0
        ;; B1
        ;; Enter frame
0x10eeaae50    a9bf79fd               stp fp, lr, [sp, #-16]!
0x10eeaae54    aa0f03fd               mov fp, sp
0x10eeaae58    91000771               add tmp2, pp, #0x1
0x10eeaae5c    a9bf61f1               stp tmp2, r24, [sp, #-16]!
0x10eeaae60    f842731b               ldr pp, [r24, #39]
0x10eeaae64    d100077b               sub pp, pp, #0x1
        ;; ParallelMove r1 <- fp[3]
0x10eeaae68    f9400fa1               ldr r1, [fp, #24]
        ;; v5 <- UnboxInt64:12(v2) [-9223372036854775808, 9223372036854775807] int64
0x10eeaae6c    9341fc22               asr r2, r1, #1
0x10eeaae70    36000041               tbzw r1, #0, 0x10eeaae78
0x10eeaae74    f8407022               ldr r2, [r1, #7]
        ;; ParallelMove r1 <- fp[2]
0x10eeaae78    f9400ba1               ldr r1, [fp, #16]
        ;; v6 <- UnboxInt64:12(v3) [-9223372036854775808, 9223372036854775807] int64
0x10eeaae7c    9341fc23               asr r3, r1, #1
0x10eeaae80    36000041               tbzw r1, #0, 0x10eeaae88
0x10eeaae84    f8407023               ldr r3, [r1, #7]
        ;; v4 <- BinaryInt64Op:12(* [tr], v5, v6) [-9223372036854775808, 9223372036854775807] int64
0x10eeaae88    9b037c41               mul r1, r2, r3
        ;; v7 <- BoxInt64(v4) [-9223372036854775808, 9223372036854775807] T{<:int}
0x10eeaae8c    ab010020               adds r0, r1, r1
0x10eeaae90    54000227               bvc 0x10eeaaed4
0x10eeaae94    f9436f42               ldr r2, [thr, #1752]
...
0x10eeaaeb8    f9002f40               str r0, [thr, #88]
0x10eeaaebc    d1003c00               sub r0, r0, #0xf
...
0x10eeaaed0    f8007001               str r1, [r0, #7]
        ;; ParallelMove r0 <- r0
        ;; DartReturn:16(v7 T{<:int})
0x10eeaaed4    f85f03bb               ldr pp, [fp, #-16]
0x10eeaaed8    d100077b               sub pp, pp, #0x1
0x10eeaaedc    aa1d03ef               mov sp, fp
0x10eeaaee0    a8c179fd               ldp fp, lr, [sp], #16 !
0x10eeaaee4    d65f03c0               ret
        ;; BoxInt64 slow path allocation of _Mint
0x10eeaaee8    f81f8de1               str r1, [sp, #-8]!
0x10eeaaeec    f9400b78               ldr r24, [pp, #16]   Code([Stub] AllocateMint)
...
}
```

AOT:

```console
$ ./aotil.sh mnoz.dart --disassemble-optimized --print-flow-graph-filter=_::_mnoz
Code for optimized function 'file:///sciezka/mnoz.dart_::_mnoz' (RegularFunction) {
0x10ca85650    9b027c20               mul r0, r1, r2
0x10ca85654    d65f03c0               ret
}
```

Ta sama funkcja: **dwie instrukcje w AOT** i kilkadziesiąt w JIT. W JIT parametry przychodzą na stosie jako obiekty (`fp[3]`, `fp[2]`), każdy trzeba rozpakować (`asr` dla Smi albo `ldr` z obiektu Mint — `tbzw` sprawdza najmłodszy bit), a wynik spakować z powrotem. Ponieważ iloczyny przekraczały zakres Smi, kompilator wygenerował ścieżkę `BoxInt64` z alokacją `_Mint` w miejscu (zwiększenie wskaźnika alokacji w strukturze wątku `[thr, #88]`) i wolną ścieżką przez `AllocateMint`. W AOT TFA wie, że `mnoz` jest wywoływana tylko z `int`, więc przekazuje surowe 64-bitowe wartości w rejestrach.

### Kod dla Linuksa, także x86_64

Gdy backend ma działać też na Linuksie, warto zajrzeć do kodu dla tej platformy. Szczególnie dla x86_64, bo to inny zestaw instrukcji. Pierwsza kompilacja `dart compile exe --target-os linux --target-arch arm64|x64` pobiera skrośne wersje `gen_snapshot`:

```console
$ ls ~/.dart/dartdev/sdk_cache/3.14.2/
dartaotruntime_linux_arm64
dartaotruntime_linux_x64
gen_snapshot_macos_arm64_linux_arm64
gen_snapshot_macos_arm64_linux_x64
$ ~/.dart/dartdev/sdk_cache/3.14.2/gen_snapshot_macos_arm64_linux_x64 --version
Dart SDK version: 3.14.2 (stable) (Tue Dec 1 00:07:37 2026 -0800) on "macos_simx64"
```

Przyjmują te same flagi co `gen_snapshot` z SDK. Plik kernela robisz jak w `aotil.sh`, ale z `--target-os=linux`, a snapshot zapisujesz jako ELF:

```console
$ SDK=/opt/homebrew/share/flutter/bin/cache/dart-sdk
$ $SDK/bin/dartaotruntime $SDK/bin/snapshots/gen_kernel_aot.dart.snapshot \
    --platform $SDK/lib/_internal/vm_platform.dill --aot --target-os=linux -o mnoz_linux.dill mnoz.dart
$ ~/.dart/dartdev/sdk_cache/3.14.2/gen_snapshot_macos_arm64_linux_x64 --snapshot_kind=app-aot-elf --elf=mnoz_x64.so \
    --disassemble-optimized --print-flow-graph-filter=_::_mnoz mnoz_linux.dill
Code for optimized function 'file:///sciezka/mnoz.dart_::_mnoz' (RegularFunction) {
0x10d08a000    480faffe               imulq rdi,rsi
0x10d08a004    4889f8                 movq rax,rdi
0x10d08a007    c3                     ret
}
...
$ file mnoz_x64.so
mnoz_x64.so: ELF 64-bit LSB shared object, x86-64, version 1 (SYSV), dynamically linked, BuildID[md5/uuid]=4a0b7a0df798a67ba1d7603fa8dd486e, with debug_info, not stripped
```

Na x86_64 argumenty przychodzą w `rdi` i `rsi`, a wynik wraca w `rax`. Stąd trzecia instrukcja (`movq`), której na arm64 nie było. Wersja `..._linux_arm64` daje dla `mnoz` te same dwie instrukcje co na macOS (`mul r0, r1, r2; ret`). Dla tej funkcji kod arm64 jest na obu systemach identyczny, różni się tylko format pliku (ELF zamiast Mach-O). Dopisek `macos_simx64` w wersji pokazuje, że to kompilator dla x86_64 uruchomiony na Macu z arm64. Adresy w wydruku nie mają znaczenia, bo kod nie jest tu ładowany do docelowego procesu.

> **Pułapka:** plik kernela **zależy od systemu docelowego**. `gen_kernel_aot` z `--target-os` zamienia sprawdzenia platformy na stałe. Funkcja `int platforma() => Platform.isLinux ? 1 : 2;` (z `vm:never-inline`) skompilowała się do `movl rax,1; ret` z `--target-os=linux` i do `movl rax,2; ret` z `--target-os=macos`, w obu przypadkach przez ten sam `gen_snapshot` dla Linuksa x86_64. Kernel zrobiony dla macOS i podany kompilatorowi dla Linuksa pokaże więc kod, którego Linux nigdy nie wykona.

Jak czytać szybko: szukaj (1) wywołań `bl`/`blr` w gorącej pętli, (2) ścieżek alokacji (`Allocate...`), (3) par `cmp` + skok do kodu rzucającego wyjątek (sprawdzenia zakresu, `null`, typów), (4) `ldr tmp, [thr, #72]; cmp sp, tmp` — to `CheckStackOverflow`.

> **W aplikacji graficznej:** nie musisz czytać asemblera na co dzień. Zrób to raz dla najgorętszej pętli wskazanej przez profiler — zwykle od razu widać, czy problemem są alokacje, wywołania czy sprawdzenia, i która pragma (albo zmiana typu) ma szansę pomóc.

## Ściągawka

| Pragma | Co robi | Tryb | Na co uważać |
|--------|---------|------|--------------|
| `vm:prefer-inline` | wbuduj funkcję, jeśli to możliwe | JIT i AOT | rozmiar kodu rośnie; sprawdzaj pomiarem |
| `vm:never-inline` | nigdy nie wbudowuj | JIT i AOT | przydatne do benchmarków i czytania IL |
| `vm:always-consider-inlining` | inliner nie zniechęca się po pierwszej porażce | JIT i AOT | do funkcji, które zyskują na specjalizacji w kontekście |
| `vm:unsafe:no-bounds-checks` | usuwa sprawdzanie zakresu indeksów | **tylko AOT** | błędny indeks = odczyt/zapis cudzej pamięci |
| `vm:unsafe:no-interrupts` | usuwa `CheckStackOverflow` z pętli | AOT (w JIT bez efektu w przykładzie) | isolate nie reaguje na `kill`, GC i wiadomości OOB |
| `vm:align-loops` | wyrównanie nagłówków pętli do 32 B | x64, arm64 **poza** Apple Silicon | na Apple Silicon nic nie zmienia |
| `vm:entry-point` | chroni przed tree shakingiem (dostęp z C/embeddera) | AOT | omówione w [9.1, część 1](../../01-jezyk/09-libraries/01-libraries-packages.md) |
| `vm:keep-name` | zachowuje nazwę klasy/funkcji przy obfuskacji | AOT z `--obfuscate` | — |
| `vm:invisible` | funkcja nie pojawia się w stosie wywołań | JIT i AOT | utrudnia debugowanie, jeśli przesadzisz |
| `vm:notify-debugger-on-exception` | wyjątek złapany w tej funkcji traktowany jak nieobsłużony **dla debugera** | z VM Service | w zwykłym uruchomieniu bez efektu |
| `vm:isolate-unsendable` | instancji nie da się wysłać do innego isolate'u | JIT i AOT | błąd dopiero w czasie wykonania |
| `vm:deeply-immutable` | klasa głęboko niezmienna: współdzielona między isolate'ami bez kopiowania | JIT i AOT | ostre wymagania co do pól, sprawdzane przez kompilator |
| `vm:exact-result-type`, `vm:recognized`, `vm:idempotent`, `vm:force-optimze`… | wewnętrzne | tylko biblioteki SDK | w twoim kodzie: brak błędu, brak gwarancji |

---

## Podsumowanie

1. Pragmy VM są opisane w `runtime/docs/pragmas.md` w źródłach SDK; dzielą się na ogólne, niebezpieczne (`vm:unsafe:*`, `vm:shared`), wewnętrzne i testowe.
2. Literówka w pragmie i pragma wewnętrzna w zwykłym kodzie kompilują się bez ostrzeżenia. Efekt potwierdzaj wydrukiem lub pomiarem.
3. `vm:prefer-inline` potrafi dać kilkukrotne przyspieszenie, gdy wbudowanie usuwa alokacje (domknięcia, pakowanie) — w przykładzie 7,6× w JIT i 2× w AOT. `--print-inlining-tree` pokazuje decyzje i ich powody.
4. `vm:unsafe:no-bounds-checks` działa tylko w AOT; usuwa `GenericCheckBound` (ok. 25% w ciasnej pętli z paletą), ale zamienia błąd indeksu w uszkodzenie pamięci.
5. `vm:unsafe:no-interrupts` daje kilka procent, a odbiera możliwość przerwania isolate'u: w AOT `Isolate.kill` czekał 5,5 s na koniec pętli.
6. `vm:align-loops` na Apple Silicon nie zmienia kodu.
7. `vm:keep-name`, `vm:invisible`, `vm:notify-debugger-on-exception`, `vm:isolate-unsendable` i `vm:deeply-immutable` zmieniają zachowanie, nie szybkość — wyjątkiem jest `vm:deeply-immutable`, która eliminuje kopiowanie między isolate'ami.
8. `--disassemble-optimized` działa w JIT i (przez `gen_snapshot`) w AOT; ta sama funkcja może mieć 2 instrukcje w AOT i kilkadziesiąt w JIT. Kod AOT dla Linuksa x86_64 i arm64 pokażą skrośne `gen_snapshot_macos_arm64_linux_*` z `~/.dart/dartdev/sdk_cache/`, z kernelem zrobionym z `--target-os=linux`.

---

## Ćwiczenia

### Ćwiczenie 1: Nazwy po obfuskacji (Przewidź wynik)

Co wypisze ten program uruchomiony przez `dart run`, a co po `dart compile exe --extra-gen-snapshot-options=--obfuscate`? Czy wynik `==` się zmieni?

```dart
class Kamera {}

@pragma('vm:keep-name')
class Swiatlo {}

void main() {
  print('${Kamera().runtimeType} ${Swiatlo().runtimeType}');
  print(Kamera().runtimeType.toString() == 'Kamera');
}
// Oczekiwane wyjście:
// Kamera Swiatlo
// true
```

<details><summary>Odpowiedź</summary>

`dart run`: jak wyżej. Po obfuskacji `Kamera` dostaje krótką, wygenerowaną nazwę, `Swiatlo` zostaje, a porównanie daje `false`:

```console
$ dart compile exe --extra-gen-snapshot-options=--obfuscate kamera.dart -o kamera && ./kamera
Tj Swiatlo
false
```

(Konkretna nazwa, tu `Tj`, zależy od programu.) Wniosek: kod, który porównuje nazwy typów z napisami, psuje się dopiero w wydaniu z obfuskacją — testy w JIT tego nie wykryją. `vm:keep-name` albo — lepiej — jawne identyfikatory zamiast `runtimeType.toString()`.

</details>

### Ćwiczenie 2: Pragma, która nie działa (Znajdź błąd)

Ktoś skopiował benchmark z sekcji 2, dodał pragmę do `probkaWbudowana` — i różnicy nie ma: `domyślnie 21,92 ms`, „`vm:prefer-inline` 20,20 ms”. Kod się kompiluje, analizator milczy. Gdzie jest błąd i jak go wykryć bez czytania kodu linia po linii?

```diff
-@pragma('vm:prefer-inline')
+@pragma('vm:prefer_inline')
 double probkaWbudowana(Float64List s, int i) {
```

(Reszta programu bez zmian względem sekcji 2.)

<details><summary>Odpowiedź</summary>

W nazwie pragmy jest podkreślnik: `vm:prefer_inline` zamiast `vm:prefer-inline`. VM nie zna takiej pragmy i cicho ją ignoruje. Wykrywa to `--print-inlining-tree`:

```console
$ dart --print-inlining-tree literowka.dart 2>&1 | grep "probkaWbudowana -" | sort | uniq -c
   3   NO 30 ::.probkaWbudowana - Early heuristic
```

Funkcja nie została wbudowana z powodu heurystyki — gdyby pragma zadziałała, linii `NO` by nie było. Każdą pragmę wydajnościową weryfikuj takim wydrukiem albo przez IL, zanim uwierzysz pomiarowi.

</details>

### Ćwiczenie 3: Kolory do workera (Przepisz idiomatycznie)

Program wysyła milion kolorów do isolate'u. Przepisz klasę tak, żeby wysyłka była wielokrotnie tańsza, i zmierz w JIT i AOT. Jakie warunki musi spełnić klasa?

```dart
import 'dart:isolate';

final class Kolor {
  final double r, g, b;
  const Kolor(this.r, this.g, this.b);
}

Future<int> wyslij(List<Object> l) => Isolate.run(() => l.length);

Future<void> main() async {
  final kolory = [for (var i = 0; i < 1000; i++) Kolor(i / 1000, 0.5, 0.25)];
  print(await wyslij(kolory));
}
// Oczekiwane wyjście:
// 1000
```

<details><summary>Rozwiązanie referencyjne</summary>

Klasa jest już `final` i ma tylko pola `final double`, więc spełnia warunki `vm:deeply-immutable`. Trzeba dodać pragmę:

```dart
import 'dart:isolate';

final class Kolor {
  final double r, g, b;
  const Kolor(this.r, this.g, this.b);
}

@pragma('vm:deeply-immutable')
final class KolorNiezmienny {
  final double r, g, b;
  const KolorNiezmienny(this.r, this.g, this.b);
}

// Osobne funkcje: domknięcie przechwytuje tylko swoją listę (zob. 8.4).
Future<int> wyslij(List<Object> l) => Isolate.run(() => l.length);

Future<void> main() async {
  const n = 1000000;
  final zwykle = [for (var i = 0; i < n; i++) Kolor(i / n, 0.5, 0.25)];
  final niezmienne = [
    for (var i = 0; i < n; i++) KolorNiezmienny(i / n, 0.5, 0.25),
  ];

  for (var proba = 0; proba < 3; proba++) {
    final sw = Stopwatch()..start();
    await wyslij(zwykle);
    final tZwykle = sw.elapsedMilliseconds;
    sw.reset();
    await wyslij(niezmienne);
    final tNiezmienne = sw.elapsedMilliseconds;
    print('zwykłe: $tZwykle ms, deeply-immutable: $tNiezmienne ms');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// zwykłe: 306 ms, deeply-immutable: 6 ms
// zwykłe: 273 ms, deeply-immutable: 6 ms
// zwykłe: 253 ms, deeply-immutable: 6 ms
```

```console
$ dart compile exe kolory.dart -o kolory && ./kolory
zwykłe: 167 ms, deeply-immutable: 4 ms
zwykłe: 224 ms, deeply-immutable: 5 ms
zwykłe: 222 ms, deeply-immutable: 5 ms
```

Ok. 40–50× szybciej: lista (tablica wskaźników) nadal jest kopiowana, ale milion obiektów `KolorNiezmienny` — już nie. Warunki: klasa `final` lub `sealed`, wszystkie pola `final` i typów głęboko niezmiennych (`int`, `double`, `bool`, `String`, `Pointer`, typy SIMD, funkcje, inne klasy z tą pragmą); kompilator odrzuca resztę.

Gdyby wywołać `Isolate.run(() => zwykle.length)` i `Isolate.run(() => niezmienne.length)` bezpośrednio w `main`, obie wersje trwałyby ~300 ms. Oba domknięcia dzielą wtedy kontekst `main`, więc każde wysyła **obie** listy. To pułapka z modułu [8.4, część 1](../../01-jezyk/08-async/04-isolates.md); osobna funkcja `wyslij` ją usuwa.

</details>

### Ćwiczenie 4: Raport kosztownych instrukcji (Zadanie)

Napisz narzędzie `dart run il_raport.dart program.dart nazwaFunkcji`, które samo wykonuje potok AOT (`gen_kernel_aot` + `gen_snapshot --print-flow-graph-optimized`), wybiera IL dokładnie tej funkcji i zlicza instrukcje: `Box(`, `Unbox`, `CheckStackOverflow`, `GenericCheckBound`, `DispatchTableCall`, `InstanceCall`, `StaticCall`, `AllocateObject`. Sprawdź je na funkcjach `zPalety` i `zPaletyBezSprawdzen` z sekcji 3 oraz `mnoz` z sekcji 7.

<details><summary>Rozwiązanie referencyjne</summary>

<!-- pomin -->
```dart
import 'dart:io';

/// Kompiluje program w trybie AOT (gen_kernel_aot + gen_snapshot) i zlicza
/// w IL wskazanej funkcji instrukcje, które zwykle oznaczają koszt.
Future<void> main(List<String> args) async {
  if (args.length != 2) {
    stderr.writeln('użycie: dart run il_raport.dart program.dart nazwaFunkcji');
    exit(64);
  }
  final [program, funkcja] = args;
  // bin/dart -> katalog SDK
  final sdk = File(Platform.resolvedExecutable).parent.parent.path;
  final tmp = await Directory.systemTemp.createTemp('il_raport');
  try {
    final dill = '${tmp.path}/app.dill';
    final kernel = await Process.run('$sdk/bin/dartaotruntime', [
      '$sdk/bin/snapshots/gen_kernel_aot.dart.snapshot',
      '--platform',
      '$sdk/lib/_internal/vm_platform.dill',
      '--aot',
      '-o',
      dill,
      program,
    ]);
    if (kernel.exitCode != 0) throw StateError('gen_kernel: ${kernel.stderr}');
    final snap = await Process.run('$sdk/bin/utils/gen_snapshot', [
      if (Platform.isMacOS) ...[
        '--snapshot_kind=app-aot-macho-dylib',
        '--macho=${tmp.path}/app.so',
      ] else ...[
        '--snapshot_kind=app-aot-elf',
        '--elf=${tmp.path}/app.so',
      ],
      '--print-flow-graph-optimized',
      '--print-flow-graph-filter=_::_$funkcja',
      dill,
    ]);
    // gen_snapshot drukuje IL na stderr; filtr dopasowuje fragment nazwy,
    // więc zostawiamy tylko grafy dokładnie tej funkcji.
    final il = (snap.stderr as String)
        .split('*** BEGIN CFG')
        .where((g) => g.contains('_::_$funkcja ('))
        .join();
    if (il.isEmpty) {
      print('brak IL dla "$funkcja" (wbudowana w wywołującego?)');
      return;
    }
    const szukane = [
      'Box(',
      'Unbox',
      'CheckStackOverflow',
      'GenericCheckBound',
      'DispatchTableCall',
      'InstanceCall',
      'StaticCall',
      'AllocateObject',
    ];
    var cokolwiek = false;
    for (final s in szukane) {
      final ile = s.allMatches(il).length;
      if (ile > 0) {
        print('${s.padRight(20)} $ile');
        cokolwiek = true;
      }
    }
    if (!cokolwiek) print('brak kosztownych instrukcji');
  } finally {
    await tmp.delete(recursive: true);
  }
}
```

```console
$ dart run il_raport.dart paleta.dart zPalety
Unbox                5
CheckStackOverflow   1
GenericCheckBound    2
$ dart run il_raport.dart paleta.dart zPaletyBezSprawdzen
Unbox                3
CheckStackOverflow   1
$ dart run il_raport.dart mnoz.dart mnoz
brak kosztownych instrukcji
```

Na co uważać w takim narzędziu: (1) `gen_snapshot` drukuje IL na **stderr**, nie na stdout; (2) `--print-flow-graph-filter` dopasowuje **fragment** nazwy, więc filtr `zPalety` łapie też `zPaletyBezSprawdzen` — trzeba odsiać grafy po nagłówku; (3) ścieżkę do SDK można wyprowadzić z `Platform.resolvedExecutable` (`.../dart-sdk/bin/dart`), także gdy `dart` w `PATH` to skrypt Fluttera. `Unbox` w obu wersjach to rozpakowanie długości list przed pętlą, nie koszt w pętli.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Jak VM wykonuje kod](01-jak-vm-wykonuje-kod.md) · **Następny moduł:** [Struktury danych pod wydajność](03-struktury-danych.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
