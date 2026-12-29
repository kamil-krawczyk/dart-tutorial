---
id: "3.1"
title: "Jak VM wykonuje kod"
difficulty: "advanced"
section: "03-wydajnosc"
prerequisites:
  - "Rzetelny pomiar wydajności"
  - "Profiler CPU"
---

# 3.1 Jak VM wykonuje kod

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Rzetelny pomiar wydajności](../02-profilowanie/01-rzetelny-pomiar.md), [Profiler CPU](../02-profilowanie/02-profiler-cpu.md), znajomość modyfikatorów klas z [5.5, część 1](../../01-jezyk/05-oop/05-class-modifiers.md) i trybów kompilacji z [3.2 części 2](../../02-cli/03-uruchamianie-kompilacja/02-dart-compile.md)
- **Cele nauki:**
  1. Rozumieć, jak JIT przechodzi od kodu nieoptymalizowanego do zoptymalizowanego, co to jest spekulacja i deoptymalizacja — i umieć je zobaczyć flagami `--trace-compiler` i `--trace-deoptimization`.
  2. Rozumieć, czym AOT różni się od JIT: analiza całego programu (TFA), brak spekulacji, brak deoptymalizacji.
  3. Czytać fragmenty grafu przepływu (IL) z `--print-flow-graph-optimized` w JIT i w AOT i rozpoznawać w nich kosztowne instrukcje: `Box`, `CheckSmi`, `AssertAssignable`, `DispatchTableCall`, `InstanceCall`.
  4. Wiedzieć, kiedy `int` i `double` są „rozpakowane” (w rejestrze), a kiedy stają się obiektami na stercie, oraz ile kosztują `dynamic`, `num`, hierarchie przez `implements` i pola `late` — na podstawie pomiarów, a nie przekonań.

---

Profil wskazał gorącą funkcję, ale jej kod wygląda zwyczajnie: pętla i dodawanie. Ta sama pętla bywa jednak kilka razy wolniejsza zależnie od tego, jakim typem zadeklarowano listę, jakie wartości widziała funkcja wcześniej albo czy dziesiątki plików dalej ktoś dodał drugą klasę z metodą o tej samej nazwie. Z samego źródła nie da się tego wyczytać. Popularne rady w rodzaju „dodaj `final`, będzie szybciej” nie pomagają, a sprawdzenie ich wymaga zajrzenia w to, co kompilator faktycznie wygenerował.

Ten sam kod Darta może wykonywać się w dwóch trybach. **JIT** (`dart run`) kompiluje w trakcie działania i *zgaduje* typy na podstawie tego, co już widział; gdy zgadywanie zawiedzie, wycofuje się do wolniejszego kodu (*deoptymalizacja*). **AOT** (`dart compile exe`) kompiluje wszystko z góry, zna cały program, ale niczego nie może zgadywać — musi wygenerować kod poprawny dla każdego typu, który *może* się pojawić.

Moduł pokazuje oba tryby od środka: jak JIT przechodzi do kodu zoptymalizowanego i kiedy się z niego wycofuje, co AOT wie dzięki analizie całego programu oraz jak czytać wydruk pośredniej postaci kodu. Potem przychodzą konkretne koszty, każdy z pomiarem: pakowanie liczb, sposoby wywołania metod, `dynamic` i pola `late`. Nie trzeba zapamiętywać wszystkich instrukcji IL. Wystarczy rozpoznawać te kilka, które oznaczają alokację, sprawdzenie typu albo skok pośredni.

Wszystkie liczby w tym module pochodzą z MacBooka z Apple A18 Pro (2 rdzenie wydajnościowe + 4 energooszczędne), Dart 3.14.2. Maszyna była w trakcie pomiarów obciążona innymi procesami, dlatego helper zwraca **minimum** z 15 powtórzeń (najmniej zaszumiony estymator „czystego” czasu — zob. [2.1](../02-profilowanie/01-rzetelny-pomiar.md)). Wnioskuj ze stosunków, nie z wartości bezwzględnych.

Wszystkie benchmarki używają tego samego, minimalnego helpera:

```dart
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
  pomiar('pusta pętla', () {
    var s = 0;
    for (var i = 0; i < 1000; i++) {
      s += i;
    }
    return s;
  });
}
// Przykładowe wyjście (zależy od maszyny):
// pusta pętla              0.00 ms  (499500)
```

Wynik funkcji jest wypisywany — inaczej kompilator mógłby uznać obliczenia za martwy kod i je usunąć.

---

## 1. JIT: od kodu nieoptymalizowanego do zoptymalizowanego

`dart run` nie interpretuje kodu. Każda funkcja przy pierwszym wywołaniu jest kompilowana **szybko i bez optymalizacji** do kodu maszynowego. Ten kod robi dwie rzeczy naraz: wykonuje program i **zbiera informacje** — liczniki wywołań oraz, w każdym miejscu wywołania, typy odbiorców i argumentów (tzw. *inline cache*, IC). Gdy licznik funkcji przekroczy próg (flaga `optimization_counter_threshold`, domyślnie 30000; pętle też podbijają licznik), funkcja trafia do **kompilatora optymalizującego**. Ten działa domyślnie w osobnym wątku (`background_compilation: true`), a gotowy kod podmienia przy następnym wywołaniu.

Funkcja, która się nie kończy, nie może czekać na następne wywołanie — dlatego długie pętle są podmieniane w trakcie wykonywania: **OSR** (*on-stack replacement*).

Cały cykl życia funkcji w JIT wygląda tak:

```mermaid
stateDiagram-v2
    [*] --> Nieoptymalizowany: pierwsze wywołanie
    Nieoptymalizowany: kod nieoptymalizowany<br/>wykonuje i zbiera typy
    Zoptymalizowany: kod zoptymalizowany<br/>pod zebrane typy
    Nieoptymalizowany --> Zoptymalizowany: funkcja „gorąca”<br/>(albo OSR w długiej pętli)
    Zoptymalizowany --> Nieoptymalizowany: deoptymalizacja<br/>(przyszedł typ spoza spekulacji)
    Zoptymalizowany --> Zoptymalizowany: kolejne wywołania
```

Po deoptymalizacji funkcja znów zbiera typy, a przy ponownej optymalizacji kompilator uwzględnia także ten, który ją zepsuł. Nowy kod jest więc ogólniejszy i wolniejszy. Sekcja 2 pokazuje to na liczbach.

Program, na którym zobaczymy cały cykl życia:

```dart
// Gorąca funkcja: VM optymalizuje ją pod typy, które widziała do tej pory.
@pragma('vm:never-inline') // żeby suma nie została wtopiona w main (moduł 3.2)
num suma(List<num> dane) {
  num s = 0;
  for (var i = 0; i < dane.length; i++) {
    s += dane[i];
  }
  return s;
}

void main() {
  final calkowite = List<num>.generate(1000, (i) => i);
  var w = 0 as num;
  for (var k = 0; k < 20000; k++) {
    w = suma(calkowite); // tylko int -> kod zoptymalizowany pod Smi
  }
  print('int: $w');

  final mieszane = List<num>.generate(1000, (i) => i.isEven ? i : i + 0.5);
  print('mieszane: ${suma(mieszane)}'); // pierwszy double -> deoptymalizacja
}
// Oczekiwane wyjście:
// int: 499500
// mieszane: 499750.0
```

Flagi diagnostyczne kompilatora to **flagi VM**, nie opcje `dart run`. Trzeba je podać bezpośrednio po `dart`:

```console
$ dart run --trace-compiler deopt.dart
Could not find an option named "--trace-compiler".
...
$ dart --trace-compiler deopt.dart 2>&1 | grep -E "suma|osr"
Compiling function : 'file:///sciezka/deopt.dart_::_suma' @ token 76, size 196
--> 'file:///sciezka/deopt.dart_::_suma' entry: 0x10e92bb70 size: 608 time: 543 us
Compiling optimized function (background): 'file:///sciezka/deopt.dart_::_suma' @ token 76, size 196
--> 'file:///sciezka/deopt.dart_::_suma' entry: 0x10e92bde0 size: 200 time: 343 us
Compiling osr optimized function : 'file:///sciezka/deopt.dart_::_main' @ token 275, size 374
```

Widać trzy etapy: `suma` skompilowana bez optymalizacji (608 bajtów kodu), potem w tle zoptymalizowana (200 bajtów, czyli trzy razy mniej), a pętla w `main` podmieniona przez OSR. Pełną listę takich flag (ok. 270, z opisami) wypisuje `dart --print-flags plik.dart`.

> **Pułapka:** `dart run --flaga` przyjmuje tylko opcje wymienione w `dart run --help -v`. Wewnętrzne flagi VM (`--trace-*`, `--print-*`, `--optimization-counter-threshold` itd.) podajesz jako `dart --flaga plik.dart`. Akceptowane są obie pisownie: `--trace-compiler` i `--trace_compiler`.

### Co widzi kompilator optymalizujący

Flaga `--print-flow-graph-optimized` wypisuje pośrednią reprezentację (IL, *intermediate language*) każdej optymalizowanej funkcji, a `--print-flow-graph-filter=` zawęża wydruk do funkcji, których nazwa **zawiera** podany tekst (można podać kilka po przecinku). Wydruk poniżej skrócono tylko o linie `ParallelMove` (przesunięcia rejestrów):

```console
$ dart --print-flow-graph-optimized --print-flow-graph-filter=suma deopt.dart
==== file:///sciezka/deopt.dart_::_suma (RegularFunction)
  0: B0[graph]:0 {
      v0 <- Constant(#null) T{Null?}
      v3 <- Constant(#0) [0, 0] T{_Smi}
      v11 <- Constant(#1) [1, 1] T{_Smi}
}
  2: B1[function entry]:2 {
      v2 <- Parameter(0 @fp[2]) T{<:List<num>}
}
  4:     CheckClass:36(v2 Cids[1: _GrowableList@0150898 etc.  cid 93])
  8: B5[join]:34 pred(B1, B3) loop(0, h) {
      v4 <- phi(v3, v10) alive [-4611686018427387904, 4611686018427387903] T{_Smi}
      v5 <- phi(v3, v12) alive [0, 4611686018427387903] T{_Smi}
}
 10:     CheckStackOverflow:40(stack=0, loop=1)
 12:     v21 <- LoadField(v2 T{_GrowableList} . GrowableObjectArray.length) [0, 576460752303423487] T{_Smi}
 14:     Branch if RelationalOp:18(<, v5 T{_Smi}, v21 T{_Smi}) T{bool} goto (3, 4)
 16: B3[target]:24 loop(0)
 18:     v15 <- LoadField(v2 T{_GrowableList} . GrowableObjectArray.data) T{_List}
 20:     v16 <- LoadIndexed:30([_List] v15, v5 T{_Smi}) T{<:num}
 22:     CheckSmi:32(v16)
 24:     v10 <- BinarySmiOp:32(+, v4 T{_Smi}, v16 T{_Smi}) [-4611686018427387904, 4611686018427387903] T{_Smi}
 26:     v12 <- BinarySmiOp:28(+ [-o], v5 T{_Smi}, v11) [1, v21] T{_Smi}
 30: B4[target]:26
 32:     DartReturn:44(v4)
*** END CFG
int: 499500
mieszane: 499750.0
```

Jak to czytać:

- `vN <- ...` to wartości w postaci SSA (*static single assignment*: każda wartość jest przypisywana dokładnie raz), `B3`, `B5` — bloki podstawowe, `phi` — wartość zależna od tego, skąd przyszło sterowanie (tu: zmienne pętli).
- `T{...}` to typ, który kompilator wywnioskował; `[a, b]` — zakres wartości.
- `CheckClass` i `CheckSmi` to **strażnicy spekulacji**: „zakładam, że lista to `_GrowableList`, a element to Smi”. Jeśli założenie zawiedzie, następuje deoptymalizacja.
- `BinarySmiOp(+)` — dodawanie bezpośrednio na liczbach w słowie maszynowym, bez wywołania `num.+`. Typ deklarowany to `List<num>`, ale kod jest tak szybki, jakby był napisany dla `int`.

---

## 2. Deoptymalizacja na żywo

Ostatnie wywołanie `suma(mieszane)` dostaje `double`. `CheckSmi` zawodzi:

```console
$ dart --trace-deoptimization deopt.dart
int: 499500
== Deoptimizing code for 'file:///sciezka/deopt.dart_::_suma', code & frame, 
Eager deopt fp=000000016bc8e440 pc=0000000112babea0
Deoptimizing (reason 3 'CheckSmi') at pc=0000000112babea0 fp=000000016bc8e440 'file:///sciezka/deopt.dart_::_suma' (count 0)
Deopt created 1 frames
Deoptimizing 'file:///sciezka/deopt.dart_::_suma' (count 1)
  Function: file:///sciezka/deopt.dart_::_suma
  Line 6: '    s += dane[i];'
  Deopt args: 0
mieszane: 499750.0
```

VM przebudowuje ramkę stosu zoptymalizowanej funkcji w ramkę kodu nieoptymalizowanego i kontynuuje wykonanie w nim od miejsca, w którym zawiodła spekulacja (linia 6). Program działa poprawnie, tylko wolniej. Śledzenie trafia na **stderr**.

Ile to kosztuje? Ta sama funkcja, trzy fazy: najpierw tylko liczby całkowite, potem lista mieszana, potem znów tylko całkowite:

```dart
num suma(List<num> dane) {
  num s = 0;
  for (var i = 0; i < dane.length; i++) {
    s += dane[i];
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
  final calkowite = List<num>.generate(1000000, (i) => i % 100);
  final mieszane = List<num>.generate(1000000, (i) => i.isEven ? i % 100 : 0.5);

  num petla(List<num> l) {
    num w = 0;
    for (var k = 0; k < 20; k++) {
      w = suma(l);
    }
    return w;
  }

  pomiar('tylko int', () => petla(calkowite));
  pomiar('int + double', () => petla(mieszane));
  pomiar('znów tylko int', () => petla(calkowite));
}
// Przykładowe wyjście (zależy od maszyny):
// tylko int                16.20 ms  (49500000)
// int + double             69.66 ms  (24750000.0)
// znów tylko int           57.07 ms  (49500000)
```

I ten sam program skompilowany AOT:

```console
$ dart compile exe deopt_pomiar.dart -o deopt_pomiar && ./deopt_pomiar
tylko int                63.03 ms  (49500000)
int + double             109.59 ms  (24750000.0)
znów tylko int           74.86 ms  (49500000)
```

Wnioski dla backendu obliczeniowego:

1. **JIT po deoptymalizacji nie wraca do szybkiego kodu.** „Znów tylko int” jest 3–4 razy wolniejsze niż na początku, bo funkcja została przekompilowana z wiedzą, że widziała też `double`. Jedna „egzotyczna” wartość na początku działania programu może trwale spowolnić gorącą funkcję.
2. **AOT nie spekuluje**, więc nie ma deoptymalizacji — ale też nie ma szybkiej ścieżki. Dla `List<num>` AOT generuje ogólny kod, który jest tu ~4 razy wolniejszy od spekulującego JIT.
3. Typ deklarowany ma znaczenie przede wszystkim dla AOT. Gdyby `suma` przyjmowała `List<int>` albo `Int64List`, obie wersje byłyby szybkie.

Tak wygląda ta sama funkcja w AOT (jak uzyskać ten wydruk — sekcja 3):

```console
$ ./aotil.sh deopt.dart --print-flow-graph-optimized --print-flow-graph-filter=_suma
==== file:///sciezka/deopt.dart_::_suma (RegularFunction)
  0: B0[graph]:0 {
      v3 <- Constant(#0) [0, 0] T{_Smi}
      v27 <- UnboxedConstant(#0) [0, 0] int64
      v29 <- UnboxedConstant(#1) [1, 1] int64
}
  2: B1[function entry]:2 {
      v2 <- Parameter(0 @r1) T{_GrowableList}
}
  4:     CheckStackOverflow:8(stack=0, loop=0)
  8: B5[join]:28 pred(B1, B3) loop(0, h) {
      v4 <- phi(v3, v10 T{<:num}) alive T{<:num}
      v5 <- phi(v27 T{_Smi}, v12) alive [0, 4611686018427387903] int64 T{<:int}
}
 10:     CheckStackOverflow:34(stack=0, loop=1)
 12:     v21 <- LoadField(v2 T{_GrowableList} . GrowableObjectArray.length) [0, 576460752303423487] T{_Smi}
 14:     v24 <- UnboxInt64(v21 T{_Smi}) [v21, v21] int64
 16:     Branch if RelationalOp(<, v5, v24 T{_Smi}) T{bool} goto (3, 4)
 18: B3[target]:18 loop(0)
 20:     v15 <- LoadField(v2 . GrowableObjectArray.data) T{_List}
 22:     v28 <- LoadIndexed:24([_List] v15, v5 T{<:int}) T{<:num}
 24:     v34 <- LoadClassId(v4) int64
 26:     MoveArgument(sp[1] <- v4)
 28:     MoveArgument(sp[0] <- v28 T{<:num})
 30:     v10 <- DispatchTableCall( cid=v34 num.+<0>, v4, v28 T{<:num}) T{<:num}
 32:     v12 <- BinaryInt64Op(+ [tr], v5 T{<:int}, v29 T{_Smi}) [1, v24] int64
 36: B4[target]:20
 38:     DartReturn:36(v4)
*** END CFG
```

Zamiast `CheckSmi` + `BinarySmiOp` jest pełne wywołanie `num.+` przez tablicę metod (`DispatchTableCall`) dla **każdego** elementu. Za to AOT wie z analizy całego programu, że lista to zawsze `_GrowableList` — w JIT było to spekulowane (`CheckClass`), tu jest udowodnione (`T{_GrowableList}` przy parametrze).

> **Pułapka:** deoptymalizacje są **niedeterministyczne** w czasie: optymalizacja odbywa się w tle, więc przy obciążonej maszynie krótki program może się skończyć, zanim zoptymalizowany kod zostanie zainstalowany — i deoptymalizacji nie będzie. Do powtarzalnych eksperymentów dodaj `--no-background-compilation`.

> **W aplikacji graficznej:** backend, który najpierw parsuje plik konfiguracyjny (dużo `num`, `dynamic`, mieszanych typów), a potem liczy geometrię tymi samymi funkcjami pomocniczymi, może w ten sposób spowolnić sobie gorące funkcje w JIT. Rozdzielaj ścieżki: parsowanie na wejściu konwertuje wszystko do konkretnych typów (`double`, `Float64List`), a funkcje obliczeniowe przyjmują tylko je.

---

## 3. AOT: analiza całego programu

`dart compile exe` uruchamia najpierw kompilator do kernela w trybie AOT, który wykonuje **TFA** (*type flow analysis*): globalną analizę, jakie klasy faktycznie powstają, jakie wartości trafiają do pól i parametrów, które metody są osiągalne. Wyniki służą do:

- **tree shakingu** — usunięcia nieosiągalnego kodu i klas,
- **dewirtualizacji** — zamiany wywołań wirtualnych na bezpośrednie, gdy cel jest jeden,
- zawężenia typów (np. `List<num>` → `_GrowableList`) i stałych pól,
- przekazywania `int` i `double` **rozpakowanych** (w rejestrach) przez parametry i wyniki funkcji.

Następnie `gen_snapshot` kompiluje każdą funkcję kompilatorem optymalizującym — tym samym, którego używa JIT, ale bez spekulacji.

### Jak zobaczyć IL w AOT

`dart compile exe` przyjmuje ukrytą opcję `--extra-gen-snapshot-options=<flaga>`, ale **połyka** standardowe wyjście `gen_snapshot`, więc `--print-flow-graph-optimized` przez nią nic nie pokaże. Działa natomiast ręczne odtworzenie potoku. Narzędzia leżą w SDK (przy Darcie z Fluttera z Homebrew: `/opt/homebrew/share/flutter/bin/cache/dart-sdk`; przy samodzielnym SDK — katalog nad `bin/dart`, który pokazuje `dart info` albo `which dart`):

```console
$ cat aotil.sh
#!/bin/sh
# aotil.sh plik.dart [flagi gen_snapshot...]
SDK=/opt/homebrew/share/flutter/bin/cache/dart-sdk
f=$1; shift
$SDK/bin/dartaotruntime $SDK/bin/snapshots/gen_kernel_aot.dart.snapshot \
  --platform $SDK/lib/_internal/vm_platform.dill --aot -o aot.dill $f >/dev/null || exit 1
$SDK/bin/utils/gen_snapshot --snapshot_kind=app-aot-macho-dylib --macho=aot.dylib "$@" aot.dill
rm -f aot.dill aot.dylib
```

`gen_snapshot` w dystrybucji SDK jest w wersji „product”, a mimo to obsługuje `--print-flow-graph-optimized`, `--print-flow-graph-filter`, `--disassemble-optimized` i `--print-precompiler-timings`. Dla Linuksa snapshot zapisuje się jako ELF (`app-aot-elf --elf=` zamiast `app-aot-macho-dylib --macho=`). Kod dla Linuksa arm64 i x86_64 da się obejrzeć na Macu skrośnym `gen_snapshot`, opisanym w [3.2](02-pragmy-i-kod-maszynowy.md#kod-dla-linuksa-także-x86_64).

> **Pułapka:** w AOT małe funkcje są agresywnie wbudowywane w wywołujących. Jeśli filtr nic nie wypisuje, funkcji po prostu nie ma jako osobnego bytu — filtruj po wywołującym (np. `main`) albo tymczasowo dodaj `@pragma('vm:never-inline')` ([3.2](02-pragmy-i-kod-maszynowy.md)).

### TFA potrafi zaskoczyć

```dart
class Punkt {
  double x, y;
  Punkt(this.x, this.y);
}

@pragma('vm:never-inline')
double dlugoscKw(Punkt p) => p.x * p.x + p.y * p.y;

@pragma('vm:never-inline')
double sumaListy(List<double> l) {
  var s = 0.0;
  for (var i = 0; i < l.length; i++) {
    s += l[i];
  }
  return s;
}

@pragma('vm:never-inline')
int mnoz(int a, int b) => a * b;

void main() {
  final p = Punkt(3, 4);
  final l = List<double>.generate(100, (i) => i * 0.5);
  var t = 0.0;
  var m = 0;
  for (var k = 0; k < 200000; k++) {
    t += dlugoscKw(p) + sumaListy(l);
    m ^= mnoz(k, k);
  }
  print('$t $m');
}
// Oczekiwane wyjście:
// 500000000.0 7730848000
```

IL w AOT (skrócone o `ParallelMove`):

```console
$ ./aotil.sh liczby.dart --print-flow-graph-optimized --print-flow-graph-filter=dlugoscKw,sumaListy,mnoz
==== file:///sciezka/liczby.dart_::_mnoz (RegularFunction)
  2: B1[function entry]:2 {
      v2 <- Parameter(0 @r1) [-9223372036854775808, 9223372036854775807] int64
      v3 <- Parameter(1 @r2) [-9223372036854775808, 9223372036854775807] int64
}
  4:     v4 <- BinaryInt64Op(* [tr], v2, v3) [-9223372036854775808, 9223372036854775807] int64
  6:     DartReturn:12(v4)
==== file:///sciezka/liczby.dart_::_sumaListy (RegularFunction)
...
 20:     v32 <- LoadIndexed:24([_List] v16, v6 T{<:int}) T{==_Double}
 22:     v29 <- Unbox(v32 T{==_Double}) double
 24:     v11 <- BinaryDoubleOp(+, v5, v29 T{==_Double}) double
 26:     v13 <- BinaryInt64Op(+ [tr], v6 T{<:int}, v33 T{_Smi}) [1, v26] int64
 30: B4[target]:20
 32:     DartReturn:36(v5)
==== file:///sciezka/liczby.dart_::_dlugoscKw (RegularFunction)
  0: B0[graph]:0 {
      v12 <- UnboxedConstant(#25.0) double
}
  2: B1[function entry]:2 {
      v2 <- Parameter(0 @r1) T{Punkt}
}
  4:     DartReturn:24(v12 T{_Double})
```

- `mnoz` dostaje i zwraca surowe `int64` w rejestrach (`@r1`, `@r2`) — bez `CheckSmi`, bez obiektów.
- `sumaListy` wczytuje z `List<double>` **obiekt** `_Double` i rozpakowuje go (`Unbox`) — tak wygląda koszt `List<double>` (moduł [3.3](03-struktury-danych.md)). Suma `v5` jest w rejestrze przez całą pętlę i zwracana bez pakowania.
- `dlugoscKw` **zwraca stałą 25.0**. TFA zauważyło, że w całym programie powstaje tylko `Punkt(3, 4)` i nikt nie zapisuje pól — więc `x*x + y*y` policzono w czasie kompilacji.

Ostatni punkt to ostrzeżenie dla benchmarków: w AOT mikrobenchmark na stałych danych może mierzyć coś innego niż docelowy program. Dane wejściowe benchmarku powinny pochodzić z zewnątrz (argumenty, plik) albo przynajmniej być różnorodne.

Dla porównania JIT dla tych samych funkcji: `mnoz` ma strażników `CheckSmi` na obu parametrach i `BinarySmiOp(*)`, a `dlugoscKw` liczy normalnie z pól i **pakuje wynik** (`Box`), bo zwraca go przez standardową konwencję wywołań:

```console
$ dart --print-flow-graph-optimized --print-flow-graph-filter=dlugoscKw,mnoz liczby.dart
==== file:///sciezka/liczby.dart_::_dlugoscKw (RegularFunction)
  2: B1[function entry]:2 {
      v2 <- Parameter(0 @fp[2]) T{Punkt}
}
  4:     v3 <- LoadField(v2 . x) double
  6:     v17 <- UnaryDoubleOp:16(square, v3) double
  8:     v6 <- LoadField(v2 . y) double
 10:     v18 <- UnaryDoubleOp:22(square, v6) double
 12:     v9 <- BinaryDoubleOp:24(+, v17 T{_Double}, v18 T{_Double}) double
 14:     v16 <- Box(v9) T{_Double}
 16:     DartReturn:28(v16 T{_Double})
==== file:///sciezka/liczby.dart_::_mnoz (RegularFunction)
...
  4:     CheckSmi:12(v2)
  6:     CheckSmi:12(v3)
  8:     v4 <- BinarySmiOp:12(*, v2 T{_Smi}, v3 T{_Smi}) [-4611686018427387904, 4611686018427387903] T{_Smi}
 10:     DartReturn:16(v4)
```

Pola `x` i `y` są czytane jako `double` bez rozpakowywania: VM przechowuje pola `double` klas **bezpośrednio** (nie jako wskaźnik do obiektu), jeśli zawsze trafiają do nich wartości `double`.

---

## 4. Liczby: Smi, Mint i double

W gorącej pętli obliczeniowej liczą się przede wszystkim liczby, a `int` i `double` nie mają w VM jednej postaci. Ta sama wartość raz leży w rejestrze i nic nie kosztuje, a raz staje się osobnym obiektem, który trzeba przydzielić i później sprzątnąć.

W VM każda wartość to słowo maszynowe. Najmłodszy bit mówi, czy słowo jest wskaźnikiem do obiektu, czy liczbą zakodowaną bezpośrednio:

| Reprezentacja | Co to jest | Zakres na arm64/x64 | Koszt |
|---------------|-----------|---------------------|-------|
| **Smi** (*small integer*) | liczba zapisana w słowie, przesunięta o 1 bit | od −2⁶² do 2⁶²−1 (zakres `[-4611686018427387904, 4611686018427387903]` z wydruków IL) | zero alokacji |
| **Mint** (*medium integer*) | obiekt na stercie z 64-bitową wartością | pozostałe `int` | alokacja przy każdym „spakowaniu” |
| `int64` w rejestrze | wartość „rozpakowana” w kodzie zoptymalizowanym | pełne 64 bity | zero, ale tylko wewnątrz funkcji (i przez parametry w AOT) |
| `_Double` | obiekt na stercie z 64-bitowym `double` | — | alokacja przy każdym spakowaniu |
| `double` w rejestrze | rozpakowany | — | zero |

Pakowanie (`Box`) następuje, gdy wartość musi „wyjść” jako obiekt: zapis do `List<int>`/`List<double>`/`Map`, przekazanie jako `Object`/`num`/`dynamic`, zwrot z funkcji w JIT, przechowanie w domknięciu. Dla Smi pakowanie to przesunięcie bitowe; dla Mint i `double` — alokacja.

Zmierzmy to. Funkcja mieszająca (FNV-1a) zapisuje wyniki do listy. Raz wyniki obcinamy do 30 bitów (zawsze Smi), raz zostawiamy pełne 64 bity (zwykle Mint):

```dart
import 'dart:typed_data';

// Zapisuje do listy wyniki mieszania (hash) — wartości z pełnego zakresu 64 bitów.
void wypelnij(List<int> cel, int ziarno) {
  var h = ziarno;
  for (var i = 0; i < cel.length; i++) {
    h = (h ^ i) * 0x100000001b3; // FNV-1a: wynik zwykle poza zakresem Smi
    cel[i] = h;
  }
}

void wypelnijMale(List<int> cel, int ziarno) {
  var h = ziarno;
  for (var i = 0; i < cel.length; i++) {
    h = ((h ^ i) * 0x100000001b3) & 0x3fffffff; // obcięte do 30 bitów: zawsze Smi
    cel[i] = h;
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
  const n = 1000000;
  final lista = List<int>.filled(n, 0);
  final typowana = Int64List(n);
  pomiar('List<int>, wartości Smi', () {
    wypelnijMale(lista, 7);
    return lista.last;
  });
  pomiar('List<int>, wartości Mint', () {
    wypelnij(lista, 7);
    return lista.last;
  });
  pomiar('Int64List, wartości Mint', () {
    wypelnij(typowana, 7);
    return typowana.last;
  });
}
// Przykładowe wyjście (zależy od maszyny):
// List<int>, wartości Smi  3.70 ms  (1040686983)
// List<int>, wartości Mint 8.35 ms  (-8962842812520882297)
// Int64List, wartości Mint 1.88 ms  (-8962842812520882297)
```

```console
$ dart compile exe mint.dart -o mint && ./mint
List<int>, wartości Smi  2.74 ms  (1040686983)
List<int>, wartości Mint 7.49 ms  (-8962842812520882297)
Int64List, wartości Mint 1.63 ms  (-8962842812520882297)
```

Milion zapisów dużych liczb do `List<int>` to milion alokacji Mint (i więcej pracy dla GC — [2.4](../02-profilowanie/04-pamiec-i-gc.md)). `Int64List` przechowuje surowe słowa, więc ten sam kod jest 4–5 razy szybszy. Nawet dla małych liczb `Int64List` wygrywa z `List<int>`, bo zapis do zwykłej listy obiektów wymaga dodatkowych sprawdzeń (bariera zapisu dla GC).

> **W aplikacji graficznej:** typowe źródła wartości spoza zakresu Smi to losowe 64-bitowe identyfikatory i hashe geometrii. Trzymaj je w `Int64List`/`Uint64List`. Klucz kafelka `(x << 32) | y` mieści się w Smi, dopóki nieujemne `x` jest mniejsze niż 2³⁰ (a `y` mniejsze niż 2³²).

---

## 5. Wywołania metod: od wbudowania do tablicy metod

Wywołanie `obiekt.metoda()` może zostać wykonane na kilka sposobów — od najszybszego:

1. **Wbudowanie** (*inlining*) ciała metody, gdy cel jest znany.
2. **Porównanie numeru klasy** (`LoadClassId` + `Branch if EqualityCompare`) i wbudowanie kilku wariantów — wywołanie polimorficzne rozpisane jak `switch`.
3. **Wywołanie przez globalną tablicę metod** (`DispatchTableCall`, tylko AOT) — skok pośredni, bez wbudowania.
4. **Wywołanie przez pamięć podręczną** (`InstanceCall` z IC) — dla `dynamic` i w kodzie nieoptymalizowanym.

W JIT kompilator wybiera na podstawie typów **zaobserwowanych**. W AOT na podstawie tego, co udowodni TFA. Zmierzmy cztery figury geometryczne w dwóch wariantach hierarchii: przez `extends` (wspólna klasa bazowa) i przez `implements` (interfejs), oraz wersję ze `switch` po typach:

```dart
// Hierarchia A: podklasy przez `extends` (sealed — ale to tylko dla switcha).
sealed class Figura {
  double pole();
}

final class KoloA extends Figura {
  final double r;
  KoloA(this.r);
  @override
  double pole() => 3.14159 * r * r;
}

final class KwadratA extends Figura {
  final double a;
  KwadratA(this.a);
  @override
  double pole() => a * a;
}

final class ProstokatA extends Figura {
  final double a, b;
  ProstokatA(this.a, this.b);
  @override
  double pole() => a * b;
}

final class TrojkatA extends Figura {
  final double a, h;
  TrojkatA(this.a, this.h);
  @override
  double pole() => 0.5 * a * h;
}

// Hierarchia B: te same klasy, ale przez `implements` interfejsu.
abstract interface class Ksztalt {
  double pole();
}

final class KoloB implements Ksztalt {
  final double r;
  KoloB(this.r);
  @override
  double pole() => 3.14159 * r * r;
}

final class KwadratB implements Ksztalt {
  final double a;
  KwadratB(this.a);
  @override
  double pole() => a * a;
}

final class ProstokatB implements Ksztalt {
  final double a, b;
  ProstokatB(this.a, this.b);
  @override
  double pole() => a * b;
}

final class TrojkatB implements Ksztalt {
  final double a, h;
  TrojkatB(this.a, this.h);
  @override
  double pole() => 0.5 * a * h;
}

double sumaA(List<Figura> l) {
  var s = 0.0;
  for (var i = 0; i < l.length; i++) {
    s += l[i].pole();
  }
  return s;
}

double sumaB(List<Ksztalt> l) {
  var s = 0.0;
  for (var i = 0; i < l.length; i++) {
    s += l[i].pole();
  }
  return s;
}

double sumaSwitch(List<Figura> l) {
  var s = 0.0;
  for (var i = 0; i < l.length; i++) {
    s += switch (l[i]) {
      KoloA(:final r) => 3.14159 * r * r,
      KwadratA(:final a) => a * a,
      ProstokatA(:final a, :final b) => a * b,
      TrojkatA(:final a, :final h) => 0.5 * a * h,
    };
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
  const n = 1000000;
  final a = <Figura>[
    for (var i = 0; i < n; i++)
      switch (i % 4) {
        0 => KwadratA(1),
        1 => ProstokatA(1, 2),
        2 => TrojkatA(2, 1),
        _ => KoloA(1),
      },
  ];
  final b = <Ksztalt>[
    for (var i = 0; i < n; i++)
      switch (i % 4) {
        0 => KwadratB(1),
        1 => ProstokatB(1, 2),
        2 => TrojkatB(2, 1),
        _ => KoloB(1),
      },
  ];
  pomiar('extends, wirtualne', () => sumaA(a));
  pomiar('implements, wirtualne', () => sumaB(b));
  pomiar('sealed + switch', () => sumaSwitch(a));
}
// Przykładowe wyjście (zależy od maszyny):
// extends, wirtualne       1.24 ms  (1785397.4999911783)
// implements, wirtualne    1.21 ms  (1785397.4999911783)
// sealed + switch          6.06 ms  (1785397.4999911783)
```

```console
$ dart compile exe wywolania.dart -o wywolania && ./wywolania
extends, wirtualne       1.27 ms  (1785397.4999911783)
implements, wirtualne    4.70 ms  (1785397.4999911783)
sealed + switch          1.40 ms  (1785397.4999911783)
```

Wyniki są powtarzalne: trzy uruchomienia dawały te same proporcje. Po kolei:

**AOT, `extends`: 1,27 ms.** Klasy dziedziczące po wspólnej bazie dostają kolejne numery klas (*cid*), więc TFA wie, że element to jedna z klas o numerach 316–319, i rozpisuje wywołanie na porównania z wbudowanymi ciałami metod:

```console
$ ./aotil.sh wywolania.dart --print-flow-graph-optimized --print-flow-graph-filter=sumaA
...
 22:     v61 <- LoadClassId(v85 T{<:Figura}) [316, 319] int64
 24:     Branch if EqualityCompare:26(v61 == v62) goto (7, 16)
 32:     Branch if EqualityCompare:26(v61 == v63) goto (9, 17)
 40:     Branch if EqualityCompare:26(v61 == v64) goto (11, 18)
```

**AOT, `implements`: 4,7 ms — prawie 4 razy wolniej.** Tu kompilator nie rozpisał wywołania; każda iteracja to skok pośredni przez globalną tablicę metod, bez wbudowania:

```console
$ ./aotil.sh wywolania.dart --print-flow-graph-optimized --print-flow-graph-filter=sumaB
...
 24:     v38 <- LoadClassId(<non-smi> v32 T{<:Ksztalt}) int64
 26:     v11 <- DispatchTableCall( cid=v38 Ksztalt.pole<0>, v32 T{<:Ksztalt}) double
```

**JIT, `sealed + switch`: 6 ms — 5 razy wolniej niż w AOT.** W JIT wyczerpujący `switch` kompiluje się do porównań klas, ale ma też niejawną, „niemożliwą” gałąź (VM nie wykorzystuje wiedzy o zapieczętowaniu), która wnosi `null` do wspólnej wartości wyniku. Wynik `switch` jest więc typu `double?` i **każda gałąź pakuje swój wynik** (`Box`) — milion alokacji na przebieg:

```console
$ dart --print-flow-graph-optimized --print-flow-graph-filter=sumaSwitch wywolania.dart
...
 34:     v40 <- BinaryDoubleOp:44(*, v39 T{_Double}, v37 T{_Double}) double
 36:     v86 <- Box(v40) T{_Double}
...
 98: B6[join]:46 pred(B5, B11, B16, B21, B22) loop(0) {
      v33 <- phi(v86 T{_Double}, v87 T{_Double}, v88 T{_Double}, v89 T{_Double}, v0) alive T{_Double?}
}
100:     v66 <- Unbox:170(v33) double
102:     v34 <- BinaryDoubleOp:170(+, v5 T{_Double}, v66) double
```

W AOT ta sama funkcja nie ma żadnej instrukcji `Box`.

**JIT, wywołania wirtualne: 1,2 ms w obu hierarchiach.** JIT widział w miejscu wywołania cztery klasy i wbudował wszystkie cztery warianty za porównaniami numerów klas — niezależnie od tego, czy to `extends`, czy `implements`.

### Czy `final class` przyspiesza?

Nie. Modyfikatory `final`, `sealed`, `base`, `interface` to reguły dla **programisty** i analizatora (wyczerpywalność `switch`, kontrola, kto może rozszerzać klasę). Kompilator AOT i tak widzi cały program, więc wie, ile klas implementuje dany interfejs. Potwierdza to próba: program z jedną implementacją `Kwadrat implements Ksztalt` skompilowany raz z `class`/`abstract class`, raz z `final class`/`sealed class` daje **identyczny** IL — wywołanie `pole()` jest w obu wersjach wbudowane:

```console
$ ./aotil.sh jedna.dart --print-flow-graph-optimized --print-flow-graph-filter=sumaPol
...
 20:     v39 <- LoadIndexed:24([_List] v17, v6 T{<:int}) T{==Kwadrat}
 22:     v23 <- LoadField(v39 T{Kwadrat} . a {final}) double
 24:     v40 <- UnaryDoubleOp(square, v23) double
 26:     v12 <- BinaryDoubleOp(+, v5, v40 T{_Double}) double
```

Liczy się to, **ile klas istnieje** w programie i czy mają kolejne numery (wspólna nadklasa). Dodanie piątej implementacji gdziekolwiek w programie — nawet w rzadko używanym module — może zmienić kod w gorącej pętli.

> **W aplikacji graficznej:** węzły sceny, prymitywy rysowania, polecenia renderera — to klasyczne hierarchie wywoływane w gorących pętlach. Jeśli zależy ci na wydajności w AOT, buduj je jako `sealed class` z podklasami przez `extends` (dostajesz rozpisanie po numerach klas i sprawdzanie wyczerpywalności), a nie jako interfejs implementowany przez niezależne klasy.

---

## 6. `dynamic` i `Object?`

Oba typy pozwalają trzymać „cokolwiek”, więc łatwo uznać je za zamienniki. Trafiają do programu zwykle tymi samymi drogami, na przykład z `jsonDecode` albo z wiadomości z innego isolate'u. Różnica polega na tym, że po `Object?` trzeba jawnie sprawdzić typ, zanim cokolwiek się wywoła, a `dynamic` odkłada to sprawdzenie do chwili każdego wywołania.

```dart
class Wektor {
  final double x, y;
  const Wektor(this.x, this.y);
  double dot(Wektor o) => x * o.x + y * o.y;
}

// Druga, niezwiązana klasa z metodą o tej samej nazwie. W prawdziwym
// programie takich klas są dziesiątki — TFA nie może już zgadnąć celu.
class Macierz {
  final double a;
  const Macierz(this.a);
  double dot(Macierz o) => a * o.a;
}

double sumaTyp(List<Wektor> l) {
  var s = 0.0;
  for (var i = 0; i < l.length - 1; i++) {
    s += l[i].dot(l[i + 1]);
  }
  return s;
}

double sumaObject(List<Object?> l) {
  var s = 0.0;
  for (var i = 0; i < l.length - 1; i++) {
    s += (l[i] as Wektor).dot(l[i + 1] as Wektor); // jawne rzutowanie
  }
  return s;
}

double sumaDynamic(List<dynamic> l) {
  var s = 0.0;
  for (var i = 0; i < l.length - 1; i++) {
    s += l[i].dot(l[i + 1]); // wywołanie dynamiczne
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
  final dane = [for (var i = 0; i < 1000000; i++) Wektor(i % 7, i % 3)];
  final inne = <dynamic>[const Macierz(2), const Macierz(3)];
  print('macierze: ${sumaDynamic(inne)}'); // ten sam kod widzi teraz 2 klasy
  pomiar('List<Wektor>', () => sumaTyp(dane));
  pomiar('List<Object?>', () => sumaObject(dane));
  pomiar('List<dynamic>', () => sumaDynamic(dane));
}
// Przykładowe wyjście (zależy od maszyny):
// macierze: 6.0
// List<Wektor>             1.68 ms  (10666656.0)
// List<Object?>            6.29 ms  (10666656.0)
// List<dynamic>            6.02 ms  (10666656.0)
```

```console
$ dart compile exe dynamic.dart -o dynamic && ./dynamic
macierze: 6.0
List<Wektor>             1.28 ms  (10666656.0)
List<Object?>            1.45 ms  (10666656.0)
List<dynamic>            7.17 ms  (10666656.0)
```

- **AOT, `dynamic`: ~5–6 razy wolniej.** IL pokazuje wywołanie przez nazwę metody i pamięć podręczną: `InstanceCall:32( dyn:dot<0>, ... IC[0: ])`. Każde wywołanie sprawdza dodatkowo typy argumentów, bo przez `dynamic` można przekazać cokolwiek.
- **AOT, `Object?` + `as`: prawie bez kosztu.** TFA udowodniło, że w liście są tylko `Wektor`y, i usunęło sprawdzenia rzutowań.
- **JIT, `Object?` + `as`: 4 razy wolniej.** W JIT każde `as Wektor` to instrukcja `AssertAssignable` — wywołanie procedury testującej typ:

```console
$ dart --print-flow-graph-optimized --print-flow-graph-filter=sumaObject dynamic.dart
...
 24:     t1 <- AssertAssignable:34(v24, v13, ' in type cast', instantiator_type_args(v0), function_type_args(v0)) T{Wektor}
 30:     t2 <- AssertAssignable:40(v28, v13, ' in type cast', instantiator_type_args(v0), function_type_args(v0)) T{Wektor}
```

Wniosek praktyczny: `dynamic` jest drogi w obu trybach. Typuj dane na granicy modułu (po `jsonDecode`, po odczycie z portu isolate'u) i dalej pracuj na konkretnych typach.

> **Pułapka:** dopóki w programie nie ma drugiej klasy z metodą `dot`, `List<dynamic>` w AOT jest tak samo szybka jak `List<Wektor>` — TFA widzi tylko jedną możliwą metodę. Mikrobenchmark w małym pliku często pokazuje, że „`dynamic` nic nie kosztuje”. W dużej aplikacji koszt wraca.

---

## 7. Pola `late`

Pole `late` bez inicjalizatora musi przy każdym odczycie sprawdzić, czy zostało przypisane:

```dart
class Licznik {
  late int wartosc; // bez inicjalizatora: każdy odczyt sprawdza, czy przypisano
  int zwykla = 0;
}

@pragma('vm:never-inline')
int czytajLate(Licznik l) => l.wartosc;

@pragma('vm:never-inline')
int czytajZwykle(Licznik l) => l.zwykla;

void main() {
  final l = Licznik()..wartosc = 1;
  var s = 0;
  for (var i = 0; i < 100000; i++) {
    s += czytajLate(l) + czytajZwykle(l);
  }
  print(s);
  try {
    print(Licznik().wartosc);
  } on Error catch (e) {
    print(e);
  }
}
// Oczekiwane wyjście:
// 100000
// LateInitializationError: Field 'wartosc' has not been initialized.
```

W IL (JIT i AOT) odczyt pola `late` ma znacznik `CallsInitializer`. Kod maszynowy AOT (`--disassemble-optimized`) pokazuje, ile to kosztuje:

```console
$ ./aotil.sh late.dart --disassemble-optimized --print-flow-graph-filter=czytajLate
Code for optimized function 'file:///sciezka/late.dart_::_czytajLate' (RegularFunction) {
0x10d285770    f8407022               ldr r2, [r1, #7]
0x10d285774    f9404750               ldr tmp, [thr, #136]   sentinel
0x10d285778    eb10005f               cmp r2, tmp
0x10d28577c    54000060               beq 0x10d285788
0x10d285780    d2800020               movz r0, #0x1
0x10d285784    d65f03c0               ret
0x10d285788    a9bf79fd               stp fp, lr, [sp, #-16]!
0x10d28578c    aa0f03fd               mov fp, sp
0x10d285790    f96c7b69               ldr r9, [pp, #22768]   Field <Licznik.wartosc>: late
0x10d285794    94000000               bl 0x10d285794
}
```

Trzy instrukcje: wczytaj pole, porównaj z wartownikiem (*sentinel*) „nieprzypisane”, skocz do rzucenia `LateInitializationError`. TFA wywnioskowało, że funkcja zwraca 1 (`movz r0, #0x1`), ale **sprawdzenia nie usunęło**. Koszt jest znikomy w porównaniu z resztą tego modułu; `late` nie jest problemem wydajności — w przeciwieństwie do `dynamic` czy pakowania liczb.

## Ściągawka

| Zjawisko | JIT (`dart run`) | AOT (`dart compile exe`) | Na co uważać |
|----------|------------------|--------------------------|--------------|
| kiedy powstaje kod maszynowy | najpierw szybki nieoptymalizowany, potem zoptymalizowany dla „gorących” funkcji | cały program z góry | pomiary JIT bez rozgrzewki mierzą kompilator |
| typy w gorącym kodzie | spekulacja na podstawie zebranych typów (`CheckSmi`, `CheckClass`) | to, co udowodni analiza całego programu (TFA) | JIT bywa **szybszy** od AOT dla kodu „zbyt ogólnie” otypowanego |
| zła spekulacja | deoptymalizacja, kod staje się ogólniejszy na stałe | nie istnieje | jedna „dziwna” wartość potrafi spowolnić funkcję kilkukrotnie |
| `int` | Smi (63 bity w słowie) albo Mint (obiekt na stercie) | `int64` w rejestrze; obiekt dopiero przy zapisie do kolekcji | `List<int>` z dużymi wartościami alokuje obiekt na każdy element |
| `double` | w rejestrze w obrębie funkcji, obiekt na granicach | jak JIT, ale mniej granic (rozpakowane parametry i wyniki) | `List<double>` to lista obiektów; `Float64List` — surowe liczby |
| wywołanie metody | wbudowanie (*inlining*) po sprawdzeniu klasy | porównania numerów klas albo wywołanie przez tablicę (*dispatch table*) | hierarchia przez `implements` może kosztować kilka razy więcej niż przez `extends` |
| `final class`, `sealed` | nie zmieniają kodu maszynowego | nie zmieniają kodu maszynowego | liczy się, ile klas **istnieje** w programie |
| `dynamic` | wywołanie przez pamięć podręczną (*inline cache*) | `InstanceCall dyn:...` — wyraźnie wolniejsze | `Object?` + rzutowanie bywa tanie w AOT, drogie w JIT |
| `late` bez inicjalizatora | sprawdzenie przy każdym odczycie | 3 instrukcje: wczytaj, porównaj, skocz | koszt znikomy, ale analiza go nie usunie |

---

## Podsumowanie

1. JIT kompiluje najpierw bez optymalizacji, zbiera typy i liczniki, potem optymalizuje gorące funkcje w tle (i pętle przez OSR). Widać to w `dart --trace-compiler`.
2. Zoptymalizowany kod JIT **spekuluje** (`CheckSmi`, `CheckClass`); gdy spekulacja zawodzi, następuje **deoptymalizacja** (`dart --trace-deoptimization`), a przekompilowana funkcja jest trwale ogólniejsza i może być kilkukrotnie wolniejsza.
3. AOT nie spekuluje: korzysta z analizy całego programu (TFA). Dla dobrze otypowanego kodu jest równie szybki jak JIT, dla kodu na `num`/`dynamic` — często wolniejszy.
4. Flagi diagnostyczne VM podajesz jako `dart --flaga plik.dart`, nie przez `dart run`. IL w AOT zobaczysz przez ręczny potok `gen_kernel_aot` + `gen_snapshot`, bo `dart compile exe` połyka ich wyjście.
5. `int` to Smi (63 bity w słowie) albo Mint (obiekt); `double` w kolekcjach i na granicach funkcji to obiekt. Zapis dużych liczb do `List<int>` alokuje obiekt na element — `Int64List` jest kilka razy szybsza.
6. W AOT hierarchia przez `extends` daje rozpisanie wywołania po numerach klas i wbudowanie; przez `implements` — `DispatchTableCall` bez wbudowania (w pomiarze prawie 4× wolniej).
7. `final class` i `sealed` nie zmieniają kodu maszynowego; liczy się faktyczna liczba klas w programie.
8. `dynamic` kosztuje kilka razy więcej w obu trybach; `Object?` z rzutowaniem jest tanie w AOT (TFA usuwa sprawdzenia), drogie w JIT (`AssertAssignable`).
9. Odczyt pola `late` to trzy dodatkowe instrukcje — pomijalne.

---

## Ćwiczenia

### Ćwiczenie 1: Pies i kot (Przewidź wynik)

Co wypisze `dart --no-background-compilation --trace-deoptimization zwierzeta.dart 2>&1 | grep reason`? Ile razy nastąpi deoptymalizacja i z jakim powodem? Co się zmieni, jeśli usuniesz przedostatnią linię `main`?

```dart
abstract class Zwierze {
  String glos();
}

class Pies extends Zwierze {
  @override
  String glos() => 'hau';
}

class Kot extends Zwierze {
  @override
  String glos() => 'miau';
}

@pragma('vm:never-inline')
int dlugoscGlosu(Zwierze z) => z.glos().length;

void main() {
  var suma = 0;
  final pies = Pies();
  for (var i = 0; i < 100000; i++) {
    suma += dlugoscGlosu(pies);
  }
  suma += dlugoscGlosu(Kot());
  print(suma);
}
// Oczekiwane wyjście:
// 300004
```

<details><summary>Odpowiedź</summary>

Jedna deoptymalizacja, powód `CheckClass`:

```console
$ dart --no-background-compilation --trace-deoptimization zwierzeta.dart 2>&1 | grep reason
Deoptimizing (reason 4 'CheckClass') at pc=000000010ef2b9a0 fp=000000016f7f6460 'file:///sciezka/zwierzeta.dart_::_dlugoscGlosu' (count 0)
```

Przez 100 000 wywołań w miejscu `z.glos()` pojawiał się tylko `Pies`, więc kompilator optymalizujący wbudował `Pies.glos` za strażnikiem `CheckClass`. Pierwszy `Kot` zawodzi strażnika. Mimo że klasa `Kot` jest załadowana od początku (JIT ją zna), JIT postawił na zaobserwowany typ — dlatego `extends` w JIT nie chroni przed deoptymalizacją.

Bez linii z `Kot()` deoptymalizacji nie ma (a wynik to `300000`). Bez `--no-background-compilation` na obciążonej maszynie mogłoby jej też nie być — zoptymalizowany kod mógłby nie zdążyć się zainstalować przed końcem pętli.

</details>

### Ćwiczenie 2: Średnia, która nie przyspiesza w AOT (Znajdź błąd)

Ktoś przeniósł liczenie średniej do `Float64List`, skompilował AOT — i jest wolniej niż w JIT. Dlaczego? Popraw.

```dart
import 'dart:typed_data';

num srednia(Float64List probki) {
  num suma = 0;
  for (var i = 0; i < probki.length; i++) {
    suma += probki[i];
  }
  return suma / probki.length;
}

void main() {
  final probki = Float64List.fromList([for (var i = 0; i < 10; i++) i / 10]);
  print(srednia(probki));
}
// Oczekiwane wyjście:
// 0.45
```

<details><summary>Odpowiedź</summary>

Akumulator ma typ `num`. Zaczyna jako `int` 0, potem staje się `double`, więc kompilator AOT nie może trzymać go w rejestrze jako `double` — każde `suma += ...` to wywołanie `num.+` przez tablicę metod (jak w sekcji 2) i pakowanie wyniku. JIT radzi sobie lepiej, bo spekuluje (po pierwszej iteracji widzi same `double`). Poprawka: `var suma = 0.0;` (typ `double`) i zwracany typ `double`.

```dart
import 'dart:typed_data';

num srednia(Float64List probki) {
  num suma = 0;
  for (var i = 0; i < probki.length; i++) {
    suma += probki[i];
  }
  return suma / probki.length;
}

double sredniaPoprawiona(Float64List probki) {
  var suma = 0.0; // double, nie num
  for (var i = 0; i < probki.length; i++) {
    suma += probki[i];
  }
  return suma / probki.length;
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
  final probki = Float64List.fromList([
    for (var i = 0; i < 1000000; i++) i % 10 / 10,
  ]);
  pomiar('num suma', () => srednia(probki));
  pomiar('double suma', () => sredniaPoprawiona(probki));
}
// Przykładowe wyjście (zależy od maszyny):
// num suma                 3.71 ms  (0.45)
// double suma              1.01 ms  (0.45)
```

```console
$ dart compile exe srednia.dart -o srednia && ./srednia
num suma                 6.82 ms  (0.45)
double suma              1.06 ms  (0.45)
```

W AOT poprawka daje 6,5×, w JIT 3,5×.

</details>

### Ćwiczenie 3: Dane prosto z JSON-a (Przepisz idiomatycznie)

Funkcja liczy sumę kwadratów długości odcinków łamanej, korzystając bezpośrednio z wyniku `jsonDecode` (`List<dynamic>` map). Przepisz tak, by gorąca pętla działała na konkretnych typach, i zmierz w JIT i AOT. Kiedy konwersja się opłaca?

```dart
double dlugoscLamanejDyn(List<dynamic> punkty) {
  var suma = 0.0;
  for (var i = 1; i < punkty.length; i++) {
    final dx = punkty[i]['x'] - punkty[i - 1]['x'];
    final dy = punkty[i]['y'] - punkty[i - 1]['y'];
    suma += dx * dx + dy * dy;
  }
  return suma;
}

void main() {
  final json = <dynamic>[
    {'x': 0.0, 'y': 0.0},
    {'x': 3.0, 'y': 4.0},
  ];
  print(dlugoscLamanejDyn(json));
}
// Oczekiwane wyjście:
// 25.0
```

<details><summary>Rozwiązanie referencyjne</summary>

Konwersja raz, na granicy, do klasy z polami `double`; gorąca pętla na `List<Punkt>`:

```dart
// Punkty prosto z jsonDecode: List<dynamic> z mapami.
double dlugoscLamanejDyn(List<dynamic> punkty) {
  var suma = 0.0;
  for (var i = 1; i < punkty.length; i++) {
    final dx = punkty[i]['x'] - punkty[i - 1]['x'];
    final dy = punkty[i]['y'] - punkty[i - 1]['y'];
    suma += dx * dx + dy * dy;
  }
  return suma;
}

// Po konwersji raz, na wejściu: typowana klasa.
final class Punkt {
  final double x, y;
  const Punkt(this.x, this.y);
}

List<Punkt> konwertuj(List<dynamic> json) => [
      for (final p in json)
        Punkt((p['x'] as num).toDouble(), (p['y'] as num).toDouble()),
    ];

double dlugoscLamanej(List<Punkt> punkty) {
  var suma = 0.0;
  for (var i = 1; i < punkty.length; i++) {
    final dx = punkty[i].x - punkty[i - 1].x;
    final dy = punkty[i].y - punkty[i - 1].y;
    suma += dx * dx + dy * dy;
  }
  return suma;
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
  final json = <dynamic>[
    for (var i = 0; i < 100000; i++) {'x': (i % 10) * 1.0, 'y': (i % 7) * 1.0},
  ];
  pomiar('dynamic + Map', () => dlugoscLamanejDyn(json));
  final punkty = konwertuj(json);
  pomiar('List<Punkt>', () => dlugoscLamanej(punkty));
  pomiar('konwersja + List<Punkt>', () => dlugoscLamanej(konwertuj(json)));
}
// Przykładowe wyjście (zależy od maszyny):
// dynamic + Map            4.21 ms  (1499893.0)
// List<Punkt>              0.14 ms  (1499893.0)
// konwersja + List<Punkt>  4.17 ms  (1499893.0)
```

```console
$ dart compile exe lamana.dart -o lamana && ./lamana
dynamic + Map            4.11 ms  (1499893.0)
List<Punkt>              0.09 ms  (1499893.0)
konwersja + List<Punkt>  3.04 ms  (1499893.0)
```

Sama pętla na typach jest 30–45 razy szybsza (wyszukiwanie w mapie po kluczu i wywołania dynamiczne znikają). Konwersja razem z typowaną pętlą trwa tu nie dłużej niż jeden przebieg dynamiczny. Przy jednym użyciu danych nic więc nie tracisz, a zysk pojawia się od drugiego, np. gdy te same punkty są rysowane w każdej klatce.

</details>

### Ćwiczenie 4: Licznik deoptymalizacji (Zadanie)

Napisz narzędzie `dart run licznik_deopt.dart program.dart [argumenty]`, które uruchamia wskazany program z `--trace-deoptimization` i wypisuje, ile razy i z jakiego powodu deoptymalizowała się każda funkcja (posortowane malejąco). Wskazówki: `Platform.resolvedExecutable` to ścieżka do bieżącej binarki `dart`; śledzenie trafia na stderr.

<details><summary>Rozwiązanie referencyjne</summary>

<!-- args: deopt.dart -->
```dart
import 'dart:io';

/// Uruchamia program Darta z --trace-deoptimization i zlicza deoptymalizacje
/// według funkcji i powodu.
Future<void> main(List<String> args) async {
  if (args.isEmpty) {
    stderr.writeln('użycie: dart run licznik_deopt.dart program.dart [argumenty]');
    exit(64);
  }
  final wynik = await Process.run(Platform.resolvedExecutable, [
    '--trace-deoptimization',
    '--no-background-compilation', // deterministycznie: optymalizacja od razu w wątku programu
    ...args,
  ]);
  // Śledzenie trafia na stderr. Przykład linii:
  // Deoptimizing (reason 3 'CheckSmi') at pc=... fp=... 'file:///.../x.dart_::_suma' (count 0)
  final wzorzec = RegExp(r"Deoptimizing \(reason \d+ '(\w+)'\).*'(.+?)' \(count");
  final licznik = <String, int>{};
  for (final linia in (wynik.stderr as String).split('\n')) {
    final m = wzorzec.firstMatch(linia);
    if (m == null) continue;
    final funkcja = m.group(2)!.split('_::_').last; // obetnij URI biblioteki
    final klucz = '$funkcja (${m.group(1)})';
    licznik[klucz] = (licznik[klucz] ?? 0) + 1;
  }
  if (licznik.isEmpty) {
    print('brak deoptymalizacji');
    return;
  }
  final posortowane = licznik.entries.toList()
    ..sort((a, b) => b.value.compareTo(a.value));
  for (final e in posortowane) {
    print('${e.value.toString().padLeft(4)}  ${e.key}');
  }
}
// Oczekiwane wyjście:
//    1  suma (CheckSmi)
```

Wyjście dotyczy programu `deopt.dart` z sekcji 1. Dla programu z ćwiczenia 1 narzędzie wypisze `1  dlugoscGlosu (CheckClass)`, dla programu bez deoptymalizacji — `brak deoptymalizacji`.

```console
$ dart run licznik_deopt.dart zwierzeta.dart
   1  dlugoscGlosu (CheckClass)
```

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Profilowanie AOT narzędziami systemowymi](../02-profilowanie/05-profilery-natywne.md) · **Następny moduł:** [Pragmy i inspekcja kodu maszynowego](02-pragmy-i-kod-maszynowy.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
