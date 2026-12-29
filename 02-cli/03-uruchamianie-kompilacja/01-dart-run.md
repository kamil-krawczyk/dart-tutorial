---
id: "3.1"
title: "dart run — uruchamianie programów"
difficulty: "intermediate"
section: "03-uruchamianie-kompilacja"
prerequisites:
  - "Tworzenie projektów — dart create"
---

# 3.1 dart run — uruchamianie programów

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md)
- **Cele nauki:**
  1. Uruchamiać lokalny plik Dart, plik wykonywalny lokalnego pakietu (`<pakiet>:<wykonywalny>`) oraz zdalnego pakietu (`<pakiet>@<deskryptor>`).
  2. Rozumieć, co dzieje się przy `dart run` (kompilacja JIT) i jak odróżnić błąd kompilacji od błędu w czasie działania po kodzie wyjścia.
  3. Stosować flagi `--enable-asserts`, `--observe`, `--verbosity`, `-e`/`--eval` i `--offline`.
  4. Przekazywać argumenty do programu i odróżniać je od opcji VM.
  5. Definiować stałe kompilacyjne opcją `-D<nazwa>=<wartość>` i odczytywać je konstruktorami `fromEnvironment`.

Kod w Darcie to tekst, którego procesor nie rozumie. Zanim cokolwiek się wykona, ktoś musi go przetłumaczyć. Możesz to zrobić raz, z góry, i dostać gotowy program (moduł 3.2), ale przy pisaniu kodu, gdy zmieniasz go co chwilę, wygodniej uruchamiać go od razu. Do tego służy `dart run`, komenda, z której będziesz korzystać najczęściej.

Przy pierwszym programie wystarczy wpisać `dart run` i nic więcej. Pytania pojawiają się chwilę później. Dlaczego flaga, którą podajesz, nie działa? Dlaczego `assert` nie zatrzymuje programu, choć warunek jest fałszywy? Jak przekazać inne ustawienie bez zmiany kodu? Czy nieudane uruchomienie w skrypcie to błąd w kodzie, czy złe dane? Każde z tych pytań ma krótką odpowiedź, ale bez niej szuka się przyczyny nie tam, gdzie leży. Zobaczysz tu kilka sposobów wskazania, co uruchomić, miejsce w poleceniu, w którym muszą stać opcje, i kody wyjścia, po których rozpoznasz rodzaj niepowodzenia.

> Ścieżki w komunikatach skrócono do `/sciezka/...`.

---

## Jak to działa

`dart run` uruchamia program Dart na **maszynie wirtualnej Dart (Dart VM)** bez tworzenia osobnego pliku wykonywalnego. Maszyna wirtualna to program, który wykonuje twój kod i zapewnia mu pamięć, odśmiecacz i biblioteki. Kod jest najpierw kompilowany do formatu pośredniego (*kernel*), czyli zapisu już sprawdzonego i uproszczonego, ale jeszcze niezależnego od procesora. Potem wykonuje go VM z kompilatorem **JIT** (just-in-time), który tłumaczy kod na maszynowy w trakcie działania. Nie trzeba czekać na pełną kompilację do kodu maszynowego, więc cykl „zmień kod → uruchom” jest krótki. Ceną jest wolniejszy start przy każdym uruchomieniu i konieczność posiadania SDK. Gotowy program dystrybuuje się więc po kompilacji przez `dart compile` (moduł 3.2).

**Składnia:**

```text
dart run [vm-options] <dart-file>|<local-package>[:<executable>] [args]
dart run <remote-package>[:<executable>]@<descriptor> [args]
```

Cztery formy uruchamiania:

1. **Bez argumentów** — `dart run` w katalogu pakietu uruchamia `bin/<nazwa_pakietu>.dart`. Dlatego `dart create` podpowiada `cd moja_apka` i `dart run`.
2. **Lokalny plik Dart** — `dart run bin/main.dart`. Krótsza forma `dart bin/main.dart` uruchamia ten sam plik, ale nie przygotowuje projektu: nie pobiera brakujących zależności ani nie wykonuje haków budowania (moduł 3.3).
3. **Plik wykonywalny lokalnego pakietu** — `<pakiet>:<wykonywalny>` uruchamia program z pakietu będącego zależnością projektu (lub z samego projektu). `dart run test:test` uruchamia plik wykonywalny `test` z pakietu `test`. Gdy nazwę pliku wykonywalnego pominiesz, użyta zostanie nazwa pakietu: `dart run test` ≡ `dart run test:test`.
4. **Plik wykonywalny zdalnego pakietu** — `<pakiet>@<deskryptor>` pobiera i uruchamia pakiet, który **nie jest** zależnością projektu (np. jednorazowe narzędzie).

**Plik wykonywalny pakietu** to plik `.dart` z jego katalogu `bin/`. Zapis `test:test` czytaj więc jako „z pakietu `test` uruchom `bin/test.dart`”. Dzięki temu narzędzia dodane do projektu jako zależności uruchamiasz w wersji zapisanej w projekcie, takiej samej u każdego w zespole.

**Argumenty po wskazaniu programu trafiają do programu** (do `main(List<String> args)`), a nie do `dart run`. Opcje dla `dart run` i dla VM muszą stać **przed** nazwą pliku.

Podział wynika z tego, że `dart run` nie zna flag twojego programu. Wszystko po nazwie przekazuje dalej bez sprawdzania, także flagę, która wygląda jak jego własna.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--[no-]enable-asserts` | — | Włącza wykonywanie instrukcji `assert`. | wyłączone |
| `--observe[=<port>[/<adres>]]` | — | Uruchamia program w trybie debugowania: włącza VM Service (domyślnie port `8181`), serwuje DevTools i wstrzymuje isolate'y przy wyjściu oraz przy nieobsłużonym wyjątku. | wyłączone |
| `--verbosity=<poziom>` | — | Poziom szczegółowości komunikatów **kompilacji**: `error`, `warning`, `info`, `all`. | `all` |
| `--eval=<kod>` | `-e` | Wykonuje fragment kodu Dart podany w wierszu poleceń (musi zawierać funkcję `main`). | — |
| `--offline` | — | Nie odpytuje sieci (np. przy rozwiązywaniu zależności). | wyłączone |
| `--package-constraint=<spec>` | `-P` | Dodatkowe ograniczenie wersji jednego pakietu przy rozwiązywaniu zależności, np. `-P path:^1.8.0` (przydatne przy zdalnych pakietach). | — |
| `-D<nazwa>=<wartość>` | — | Opcja VM: definiuje stałą środowiskową odczytywaną przez `fromEnvironment`. | — |

Pełną listę opcji VM (np. `--pause-isolates-on-start`, `--enable-vm-service`) pokazuje `dart help -v run`.

W tabeli pojawiają się **isolate'y**. Tak w Darcie nazywa się niezależny wątek wykonania z własną pamięcią; każdy program ma co najmniej jeden, ten, w którym działa `main`. „Wstrzymuje isolate'y przy wyjściu” znaczy więc: program dobiega do końca i czeka, zamiast się zakończyć.

### Składnia `@<deskryptor>` dla zdalnych pakietów

Czasem chcesz uruchomić narzędzie raz, bez dopisywania go do projektu i bez instalowania. Opisujesz wtedy, skąd je wziąć. **Deskryptor** to łańcuch w formacie YAML, zapisany tak samo jak wpis zależności w `pubspec.yaml`:

- **Najnowsza stabilna wersja:** `dart run pubviz@`
- **Ograniczenie wersji:** `dart run pubviz@^4.0.0`
- **Własny serwer pakietów:** `dart run 'pubviz@{hosted: https://my_repository.com, version: ^1.0.0}'`
- **Repozytorium git:** `dart run 'pubviz@{git: https://github.com/kevmoo/pubviz}'`

Deskryptory ze spacjami lub nawiasami klamrowymi ujmij w apostrofy, aby powłoka przekazała je jako jeden argument. Uruchamiasz w ten sposób **cudzy kod** z uprawnieniami swojego konta, więc źródło musi być zaufane. Forma bez wersji (`pubviz@`) za każdym razem może oznaczać inny kod; w skryptach i w CI podawaj ograniczenie.

Skompilowane narzędzie zostaje na dysku. Zobaczysz je przez `dart installed --all` z dopiskiem `(not active)`, a usuniesz przez `dart uninstall <pakiet>` (moduł 5.3).

### Stałe kompilacyjne przez `-D`

Ten sam kod często ma działać trochę inaczej w wersji deweloperskiej i produkcyjnej: inny adres serwera, więcej logów. Możesz o tym zdecydować w chwili budowania programu.

`-D<nazwa>=<wartość>` definiuje **stałą środowiskową dostępną w czasie kompilacji**. Odczytuje się ją konstruktorami `String.fromEnvironment`, `bool.fromEnvironment` lub `int.fromEnvironment`, w wyrażeniu `const`:

```dart
const tryb = String.fromEnvironment('TRYB', defaultValue: 'produkcja');
const debug = bool.fromEnvironment('DEBUG');            // domyślnie false
const port = int.fromEnvironment('PORT', defaultValue: 8080);
```

Ponieważ wartość jest stałą kompilacyjną, kompilator może wyciąć nieużywane gałęzie (`if (debug) {...}` przy `debug == false` znika z wyniku). Przy `dart compile` wartość zostaje **na stałe wkompilowana** w artefakt — zmiana wymaga ponownej kompilacji. To odróżnia `-D` od zmiennych środowiskowych systemu (`Platform.environment['X']`), które są odczytywane w czasie działania. Z tego samego powodu nie przekazuj przez `-D` haseł ani kluczy: wartość zostaje w pliku wykonywalnym i da się ją z niego odczytać.

### Kody wyjścia: błąd kompilacji czy błąd w działaniu?

| Sytuacja | Kod wyjścia |
|----------|-------------|
| program zakończył się normalnie | `0` (lub wartość ustawiona przez `exit(n)` z `dart:io`) |
| błąd kompilacji (np. błąd typów) — program w ogóle nie wystartował | `254` |
| nieobsłużony wyjątek w czasie działania (np. niespełniony `assert`) | `255` |

Po kodzie odróżnisz więc dwie różne sytuacje. `254` oznacza, że błąd siedzi w samym kodzie i analiza statyczna by go znalazła. `255` oznacza, że kod był poprawny, a coś poszło źle przy konkretnych danych lub w konkretnym środowisku.

---

## Przykłady użycia

### Przykład 1 — lokalny plik Dart z argumentami

```dart
// powitanie.dart
void main(List<String> args) {
  if (args.isEmpty) {
    print('Uzycie: dart run powitanie.dart <imie> [imie...]');
    return;
  }
  for (final imie in args) {
    print('Witaj, $imie!');
  }
}
```

```console
$ dart run powitanie.dart Ala Bartek
Witaj, Ala!
Witaj, Bartek!
```

### Przykład 2 — plik wykonywalny pakietu

```console
$ dart run test:test
00:00 +0: loading test/moja_apka_test.dart
00:00 +0: test/moja_apka_test.dart: calculate
00:00 +1: All tests passed!
```

Uruchomiony został plik wykonywalny `test` z pakietu `test` (zależności projektu) — to samo robi `dart test`. W projekcie `moja_apka` zadziałają też `dart run moja_apka` oraz `dart run moja_apka:moja_apka` — wszystkie trzy uruchomią `bin/moja_apka.dart`.

Wyjście to przebieg testów; jak je czytać, wyjaśnia moduł 4.4.

### Przykład 3 — zdalny pakiet z ograniczeniem wersji

```console
$ dart run pubviz@^4.0.0 --help
```

`dart run` pobierze z pub.dev pakiet `pubviz` w wersji zgodnej z `^4.0.0` (do pamięci podręcznej, nie do twojego `pubspec.yaml`), skompiluje go i uruchomi z argumentem `--help`.

### Przykład 4 — `--enable-asserts`

`assert(warunek, komunikat)` to sprawdzenie założenia programisty: „w tym miejscu to musi być prawda”. Służy do wyłapywania błędów w kodzie podczas pracy, dlatego można je wyłączyć bez zmiany działania poprawnego programu. Program poniżej zakłada, że wiek nie jest ujemny, a `int.parse` zamienia tekst z argumentu na liczbę.

```dart
// sprawdz.dart
void main(List<String> args) {
  final wiek = int.parse(args.isEmpty ? '-5' : args[0]);
  assert(wiek >= 0, 'wiek nie moze byc ujemny: $wiek');
  print('wiek = $wiek');
}
```

Domyślnie `assert` jest ignorowany:

```console
$ dart run sprawdz.dart -5
wiek = -5
```

Z `--enable-asserts` niespełniony `assert` rzuca `AssertionError`:

```console
$ dart run --enable-asserts sprawdz.dart -5
Unhandled exception:
'file:///sciezka/sprawdz.dart': Failed assertion: line 3 pos 10: 'wiek >= 0': wiek nie moze byc ujemny: -5
#0      _AssertionError._doThrowNew (dart:core-patch/errors_patch.dart:67:4)
#1      _AssertionError._throwNew (dart:core-patch/errors_patch.dart:49:5)
#2      main (file:///sciezka/sprawdz.dart:3:10)
#3      _delayEntrypointInvocation.<anonymous closure> (dart:isolate-patch/isolate_patch.dart:311:33)
#4      _RawReceivePort._handleMessage (dart:isolate-patch/isolate_patch.dart:192:12)
$ echo $?
255
```

Pod komunikatem widać **ślad stosu** (stack trace): ramka `#2 main (.../sprawdz.dart:3:10)` wskazuje plik, wiersz i kolumnę w twoim kodzie. Asercje to narzędzie programisty — `dart test` włącza je automatycznie, a skompilowane programy (`dart compile exe`) domyślnie je pomijają.

### Przykład 5 — błąd kompilacji

```dart
// blad.dart
void main() {
  int x = "a";
}
```

```console
$ dart run blad.dart
blad.dart:2:11: Error: A value of type 'String' can't be assigned to a variable of type 'int'.
  int x = "a";
          ^
$ echo $?
254
```

Tym razem nie ma śladu stosu — program nawet nie wystartował. Taki błąd wykryłby wcześniej `dart analyze` (moduł 4.1).

### Przykład 6 — stała kompilacyjna przez `-D`

```dart
// env.dart
const tryb = String.fromEnvironment('TRYB', defaultValue: 'produkcja');

void main() {
  print('Tryb: $tryb');
}
```

```console
$ dart run env.dart
Tryb: produkcja

$ dart run -DTRYB=deweloperski env.dart
Tryb: deweloperski

$ dart run env.dart -DTRYB=deweloperski
Tryb: produkcja
```

Trzecie wywołanie nie zgłasza błędu, a stała ma wartość domyślną: `-DTRYB=...` stoi **po** nazwie pliku, więc trafiło do `args` programu jako zwykły tekst, a nie do VM.

### Przykład 7 — szybki eksperyment z `-e`

```console
$ dart run -e 'void main() => print(2 + 2);'
4
```

Kod musi być kompletnym programem z funkcją `main` — samo `print(2 + 2)` zakończy się błędem kompilacji. `-e` przydaje się do szybkich sprawdzeń, np. `dart run -e 'import "dart:io"; void main() => print(Platform.version);'`.

Forma istnieje tylko w `dart run`; `dart -e ...` kończy się błędem `Could not find an option or flag "-e"`.

### Przykład 8 — debugowanie z `--observe`

Żeby zajrzeć do działającego programu, na przykład sprawdzić, na co idzie czas albo pamięć, trzeba się do niego podłączyć. Flaga `--observe` uruchamia w procesie **VM Service**, czyli lokalny serwer, przez który narzędzia odpytują maszynę wirtualną i nią sterują. Program poniżej czeka dwie sekundy, żeby było co obserwować.

```dart
// dlugi.dart
Future<void> main() async {
  print('start');
  await Future<void>.delayed(const Duration(seconds: 2));
  print('koniec');
}
```

```console
$ dart run --observe dlugi.dart
The Dart VM service is listening on http://127.0.0.1:8181/<TOKEN>=/
The Dart DevTools debugger and profiler is available at: http://127.0.0.1:8181/<TOKEN>=/devtools/?uri=ws://127.0.0.1:8181/<TOKEN>=/ws
start
koniec
vm-service: isolate(...)  'main' has no debugger attached and is paused at exit.  Connect to the Dart VM service at http://127.0.0.1:8181/<TOKEN>=/ to debug.
```

Otwórz drugi adres w przeglądarce, aby zobaczyć DevTools (profiler, pamięć, debugger) dla działającego programu. Ostatni wiersz informuje, że `--observe` **wstrzymało program przy wyjściu**, żeby był czas obejrzeć jego stan — proces nie zakończy się sam, przerwij go klawiszami Ctrl+C. Port zmienisz przez `--observe=8282`. `<TOKEN>` to losowy kod uwierzytelniający, który chroni VM Service przed nieuprawnionym dostępem. Kto zna pełny adres, może wykonywać kod w twoim procesie, więc nie wklejaj go do zgłoszeń i nie wystawiaj tego portu poza własny komputer.

---

## Typowe pułapki

- **Opcje po nazwie pliku.** `dart run plik.dart --enable-asserts` przekaże `--enable-asserts` programowi, a nie VM. Opcje `dart run` podawaj przed plikiem.
- **„Mój program się zawiesił” przy `--observe`.** To zamierzone wstrzymanie przy wyjściu, nie zawieszenie.
- **Asercje w produkcji.** Nie używaj `assert` do walidacji danych od użytkownika — w skompilowanym programie asercje są domyślnie wyłączone, więc walidacja zniknie. Do tego służą zwykłe `if` + wyjątek.
- **`-D` a zmienne środowiskowe.** `-DTRYB=x` nie ustawia zmiennej środowiskowej i `Platform.environment['TRYB']` jej nie zobaczy. Z kolei `TRYB=x dart run env.dart` ustawia zmienną środowiskową, ale nie stałą `fromEnvironment`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart run` uruchamia program na Dart VM (kompilacja JIT) — szybki cykl pracy podczas programowania; bez argumentów uruchamia `bin/<nazwa_pakietu>.dart`.
2. Formy: plik (`dart run plik.dart` lub `dart plik.dart`), pakiet lokalny (`<pakiet>:<wykonywalny>`), pakiet zdalny (`<pakiet>@<deskryptor>`).
3. Wszystko po nazwie programu trafia do `main(args)`; opcje VM i `dart run` (`--enable-asserts`, `-D...`, `--observe`) muszą stać przed nią.
4. Kod `254` oznacza błąd kompilacji, `255` — nieobsłużony wyjątek w czasie działania.
5. `-D<nazwa>=<wartość>` definiuje stałą kompilacyjną (`fromEnvironment`), wkompilowywaną na stałe przy `dart compile`.
6. `--observe` uruchamia VM Service i DevTools, a `-e` pozwala wykonać fragment kodu z wiersza poleceń.
7. `dart plik.dart` nie pobiera zależności i nie wykonuje haków budowania; w projekcie używaj `dart run`.

<!-- nawigacja -->

---

**Poprzedni moduł:** [Tworzenie projektów — dart create](../02-projekty/01-dart-create.md) · **Następny moduł:** [dart compile — kompilacja do różnych formatów](02-dart-compile.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
