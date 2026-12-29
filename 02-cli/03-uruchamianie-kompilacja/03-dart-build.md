---
id: "3.3"
title: "Budowanie aplikacji — dart build"
difficulty: "intermediate"
section: "03-uruchamianie-kompilacja"
prerequisites:
  - "Tworzenie projektów — dart create"
  - "dart compile — kompilacja do różnych formatów"
---

# 3.3 Budowanie aplikacji — dart build

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md), [dart compile — kompilacja do różnych formatów](02-dart-compile.md)
- **Cele nauki:**
  1. Zrozumieć przeznaczenie komendy `dart build` i jej składnię z podkomendami.
  2. Wyjaśnić pojęcia „zasobów kodu” (*code assets*) i „haków budowania” (*build hooks*).
  3. Użyć `dart build cli` do zbudowania paczki aplikacji CLI i wskazać lokalizację wyniku.
  4. Rozróżnić `dart build` od `dart compile` i dobrać komendę do scenariusza.

`dart compile exe` zakłada, że cały program to kod w Darcie, który zmieści się w jednym pliku. To założenie przestaje być prawdziwe, gdy któraś biblioteka przynosi ze sobą kod napisany w C czy Ruście, bo taki kod trzeba skompilować osobno i dostarczyć razem z programem.

`dart build` obsługuje ten przypadek. W tym module zbudujesz nim aplikację terminalową, zobaczysz, z czego składa się wynik, i napiszesz mały program, który sam korzysta z funkcji w C.

Zwykle wychodzi to przy pierwszym wydaniu. Aplikacja tygodniami działa przez `dart run`, bo ta komenda sama buduje potrzebne biblioteki, a potem `dart compile exe` odmawia pracy. Przy takiej aplikacji nie wystarczy też skopiować na serwer jednego pliku: program szuka swoich bibliotek w ustalonym miejscu obok siebie i bez nich nie wystartuje. Wynikiem budowania jest więc katalog, który przenosi się w całości, i od tego zależy sposób dystrybucji.

> W Dart SDK 3.14 `dart build` ma jedną podkomendę: `cli`.

---

## Jak to działa

`dart build` służy do **zbudowania aplikacji Dart wraz z zasobami kodu**. W odróżnieniu od `dart compile exe`, który tworzy jeden plik, wynikiem jest **paczka** (*bundle*): katalog z plikiem wykonywalnym i dodatkowymi plikami potrzebnymi w czasie działania.

**Składnia:**

```console
dart build <subcommand> [arguments]
```

Komenda sama w sobie nic nie buduje — wymaga podkomendy określającej rodzaj aplikacji.

Pisząc `cli`, mówisz, że budujesz program uruchamiany z terminala (*command-line interface*).

### Zasoby kodu i haki budowania

Wiele pakietów Dart korzysta z bibliotek napisanych w C, C++ czy Ruście (np. bazy danych, kodeki, kryptografia), wywołując je przez **FFI** (*foreign function interface*). Taka biblioteka musi zostać skompilowana na konkretną platformę (`.so` na Linuksie, `.dylib` na macOS, `.dll` na Windows) i dostarczona razem z programem. Biblioteki dołączane w ten sposób Dart nazywa **zasobami kodu** (*code assets*). Końcówki `.so`, `.dylib` i `.dll` oznaczają **bibliotekę dynamiczną**: plik ze skompilowanym kodem, który program wczytuje dopiero po uruchomieniu.

Skąd `dart build` wie, co zbudować? Pakiet może zawierać plik **`hook/build.dart`** — tzw. **hak budowania** (*build hook*). To zwykły program Dart, który `dart build` uruchamia przed kompilacją: hak kompiluje kod natywny (lub pobiera gotową bibliotekę) i zgłasza powstałe pliki jako zasoby kodu. `dart build` uruchamia haki wszystkich zależności, a wyniki umieszcza w paczce. Dzięki temu użytkownik pakietu nie musi ręcznie instalować biblioteki natywnej. Jeśli jednak hak kompiluje ją ze źródeł, na maszynie budującej musi być kompilator C. Hak to też cudzy kod wykonywany podczas budowania, więc nową zależność z `hook/build.dart` warto przejrzeć.

Haki uruchamia także `dart run`, dlatego podczas programowania taka zależność działa bez dodatkowych kroków. Problem ujawnia się dopiero przy wydaniu: `dart compile exe` haków nie obsługuje i odmawia pracy komunikatem `'dart compile' does not support build hooks, use 'dart build' instead.` (kod `255`). Dla takich aplikacji właściwym narzędziem jest `dart build`.

### Podkomenda `cli`

`dart build cli` buduje aplikację z interfejsem wiersza poleceń. Wynik ma strukturę:

```
bundle/
  bin/
    <plik_wykonywalny>       # to uruchamiasz
  lib/
    <biblioteki dynamiczne>  # zasoby kodu, a na Linuksie także skompilowany program
```

Domyślna lokalizacja to `build/cli/<system>_<architektura>/bundle/`, np. `build/cli/macos_arm64/bundle/`.

To, co leży w obu katalogach, zależy od systemu, na którym budujesz. Na macOS plik w `bin/` to cały program, więc bez zasobów kodu `lib/` jest pusty. Tak samo wygląda paczka dla Linuksa zbudowana na Macu przez `--target-os`. Jeśli jednak budujesz na samym Linuksie (tak zachowują się SDK 3.14.0 i 3.14.2 na arm64), skompilowany program trafia do `lib/libdartaot<nazwa>.so`, a plik w `bin/` to tylko środowisko uruchomieniowe, które tę bibliotekę wczytuje. Skopiowany sam nie uruchomi twojego programu: wypisze pomoc maszyny wirtualnej (`Usage: dartvm ...`) albo błąd `... is not an AOT snapshot`.

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--output=<ścieżka>` | `-o` | Zapisuje paczkę do `<ścieżka>/bundle/`. | `build/cli/<platforma>/` |
| `--target=<plik>` | `-t` | Plik punktu wejścia. Wymagany, gdy w `bin/` jest więcej niż jeden plik `.dart`. | jedyny plik w `bin/` |
| `--target-os`, `--target-arch` | — | Budowanie na inną platformę (jak w `dart compile`, cele linuksowe). | platforma bieżąca |
| `--enable-asserts` | — | Wkompilowuje asercje. | wyłączone |
| `--verbosity=<poziom>` | — | Szczegółowość komunikatów kompilacji. | `all` |

Plik wykonywalny nazywa się tak jak plik punktu wejścia (bez `.dart` i — inaczej niż w `dart compile exe` — bez dopisanego `.exe` na systemach uniksowych).

### `dart build` a `dart compile` — kiedy której użyć?

| | `dart compile exe` | `dart build cli` |
|---|---|---|
| Wynik | jeden plik | katalog `bundle/` z `bin/` i `lib/` |
| Haki budowania / zasoby kodu | nie | tak |
| Inne formaty (JS, Wasm, kernel, snapshoty) | tak | nie |
| Typowy scenariusz | proste narzędzie, skopiowanie jednego pliku do `/usr/local/bin` | aplikacja z zależnościami natywnymi, dystrybucja jako archiwum katalogu |

Zasada praktyczna: jeśli żadna zależność nie ma `hook/build.dart` i chcesz jeden plik do skopiowania, użyj `dart compile exe`. Ta komenda daje pojedynczy plik na każdym systemie, a `dart build cli` na Linuksie już nie. Gdy pojawi się zależność z kodem natywnym, `dart build cli` to jedyna z tych dwóch komend, która da działający program. To także `dart build` wykorzystuje `dart install` (moduł 5.3) do instalowania narzędzi.

---

## Przykłady użycia

### Przykład 1 — budowanie aplikacji CLI

Projekt utworzony poleceniem `dart create -t cli witaj_cli`:

```console
$ cd witaj_cli
$ dart build cli
Compiling witaj_cli...
Generating snapshot for witaj_cli...
Generated: /sciezka/witaj_cli/build/cli/macos_arm64/bundle/bin/witaj_cli
$ ./build/cli/macos_arm64/bundle/bin/witaj_cli --version
witaj_cli version: 0.0.1
```

Trzy wiersze przed `Generated:` to kolejne etapy kompilacji. Potem uruchamiamy gotowy plik bezpośrednio, już bez udziału komendy `dart`.

Zawartość katalogu `build/` (na macOS):

```text
build/cli/macos_arm64/bundle/
├── bin/
│   └── witaj_cli
└── lib/              # pusty — aplikacja nie ma zasobów kodu
```

### Przykład 2 — własny katalog wyjściowy

```console
$ dart build cli -o dist
...
Generated: /sciezka/witaj_cli/dist/bundle/bin/witaj_cli
```

Opcja `-o dist` tworzy `dist/bundle/`, a nie umieszcza plików bezpośrednio w `dist/`.

### Przykład 3 — wiele plików w `bin/`

```console
$ ls bin
drugi.dart  witaj_cli.dart
$ dart build cli
There are multiple possible targets in the `bin/` directory, and the target wasn't specified.
$ echo $?
255
$ dart build cli -t bin/drugi.dart
...
Generated: /sciezka/witaj_cli/build/cli/macos_arm64/bundle/bin/drugi
```

Po tym poleceniu w `bundle/bin/` jest tylko `drugi` — wcześniej zbudowany `witaj_cli` został usunięty, bo `dart build` czyści katalog paczki przed budowaniem.

### Przykład 4 — paczka dla serwera z Linuksem

```console
$ dart build cli --target-os=linux --target-arch=x64
...
Generated: /sciezka/witaj_cli/build/cli/linux_x64/bundle/bin/witaj_cli
```

Paczki dla różnych platform trafiają do osobnych podkatalogów (`macos_arm64`, `linux_x64`), więc się nie nadpisują.

Plik zbudowany dla `linux_x64` nie uruchomi się na Macu. Przenieś cały katalog `bundle/` na serwer.

### Przykład 5 — zasób kodu z hakiem budowania

Najmniejszy program z kodem natywnym: funkcja w C dodaje dwie liczby, a Dart ją wywołuje. Potrzebujesz kompilatora C, na macOS z Xcode Command Line Tools (`xcode-select --install`); wyjście przykładu pochodzi z macOS. Utwórz projekt i dodaj trzy pakiety: `hooks` (szkielet haka), `code_assets` (opis zasobów kodu) i `native_toolchain_c` (wywołuje kompilator):

```console
$ dart create natywny
$ cd natywny
$ rm -r test          # test z szablonu sprawdza kod, który zaraz zastąpisz
$ dart pub add hooks code_assets native_toolchain_c
```

Kod w C to zwykła funkcja. `int32_t` to 32-bitowa liczba całkowita o rozmiarze takim samym na każdej platformie, co ma znaczenie, bo obie strony muszą się zgadzać co do typów:

```c
// src/dodaj.c
#include <stdint.h>

int32_t dodaj(int32_t a, int32_t b) {
  return a + b;
}
```

Hak mówi, z jakich plików zbudować bibliotekę. `assetName` wiąże ją z biblioteką Darta `lib/natywny.dart`, a warunek na początku pomija kompilację, gdy narzędzie nie prosi o zasoby kodu:

```dart
// hook/build.dart
import 'package:code_assets/code_assets.dart';
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    if (!input.config.buildCodeAssets) return;
    await CBuilder.library(
      name: 'dodaj',
      assetName: 'natywny.dart',
      sources: ['src/dodaj.c'],
    ).run(input: input, output: output);
  });
}
```

Po stronie Darta `external` oznacza, że ciało funkcji jest gdzie indziej, a `@Native` podaje jej sygnaturę w typach C. Zastąp tym pliki z szablonu:

```dart
// lib/natywny.dart
import 'dart:ffi';

@Native<Int32 Function(Int32, Int32)>()
external int dodaj(int a, int b);
```

```dart
// bin/natywny.dart
import 'package:natywny/natywny.dart';

void main() {
  print(dodaj(40, 2));
}
```

`dart run` sam wywoła hak, więc nie musisz niczego budować ręcznie. `dart compile exe` odmówi, a `dart build cli` umieści bibliotekę w paczce:

```console
$ dart run
42
$ dart compile exe bin/natywny.dart
'dart compile' does not support build hooks, use 'dart build' instead.
Packages with build hooks: natywny.
$ dart build cli
Running build hooks...
Compiling natywny...
Running link hooks...
Generating snapshot for natywny...
Generated: /sciezka/natywny/build/cli/macos_arm64/bundle/bin/natywny
$ ./build/cli/macos_arm64/bundle/bin/natywny
42
```

W `bundle/lib/` leży teraz `libdodaj.dylib`. Plik z `bin/` skopiowany bez niej kończy się błędem `Failed to load dynamic library '../lib/libdodaj.dylib'`. Więcej o wywoływaniu kodu C znajdziesz w [części 7 o FFI](../../README.md#część-7-ffi-i-integracja-natywna).

---

## Typowe pułapki

- **Kopiowanie samego pliku z `bundle/bin/`.** Program szuka bibliotek w sąsiednim `bundle/lib/`: zasobów kodu na każdym systemie, a na Linuksie także samego siebie. Na Macu taki błąd może przejść niezauważony, dopóki nie zbudujesz tej samej aplikacji na Linuksie. Dystrybuuj **cały katalog `bundle/`** (np. jako archiwum `.tar.gz`). Żeby uruchamiać program po nazwie, dodaj dowiązanie symboliczne do pliku w `bin/` z katalogu na `PATH`, zamiast go kopiować.
- **`dart build` czyści katalog `bundle/`.** Przed każdym budowaniem zawartość `bundle/` jest usuwana. Własne pliki zostawione w tym katalogu znikną, a zbudowanie drugiego programu (`-t bin/drugi.dart`) usunie pierwszy. Kilka programów buduj do osobnych katalogów (`-o`).
- **Commitowanie katalogu `build/`.** To artefakty budowania, ale `.gitignore` wygenerowany przez `dart create` zawiera tylko `.dart_tool/` — dopisz do niego `build/` samodzielnie.
- **Szukanie `dart build web`.** W 3.14 jedyną podkomendą jest `cli`; aplikacje webowe kompiluje się przez `dart compile js`/`wasm` lub narzędzie `webdev`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart build <subcommand>` buduje aplikację wraz z **zasobami kodu** — bibliotekami natywnymi tworzonymi przez **haki budowania** (`hook/build.dart`) zależności.
2. `dart build cli` tworzy paczkę `bundle/` (plik wykonywalny w `bin/`, zasoby kodu w `lib/`, na Linuksie także skompilowany program), domyślnie w `build/cli/<system>_<architektura>/bundle/`. Przenosi się całą paczkę.
3. Przy kilku plikach w `bin/` punkt wejścia wskazuje się flagą `-t`.
4. `dart compile exe` jest odpowiedni dla programów bez kodu natywnego; gdy zależności używają FFI z bibliotekami natywnymi, potrzebny jest `dart build cli`.

<!-- nawigacja -->

---

**Poprzedni moduł:** [dart compile — kompilacja do różnych formatów](02-dart-compile.md) · **Następny moduł:** [dart analyze — analiza statyczna kodu](../04-jakosc-kodu/01-dart-analyze.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
