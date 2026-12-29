---
id: "0.1"
title: "Parsowanie w Darcie w pigułce"
difficulty: "intermediate"
section: "00-start"
prerequisites:
  - "Napisy i Unicode"
  - "dart:typed_data"
---

# 0.1 Parsowanie w Darcie w pigułce

## Informacje o module

- **Poziom trudności:** intermediate
- **Wymagania wstępne:** [Napisy i Unicode](../../01-jezyk/01-basics/04-strings.md), [dart:convert — JSON i kodowania](../../01-jezyk/10-standard-library/05-dart-convert.md), [dart:math i dart:typed_data](../../01-jezyk/10-standard-library/06-dart-math-typed.md)
- **Cele nauki:**
  1. Znać mapę technik parsowania i umieć dobrać technikę do formatu: ręczny lekser i parser, kombinatory, generator parserów, parsowanie binarne, strumieniowe, równoległe.
  2. Rozumieć, czym różni się wejście `String` (jednostki kodu UTF-16) od `Uint8List` (bajty) i kiedy parsować bez dekodowania.
  3. Rozróżniać przesunięcie (*offset*) w jednostkach kodu, w bajtach i pozycję „linia:kolumna” oraz umieć je przeliczać.
  4. Przygotować projekt roboczy, w którym uruchomisz wszystkie przykłady tej części.

Prawie każdy program czyta coś, co ktoś zapisał w ustalonym formacie: plik konfiguracyjny, eksport z innego narzędzia, opis sceny, linię polecenia we własnej konsoli. Pierwsza wersja bywa zrobiona kilkoma wywołaniami `split` i jednym wyrażeniem regularnym i działa, dopóki dane wyglądają tak jak przykład. Potem pojawia się średnik wewnątrz napisu, komentarz na końcu linii albo zagnieżdżone nawiasy i każdy taki przypadek dostaje kolejną łatkę. Błędne dane kończą się wtedy wyjątkiem `RangeError` z wnętrza programu, a użytkownik nie wie, którą linię poprawić. Przy dużych plikach dochodzi czas: wczytywanie trwa sekundy i zajmuje kilka razy więcej pamięci niż sam plik.

Ta część pokazuje, jak pisać parsery, które tych problemów nie mają. Na początek dostajesz mapę technik, żeby wiedzieć, po którą sięgnąć, oraz dwie sprawy, które wracają w każdym module: czy czytać tekst, czy bajty, i jak pamiętać pozycję w wejściu. Na końcu założysz projekt, w którym uruchomisz wszystkie przykłady.

---

## Najważniejsze w jednej tabeli

Parsowanie to zamiana ciągu znaków lub bajtów na strukturę danych, z którą program może pracować: drzewo składni (*AST*), model sceny, bufor wierzchołków. W aplikacji graficznej parser jest zwykle na ścieżce krytycznej: wczytanie sceny, siatki czy tekstury odbywa się, zanim użytkownik cokolwiek zobaczy. Dart ma do tego potrzebne narzędzia: kompiluje się do kodu natywnego (AOT), ma tanie typowane listy (`Uint8List`, `Float32List`), klasy zapieczętowane do modelowania AST i isolate'y do równoległości.

| Technika | Kiedy | Na co uważać | Moduł |
|----------|-------|--------------|-------|
| Ręczny lekser (*lexer*) | każdy format tekstowy z „tokenami” | iteruj po `codeUnitAt`, nie po `substring`/`split('')` | [1.1](../01-reczne-parsery/01-lekser.md) |
| Parser rekurencyjny zstępujący | własne DSL-e, formaty sceny, konfiguracje | lewostronna rekursja, głębokość stosu | [1.2](../01-reczne-parsery/02-parser-rekurencyjny.md) |
| Parsowanie Pratta | wyrażenia z wieloma operatorami | moc wiązania (*binding power*) decyduje o łączności | [1.3](../01-reczne-parsery/03-pratt.md) |
| Kombinatory parserów | szybki prototyp, średnie gramatyki | nawracanie (*backtracking*) kosztuje, słabsze komunikaty błędów | [2.1](../02-kombinatory/01-kombinatory-od-zera.md), [2.2](../02-kombinatory/02-petitparser.md) |
| Generator parserów (ANTLR, tree-sitter) | duże, stabilne języki | dla Darta jest ANTLR 4 (pakiet `antlr4`); narzędzie do generowania wymaga Javy, wygenerowany kod ma własny runtime | — |
| Parsowanie binarne | PNG, glTF/GLB, STL, własne formaty buforów | granice, złośliwe długości, kolejność bajtów | [3.1](../03-binaria/01-formaty-binarne.md), [3.2](../03-binaria/02-zapis-binarny.md) |
| Parsowanie strumieniowe | pliki większe niż rozsądna ilość RAM | tokeny przecięte na granicy kawałków | [4.1](../04-strumienie/01-parsowanie-strumieniowe.md) |
| Parsowanie równoległe | duże pliki liniowe (OBJ, CSV, PLY ASCII) | bezpieczne granice podziału, koszt scalania | [4.2](../04-strumienie/02-parsowanie-rownolegle.md) |

Punkt wyjścia: **format znany i gotowy parser istnieje → użyj go** (JSON: `jsonDecode`, patrz [10.5, część 1](../../01-jezyk/10-standard-library/05-dart-convert.md)). Format własny i mały → kombinatory albo ręczny parser rekurencyjny. Format, przez który przechodzą setki megabajtów → ręczny lekser na bajtach, strumieniowo, a w razie potrzeby równolegle.

---

## 1. Mapa technik — dokładniej

### Lekser + parser

Klasyczny podział na dwie warstwy:

1. **Lekser** (*lexer*, *tokenizer*, *scanner*) zamienia znaki na **tokeny**: `sphere`, `kula`, `{`, `promien`, `:`, `2.5`, `;`. Pomija białe znaki i komentarze, rozpoznaje liczby i napisy z sekwencjami ucieczki.
2. **Parser** (*parser*) składa tokeny w **drzewo składni** zgodnie z gramatyką: „deklaracja obiektu to słowo kluczowe, nazwa i blok właściwości”.

Podział upraszcza obie warstwy: parser nie myśli o spacjach, a lekser nie myśli o zagnieżdżeniu. Ręcznie napisany lekser i parser rekurencyjny zstępujący (*recursive descent*) to rozwiązanie, którego używa większość produkcyjnych kompilatorów — łącznie z analizatorem samego Darta (pakiet `_fe_analyzer_shared` ma ręczny skaner i parser). Daje pełną kontrolę nad wydajnością i komunikatami błędów.

### Kombinatory parserów

Parser to wartość (obiekt lub funkcja), a większe parsery buduje się z mniejszych operacjami „sekwencja”, „alternatywa”, „powtórzenie”. Gramatykę zapisujesz w Darcie, bez osobnego leksera. Pasuje do prototypów i średnich formatów; płacisz za to wydajnością (alokacje, nawracanie) i zwykle słabszymi komunikatami błędów. W Darcie używa się do tego zwykle `package:petitparser` (moduł [2.2](../02-kombinatory/02-petitparser.md)).

### Generatory parserów

Narzędzia, które z pliku gramatyki generują kod parsera (ANTLR, yacc/bison, tree-sitter). ANTLR 4 oficjalnie generuje kod w Darcie, a jego runtime to pakiet `antlr4` z pub.dev. Ma sens, gdy gramatyka jest duża, istnieje już w formacie ANTLR albo ma być wspólna dla kilku języków. Ceną jest dodatkowy krok budowania (generator działa na Javie), kod, którego nie czyta się przyjemnie w debugerze, i mniejsza kontrola nad komunikatami oraz alokacjami. W tej części piszemy parsery ręcznie i na kombinatorach; w samym Darcie najbliższym odpowiednikiem gramatyki trzymanej w jednym miejscu jest `GrammarDefinition` z `petitparser`.

### Parsowanie binarne

Formaty binarne (PNG, glTF GLB, binarny STL, własne bufory geometrii) nie mają tokenów ani gramatyki w zwykłym sensie: mają nagłówki, długości, przesunięcia i tablice struktur. Parsowanie to czytanie liczb spod znanych przesunięć z kontrolą granic. Główne ryzyko to **zaufanie do danych**: plik może kłamać o swoich długościach.

### Strumieniowo i równolegle

Gdy plik ma gigabajty, nie wczytujesz go w całości. Czytasz kawałkami (*chunks*), uważając na tokeny przecięte granicą kawałka. Gdy format jest liniowy (każdy rekord w osobnej linii), plik można pociąć na części o bezpiecznych granicach i parsować na kilku rdzeniach w isolate'ach.

---

## 2. Reprezentacja wejścia: `String` czy `Uint8List`

`String` w Darcie to ciąg **jednostek kodu UTF-16** (*code units*). `length` i indeksowanie liczą jednostki kodu, nie znaki ani bajty — szczegóły w module [1.4 części 1](../../01-jezyk/01-basics/04-strings.md). Plik na dysku to natomiast bajty, najczęściej UTF-8. Ten sam tekst ma więc trzy różne „długości”:

```dart
import 'dart:convert';

void main() {
  const s = 'zażółć 😀!';
  final bajty = utf8.encode(s);

  print('jednostki kodu UTF-16: ${s.length}');
  print('punkty kodowe (runes): ${s.runes.length}');
  print('bajty UTF-8:           ${bajty.length}');

  // Ten sam znak '!' ma różne przesunięcia w każdej reprezentacji.
  print('offset "!" w String:    ${s.indexOf('!')}');
  print('offset "!" w bajtach:   ${bajty.indexOf(0x21)}');

  // Emoji to para zastępcza (surrogate pair) — dwie jednostki kodu.
  print(s.codeUnitAt(7).toRadixString(16));
  print(s.codeUnitAt(8).toRadixString(16));
}
// Oczekiwane wyjście:
// jednostki kodu UTF-16: 10
// punkty kodowe (runes): 9
// bajty UTF-8:           16
// offset "!" w String:    9
// offset "!" w bajtach:   15
// d83d
// de00
```

Dla parsera wynika z tego kilka praktycznych reguł:

- **Iteruj po jednostkach kodu** (`codeUnitAt`), a nie po `runes` czy `split('')`. Wszystkie znaki składni (nawiasy, operatory, cyfry, litery ASCII) to jednostki kodu poniżej 128. Znaki spoza ASCII pojawiają się zwykle tylko wewnątrz napisów, komentarzy i identyfikatorów — tam lekser je przepuszcza.
- **Pary zastępcze nie są problemem**, dopóki nie tniesz napisu w ich środku. Jednostka kodu pary zastępczej (0xD800–0xDFFF) nigdy nie jest równa żadnemu znakowi ASCII, więc lekser szukający `"` lub `;` nie pomyli się.
- **`substring` alokuje nowy napis.** Wywołuj go raz na token (na końcu), nie w pętli po znakach.

### UTF-8 i znaki ASCII: parsowanie bez dekodowania

Parsery na bajtach korzystają z jednej własności UTF-8: **każdy bajt znaku wielobajtowego ma ustawiony najstarszy bit** (wartość ≥ 0x80). Bajt o wartości poniżej 0x80 zawsze oznacza ten sam znak ASCII. Dzięki temu w formatach, w których składnia jest czysto ASCII (OBJ, CSV, PLY, STL ASCII, większość formatów scen), możesz szukać separatorów i liczb **bezpośrednio w bajtach**, bez `utf8.decode` — a dekodować tylko fragmenty, które faktycznie są tekstem (nazwy materiałów, komentarze). Jeden szczegół trzeba wtedy obsłużyć samemu: plik może zaczynać się od znacznika BOM (bajty `EF BB BF`, dopisują go niektóre edytory w Windows). `utf8.decode` go usuwa, a parser na bajtach musi go pominąć, inaczej pierwsza linia nie zostanie rozpoznana.

```dart
import 'dart:convert';
import 'dart:typed_data';

void main() {
  // Linia CSV z polskimi znakami: separator ',' i '\n' to bajty ASCII.
  final Uint8List bajty = utf8.encode('żółw,12.5,ćma\n');

  var poczatek = 0;
  for (var i = 0; i < bajty.length; i++) {
    final b = bajty[i];
    if (b == 0x2C || b == 0x0A) {
      // ',' albo '\n'
      // Dekodujemy tylko gotowe pole — bez dekodowania całego pliku.
      final pole = utf8.decode(Uint8List.sublistView(bajty, poczatek, i));
      print('pole [$poczatek, $i): $pole');
      poczatek = i + 1;
    }
  }
}
// Oczekiwane wyjście:
// pole [0, 7): żółw
// pole [8, 12): 12.5
// pole [13, 17): ćma
```

`Uint8List.sublistView` tworzy widok bez kopiowania (moduł [10.6, część 1](../../01-jezyk/10-standard-library/06-dart-math-typed.md)), a `utf8.decode` kopiuje tylko potrzebny fragment.

> **Pułapka:** odwrotnie to nie działa. Bajt ≥ 0x80 sam w sobie nie jest znakiem. Jeśli tniesz bufor bajtów w dowolnym miejscu (np. na granicy kawałka czytanego z pliku), możesz przeciąć znak wielobajtowy. Tnij tylko na bajtach ASCII (np. na `\n`) — wtedy masz gwarancję, że żaden znak nie został rozcięty. Do tego wrócimy w module [4.1](../04-strumienie/01-parsowanie-strumieniowe.md).

---

## 3. Pozycje: offset, linia, kolumna

Wewnątrz parsera pozycję trzymaj jako **jedną liczbę całkowitą: offset** (w jednostkach kodu dla `String`, w bajtach dla `Uint8List`). Linię i kolumnę licz dopiero wtedy, gdy są potrzebne — przy zgłaszaniu błędu. Śledzenie linii i kolumny przy każdym znaku spowalnia lekser, a prawie żaden token nie trafi do komunikatu.

Przeliczenie offsetu na „linia:kolumna” najtaniej zrobić tablicą początków linii i wyszukiwaniem binarnym:

```dart
import 'dart:typed_data';

/// Tablica początków linii: budowana raz, potem każde zapytanie to O(log n).
class MapaLinii {
  final Uint32List _poczatki;

  MapaLinii._(this._poczatki);

  factory MapaLinii(String tekst) {
    final poczatki = <int>[0];
    for (var i = 0; i < tekst.length; i++) {
      if (tekst.codeUnitAt(i) == 0x0A) poczatki.add(i + 1); // '\n'
    }
    return MapaLinii._(Uint32List.fromList(poczatki));
  }

  /// Linia i kolumna liczone od 1, kolumna w jednostkach kodu.
  (int linia, int kolumna) pozycja(int offset) {
    var lo = 0, hi = _poczatki.length - 1;
    while (lo < hi) {
      final srodek = (lo + hi + 1) >> 1;
      if (_poczatki[srodek] <= offset) {
        lo = srodek;
      } else {
        hi = srodek - 1;
      }
    }
    return (lo + 1, offset - _poczatki[lo] + 1);
  }
}

void main() {
  const zrodlo = 'let a = 1;\nlet b = 2;\n\nsphere s {}\n';
  final mapa = MapaLinii(zrodlo);
  for (final offset in [0, 10, 11, 15, 22, 23, 30]) {
    final (linia, kolumna) = mapa.pozycja(offset);
    print('offset $offset → $linia:$kolumna');
  }
}
// Oczekiwane wyjście:
// offset 0 → 1:1
// offset 10 → 1:11
// offset 11 → 2:1
// offset 15 → 2:5
// offset 22 → 3:1
// offset 23 → 4:1
// offset 30 → 4:8
```

Te decyzje podejmij, zanim zaczniesz pisać, i zapisz je w dokumentacji parsera:

| Pytanie | Typowa odpowiedź | Dlaczego |
|---------|------------------|----------|
| Linie i kolumny od 0 czy od 1? | od 1 w komunikatach, offset od 0 | tak liczą edytory i kompilatory |
| Kolumna w czym? | w jednostkach kodu UTF-16 | zgodne z `String` w Darcie i z protokołem LSP |
| Co jest końcem linii? | `\n`; w `\r\n` znak `\r` jest ostatnim znakiem linii | jedna reguła obsługuje końce linii LF i CRLF |
| Kolumna dla tabulatora? | jedna jednostka kodu | rozwijanie tabulatorów zostaw formatowaniu komunikatu (moduł [1.4](../01-reczne-parsery/04-bledy.md)) |

Biblioteka standardowa ma zresztą wbudowany formatter takiej pozycji: `FormatException(komunikat, zrodlo, offset)` w `toString()` sam wylicza linię i kolumnę i rysuje daszek. Wykorzystamy to w module [1.1](../01-reczne-parsery/01-lekser.md).

```dart
void main() {
  const zrodlo = 'let a = 1;\nlet b = 2 # 3;\n';
  print(FormatException('nieoczekiwany znak "#"', zrodlo, 21));
}
// Oczekiwane wyjście:
// FormatException: nieoczekiwany znak "#" (at line 2, character 11)
// let b = 2 # 3;
//           ^
```

---

## 4. Dlaczego „po jednostkach kodu” — pierwszy pomiar

Poniższy program liczy linie i średnią długość linii w 20 MB tekstu na trzy sposoby. To nie jest rzetelny benchmark (o metodologii pomiarów pisze część 4), ale rząd wielkości różnic jest wyraźny i powtarzalny.

```dart
import 'dart:convert';
import 'dart:typed_data';

void main() {
  final linia = 'v 0.123456 -1.250000 3.750000 # wierzchołek\n';
  final tekst = linia * (20 * 1024 * 1024 ~/ linia.length);
  final Uint8List bajty = utf8.encode(tekst);

  int przezSplit() => tekst.split('\n').length - 1;

  int przezCodeUnitAt() {
    var n = 0;
    for (var i = 0; i < tekst.length; i++) {
      if (tekst.codeUnitAt(i) == 0x0A) n++;
    }
    return n;
  }

  int przezBajty() {
    var n = 0;
    for (var i = 0; i < bajty.length; i++) {
      if (bajty[i] == 0x0A) n++;
    }
    return n;
  }

  for (final (nazwa, f) in [
    ('split(\'\\n\')', przezSplit),
    ('codeUnitAt   ', przezCodeUnitAt),
    ('Uint8List    ', przezBajty),
  ]) {
    f(); // rozgrzewka (kompilacja JIT)
    final zegar = Stopwatch()..start();
    final n = f();
    print('$nazwa: $n linii, ${zegar.elapsedMilliseconds} ms');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// split('\n'): 476625 linii, 100 ms
// codeUnitAt   : 476625 linii, 25 ms
// Uint8List    : 476625 linii, 25 ms
```

`split` alokuje setki tysięcy napisów i listę, tylko po to, by je policzyć. Pętla po `codeUnitAt` i po bajtach nie alokuje niczego. Przy parsowaniu różnica rośnie, bo naiwny parser zwykle robi `split` kilka razy (na linie, potem na pola) i `double.parse` na każdym kawałku.

> **W aplikacji graficznej:** model z milionem trójkątów to dziesiątki megabajtów tekstu OBJ. Wczytanie 57-megabajtowego pliku (milion wierzchołków, dwa miliony trójkątów) przez `readAsString` + `split` zajęło w pomiarze z modułu 4.1 ok. 0,55 s i ok. 250 MB pamięci w szczycie. Parser na bajtach, który od razu wypełnia `Float32List`, zrobił to samo 2,5× szybciej, przy szczycie ok. 60 MB — niewiele więcej niż sam wynik. Zbudujemy taki w module [4.1](../04-strumienie/01-parsowanie-strumieniowe.md).

---

## 5. Projekt roboczy

Wszystkie przykłady tej części są samodzielnymi programami. Najwygodniej uruchamiać je w jednym projekcie, w którym są już potrzebne pakiety:

```console
$ dart create -t console parsowanie
$ cd parsowanie
$ dart pub add petitparser
$ dart pub add dev:glados
```

Wersje, na których zweryfikowano przykłady: Dart SDK 3.14.2, `petitparser: ^7.3.0`, `glados: ^1.1.7`, `test: ^1.25.6` (już w szablonie `console`). Plik przykładu zapisz np. jako `bin/przyklad.dart` i uruchom:

```console
$ dart run --enable-asserts bin/przyklad.dart
```

W sekcji 1 budujemy bibliotekę `lib/scena/` — lekser, parser, diagnostykę i narzędzia dla małego języka opisu sceny. Bloki kodu, które zaczynają się od komentarza `// plik: lib/scena/...`, są plikami tej biblioteki: zapisz je pod wskazaną ścieżką, a kolejne przykłady zaimportują je przez `package:parsowanie/scena/...`. Projekt końcowy (moduł [6.1](../06-projekt/01-projekt-koncowy.md)) składa z nich kompletne narzędzie.

Pomiary czasu w tej części to proste `Stopwatch` z rozgrzewką, uruchamiane w trybie JIT (`dart run`). Po kompilacji AOT (`dart compile exe`, patrz [3.2 części 2](../../02-cli/03-uruchamianie-kompilacja/02-dart-compile.md)) liczby się zmieniają, a proporcje między wariantami też potrafią się przesunąć (przykład w module [1.1](../01-reczne-parsery/01-lekser.md)). Jeśli program wdrażasz jako AOT, mierz AOT. Profilowanie i rzetelne benchmarki opisuje część 4 o wydajności.

---

## Podsumowanie

1. Format standardowy → gotowy parser. Własny mały format → kombinatory lub ręczny parser rekurencyjny. Duże dane → ręczny lekser na bajtach, strumieniowo, ewentualnie równolegle.
2. `String` to jednostki kodu UTF-16. Iteruj po `codeUnitAt`; `substring` wywołuj raz na token.
3. W UTF-8 bajty < 0x80 to zawsze ASCII, więc formaty o składni ASCII można parsować bezpośrednio z `Uint8List` i dekodować tylko fragmenty tekstowe.
4. Tnij bufory bajtów wyłącznie na bajtach ASCII, inaczej rozetniesz znak wielobajtowy.
5. Pozycję trzymaj jako offset; linię i kolumnę licz leniwie z tablicy początków linii (wyszukiwanie binarne).
6. `FormatException(komunikat, zrodlo, offset)` sama formatuje linię, kolumnę i daszek.

---

## Ćwiczenia

### Ćwiczenie 1: Trzy offsety (Przewidź wynik)

Co wypisze program?

```dart
import 'dart:convert';

void main() {
  const s = 'a€b😀c';
  print(s.length);
  print(s.indexOf('c'));
  print(utf8.encode(s).length);
  print(utf8.encode(s).indexOf(0x63)); // 'c'
}
// Oczekiwane wyjście:
// 6
// 5
// 10
// 9
```

<details><summary>Odpowiedź</summary>

`€` (U+20AC) to jedna jednostka kodu UTF-16, ale 3 bajty UTF-8. `😀` (U+1F600) to dwie jednostki kodu (para zastępcza) i 4 bajty UTF-8. Napis ma więc 1+1+1+2+1 = 6 jednostek kodu; `c` jest pod indeksem 5. W UTF-8: 1+3+1+4+1 = 10 bajtów, a `c` jest pod offsetem 9.

</details>

### Ćwiczenie 2: Pole ucięte w połowie (Znajdź błąd)

Funkcja ma zwrócić pierwsze pole linii CSV w postaci tekstu. Dla `zażółć,1` zwraca coś dziwnego. Dlaczego?

```dart
import 'dart:convert';

String pierwszePole(String linia) {
  final bajty = utf8.encode(linia);
  final przecinek = linia.indexOf(',');
  return utf8.decode(bajty.sublist(0, przecinek), allowMalformed: true);
}

void main() {
  print(pierwszePole('abc,1'));
  print(pierwszePole('zażółć,1'));
}
// Oczekiwane wyjście:
// abc
// zażó
```

<details><summary>Odpowiedź</summary>

Offset z `String.indexOf` jest w jednostkach kodu UTF-16 (`6`), a używamy go jako offsetu w bajtach UTF-8 (przecinek jest tam pod `10`). Dla czystego ASCII obie liczby się pokrywają, dlatego pierwszy przypadek działa. Poprawka: szukaj w tej samej reprezentacji, w której tniesz.

```dart
import 'dart:convert';
import 'dart:typed_data';

String pierwszePole(String linia) {
  final bajty = utf8.encode(linia);
  final przecinek = bajty.indexOf(0x2C); // offset w bajtach
  return utf8.decode(Uint8List.sublistView(bajty, 0, przecinek));
}

void main() {
  print(pierwszePole('abc,1'));
  print(pierwszePole('zażółć,1'));
}
// Oczekiwane wyjście:
// abc
// zażółć
```

(Jeśli masz już `String`, najprościej `linia.substring(0, linia.indexOf(','))`.)

</details>

### Ćwiczenie 3: Liczenie słów (Przepisz idiomatycznie)

Przepisz funkcję tak, żeby nie alokowała list ani napisów pośrednich.

```dart
int liczSlowa(String tekst) =>
    tekst.split(RegExp(r'\s+')).where((s) => s.isNotEmpty).length;

void main() {
  print(liczSlowa('  ala ma\tkota \n i psa '));
}
// Oczekiwane wyjście:
// 5
```

<details><summary>Rozwiązanie referencyjne</summary>

Słowo zaczyna się tam, gdzie znak nie-biały następuje po białym (albo na początku tekstu). Do rozpoznania tego momentu potrzebna jest jedna flaga.

```dart
bool bialy(int c) => c == 0x20 || c == 0x09 || c == 0x0A || c == 0x0D;

int liczSlowa(String tekst) {
  var n = 0;
  var wSlowie = false;
  for (var i = 0; i < tekst.length; i++) {
    final b = bialy(tekst.codeUnitAt(i));
    if (!b && !wSlowie) n++;
    wSlowie = !b;
  }
  return n;
}

void main() {
  print(liczSlowa('  ala ma\tkota \n i psa '));
}
// Oczekiwane wyjście:
// 5
```

Uwaga: `\s` w `RegExp` obejmuje też białe znaki Unicode (np. U+00A0). Jeśli twój format je dopuszcza, rozszerz `bialy`.

</details>

### Ćwiczenie 4: Linia i kolumna w bajtach (Zadanie)

Napisz `(int, int) pozycjaWBajtach(Uint8List utf8, int offsetBajtowy)`, która zwraca linię (od 1) i kolumnę (od 1) **liczoną w znakach (punktach kodowych)**, nie w bajtach. Wskazówka: bajty kontynuacji UTF-8 mają postać `10xxxxxx` (`b & 0xC0 == 0x80`) — nie rozpoczynają nowego znaku.

| Wejście | `offsetBajtowy` | Wynik |
|---------|-----------------|-------|
| `'ab\nżółw!'` | 10 (bajt `!`) | `(2, 5)` |
| `'ab\nżółw!'` | 1 | `(1, 2)` |

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:convert';
import 'dart:typed_data';

(int, int) pozycjaWBajtach(Uint8List bajty, int offsetBajtowy) {
  var linia = 1, kolumna = 1;
  for (var i = 0; i < offsetBajtowy; i++) {
    final b = bajty[i];
    if (b == 0x0A) {
      linia++;
      kolumna = 1;
    } else if (b & 0xC0 != 0x80) {
      kolumna++; // początek nowego znaku (ASCII albo bajt wiodący)
    }
  }
  return (linia, kolumna);
}

void main() {
  final b = utf8.encode('ab\nżółw!');
  print(pozycjaWBajtach(b, b.indexOf(0x21)));
  print(pozycjaWBajtach(b, 1));
}
// Oczekiwane wyjście:
// (2, 5)
// (1, 2)
```

Kolumna liczona w punktach kodowych jest wygodna dla człowieka. Jeśli pozycję konsumuje edytor przez LSP, potrzebna jest kolumna w jednostkach UTF-16 — wtedy znak 4-bajtowy liczysz jako 2.

</details>

<!-- nawigacja -->

---

**Poprzednia część:** [4. Debugowanie, profilowanie i wydajność](../../04-debugowanie-i-wydajnosc/04-projekt/01-projekt-koncowy.md) · **Następny moduł:** [1.1 Lekser pisany ręcznie](../01-reczne-parsery/01-lekser.md) · [Spis treści](../../README.md#część-5-parsowanie-danych-tekst-binaria-strumienie)
