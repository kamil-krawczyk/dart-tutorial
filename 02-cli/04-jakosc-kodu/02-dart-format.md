---
id: "4.2"
title: "dart format — formatowanie kodu"
difficulty: "intermediate"
section: "04-jakosc-kodu"
prerequisites:
  - "dart analyze — analiza statyczna kodu"
---

# 4.2 dart format — formatowanie kodu

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [dart analyze — analiza statyczna kodu](01-dart-analyze.md)
- **Cele nauki:**
  1. Rozumieć, dlaczego Dart ma jeden, nieskonfigurowalny w szczegółach styl formatowania.
  2. Stosować flagi `-o`/`--output`, `--set-exit-if-changed` oraz opcje ukryte (`--page-width`, `--trailing-commas`, `--language-version`).
  3. Rozumieć zasady „wysokiego” stylu formatowania (*tall style*), w tym automatyczne przecinki końcowe.
  4. Konfigurować formater dla całego projektu w `analysis_options.yaml`.
  5. Wymuszać formatowanie w CI.

Spory o to, gdzie postawić nawias i jak łamać długi wiersz, zajmują w przeglądach kodu miejsce, które należałoby się błędom. Gdy każdy formatuje po swojemu, w różnicach między wersjami pliku zmiany stylu mieszają się też ze zmianami logiki.

Dart rozstrzyga to narzędziem: formater przepisuje kod do jednej ustalonej postaci. W tym module zobaczysz, co dokładnie zmienia, co da się w nim ustawić i jak wymusić formatowanie w zespole.

Przy jednej osobie i małym projekcie wygląda to na drobiazg. W zespole każdy commit może przestawiać cudze wcięcia i przecinki, a przegląd jednej poprawionej linii pokazuje wtedy czterdzieści zmienionych. Spisanie zasad w dokumencie pomaga słabo, bo ktoś musiałby ich pilnować ręcznie. Formater zdejmuje tę decyzję z ludzi: niczego nie trzeba pamiętać, wystarczy go uruchamiać i sprawdzać wynik w CI. Zostaje kilka pytań, na które warto znać odpowiedź: kiedy zmieni układ, który ułożono celowo, i dlaczego u dwóch osób może dać różny wynik.

> Przykłady pochodzą z formatera `dart_style` 3.1.14, wbudowanego w SDK 3.14.

---

## Jak to działa

`dart format` doprowadza kod do kanonicznej postaci zgodnej z oficjalnym stylem Dart. Formater celowo ma bardzo mało opcji: kod w różnych projektach wygląda podobnie, a w code review nie trzeba omawiać wcięć. Ceną jest to, że czasem podzieli wyrażenie inaczej, niż zrobiłby to człowiek. Wynik jest deterministyczny — ten sam kod przy tej samej wersji formatera, wersji języka i konfiguracji daje identyczną postać.

**Składnia:**

```text
dart format [options...] <files or directories...>
```

Katalogi są przeszukiwane rekurencyjnie (`dart format .` formatuje cały projekt; katalogi ukryte, np. `.dart_tool/`, są pomijane).

### Co robi formater

1. **Wcięcia** — dwie spacje na poziom zagnieżdżenia, nigdy tabulatory.
2. **Odstępy** — spacje wokół operatorów i po przecinkach, pusta linia między deklaracjami najwyższego poziomu.
3. **Łamanie długich linii** — wiersze dłuższe niż szerokość strony (domyślnie 80 znaków) są dzielone.
4. **Przecinki końcowe** — od Darta 3.7 formater używa stylu „wysokiego” (*tall style*): gdy dzieli listę argumentów, parametrów czy elementów kolekcji na osobne wiersze, **sam dodaje przecinek po ostatnim elemencie**, a gdy lista zmieści się w jednym wierszu — **sam go usuwa**.

Formater zmienia tylko białe znaki i przecinki końcowe — nigdy nie zmienia znaczenia kodu.

**Przecinek końcowy** to przecinek po ostatnim elemencie listy, dopuszczalny w Darcie i niewpływający na działanie programu. **Białe znaki** to spacje, tabulatory i końce wierszy.

> **Wersja języka ma znaczenie.** Styl formatowania zależy od wersji języka pakietu (ograniczenia `sdk:` w `pubspec.yaml`). Kod pakietu z wersją języka starszą niż 3.7 jest formatowany starszym stylem, w którym to programista decydował o przecinkach końcowych, a wiersze kontynuacji miały wcięcie czterech spacji. Ten sam kod w pakiecie z `sdk: ^3.6.0`:
>
> ```dart
> obliczCos(
>     pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3, czwarty: 4);
> ```
>
> i w pakiecie z `sdk: ^3.14.0`:
>
> ```dart
> obliczCos(
>   pierwszyArgument: 1,
>   drugiArgument: 2,
>   trzeciArgument: 3,
>   czwarty: 4,
> );
> ```
>
> Dlatego po podniesieniu dolnej granicy `sdk:` (moduł 4.5) formatowanie projektu może się zmienić.
>
> Wersję języka formater odczytuje z `.dart_tool/package_config.json`, czyli z pliku tworzonego przez `dart pub get`. Gdy go nie ma, przyjmuje najnowszą. W CI uruchamiaj więc `dart pub get` **przed** `dart format` — w pakiecie ze starszą wersją języka odwrotna kolejność zgłosi jako niesformatowany kod, który lokalnie jest poprawny.

### Tabela flag

| Flaga | Forma skrócona | Opis | Wartość domyślna |
|-------|----------------|------|------------------|
| `--output` | `-o` | Gdzie zapisać wynik: `write` (nadpisz pliki), `show` (wypisz w terminalu), `json`, `none` (odrzuć). | `write` |
| `--set-exit-if-changed` | — | Zwraca kod `1`, jeśli formatowanie zmieniłoby którykolwiek plik. | wyłączona |
| `--verbose` | `-v` | Razem z `--help` pokazuje wszystkie opcje. | — |
| `--page-width=<n>` | — | Szerokość strony (opcja ukryta). | `80` |
| `--trailing-commas=<tryb>` | — | `automate` (formater sam dodaje i usuwa przecinki końcowe) lub `preserve` (istniejący przecinek końcowy wymusza podział — nie jest usuwany). Opcja ukryta. | `automate` |
| `--language-version=<wersja>` | — | Wersja języka używana do formatowania (`latest` = najnowsza); bez niej formater odczytuje ją z pakietu. Opcja ukryta. | z pakietu |

### Konfiguracja dla całego projektu

Zamiast podawać flagi przy każdym wywołaniu (i liczyć, że cały zespół o nich pamięta), umieść je w `analysis_options.yaml` — `dart format` i edytory odczytają je automatycznie:

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml

formatter:
  page_width: 100
  trailing_commas: preserve
```

### `--set-exit-if-changed` w CI

Domyślnie `dart format` kończy się kodem `0`, nawet gdy coś zmienił. W CI chcemy, by krok **nie przeszedł**, gdy ktoś zacommitował niesformatowany kod, i nie chcemy niczego zmieniać na maszynie budującej:

```console
$ dart format -o none --set-exit-if-changed .
```

### Fragmenty formatowane ręcznie

Czasem układ kodu niesie informację, na przykład macierz albo tabela wartości. Formatowanie można wtedy wyłączyć dla wskazanego fragmentu parą komentarzy:

```dart
void main() {
  // dart format off
  const m = [
    1, 0,
    0, 1,
  ];
  // dart format on
  print(m);
}
```

Formater zostawi wiersze między komentarzami bez zmian, a resztę pliku sformatuje. Używaj tego rzadko: każdy taki fragment ktoś musi potem utrzymywać ręcznie.

---

## Przykłady użycia

### Przykład 1 — formatowanie pliku w miejscu

Poniższy plik jest poprawny, ale nieczytelny, bo cały program stoi w jednym wierszu. Po formatowaniu narzędzie podaje, ile plików obejrzało i ile zmieniło.

```dart
// sample.dart (przed formatowaniem)
void main(){var list=[1,2,3];for(var i in list){print(i);}}
```

```console
$ dart format sample.dart
Formatted sample.dart
Formatted 1 file (1 changed) in 0.00 seconds.
```

```dart
// sample.dart (po formatowaniu)
void main() {
  var list = [1, 2, 3];
  for (var i in list) {
    print(i);
  }
}
```

Ponowne uruchomienie niczego nie zmienia:

```console
$ dart format sample.dart
Formatted 1 file (0 changed) in 0.00 seconds.
```

### Przykład 2 — podgląd bez zapisu (`-o show`)

```console
$ dart format -o show sample.dart
void main() {
  var list = [1, 2, 3];
  for (var i in list) {
    print(i);
  }
}
Formatted 1 file (1 changed) in 0.00 seconds.
```

Plik na dysku pozostał niezmieniony.

Użyj `-o show`, gdy chcesz zobaczyć efekt przed zapisaniem albo sprawdzić, jak działa któraś opcja.

### Przykład 3 — automatyczne przecinki końcowe (tall style)

```dart
// long.dart (przed)
void main() {
  final wynik = obliczCos(pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3);
  print(wynik);
}
int obliczCos({required int pierwszyArgument, required int drugiArgument, required int trzeciArgument}) => pierwszyArgument + drugiArgument + trzeciArgument;
```

```console
$ dart format -o show long.dart
void main() {
  final wynik = obliczCos(
    pierwszyArgument: 1,
    drugiArgument: 2,
    trzeciArgument: 3,
  );
  print(wynik);
}

int obliczCos({
  required int pierwszyArgument,
  required int drugiArgument,
  required int trzeciArgument,
}) => pierwszyArgument + drugiArgument + trzeciArgument;
Formatted 1 file (1 changed) in 0.00 seconds.
```

Wywołanie przekraczało 80 znaków, więc formater rozłożył argumenty po jednym w wierszu i **dodał przecinek po ostatnim**. Dzięki temu dopisanie kolejnego argumentu w przyszłości zmieni w diffie tylko jeden wiersz.

Działa to także w drugą stronę — przecinek końcowy w krótkiej liście zostanie usunięty:

```dart
void f() {
  g(
    1,
    2,
  );
}
```

```console
$ dart format -o show tc.dart
void f() {
  g(1, 2);
}
...
```

Z `trailing_commas: preserve` w `analysis_options.yaml` ten sam kod zostanie podzielony tak jak w oryginale — przecinek końcowy działa wtedy jak „ręczne” wymuszenie podziału (styl znany z kodu Fluttera).

### Przykład 4 — szerokość strony

Z `page_width: 100` w `analysis_options.yaml` wywołanie z przykładu 3 (84 znaki) mieści się w jednym wierszu:

```console
$ dart format -o show long.dart
void main() {
  final wynik = obliczCos(pierwszyArgument: 1, drugiArgument: 2, trzeciArgument: 3);
  print(wynik);
}
...
```

### Przykład 5 — sprawdzenie w CI

```console
$ dart format -o none --set-exit-if-changed .
Changed sample.dart
Formatted 4 files (1 changed) in 0.00 seconds.
$ echo $?
1
```

Komunikat wymienia pliki wymagające formatowania (`Changed ...`), a kod `1` przerywa potok. Programista uruchamia lokalnie `dart format .` i commituje wynik. Gdy wszystko jest sformatowane:

```console
$ dart format -o none --set-exit-if-changed .
Formatted 4 files (0 changed) in 0.00 seconds.
$ echo $?
0
```

---

## Typowe pułapki

- **Różne wyniki u różnych osób.** Sprawdź, czy ktoś nie ma innej wersji SDK, nie podaje `--page-width` ręcznie albo nie formatuje przed `dart pub get`. Trzymaj konfigurację w `analysis_options.yaml` i tę samą wersję SDK w CI.
- **„Formater usunął mój przecinek!”** To zamierzone zachowanie stylu tall (`automate`). Jeśli wolisz decydować sam, ustaw `trailing_commas: preserve`.
- **Formatowanie a błędy składni.** Formater nie sformatuje pliku z błędem składniowym — wypisze `Could not format because the source could not be parsed:` z listą błędów i zakończy się kodem `65`. Najpierw napraw kod (pomoże `dart analyze`).
- **Masowe formatowanie istniejącego projektu.** Pierwsze `dart format .` w starym projekcie może zmienić setki plików. Zrób to w osobnym commicie, żeby nie mieszać zmian stylu ze zmianami logiki. Hash tego commita można wpisać do pliku `.git-blame-ignore-revs`, żeby `git blame` nie wskazywał go jako autora każdej linii (GitHub czyta ten plik sam, lokalnie trzeba jeszcze wykonać `git config blame.ignoreRevsFile .git-blame-ignore-revs`).

---

## Podsumowanie

### Kluczowe wnioski

1. `dart format` doprowadza kod do jednego, kanonicznego stylu: dwuspacjowe wcięcia, spacje wokół operatorów, łamanie wierszy dłuższych niż 80 znaków.
2. Styl tall (od wersji języka 3.7) automatycznie dodaje przecinki końcowe przy dzieleniu list i usuwa je przy łączeniu.
3. `-o` steruje wyjściem (`write` domyślnie, `show` do podglądu, `none` do samego sprawdzenia).
4. Szerokość strony i obsługę przecinków konfiguruje się w `analysis_options.yaml` (sekcja `formatter:`).
5. `dart format -o none --set-exit-if-changed .` to standardowy krok CI — kod `1` oznacza niesformatowany kod.

<!-- nawigacja -->

---

**Poprzedni moduł:** [dart analyze — analiza statyczna kodu](01-dart-analyze.md) · **Następny moduł:** [dart fix — automatyczne poprawki](03-dart-fix.md) · [Spis treści](../../README.md#część-2-narzędzie-dart-cli)
