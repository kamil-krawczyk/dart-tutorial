---
id: "2.2"
title: "Profiler CPU"
difficulty: "advanced"
section: "02-profilowanie"
prerequisites:
  - "Rzetelny pomiar wydajności"
  - "Programowe sterowanie VM: package:vm_service"
---

# 2.2 Profiler CPU

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Rzetelny pomiar wydajności](01-rzetelny-pomiar.md), [Programowe sterowanie VM: package:vm_service](../01-debugowanie/03-vm-service-programowo.md)
- **Cele nauki:**
  1. Rozumieć, jak działa próbkujący profiler Dart VM: okres próbkowania, bufor, tagi VM i tagi użytkownika.
  2. Czytać profil w DevTools: *Bottom Up*, *Call Tree*, *Method Table*, *CPU Flame Chart*.
  3. Pobierać próbki programowo (`getCpuSamples`) i samodzielnie liczyć czas *self* i *inclusive*.
  4. Przechodzić cykl „profil → hipoteza → zmiana → nowy profil” na parserze z prawdziwym hot spotem.

---

Pomiar mówi, że przetworzenie pliku trwa za długo, ale nie mówi dlaczego. Bez profilu zostaje zgadywanie: ktoś wskazuje pętlę, która „wygląda na wolną”, przepisuje ją przez pół dnia i czas całości prawie się nie zmienia, bo ta pętla zajmowała kilka procent. Autor kodu zwykle źle ocenia, gdzie program spędza czas, bo drogie operacje często kryją się w jednej niewinnej linii: dopasowaniu wzorca, podziale napisu, alokacji w środku pętli.

Profiler Dart VM jest **próbkujący** (*sampling*). Co `profile_period` mikrosekund wątek profilera przerywa wątek wykonujący kod isolate'u (*mutator*) i zapisuje jego stos wywołań. Funkcja obecna w 30% próbek zajmowała ok. 30% czasu. Kod nie jest instrumentowany, więc narzut jest mały. Ceną jest przybliżenie statystyczne: pojedyncze zdarzenie krótsze niż okres próbkowania łatwo umyka.

Żeby z jego wyników wyciągać właściwe wnioski, trzeba wiedzieć, czym różni się czas własny funkcji od łącznego, co oznaczają tagi i kiedy liczby kłamią. Moduł pokazuje to na jednym parserze, który profil po profilu przyspiesza kilkanaście razy. Najpierw oglądasz profil w DevTools, potem pobierasz te same próbki programowo, ustawiasz częstość próbkowania i na koniec profilujesz wybrany fragment z wnętrza programu. Kolejność pracy jest zawsze ta sama i warto ją przejąć: profil, hipoteza, jedna zmiana, nowy profil i osobny pomiar czasu bez profilera.

---

## 1. Cel: parser z prawdziwym hot spotem

Przez cały moduł pracujemy na jednym przykładzie: parserze uproszczonego formatu OBJ (siatki 3D) z liniami `v x y z` (wierzchołek) i `f a b c` (ściana). Taki parser to typowy backend aplikacji graficznej: wczytuje model, liczy statystyki i przekazuje bufory dalej. Mamy trzy wersje. Pierwsza, naiwna, używa wyrażenia regularnego na każdą linię. Dwie kolejne powstały na podstawie profilu.

```dart
import 'dart:developer';

// Uproszczony format OBJ: linie "v x y z" (wierzchołek) i "f a b c" (ściana).
final _wierzcholek = RegExp(r'^v\s+(-?[\d.]+)\s+(-?[\d.]+)\s+(-?[\d.]+)\s*$');
final _sciana = RegExp(r'^f\s+(\d+)\s+(\d+)\s+(\d+)\s*$');

final tagGenerowanie = UserTag('generowanie');
final tagParsowanie = UserTag('parsowanie');

String generujObj(int n) {
  final b = StringBuffer();
  for (var i = 0; i < n; i++) {
    b.writeln('v ${(i % 100) * 0.5} ${(i ~/ 100) * 0.25} ${(i % 7) - 3.0}');
  }
  for (var i = 1; i + 2 <= n; i += 3) {
    b.writeln('f $i ${i + 1} ${i + 2}');
  }
  return b.toString();
}

typedef Wynik = ({int wierzcholki, int sciany, double sumaZ});

/// Wersja 1: RegExp na każdą linię.
@pragma('vm:never-inline')
Wynik parsujRegExp(String tekst) {
  var w = 0, s = 0, sumaZ = 0.0;
  for (final linia in tekst.split('\n')) {
    final m = _wierzcholek.firstMatch(linia);
    if (m != null) {
      w++;
      sumaZ += double.parse(m.group(3)!);
    } else if (_sciana.firstMatch(linia) != null) {
      s++;
    }
  }
  return (wierzcholki: w, sciany: s, sumaZ: sumaZ);
}

/// Wersja 2: split zamiast RegExp.
@pragma('vm:never-inline')
Wynik parsujSplit(String tekst) {
  var w = 0, s = 0, sumaZ = 0.0;
  for (final linia in tekst.split('\n')) {
    if (linia.startsWith('v ')) {
      final czesci = linia.split(' ');
      w++;
      sumaZ += double.parse(czesci[3]);
    } else if (linia.startsWith('f ')) {
      s++;
    }
  }
  return (wierzcholki: w, sciany: s, sumaZ: sumaZ);
}

/// Wersja 3: bez split — indeksy w jednym napisie, parsujemy tylko z.
@pragma('vm:never-inline')
Wynik parsujIndeksy(String tekst) {
  var w = 0, s = 0, sumaZ = 0.0;
  var poczatek = 0;
  while (poczatek < tekst.length) {
    var koniec = tekst.indexOf('\n', poczatek);
    if (koniec < 0) koniec = tekst.length;
    final pierwszy = tekst.codeUnitAt(poczatek);
    if (pierwszy == 0x76 /* v */) {
      w++;
      final spacja = tekst.lastIndexOf(' ', koniec - 1);
      sumaZ += double.parse(tekst.substring(spacja + 1, koniec));
    } else if (pierwszy == 0x66 /* f */) {
      s++;
    }
    poczatek = koniec + 1;
  }
  return (wierzcholki: w, sciany: s, sumaZ: sumaZ);
}

void main(List<String> args) {
  final parser = args.contains('indeksy')
      ? parsujIndeksy
      : args.contains('split')
          ? parsujSplit
          : parsujRegExp;
  final poprzedni = tagGenerowanie.makeCurrent();
  final obj = generujObj(200000);
  tagParsowanie.makeCurrent();
  final sw = Stopwatch()..start();
  late Wynik wynik;
  var przebiegi = 0;
  while (sw.elapsedMilliseconds < 2000) {
    wynik = parser(obj);
    przebiegi++;
  }
  poprzedni.makeCurrent();
  print('$wynik');
  print('${(sw.elapsedMilliseconds / przebiegi).toStringAsFixed(1)} ms na przebieg');
}
// Przykładowe wyjście (zależy od maszyny):
// (sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
// 344.7 ms na przebieg
```

Z argumentami `split` i `indeksy` ten sam program dał 129,1 ms i 26,5 ms na przebieg. To mediany z trzech uruchomień na obciążonej maszynie: rozrzut wynosił 318–362, 72–172 i 15–40 ms. Jak doszliśmy od wersji 1 do 3? Profiler pokazał, gdzie jest czas. Zanim przejdziemy do liczb, dwie uwagi o kodzie:

- `@pragma('vm:never-inline')` nie służy tu przyspieszaniu. Dzięki niej funkcje parsera **zostają osobnymi ramkami na stosie**, więc profil przypisuje im czas poprawnie. Bez niej JIT wstawił `parsujRegExp` w pętlę `main`. W części próbek stos wyglądał wtedy tak: `_RegExp._ExecuteMatch < _IntegerImplementation./ < main`. Profil przypisywał wstawioną ramkę złej funkcji. Pragmy opisuje moduł [3.2](../03-wydajnosc/02-pragmy-i-kod-maszynowy.md).
- `UserTag` dzieli czas na fazy. Każda próbka zapamiętuje tag bieżący w chwili jej pobrania. Zobaczysz to w podsumowaniu poniżej i w DevTools (*Filter by tag* / *Group by: User Tag*).

---

## 2. DevTools: profil w przeglądarce

Najwygodniejsza droga to DevTools (tu w wersji 2.61.0, dołączonej do SDK 3.14.2). Uruchomienie z `--observe` i otwarcie adresu DevTools opisuje [moduł 6.2 części 2](../../02-cli/06-narzedzia-deweloperskie/02-dart-info-devtools.md). `--observe` od razu włącza profiler. Potwierdza to `getFlagList`: `profiler=true` przy `--observe`, `profiler=false` przy samym `--enable-vm-service`.

> Opis interfejsu DevTools pochodzi z dokumentacji i z napisów w DevTools 2.61.0. Układ paneli i nazwy przycisków zmieniają się między wersjami, więc u ciebie mogą wyglądać nieco inaczej. Same dane (próbki, tagi, czas własny i łączny) sekcje 3–5 pokazują programowo, niezależnie od interfejsu.

Zakładka **CPU Profiler**:

- **Record / Stop** nagrywa próbki z wybranego okresu. **Load all CPU samples** wczytuje wszystko, co jest w buforze VM. To przydatne, gdy program już skończył pracę i czeka zatrzymany na wyjściu (`--observe` włącza `--pause-isolates-on-exit`).
- **CPU sampling rate: low / medium / high** zmienia okres próbkowania w działającej VM (flaga `profile_period`, którą można też ustawić przez `setFlag`, zob. sekcja 5).
- Widoki:
  - **Bottom Up**: funkcje posortowane po czasie *self*, a pod każdą jej wywołujący. Zacznij od tego widoku, bo od razu pokazuje „gdzie procesor spędza czas”.
  - **Call Tree**: drzewo od `main` w dół z czasem *total* (inclusive). Odpowiada na pytanie „która część programu jest droga”.
  - **Method Table**: płaska tabela metod z wywołującymi i wywoływanymi wybranej metody.
  - **CPU Flame Chart**: oś czasu ze stosami. Szerokość to czas, wysokość to głębokość stosu. Pokazuje fazy programu i pojedyncze długie wywołania, które w uśrednionych widokach giną.
- **Filter** ukrywa ramki, np. bibliotek rdzenia Darta (*Hide core Dart libraries*) albo kodu natywnego (*Hide Native code*). **Filter by tag** / **Group by: User Tag** / **Group by: VM Tag** dzielą profil według tagów.

> **Pułapka:** filtr „ukryj biblioteki rdzenia” przenosi czas spędzony w `dart:core` na wywołującą funkcję użytkownika. To wygodne przy pytaniu „która moja funkcja jest droga”. Jeśli jednak hot spotem jest `_RegExp._ExecuteMatch`, po filtrze zobaczysz tylko „drogie `parsujRegExp`”, bez odpowiedzi na pytanie dlaczego.

---

## 3. Profil programowo: `getCpuSamples`

Wszystko, co pokazuje DevTools, pochodzi z jednego wywołania VM Service: `getCpuSamples(isolateId, timeOriginMicros, timeExtentMicros)`. Odpowiedź (`CpuSamples`) zawiera:

- `samples`: listę `CpuSample` z polami `stack` (indeksy do `functions`, **szczyt stosu pierwszy**), `timestamp`, `vmTag`, `userTag`, `tid`,
- `functions`: listę `ProfileFunction` z polem `function` (`FuncRef` dla kodu Darta, `NativeFunction` dla kodu natywnego) i `resolvedUrl`,
- `samplePeriod`, `sampleCount`, `timeOriginMicros`, `timeExtentMicros`.

Poniższe narzędzie uruchamia program w procesie potomnym z VM Service, czeka na koniec programu (`--pause-isolates-on-exit`), pobiera próbki, liczy własne podsumowanie i pozwala procesowi się zakończyć. Wymaga `vm_service` (tu `^15.4.0`).

<!-- pomin -->
```dart
import 'dart:convert';
import 'dart:io';

import 'package:vm_service/vm_service.dart';
import 'package:vm_service/vm_service_io.dart';

/// Użycie: dart run hotspoty.dart [flagi VM] <program.dart> [argumenty...]
/// Uruchamia program z profilerem, czeka na jego koniec i drukuje hot spoty.
Future<void> main(List<String> args) async {
  final tmp = Directory.systemTemp.createTempSync('hotspoty_');
  final info = File('${tmp.path}/service.json');

  // `dart <flagi VM> plik.dart`, nie `dart run`: `dart run` odrzuca
  // flagi takie jak --profiler czy --profile-period.
  final proces = await Process.start(Platform.resolvedExecutable, [
    '--enable-vm-service=0', // 0 = dowolny wolny port
    '--write-service-info=${info.uri}', // VM zapisze tu adres w JSON
    '--pause-isolates-on-exit', // zatrzymaj na końcu, żeby zdążyć pobrać próbki
    '--profiler', // bez tego getCpuSamples zwraca „Feature is disabled”
    '--profile-period=250', // próbka co 250 µs zamiast domyślnych 1000 µs
    ...args,
  ]);
  proces.stdout
      .transform(utf8.decoder)
      .transform(const LineSplitter())
      .listen((l) => print('[program] $l'));
  proces.stderr.drain<void>();

  while (!info.existsSync() || info.lengthSync() == 0) {
    await Future<void>.delayed(const Duration(milliseconds: 20));
  }
  final uri = Uri.parse((jsonDecode(info.readAsStringSync()) as Map)['uri'] as String);
  final serwis = await vmServiceConnectUri(
      uri.replace(scheme: 'ws', path: '${uri.path}ws').toString());

  final izolatId = (await serwis.getVM()).isolates!.first.id!;
  await serwis.streamListen(EventStreams.kDebug);
  final pauza = (await serwis.getIsolate(izolatId)).pauseEvent?.kind;
  if (pauza != EventKind.kPauseExit) {
    await serwis.onDebugEvent.firstWhere((e) => e.kind == EventKind.kPauseExit);
  }

  final cpu = await serwis.getCpuSamples(izolatId, 0, 1 << 62);
  podsumuj(cpu);

  await serwis.resume(izolatId); // pozwól procesowi się zakończyć
  await serwis.dispose();
  await proces.exitCode;
  tmp.deleteSync(recursive: true);
}

String nazwa(ProfileFunction f) => switch (f.function) {
      FuncRef(:final name, :final owner) =>
        owner is ClassRef ? '${owner.name}.$name' : name!,
      NativeFunction(:final name) => '[natywna] $name',
      _ => '[${f.kind}]',
    };

void podsumuj(CpuSamples cpu) {
  final probki = cpu.samples!;
  final self = <String, int>{}, incl = <String, int>{};
  final tagi = <String, int>{}, vmTagi = <String, int>{};
  for (final p in probki) {
    tagi.update(p.userTag!, (v) => v + 1, ifAbsent: () => 1);
    vmTagi.update(p.vmTag!, (v) => v + 1, ifAbsent: () => 1);
    final stos = p.stack!;
    if (stos.isEmpty) continue;
    // self: funkcja na szczycie stosu; inclusive: każda funkcja ze stosu, raz.
    self.update(nazwa(cpu.functions![stos.first]), (v) => v + 1, ifAbsent: () => 1);
    for (final n in {for (final i in stos) nazwa(cpu.functions![i])}) {
      incl.update(n, (v) => v + 1, ifAbsent: () => 1);
    }
  }
  String proc(int n) => (100 * n / probki.length).toStringAsFixed(1).padLeft(5);
  void tabela(String tytul, Map<String, int> m, int ile) {
    print(tytul);
    final w = m.entries.toList()..sort((a, b) => b.value.compareTo(a.value));
    for (final e in w.take(ile)) {
      print('  ${proc(e.value)}%  ${e.key}');
    }
  }

  print('próbek: ${probki.length}, okres: ${cpu.samplePeriod} µs, '
      'zakres: ${(cpu.timeExtentMicros! / 1e6).toStringAsFixed(2)} s');
  tabela('UserTag:', tagi, 3);
  tabela('VM tag:', vmTagi, 3);
  tabela('Self (szczyt stosu):', self, 6);
  tabela('Inclusive (gdziekolwiek na stosie):', incl, 6);
}
```

Dlaczego `inclusive` i `self` liczymy sami, zamiast wziąć pola `ProfileFunction.inclusiveTicks` i `exclusiveTicks`? Bo w tej wersji VM `exclusiveTicks` **nie** obejmuje próbek, w których VM wykonywała swój kod natywny. W profilu parsera z RegExp funkcja `_RegExp._ExecuteMatch` była na szczycie stosu w 1620 z 2684 próbek (60%), a jej `exclusiveTicks` dawało 0,4%. Te próbki miały VM tag `RegExp_ExecuteMatch`, a nie `Dart`. Liczenie z `samples` daje obraz zgodny z intuicją „gdzie stał program”.

### Wersja 1: RegExp

```console
$ dart run hotspoty.dart obj.dart regexp
[program] (sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
[program] 257.5 ms na przebieg
próbek: 6242, okres: 250 µs, zakres: 2.46 s
UserTag:
   86.0%  parsowanie
    7.2%  Default
    6.8%  generowanie
VM tag:
   70.2%  RegExp_ExecuteMatch
   16.3%  Dart
    6.6%  LoadWait
Self (szczyt stosu):
   70.8%  _RegExp._ExecuteMatch
    6.6%  [natywna] __psynch_cvwait
    3.3%  _OneByteString._substringUncheckedNative
    2.6%  _Double._toString
    2.1%  _RegExp._groupCount
    1.7%  _List._List
Inclusive (gdziekolwiek na stosie):
   93.0%  <anonymous closure>
   93.0%  _RawReceivePort._handleMessage
   92.8%  main
   70.8%  _RegExp._ExecuteMatch
   68.9%  parsujRegExp
   55.6%  _RegExp.firstMatch
```

Jak to czytać:

1. **VM tag** od razu mówi najwięcej: 70% czasu VM była w natywnym kodzie wykonującym wyrażenie regularne. Składa się na to liczba wywołań, a nie jedno „wolne” wywołanie: ok. 267 tys. linii i dwa `firstMatch` na każdą linię ściany, razem ok. 333 tys. dopasowań na przebieg.
2. **`LoadWait` (6,6%) i `[natywna] __psynch_cvwait`** to start programu. Wątek główny czeka, aż serwis kernela skompiluje źródło `obj.dart`. Po skompilowaniu do `.dill` (`dart compile kernel`) tag `LoadWait` znika z profilu. W profilowaniu długich zadań to stały narzut do pominięcia. Przy krótkich programach potrafi zdominować profil.
3. **Czas pod profilerem nie jest pomiarem.** W tym uruchomieniu przebieg trwał 257 ms, w innym, przy większym obciążeniu maszyny, 728 ms. Bez profilera mediana wynosiła 345 ms. Próbkowanie co 250 µs ma swój narzut, a obciążenie maszyny zmienia wynik bardziej niż on. Profil mówi, **gdzie** jest czas, a nie **ile** go jest. Czas mierz osobno, bez profilera.
4. **Inclusive `parsujRegExp` (68,9%) < self `_ExecuteMatch` (70,8%)**, choć `_ExecuteMatch` jest wywoływane tylko z parsera. W części próbek zrobionych w środku kodu natywnego stos jest niepełny: brakuje ramek pomiędzy. Stąd reguła: liczby *self* na szczycie stosu są wiarygodne, a *inclusive* pośrednich ramek traktuj orientacyjnie.

Hipoteza: pełne dopasowanie wzorca jest tu zbędne. Można sprawdzić pierwszy znak i podzielić linię po spacjach.

### Co robi VM pod `_ExecuteMatch`? Flaga `--profile-vm`

Domyślnie profiler zbiera tylko ramki Darta. Flaga `--profile-vm` (opis: *Always collect native stack traces*) dokłada ramki C++ maszyny wirtualnej:

```console
$ dart compile kernel obj.dart -o obj.dill
$ dart run hotspoty.dart --profile-vm obj.dill regexp
...
Self (szczyt stosu):
   52.2%  [natywna] dart::IrregexpInterpreter::Result dart::
    3.7%  [natywna] void dart::UntaggedObject::StoreCompressedArrayPointer<dart::ObjectPtr, dart::ObjectPtr>
    3.1%  _GrowableList.add
    2.2%  ListIterator.moveNext
    1.8%  [natywna] double_conversion::FastDtoa
    1.5%  _OneByteString._substringUncheckedNative
```

Teraz widać szczegół, którego profil samego Darta nie pokazywał: wyrażenie regularne wykonuje **interpreter** bajtkodu (`IrregexpInterpreter`). Kod Darta nie ma wpływu na jego szybkość, może tylko rzadziej go wołać. Nazwę funkcji C++ profiler przyciął na `::`.

### Wersja 2: `split`

```console
$ dart run hotspoty.dart obj.dart split
[program] (sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
[program] 143.6 ms na przebieg
próbek: 4841, okres: 250 µs, zakres: 2.58 s
...
VM tag:
   76.9%  Dart
   12.0%  LoadWait
    6.0%  DRT_AllocateArray
Self (szczyt stosu):
   19.7%  _GrowableList.add
   12.2%  _OneByteString._splitWithCharCode
   12.0%  [natywna] __psynch_cvwait
    9.9%  _OneByteString._substringUncheckedNative
    9.1%  _GrowableList._grow
    6.8%  _GrowableList._allocateData
Inclusive (gdziekolwiek na stosie):
   86.8%  <anonymous closure>
   86.8%  _RawReceivePort._handleMessage
   86.8%  main
   75.4%  parsujSplit
   64.3%  _OneByteString.split
   62.0%  _OneByteString._splitWithCharCode
```

Bez profilera ten wariant był 2,7 raza szybszy (mediana 129 ms zamiast 345 ms). Nowy profil ma inny charakter: `RegExp_ExecuteMatch` zniknął. Czas pochłania **budowanie list i podnapisów**: `split` tworzy listę i po jednym nowym `String` na każde pole (`_GrowableList.add`, `_substringUncheckedNative`, `_grow`, VM tag `DRT_AllocateArray`). Ponad 64% czasu zajmuje `split`. Używamy przy tym tylko jednego pola z czterech.

Hipoteza: nie tworzyć list ani podnapisów, których nie potrzebujemy. Szukamy końca linii i ostatniej spacji indeksami.

### Wersja 3: indeksy

```console
$ dart run hotspoty.dart obj.dart indeksy
[program] (sciany: 66666, sumaZ: -6.0, wierzcholki: 200000)
[program] 24.3 ms na przebieg
próbek: 5276, okres: 250 µs, zakres: 2.51 s
...
VM tag:
   87.8%  Dart
    7.0%  LoadWait
    3.8%  Double_toString
Self (szczyt stosu):
   22.8%  _OneByteString.indexOf
   13.2%  double._tryParseDouble
   11.9%  _StringBase._substringMatches
   10.2%  _StringBase.lastIndexOf
    9.2%  parsujIndeksy
    7.0%  [natywna] __psynch_cvwait
Inclusive (gdziekolwiek na stosie):
   92.8%  _RawReceivePort._handleMessage
   92.8%  <anonymous closure>
   92.7%  main
   73.5%  parsujIndeksy
   22.8%  _OneByteString.indexOf
   16.1%  double.parse
```

Bez profilera: mediana 26,5 ms na przebieg, czyli **13 razy** szybciej niż wersja 1. Profil jest teraz „płaski”: żadna funkcja nie dominuje, a koszt rozkłada się na szukanie końca linii, parsowanie liczby i samą pętlę. To typowy sygnał, że łatwe zyski się skończyły.

Szybkość ma tu swoją cenę. Wyrażenie regularne przy okazji sprawdzało format: linia `v 1 abc 2` nie pasowała i była pomijana. Wersja 3 policzy ją jako poprawny wierzchołek, bo czyta tylko ostatnią liczbę. Wersje dają ten sam wynik dla poprawnych danych. Dla plików od użytkownika trzeba dodać własną walidację i zmierzyć czas razem z nią.

W profilu został jeden podejrzany ślad: `_StringBase._substringMatches` (12%) pod `lastIndexOf`. `lastIndexOf(' ')` przyjmuje dowolny `Pattern` i porównuje podnapis w każdej pozycji. Zajmiesz się tym w ćwiczeniu 4.

> **W aplikacji graficznej:** taki parser zwykle dostaje bajty z pliku, nie `String`. Dekodowanie UTF-8 do `String` to dodatkowe przejście przez dane i dodatkowa alokacja. Parsowanie wprost z `Uint8List` omawia moduł [3.3](../03-wydajnosc/03-struktury-danych.md), a pełny cykl optymalizacji pokazuje projekt [4.1](../04-projekt/01-projekt-koncowy.md).

---

## 4. Okres próbkowania i bufor

Profiler zbiera próbki co stały odstęp i trzyma je w buforze o ograniczonej wielkości. Oba ustawienia domyślne wystarczają dla typowego zadania, ale przy bardzo krótkim przebiegu próbek jest za mało, żeby cokolwiek z nich wynikało, a przy długim najstarsze zostają nadpisane.

Flagi według `dart --print-flags` w 3.14.2:

| Flaga | Domyślnie | Opis z VM |
|-------|-----------|-----------|
| `--profiler` | `false` | *Enable the profiler.* |
| `--profile-period` | `1000` | *Time between profiler samples in microseconds. Minimum 50.* |
| `--max-profile-depth` | `128` | *Maximum number stack frames walked. Minimum 2. Maximum 255.* |
| `--sample-buffer-duration` | `0` | *…contain at least N seconds of samples at a given sample rate. If not provided, the default is ~4 seconds.* |
| `--profile-vm` | `false` | *Always collect native stack traces.* |
| `--profile-startup` | `false` | po zapełnieniu bufora odrzucaj nowe próbki zamiast nadpisywać stare (profil startu) |

Kilka praktycznych obserwacji:

- Krótszy okres daje dokładniejszy profil krótkich zadań, ale więcej narzutu. 250 µs to rozsądny kompromis dla zadań trwających sekundy. 50 µs ma sens dla pojedynczego przebiegu trwającego kilkadziesiąt milisekund.
- Próbki nie przychodzą idealnie co `profile_period`. W 10-sekundowym programie z okresem 250 µs zebrały się 24 183 próbki, a nie 40 000. Na obciążonej maszynie wątek profilera też czeka na procesor. Procenty pozostają miarodajne, ale „liczba próbek × okres” nie jest dokładnym czasem.
- Bufor jest pierścieniowy. Jeśli profilujesz długi proces, pobieraj próbki okresowo z oknem czasowym (`timeOriginMicros`, `timeExtentMicros`) albo zwiększ `--sample-buffer-duration`.

> **Pułapka:** `dart run --profile-period=100 app.dart` kończy się błędem `Could not find an option named "--profile-period".`, a potem wypisuje pomoc. `dart run` akceptuje tylko flagi ze swojej listy (`dart run --help -v`). Pozostałe flagi VM (`--profiler`, `--profile-period`, `--old_gen_heap_size`, `--print-flow-graph`…) przekazuj w formie `dart <flagi VM> plik.dart`, bez `run`.

---

## 5. Profilowanie fragmentu kodu w tym samym procesie

Do profilowania nie trzeba osobnego procesu. W JIT program może sam włączyć swój VM Service (`Service.controlWebServer`), połączyć się z nim i **włączyć profiler w locie** przez `setFlag('profiler', 'true')`. Potem profiluje tylko interesujący fragment, ograniczając `getCpuSamples` do okna czasowego. Znaczniki czasu bierzemy z `getVMTimelineMicros()`, bo próbki używają tego samego zegara.

```dart
import 'dart:developer';
import 'dart:isolate';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

/// Profiluje fragment kodu we własnym procesie, bez flag wiersza poleceń.
/// Działa tylko w JIT (`dart run`), bo AOT nie ma VM Service.
Future<T> profiluj<T>(String etykieta, T Function() praca) async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;
  await serwis.setFlag('profiler', 'true'); // włącz próbkowanie w locie
  await serwis.setFlag('profile_period', '100'); // co 100 µs

  final start = (await serwis.getVMTimelineMicros()).timestamp!;
  final wynik = praca();
  final koniec = (await serwis.getVMTimelineMicros()).timestamp!;

  final cpu = await serwis.getCpuSamples(izolat, start, koniec - start);
  final self = <String, int>{};
  for (final p in cpu.samples!) {
    if (p.stack!.isEmpty) continue;
    final f = cpu.functions![p.stack!.first].function;
    final nazwa = f is FuncRef ? f.name! : (f as NativeFunction).name!;
    self.update(nazwa, (v) => v + 1, ifAbsent: () => 1);
  }
  final top = self.entries.toList()..sort((a, b) => b.value.compareTo(a.value));
  print('$etykieta: ${cpu.sampleCount} próbek w ${(koniec - start) ~/ 1000} ms');
  for (final e in top.take(4)) {
    print('  ${(100 * e.value / cpu.sampleCount!).toStringAsFixed(1).padLeft(5)}%  ${e.key}');
  }
  await serwis.dispose();
  await Service.controlWebServer(enable: false, silenceOutput: true);
  return wynik;
}

int ileSamoglosek(String tekst) {
  var n = 0;
  for (final znak in tekst.split('')) {
    if ('aeiouy'.contains(znak)) n++;
  }
  return n;
}

Future<void> main() async {
  final tekst = 'ala ma kota a kot ma ale ' * 200000;
  final n = await profiluj('samogłoski', () => ileSamoglosek(tekst));
  print('wynik: $n');
}
// Przykładowe wyjście (zależy od maszyny):
// samogłoski: 407 próbek w 62 ms
//    31.7%  contains
//    16.7%  _GrowableList.generate
//    15.0%  <anonymous closure>
//    13.3%  _List
// wynik: 2000000
```

Profil od razu wskazuje oba problemy: `split('')` alokuje listę 5 mln jednoznakowych napisów (`_GrowableList.generate`, `_List`), a `contains` przeszukuje napis dla każdego znaku. Wersję bez tych kosztów napiszesz w ćwiczeniu 3.

> **Pułapka:** `package:vm_service` eksportuje własną klasę `Isolate` (opis isolate'u w protokole), która zderza się z `dart:isolate`. Stąd `hide Isolate` w imporcie. Bez tego kompilator zgłasza `Error: Member not found: 'current'.` przy `Isolate.current`.

## Ściągawka

| Pojęcie | W Dart VM | Na co uważać |
|---------|-----------|--------------|
| włączenie profilera | flaga VM `--profiler`. `--observe` włącza ją sama, `--enable-vm-service` **nie** | bez niej `getCpuSamples` zwraca błąd `Feature is disabled` |
| okres próbkowania | `--profile-period=<µs>`, domyślnie 1000, minimum 50 | **`dart run` tej flagi nie przyjmuje**, użyj `dart --profile-period=… plik.dart` |
| bufor próbek | pierścieniowy. `--sample-buffer-duration=<s>`, domyślnie „ok. 4 s” według opisu flagi | przy długim programie najstarsze próbki mogą zostać nadpisane |
| self | funkcja na szczycie stosu | czas w kodzie natywnym VM jest przypisany ostatniej ramce Darta |
| inclusive | funkcja gdziekolwiek na stosie | ramki wstawione (*inlined*) bywają przypisane niedokładnie |
| VM tag | co robiła VM: `Dart`, `RegExp_ExecuteMatch`, `LoadWait`, `DRT_AllocateArray`… | szybka diagnoza „gdzie jest czas”, zanim zajrzysz w funkcje |
| User tag | `UserTag('nazwa').makeCurrent()` z `dart:developer` | własny podział czasu na fazy programu |
| stosy natywne | `--profile-vm` | widać funkcje C++ VM, np. interpreter wyrażeń regularnych |
| AOT | brak VM Service, brak tego profilera | profilery systemowe ([2.5](05-profilery-natywne.md)) albo `NativeRuntime.streamTimelineTo` ([2.3](03-timeline.md)) |

---

## Podsumowanie

1. Profiler Dart VM próbkuje stosy co `profile_period` µs (domyślnie 1000). Włącza go `--profiler` albo `--observe`, samo `--enable-vm-service` nie wystarcza.
2. Flagi VM spoza listy `dart run` (`--profiler`, `--profile-period`, `--profile-vm`) podawaj jako `dart <flagi> plik.dart`.
3. Najpierw spójrz na **VM tag** (Dart? RegExp? alokacja? czekanie na kompilację?), potem na *self* (szczyt stosu), na końcu na *inclusive*.
4. `@pragma('vm:never-inline')` na badanych funkcjach sprawia, że profil przypisuje im czas poprawnie. Wstawione ramki bywają przypisane źle.
5. `getCpuSamples` daje surowe próbki. Własne podsumowanie (self/incl, tagi, okno czasowe) jest proste i nie zależy od GUI. Pole `exclusiveTicks` pomija czas spędzony w kodzie natywnym VM.
6. Profil mówi **gdzie**, pomiar bez profilera mówi **ile**. Cykl pracy to profil → hipoteza → zmiana → pomiar → nowy profil. W przykładzie: RegExp → `split` → indeksy, 345 → 129 → 27 ms (mediany).
7. `UserTag` dzieli czas na fazy programu. `--profile-vm` pokazuje kod C++ VM, np. interpreter wyrażeń regularnych.

---

## Ćwiczenia

### Ćwiczenie 1: Flagi profilera (Przewidź wynik)

Co wypisze każde z trzech poleceń (program `app.dart` drukuje `ok`)?

```console
$ dart run --profile-period=100 app.dart
$ dart --profile-period=100 app.dart
$ dart --enable-vm-service=0 app.dart   # a potem getCpuSamples z innego procesu
```

<details><summary>Odpowiedź</summary>

1. `Could not find an option named "--profile-period".` i tekst pomocy `dart run`. Program się nie uruchomi. `dart run` przyjmuje tylko swoje opcje.
2. `ok`. Forma bez `run` przekazuje wszystkie flagi VM. Ale sama flaga okresu nie włącza profilera: bez `--profiler` próbki nie będą zbierane.
3. Program działa, a VM Service nasłuchuje. `getCpuSamples` kończy się jednak `RPCError`: `getCpuSamples: (100) Feature is disabled` z dopiskiem `Profiler is disabled.`. Potrzebne jest `--profiler` (albo `--observe`, albo `setFlag('profiler', 'true')` w trakcie działania).

</details>

### Ćwiczenie 2: Profil bez parsera (Znajdź błąd)

Ktoś profiluje swój parser tak jak w sekcji 3, ale funkcja `parsuj` w ogóle nie pojawia się w tabeli *inclusive*. Za to `main` ma 90%, a na szczycie stosu są funkcje `String.split` i `double.parse`. Parser wygląda tak:

```dart
double parsuj(String linia) {
  final p = linia.split(' ');
  return double.parse(p[1]) + double.parse(p[2]);
}

void main() {
  final linie = List.generate(300000, (i) => 'v $i.5 ${i * 2}.25');
  var suma = 0.0;
  final sw = Stopwatch()..start();
  while (sw.elapsedMilliseconds < 1000) {
    for (final l in linie) {
      suma += parsuj(l);
    }
  }
  print(suma > 0);
}
// Oczekiwane wyjście:
// true
```

Dlaczego, i jak to naprawić bez zmiany logiki?

<details><summary>Odpowiedź</summary>

`parsuj` jest mała i wołana w gorącej pętli, więc kompilator optymalizujący JIT wstawił ją w `main` (*inlining*). Profiler rozwija wstawione ramki na podstawie metadanych kodu, ale przy przejściach do kodu natywnego (`split` i `double.parse` szybko schodzą do runtime'u) to rozwinięcie bywa niepełne albo błędne. W sekcji 1 zdarzyło się nawet przypisanie do `_IntegerImplementation./`. Czas wstawionej funkcji „rozpływa się” w `main`.

Na czas profilowania oznacz funkcję `@pragma('vm:never-inline')`:

```dart
@pragma('vm:never-inline')
double parsuj(String linia) {
  final p = linia.split(' ');
  return double.parse(p[1]) + double.parse(p[2]);
}

void main() {
  final linie = List.generate(300000, (i) => 'v $i.5 ${i * 2}.25');
  var suma = 0.0;
  final sw = Stopwatch()..start();
  while (sw.elapsedMilliseconds < 1000) {
    for (final l in linie) {
      suma += parsuj(l);
    }
  }
  print(suma > 0);
}
// Oczekiwane wyjście:
// true
```

Pragma zmienia wydajność, bo wyłącza inlining. Mierz czas bez niej. Profil z nią mówi, która funkcja jest droga.

</details>

### Ćwiczenie 3: Samogłoski bez alokacji (Przepisz idiomatycznie)

Przepisz `ileSamoglosek` z sekcji 5 tak, żeby nie tworzyła listy znaków i nie przeszukiwała napisu dla każdego znaku. Sprawdź nowy profil helperem `profiluj` i zmierz zysk.

<details><summary>Rozwiązanie referencyjne</summary>

Iterujemy po jednostkach kodu (`codeUnitAt`) i sprawdzamy przynależność w tablicy indeksowanej kodem znaku:

```dart
import 'dart:typed_data';

final _samogloska = () {
  final t = Uint8List(128);
  for (final c in 'aeiouy'.codeUnits) {
    t[c] = 1;
  }
  return t;
}();

int ileSamogloskiNaiwnie(String tekst) {
  var n = 0;
  for (final znak in tekst.split('')) {
    if ('aeiouy'.contains(znak)) n++;
  }
  return n;
}

int ileSamoglosek(String tekst) {
  var n = 0;
  for (var i = 0; i < tekst.length; i++) {
    final c = tekst.codeUnitAt(i);
    if (c < 128) n += _samogloska[c];
  }
  return n;
}

double ms(int Function() f) {
  f(); // rozgrzewka
  f();
  final sw = Stopwatch()..start();
  for (var i = 0; i < 5; i++) {
    f();
  }
  return sw.elapsedMicroseconds / 5000;
}

void main() {
  final tekst = 'ala ma kota a kot ma ale ' * 200000;
  print('wyniki zgodne: ${ileSamoglosek(tekst) == ileSamogloskiNaiwnie(tekst)}');
  final a = ms(() => ileSamogloskiNaiwnie(tekst));
  final b = ms(() => ileSamoglosek(tekst));
  print('naiwnie: ${a.toStringAsFixed(1)} ms, tablica: ${b.toStringAsFixed(1)} ms, '
      '${(a / b).toStringAsFixed(0)}× szybciej');
}
// Przykładowe wyjście (zależy od maszyny):
// wyniki zgodne: true
// naiwnie: 149.2 ms, tablica: 15.3 ms, 10× szybciej
```

Kolejne uruchomienia na obciążonej maszynie dały 7× i 5×, więc zysk wynosi kilka razy, a nie dokładnie 10. Profil nowej wersji, zebrany helperem `profiluj` z sekcji 5, wygląda tak:

```console
samogłoski: 80 próbek w 15 ms
   98.8%  ileSamoglosek
    1.3%  _getBytes
wynik: 2000000
```

Prawie wszystkie próbki są w samej `ileSamoglosek`: czas idzie na pracę, a nie na alokację i wywołania biblioteki.

</details>

### Ćwiczenie 4: Wywołujący hot spotu (Zadanie)

Rozszerz `podsumuj` z sekcji 3 o mini-widok *Bottom Up*: dla najgorętszej funkcji (największe *self*) wypisz jej bezpośrednich wywołujących (drugi element stosu) z udziałem procentowym. Użyj go na wariancie `indeksy`, żeby sprawdzić, kto woła `_StringBase._substringMatches`. Następnie usuń ten koszt z `parsujIndeksy` i zmierz zysk.

<details><summary>Rozwiązanie referencyjne</summary>

Dodatek do `podsumuj` (dopisany na końcu funkcji). Nazwę badanej funkcji podajemy jawnie: najgorętsza bywa funkcja biblioteczna, a nas interesuje konkretny ślad z profilu.

<!-- pomin -->
```dart
  const hot = '_StringBase._substringMatches';
  final wolajacy = <String, int>{};
  for (final p in probki) {
    final s = p.stack!;
    if (s.length < 2 || nazwa(cpu.functions![s.first]) != hot) continue;
    wolajacy.update(nazwa(cpu.functions![s[1]]), (v) => v + 1, ifAbsent: () => 1);
  }
  final razem = wolajacy.values.fold(0, (a, b) => a + b);
  print('Wołający $hot ($razem próbek):');
  for (final e in wolajacy.entries.toList()..sort((a, b) => b.value - a.value)) {
    print('  ${(100 * e.value / razem).toStringAsFixed(1).padLeft(5)}%  ${e.key}');
  }
```

```console
$ dart run hotspoty.dart obj.dart indeksy
...
Wołający _StringBase._substringMatches (522 próbek):
   98.5%  parsujIndeksy
    1.5%  _Record._fieldAt
```

Wbrew oczekiwaniom bezpośrednim wywołującym jest `parsujIndeksy`, a nie `lastIndexOf`. JIT wstawił `lastIndexOf` w parser, ale `_substringMatches` zostało osobnym wywołaniem. Pozycja `_Record._fieldAt` (1,5%) to artefakt niepełnego stosu z sekcji 3. W kodzie `parsujIndeksy` jest tylko jedno miejsce, które może porównywać podnapisy: `lastIndexOf(' ', koniec - 1)`. Wzorzec `String` jest tam sprawdzany przez porównanie podnapisu w każdej pozycji. Pojedynczy znak szybciej znajdziesz pętlą po `codeUnitAt`:

<!-- pomin -->
```dart
      var spacja = koniec - 1;
      while (tekst.codeUnitAt(spacja) != 0x20) {
        spacja--;
      }
```

Ta pętla zakłada, że w linii jest spacja. Dla linii `v` bez spacji cofnie się do poprzedniej, a w pierwszej linii pliku rzuci `RangeError`. Przy niepewnych danych dodaj warunek `spacja > poczatek`.

Pomiar bez profilera, trzy pary uruchomień wariantu `indeksy` (przed → po): 20,9 → 13,5 ms, 24,2 → 12,9 ms, 22,8 → 13,0 ms. To ok. **40%** mniej czasu. W nowym profilu nie ma już `_substringMatches` ani `lastIndexOf`, a pierwsze miejsce *self* zajmuje `_OneByteString.indexOf` (28,8%, szukanie `\n`).

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Rzetelny pomiar wydajności](01-rzetelny-pomiar.md) · **Następny moduł:** [Timeline i śledzenie zdarzeń](03-timeline.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
