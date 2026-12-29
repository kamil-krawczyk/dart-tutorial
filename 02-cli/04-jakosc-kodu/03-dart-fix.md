---
id: "4.3"
title: "dart fix — automatyczne poprawki"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "dart analyze — analiza statyczna kodu"
---

# 4.3 dart fix — automatyczne poprawki

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart analyze — analiza statyczna kodu](01-dart-analyze.md)
- **Cele nauki:**
  1. Rozumieć, że `dart fix` naprawia wyłącznie te diagnostyki analizatora, które mają przypisaną automatyczną poprawkę.
  2. Stosować flagi `-n`/`--dry-run`, `--apply` oraz `--code` i przewidywać ich efekt.
  3. Wiedzieć, jak `analysis_options.yaml` wpływa na zestaw proponowanych poprawek.
  4. Bezpiecznie wprowadzać masowe poprawki w istniejącym projekcie.

Włączasz w projekcie nową regułę i analizator pokazuje dwieście miejsc do poprawienia. Większość z nich to ta sama mechaniczna zmiana: usunąć słowo, dopisać inne. Robienie tego ręcznie zajmuje czas i łatwo przy tym o pomyłkę.

`dart fix` wykonuje takie poprawki za ciebie. W tym module dowiesz się, które problemy potrafi naprawić, jak obejrzeć zmiany przed zapisaniem i jak wprowadzać je tak, żeby dało się je przejrzeć.

Przy takiej liczbie kusi, żeby regułę wyłączyć albo wyciszyć komentarzami. Wtedy problem zostaje w kodzie, a nowe miejsca dochodzą dalej. Podobnie bywa po aktualizacji biblioteki, która przemianowała metodę używaną w wielu plikach. Warto więc wiedzieć, jaką część tej pracy narzędzie wykona samo, czego nie ruszy i jak sprawdzić, że przy okazji niczego nie zepsuło. Narzędzie zmienia bowiem pliki w całym projekcie jednym poleceniem.

Poprawki wynikają z tych samych diagnostyk, które zgłasza analizator, więc od konfiguracji projektu zależy, co narzędzie w ogóle zauważy. Stąd częsta niespodzianka: polecenie odpowiada, że nie ma czego poprawiać, choć w kodzie pełno jest zapisów, które chcesz zmienić.

> Przykłady używają pakietu `lints` 6.1.0. Nowsza wersja może włączać więcej reguł, a więc i więcej poprawek.

---

## Jak to działa

`dart fix` automatycznie poprawia kod źródłowy. Uruchamia ten sam analizator co [`dart analyze`](01-dart-analyze.md) i dla każdej znalezionej diagnostyki sprawdza, czy istnieje dla niej **automatyczna poprawka** (*quick fix*) — tę samą, którą edytor oferuje pod żarówką. Jeśli tak, stosuje ją w całym projekcie naraz. Diagnostyki bez poprawki (np. błąd logiczny) trzeba naprawić ręcznie.

Przydaje się w trzech sytuacjach:

- **wprowadzenie nowej reguły lintera** w dużym projekcie — zamiast poprawiać setki miejsc ręcznie;
- **migracja API** — autorzy pakietów (np. Flutter) dołączają opisy zmian API, dzięki którym `dart fix` zamienia wywołania przestarzałych metod na nowe;
- **podniesienie wersji SDK** — na tym mechanizmie opiera się `dart migrate` (moduł 4.5).

**Składnia:**

```text
dart fix [arguments]
```

Uruchomienie samego `dart fix` niczego nie zmienia — wypisuje pomoc z informacją, że trzeba wybrać `--dry-run` albo `--apply`. Typowy przepływ pracy jest dwuetapowy: najpierw podgląd, potem zastosowanie.

Podgląd bez zapisywania nazywa się zwykle *dry run*, „próbny przebieg”, i tę samą nazwę flagi spotkasz w `dart migrate` i w `dart pub`.

### Tabela flag

| Flaga | Forma skrócona | Opis |
|-------|----------------|------|
| `--dry-run` | `-n` | Wyświetla proponowane poprawki pogrupowane według plików i kodów diagnostyk, nie modyfikując plików. |
| `--apply` | — | Zapisuje poprawki do plików. |
| `--code=<code1,code2,...>` | — | Ogranicza poprawki do wskazanych kodów diagnostyk (jeden lub kilka, oddzielonych przecinkami). |

---

## Przykłady użycia

Projekt `demo` zawiera plik z dwoma problemami: zbędnym słowem `new` (reguła `unnecessary_new`) i zmienną lokalną, która mogłaby być `final` (reguła `prefer_final_locals`):

```dart
// bin/demo.dart
void main() {
  var greeting = new StringBuffer('Hello');
  greeting.write(', world!');
  print(greeting.toString());
}
```

### Przykład 1 — wpływ `analysis_options.yaml`

Reguła `unnecessary_new` należy do zestawu `package:lints/recommended.yaml`, a `prefer_final_locals` — nie. W świeżym projekcie z `dart create` zobaczysz więc tylko jedną propozycję:

```console
$ dart fix --dry-run
Computing fixes in demo (dry run)...

1 proposed fix in 1 file.

bin/demo.dart
  unnecessary_new - 1 fix

To fix an individual diagnostic, run one of:
  dart fix --apply --code=unnecessary_new

To fix all diagnostics, run:
  dart fix --apply
```

`dart fix` nie poprawia „wszystkiego, co się da” — poprawia tylko to, co zgłasza analizator przy **twojej** konfiguracji. Włączmy drugą regułę:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

linter:
  rules:
    - prefer_final_locals
```

### Przykład 2 — podgląd z `--dry-run`

```console
$ dart fix --dry-run
Computing fixes in demo (dry run)...

2 proposed fixes in 1 file.

bin/demo.dart
  prefer_final_locals - 1 fix
  unnecessary_new - 1 fix

To fix an individual diagnostic, run one of:
  dart fix --apply --code=prefer_final_locals
  dart fix --apply --code=unnecessary_new

To fix all diagnostics, run:
  dart fix --apply
```

Plik nie został zmieniony. Narzędzie podpowiada gotowe komendy do zastosowania poprawek.

Raport nie pokazuje samych zmian w kodzie, tylko ile ich będzie, w których plikach i z jakiej reguły. Treść zmian obejrzysz po `--apply` w `git diff`.

### Przykład 3 — tylko wybrany kod z `--code`

Poprawka dla `unnecessary_new` usuwa słowo `new`, które w Darcie jest od dawna zbędne. Poprawka dla `prefer_final_locals` zamienia `var` na `final` przy zmiennych, którym nikt nie przypisuje drugi raz. `greeting.write` zmienia obiekt, ale nie zmienną, więc `final` jest tu w porządku.

```console
$ dart fix --dry-run --code=unnecessary_new
Computing fixes in demo (dry run)...

1 proposed fix in 1 file.

bin/demo.dart
  unnecessary_new - 1 fix

To fix an individual diagnostic, run one of:
  dart fix --apply --code=unnecessary_new

To fix all diagnostics, run:
  dart fix --apply
```

Kilka kodów naraz: `dart fix --apply --code=unnecessary_new,prefer_final_locals`.

### Przykład 4 — zastosowanie z `--apply`

```console
$ dart fix --apply
Computing fixes in demo...
Applying fixes...

bin/demo.dart
  prefer_final_locals - 1 fix
  unnecessary_new - 1 fix

2 fixes made in 1 file.
```

```dart
// bin/demo.dart (po poprawkach)
void main() {
  final greeting = StringBuffer('Hello');
  greeting.write(', world!');
  print(greeting.toString());
}
```

Kolejne uruchomienie potwierdza, że nie ma już nic do poprawienia:

```console
$ dart fix --dry-run
Computing fixes in demo (dry run)...
Nothing to fix!
```

---

## Typowe pułapki

- **`--apply` bez commita.** Poprawki mogą dotknąć wielu plików. Uruchamiaj `--apply` na czystym drzewie roboczym gita, żeby łatwo przejrzeć (`git diff`) i ewentualnie cofnąć zmiany.
- **Jedna duża zmiana zamiast kilku małych.** W dużym projekcie stosuj poprawki po jednym kodzie (`--code=...`) i commituj osobno. Przegląd stu jednakowych zmian jest szybki, a przegląd pięciu rodzajów zmian wymieszanych w jednym pliku — nie.
- **Brak formatowania po poprawkach.** Po `dart fix --apply` uruchom `dart format .`, a potem testy (`dart test`). Poprawka zmienia kod mechanicznie i nie sprawdza, czy program nadal działa tak samo.
- **`dart fix` w CI.** `--dry-run` kończy się kodem `0` nawet wtedy, gdy są propozycje poprawek, więc nie nadaje się na bramkę jakości — do tego służy `dart analyze`.

---

## Podsumowanie

### Kluczowe wnioski

1. `dart fix` stosuje automatyczne poprawki tylko do diagnostyk, które je mają, i tylko do tych, które zgłasza analizator przy bieżącej konfiguracji `analysis_options.yaml`.
2. `-n`/`--dry-run` pokazuje propozycje, `--apply` je zapisuje; samo `dart fix` niczego nie zmienia.
3. `--code=<code1,code2,...>` ogranicza poprawki do wybranych kodów — przydatne przy stopniowym wprowadzaniu zmian.
4. Bezpieczny przepływ: czyste drzewo gita → `--dry-run` → `--apply` → `dart format .` → `dart test` → commit.

<!-- nawigacja -->

---

**Poprzedni moduł:** [dart format — formatowanie kodu](02-dart-format.md) · **Następny moduł:** [dart test — uruchamianie testów](04-dart-test.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
