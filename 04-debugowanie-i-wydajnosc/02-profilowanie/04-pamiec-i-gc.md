---
id: "2.4"
title: "Pamięć i odśmiecanie (GC)"
difficulty: "advanced"
section: "02-profilowanie"
prerequisites:
  - "Timeline i śledzenie zdarzeń"
  - "Programowe sterowanie VM: package:vm_service"
---

# 2.4 Pamięć i odśmiecanie (GC)

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Timeline i śledzenie zdarzeń](03-timeline.md), [Programowe sterowanie VM: package:vm_service](../01-debugowanie/03-vm-service-programowo.md), [Domknięcia](../../01-jezyk/03-functions/03-closures-hof.md)
- **Cele nauki:**
  1. Rozumieć model sterty Dart VM: nowa generacja (scavenge), stara generacja (mark-sweep, kompakcja), co mierzy RSS, a co sterta.
  2. Programowo badać pamięć: `getMemoryUsage`, `getAllocationProfile` (z wymuszonym GC), `getInstances`, `getRetainingPath`, zrzut sterty (`HeapSnapshotGraph`), zdarzenia GC.
  3. Rozpoznawać i naprawiać typowe wycieki: cache bez limitu, nieanulowany słuchacz, kontekst domknięcia, `Expando`.
  4. Używać `WeakReference`, `Finalizer` i flag sterty (`--old_gen_heap_size`, `--heap_snapshot_on_oom`, `--new_gen_semi_max_size`, `--verbose_gc`).

---

Backend startuje z kilkuset megabajtami, po godzinie pracy ma gigabajt, a po nocy system go zabija. Restart pomaga na jeden dzień. Odśmiecacz pamięci tu nie pomoże, bo robi dokładnie to, co powinien: nie usuwa obiektów, do których program nadal ma drogę. Do tego sam odczyt zużycia pamięci procesu bywa mylący, bo rośnie i maleje z opóźnieniem względem tego, co dzieje się na stercie.

Dart ma automatyczne zarządzanie pamięcią z **generacyjnym** odśmiecaczem (*garbage collector*, GC). Wiele obiektów żyje krótko (wektor tymczasowy, rekord zwrócony z funkcji). Takie obiekty trafiają do małej **nowej generacji** i są sprzątane szybko, przez kopiowanie żywych obiektów. Obiekty, które przetrwały kilka takich cykli, trafiają do **starej generacji**, sprzątanej rzadziej i w większości współbieżnie. Wyciek w Darcie to zwykle nie „zapomniane `free`”, tylko niepotrzebna już referencja, przez którą obiekt pozostaje osiągalny od korzenia.

Szukanie takiej referencji na oko, w kodzie, rzadko się udaje, bo zwykle ukrywa ją coś, czego w kodzie nie widać: subskrypcja strumienia, kontekst domknięcia albo globalny cache. Narzędzia potrafią za to powiedzieć, których obiektów przybyło i przez co są trzymane. Moduł zaczyna od budowy sterty i od tego, co właściwie mierzyć, potem pokazuje profil alokacji, typowe wycieki, zrzuty sterty, słabe referencje i zachowanie programu po przekroczeniu limitu pamięci.

---

## 1. Model sterty Dart VM

Każda grupa isolate'ów (isolate'y utworzone przez `Isolate.spawn`/`Isolate.run` należą do grupy rodzica) ma jedną stertę z dwiema generacjami:

- **Nowa generacja** (*new space*, w nomenklaturze VM: `Scavenger`) to dwie półprzestrzenie (*semi-spaces*). Alokacja to przesunięcie wskaźnika: kilka instrukcji. Gdy półprzestrzeń się zapełni, **scavenge** kopiuje żywe obiekty do drugiej półprzestrzeni, a resztę porzuca w całości. Koszt jest proporcjonalny do liczby żywych obiektów, więc milion martwych wektorów jest prawie darmowy. Obiekt, który przeżył scavenge i dotrwał do kolejnego, zostaje zwykle **awansowany** (*promoted*) do starej generacji. Rozmiar półprzestrzeni rośnie od `--new_gen_semi_initial_size` (domyślnie 2 MB) do `--new_gen_semi_max_size` (domyślnie 32 MB).
- **Stara generacja** (`PageSpace`) to strony pamięci. Sprząta ją **mark-sweep**. Znakowanie odbywa się głównie współbieżnie (`--concurrent_mark`, domyślnie włączone, `--marker_tasks=2` wątki), program zatrzymuje się tylko na krótkie fazy. Kompakcja jest przyrostowa (`StartIncrementalCompact`/`FinishIncrementalCompact` w śladzie z [2.3](03-timeline.md)). Duże obiekty (np. `Uint8List` na 100 MB) od razu trafiają na osobne duże strony starej generacji.

Flaga `--verbose_gc` wypisuje każde odśmiecanie. Wynik dla programu, który tworzy dużo krótkożyjących obiektów `Wektor` i trzyma ok. 20 MB zbioru roboczego (fragment, kolumny: numer GC, czas startu w s, czas trwania w ms, nowa generacja „przed/po” w MB…):

```console
$ dart compile kernel alok.dart -o alok.dill
$ dart --verbose_gc alok.dill 2>&1 | grep '^\[ main' | head -4
[ main         ,    Scavenge(   new space),    1,   0.02,   0.3,   2.0,   1.5,   2.0,   2.0, 0.0, 0.0,   11.1,   11.1,   12.2,   12.2,   0.0,   0.0,   0,   1,  -0.5,    0.0, ]
[ main         ,    Scavenge(   new space),    2,   0.02,   1.2,   2.0,   0.5,   2.0,   1.0, 0.0, 0.0,   11.1,   12.6,   12.2,   14.2,   0.0,   0.0,   1,   1,  -1.5,    1.5, ]
[ main         ,    Scavenge(   new space),    3,   0.02,   2.5,   8.0,   0.0,   8.0,   0.0, 0.0, 0.0,   19.6,   27.3,   21.3,   29.3,   0.0,   0.0,   1,   0,  -8.0,    7.7, ]
[ main         ,    Scavenge(   new space),    4,   0.04,   0.1,  32.0,   0.0,  32.0,   0.0, 0.0, 0.0,   27.3,   27.3,   29.3,   29.3,   0.0,   0.0,   0,   0, -32.0,    0.0, ]
```

Widać, jak nowa generacja rośnie z 2 do 32 MB. Widać też, że scavenge 32 MB samych śmieci trwa 0,1 ms. Program:

```dart
/// Wiele krótkożyjących obiektów + średni zbiór roboczy (ok. 20 MB).
class Wektor {
  final double x, y, z;
  Wektor(this.x, this.y, this.z);
  Wektor operator +(Wektor o) => Wektor(x + o.x, y + o.y, z + o.z);
}

void main() {
  final sw = Stopwatch()..start();
  final robocze = [for (var i = 0; i < 300000; i++) Wektor(i * 1.0, 0, 0)];
  var suma = Wektor(0, 0, 0);
  for (var r = 0; r < 30; r++) {
    for (var i = 0; i < robocze.length; i++) {
      suma = suma + robocze[i]; // każda iteracja: nowy Wektor (śmieć)
      if (i % 1000 == 0) robocze[i] = Wektor(r * 1.0, i * 1.0, 0); // trochę przeżywa
    }
  }
  print('suma.x=${suma.x.toStringAsExponential(3)}, ${sw.elapsedMilliseconds} ms');
}
// Przykładowe wyjście (zależy od maszyny):
// suma.x=1.349e+12, 101 ms
```

Ten sam program z różnym limitem nowej generacji (po dwa uruchomienia; liczby GC policzone z `--verbose_gc`):

| Flagi | Czas | Scavenge | GC starej generacji |
|-------|------|----------|---------------------|
| domyślne (max 32 MB) | 101, 106 ms | 11 | 0 |
| `--new_gen_semi_max_size=1` | 161, 125 ms | 288–290 | 6–8 |
| `--new_gen_semi_max_size=64` | 120, 148 ms | 7 | 0 |

Za mała nowa generacja to setki scavenge'ów. Ma to jeszcze jeden skutek: obiekty, które żyłyby chwilę dłużej, nie zdążą umrzeć przed awansem i zaśmiecają starą generację, a ta wymaga 6–8 pełnych odśmiecań. Zwiększenie limitu ponad domyślne 32 MB niczego tu nie dało: różnica mieści się w szumie.

> **Pułapka:** flagi sterty (`--new_gen_semi_max_size`, `--old_gen_heap_size`, `--verbose_gc`) przekazuj jako `dart <flagi> plik.dart`. `dart run --old_gen_heap_size=64 …` kończy się błędem `Could not find an option named "--old_gen_heap_size".`

---

## 2. Co właściwie mierzyć: RSS a sterta

`ProcessInfo.currentRss` i `ProcessInfo.maxRss` (`dart:io`) mówią, ile pamięci fizycznej zajmuje **cały proces**. VM Service mówi, ile zajmuje **sterta Darta** (`getMemoryUsage`). Te liczby różnią się bardziej, niż można się spodziewać:

```dart
import 'dart:developer';
import 'dart:io';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

late VmService serwis;
late String izolat;

String mb(int b) => '${(b / (1 << 20)).toStringAsFixed(1)} MB';

Future<void> raport(String etykieta) async {
  final u = await serwis.getMemoryUsage(izolat);
  print('${etykieta.padRight(20)} sterta ${mb(u.heapUsage!).padLeft(8)} / '
      '${mb(u.heapCapacity!).padLeft(8)}, RSS ${mb(ProcessInfo.currentRss).padLeft(8)}');
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  izolat = Service.getIsolateId(Isolate.current)!;

  await raport('start');
  final bufor = Uint8List(100 << 20); // 100 MB
  await raport('Uint8List 100 MB');
  bufor.fillRange(0, bufor.length, 1);
  await raport('po zapisaniu bajtów');
  var lista = [for (var i = 0; i < 1000000; i++) 'punkt $i'];
  await raport('1 mln napisów');
  lista = [];
  await serwis.getAllocationProfile(izolat, gc: true); // wymuś pełne GC
  await raport('po GC (${lista.length})');
  print('maxRss: ${mb(ProcessInfo.maxRss)}, bufor[7] = ${bufor[7]}');
  await serwis.dispose();
}
// Przykładowe wyjście (zależy od maszyny):
// start                sterta  13.6 MB /  14.9 MB, RSS 228.7 MB
// Uint8List 100 MB     sterta 115.1 MB / 116.9 MB, RSS 228.9 MB
// po zapisaniu bajtów  sterta 111.2 MB / 115.7 MB, RSS 328.4 MB
// 1 mln napisów        sterta 160.7 MB / 162.7 MB, RSS 395.4 MB
// po GC (0)            sterta 127.5 MB / 147.2 MB, RSS 389.6 MB
// maxRss: 395.5 MB, bufor[7] = 1
```

Co tu widać:

1. **RSS na starcie: 229 MB** przy 14 MB sterty. W trybie JIT (`dart run`) proces zawiera całą maszynę wirtualną, kompilator, serwis kernela, a tu także VM Service. Ten sam kod w AOT startuje z kilkunastoma MB RSS. Pamięci backendu nie oceniaj na podstawie `dart run`.
2. **`Uint8List(100 MB)` nie zmienił RSS**, choć sterta urosła o 100 MB. System przydziela strony leniwie, przy pierwszym zapisie. RSS skoczył dopiero po `fillRange`.
3. **Po GC sterta spadła, RSS nie.** VM nie oddaje od razu zwolnionych stron systemowi. Spadek RSS po zwolnieniu danych to wyjątek, nie reguła.
4. `getMemoryUsage` zwraca też `externalUsage`: pamięć poza stertą, przypisaną obiektom Darta (np. bufory zewnętrzne z FFI). W tym programie była bliska zera (do 1,3 MB), dlatego wyjście ją pomija.

> **W aplikacji graficznej:** jeśli backend ładuje tekstury czy siatki do `Uint8List`/`Float32List`, ich rozmiar zobaczysz w stercie (i w profilu alokacji jako `_Uint8List`), a nie jako „zewnętrzny”. Bufory przekazywane z kodu natywnego przez FFI (`asTypedList` z finalizatorem) liczą się jako `externalUsage`.

---

## 3. Profil alokacji: czego przybyło?

`getAllocationProfile(isolateId, gc: true)` wymusza pełne odśmiecanie i zwraca dla każdej klasy liczbę żywych instancji (`instancesCurrent`) i ich bajty (`bytesCurrent`). `reset: true` zeruje liczniki narastające (`accumulatedSize`, `instancesAccumulated`). Wycieku szukaj przez **różnicę dwóch profili**: przed operacją i po operacji, która nie powinna zostawić śladu w pamięci.

Przykład: galeria miniatur z cache'em bez limitu. Każda wyrenderowana miniatura zostaje w mapie na zawsze.

```dart
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

class Miniatura {
  final int nr;
  final Uint8List piksele = Uint8List(64 * 64 * 4); // 16 KB RGBA
  Miniatura(this.nr);
}

// Cache bez limitu: każda wyrenderowana miniatura zostaje na zawsze.
final _cache = <int, Miniatura>{};
Miniatura renderuj(int nr) => _cache.putIfAbsent(nr, () => Miniatura(nr));

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;

  Future<Map<String, ClassHeapStats>> profil() async {
    final p = await serwis.getAllocationProfile(izolat, gc: true);
    return {
      for (final m in p.members!)
        if (m.classRef?.name != null) m.classRef!.name!: m,
    };
  }

  final przed = await profil();
  for (var klatka = 0; klatka < 2000; klatka++) {
    renderuj(klatka); // przewijanie galerii: każda klatka to nowy numer
  }
  final po = await profil();

  // Różnica: które klasy urosły najbardziej (bajty po pełnym GC).
  final roznice = [
    for (final MapEntry(:key, :value) in po.entries)
      (
        key,
        value.bytesCurrent! - (przed[key]?.bytesCurrent ?? 0),
        value.instancesCurrent! - (przed[key]?.instancesCurrent ?? 0),
      ),
  ]..sort((a, b) => b.$2.compareTo(a.$2));
  print('Przyrost po 2000 klatkach:');
  for (final (nazwa, bajty, sztuk) in roznice.take(4)) {
    print('  ${nazwa.padRight(16)} +${(bajty / 1024).toStringAsFixed(0).padLeft(6)} KB, +$sztuk obiektów');
  }
  print('  Miniatura: ${po['Miniatura']!.instancesCurrent} żywych');

  // Kto trzyma przy życiu jedną z miniatur?
  final klasa = po['Miniatura']!.classRef!;
  final instancje = await serwis.getInstances(izolat, klasa.id!, 1);
  final sciezka = await serwis.getRetainingPath(izolat, instancje.instances!.first.id!, 10);
  print('Ścieżka utrzymania (korzeń: ${sciezka.gcRootType}):');
  for (final e in sciezka.elements!) {
    final opis = switch (e.value) {
      InstanceRef(:final classRef) => classRef!.name,
      FieldRef(:final name) => 'pole $name',
      final v => v?.type,
    };
    final klucz = e.parentMapKey;
    print('  $opis${klucz is InstanceRef ? ' pod kluczem ${klucz.valueAsString}' : ''}');
  }
  await serwis.dispose();
}
// Przykładowe wyjście (zależy od maszyny):
// Przyrost po 2000 klatkach:
//   _Uint8List       + 32086 KB, +2351 obiektów
//   _OneByteString   +  3468 KB, +102099 obiektów
//   _List            +  2166 KB, +16440 obiektów
//   _Uint32List      +  1114 KB, +11502 obiektów
//   Miniatura: 2000 żywych
// Ścieżka utrzymania (korzeń: user global):
//   Miniatura
//   _Map pod kluczem 1999
//   pole _cache
```

Jak czytać wynik:

- **`_Uint8List` +32 MB** to 2000 × 16 KB pikseli. Sama `Miniatura` jest mała (pola `nr` i referencja), więc nie wybija się w bajtach. Sortuj po bajtach, żeby znaleźć „ciężkie” dane, i po liczbie instancji, żeby znaleźć właściciela.
- **`_OneByteString` +100 tys. i `_List`** to szum: klient `vm_service` działa w **tym samym isolate'cie** i dekoduje odpowiedzi JSON z serwisu. Przy badaniu z zewnątrz (osobny proces, DevTools) tego szumu nie ma.
- **`getRetainingPath`** pokazuje najkrótszą ścieżkę od korzenia GC do obiektu. `user global` to pole najwyższego poziomu albo statyczne. Tu `Miniatura` ← mapa (pod kluczem 1999) ← pole `_cache`. Wiadomo, co poprawić.

`getInstances(isolateId, classId, limit)` zwraca do `limit` referencji do żywych instancji klasy i ich łączną liczbę (`totalCount`). `getInstancesAsList` zwraca je jako jedną listę Darta, którą można dalej przeglądać przez `getObject`. Identyfikatory obiektów (`objects/...`) żyją w strefie identyfikatorów serwisu. Pobieraj ścieżkę od razu, a nie po wielu kolejnych zapytaniach.

---

## 4. Cztery typowe wycieki

Cache bez limitu już był. Trzy kolejne są mniej oczywiste, bo kod „nie trzyma” obiektu nigdzie jawnie. Obiekty identyfikujemy przez `Service.getObjectId`, wymuszamy pełne GC i pytamy o ścieżki:

```dart
import 'dart:async';
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service.dart' hide Isolate;
import 'package:vm_service/vm_service_io.dart';

class Obraz {
  final Uint8List piksele = Uint8List(1 << 20); // 1 MB
}

// 1. Słuchacz, którego nikt nie anulował.
final zmianyMotywu = StreamController<String>.broadcast();

class Podglad {
  final obraz = Obraz();
  Podglad() {
    zmianyMotywu.stream.listen((m) => print('odśwież ${obraz.hashCode}: $m'));
  }
}

// 2. Domknięcie, które przechwytuje więcej, niż widać.
final zadania = <void Function()>[];

String? zaplanuj() {
  final duzy = Obraz();
  final rozmiar = duzy.piksele.length;
  void wyczysc() => duzy.piksele.fillRange(0, 1, 0); // nigdy nie wywołane
  zadania.add(() => print(rozmiar)); // używa tylko `rozmiar`...
  if (rozmiar < 0) wyczysc();
  return Service.getObjectId(duzy);
}

// 3. Expando przypięty do obiektu, który żyje do końca programu.
final metadane = Expando<Obraz>('metadane');

class Profil {
  const Profil();
}

const domyslnyProfil = Profil();

late VmService serwis;
late String izolat;

/// Wypisuje najkrótszą ścieżkę od korzenia GC do obiektu o danym id.
Future<void> pokazSciezke(String tytul, String id) async {
  final s = await serwis.getRetainingPath(izolat, id, 12);
  final kroki = [
    for (final e in s.elements!)
      switch (e.value) {
            InstanceRef(:final classRef) => classRef!.name!,
            ContextRef() => 'Context',
            FieldRef(:final name) => 'pole $name',
            final v => '${v?.type}',
          } +
          switch (e.parentField) {
            final String pole => '.$pole',
            final int slot => '[$slot]',
            _ => e.parentListIndex != null ? '[${e.parentListIndex}]' : '',
          },
  ];
  print('$tytul (korzeń: ${s.gcRootType})\n  ${kroki.join('\n    <- ')}');
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  izolat = Service.getIsolateId(Isolate.current)!;

  final id1 = Service.getObjectId(Podglad().obraz)!; // podgląd „zamknięty”
  final id2 = zaplanuj()!;
  final id3 = Service.getObjectId(metadane[domyslnyProfil] = Obraz())!;

  await serwis.getAllocationProfile(izolat, gc: true); // pełne GC: śmieci znikają
  await pokazSciezke('1. słuchacz', id1);
  await pokazSciezke('2. domknięcie', id2);
  await pokazSciezke('3. Expando', id3);
  await serwis.dispose();
}
// Przykładowe wyjście (indeks w tablicy Expando zależy od skrótu obiektu):
// 1. słuchacz (korzeń: user global)
//   Obraz
//     <- Podglad.obraz
//     <- Context[0]
//     <- _Closure
//     <- _BroadcastSubscription._onData@5048458
//     <- _AsyncBroadcastStreamController._firstSubscription@5048458
//     <- pole zmianyMotywu
// 2. domknięcie (korzeń: user global)
//   Obraz
//     <- Context[0]
//     <- _Closure
//     <- _GrowableList[0]
//     <- pole zadania
// 3. Expando (korzeń: user global)
//   Obraz
//     <- _WeakProperty
//     <- _List[2]
//     <- Expando._data@0150898
//     <- pole metadane
```

Co wynika z tych ścieżek:

1. **Słuchacz.** Obiekt `Podglad` nie jest nigdzie zapisany, a jednak żyje. Globalny kontroler strumienia trzyma subskrypcję, subskrypcja trzyma funkcję `onData`, a jej kontekst (`Context`) trzyma `this`, czyli podgląd z obrazem. Każdy `listen` bez `cancel` na długożyjącym strumieniu to potencjalny wyciek (ćwiczenie 2).
2. **Domknięcie.** Lambda `() => print(rozmiar)` używa tylko liczby, a mimo to trzyma 1 MB obrazu. VM tworzy **jeden kontekst na zakres**, wspólny dla wszystkich domknięć z tego zakresu. Ponieważ `wyczysc` przechwytuje `duzy`, kontekst zawiera `duzy`, a lambda trzyma cały kontekst. Ten sam mechanizm opisuje moduł [8.4, część 1](../../01-jezyk/08-async/04-isolates.md) przy wysyłaniu domknięć do isolate'ów. Naprawa w ćwiczeniu 3.
3. **`Expando`.** Wartość przypięta do klucza żyje tak długo jak klucz (`_WeakProperty`: słaby klucz, silna wartość). Klucz `const` żyje zawsze, więc wartość też. Kluczem `Expando` nie może być napis, liczba ani rekord: `metadane['tekst'] = …` rzuca `Invalid argument (object): Cannot be a string, number, boolean, record, null, Pointer, Struct or Union`.

> **Pułapka:** `@5048458` i `@0150898` w nazwach to sufiksy prywatnych identyfikatorów bibliotek SDK. Zmieniają się między wersjami SDK. Nie porównuj ich w testach jako napisów, porównuj nazwy bez sufiksu.

---

## 5. Zrzut sterty

Profil alokacji podaje liczby na klasę. **Zrzut sterty** (*heap snapshot*) to pełny graf obiektów: każdy obiekt, jego klasa, rozmiar płytki (*shallow size*) i referencje. Na nim DevTools liczy rozmiar zatrzymany (*retained size*) i ścieżki. Trzy sposoby na zrzut:

| Sposób | Gdzie działa | Wynik w przykładach |
|--------|--------------|------------|
| `HeapSnapshotGraph.getSnapshot(serwis, isolateRef)` (`package:vm_service`) | JIT z VM Service | działa: 320 tys. obiektów w 152 ms |
| `dart --heap_snapshot_on_oom=plik …` | JIT, w chwili `OutOfMemoryError` | działa |
| `NativeRuntime.writeHeapSnapshotToFile(plik)` (`dart:developer`, eksperymentalne) | JIT | działa; w AOT: `UnsupportedError: Heap snapshots are only supported in non-product mode.` |

Plik zapisany przez VM wczytasz z powrotem przez `HeapSnapshotGraph.fromChunks`:

<!-- pomin -->
```dart
import 'dart:io';
import 'dart:typed_data';

import 'package:vm_service/vm_service.dart';

/// Użycie: dart run czytaj_zrzut.dart plik.heapsnapshot
void main(List<String> args) {
  final bajty = File(args.first).readAsBytesSync();
  final graf = HeapSnapshotGraph.fromChunks(
    [ByteData.sublistView(bajty)],
    calculateReferrers: false, // szybciej, gdy nie potrzebujemy „kto wskazuje”
    decodeObjectData: false,
    decodeExternalProperties: false,
    decodeIdentityHashCodes: false,
  );
  final rozmiar = <String, int>{};
  final ile = <String, int>{};
  for (final o in graf.objects) {
    final n = o.klass.name;
    rozmiar.update(n, (v) => v + o.shallowSize, ifAbsent: () => o.shallowSize);
    ile.update(n, (v) => v + 1, ifAbsent: () => 1);
  }
  print('obiektów: ${graf.objects.length}, '
      'rozmiar płytki: ${(graf.shallowSize / 1048576).toStringAsFixed(1)} MB');
  final top = rozmiar.entries.toList()..sort((a, b) => b.value.compareTo(a.value));
  for (final e in top.take(5)) {
    print('  ${e.key.padRight(20)} ${ile[e.key].toString().padLeft(7)} szt. '
        '${(e.value / 1048576).toStringAsFixed(1).padLeft(6)} MB');
  }
}
```

Zrzut z programu, który przed zapisem zbudował listę 100 000 napisów `'wierzchołek $i'`:

```dart
import 'dart:developer';
import 'dart:io';

void main() {
  final dane = [for (var i = 0; i < 100000; i++) 'wierzchołek $i'];
  try {
    NativeRuntime.writeHeapSnapshotToFile('moj.heapsnapshot');
    print('zapisano ${File('moj.heapsnapshot').lengthSync()} B, elementów ${dane.length}');
  } on UnsupportedError catch (e) {
    print('UnsupportedError: ${e.message}');
  }
}
// Przykładowe wyjście (zależy od maszyny):
// zapisano 7520058 B, elementów 100000
```

```console
$ dart run nsnap.dart
zapisano 7520058 B, elementów 100000
$ dart run czytaj_zrzut.dart moj.heapsnapshot
obiektów: 209751, rozmiar płytki: 15.4 MB
  _TwoByteString        100003 szt.    6.0 MB
  _List                  39798 szt.    4.4 MB
  _OneByteString         34003 szt.    1.1 MB
  Function                6586 szt.    0.8 MB
  _Uint32List              163 szt.    0.4 MB
```

> **Pułapka:** napisy z polskimi znakami są w VM przechowywane jako `_TwoByteString`, czyli 2 bajty na znak. Litera „ł” w `'wierzchołek'` podwoiła rozmiar wszystkich 100 000 napisów. Napisy złożone z samych znaków Latin-1 są `_OneByteString`. Przy dużych strukturach tekstowych (słowniki, etykiety) ta różnica jest odczuwalna.

> **Pułapka:** zrzut z `writeHeapSnapshotToFile` i `--heap_snapshot_on_oom` może zawierać treść napisów z pamięci, także hasła, tokeny i dane użytkowników. Traktuj plik jak poufny: nie dołączaj go do publicznego zgłoszenia i usuń po analizie.

### DevTools → Memory

> Opis interfejsu na podstawie dokumentacji i napisów w DevTools 2.61.0. W innej wersji DevTools układ może się różnić.

- **Profile Memory**: tabela klas z liczbą instancji i rozmiarami (odpowiednik `getAllocationProfile`), z eksportem CSV.
- **Diff Snapshots**: zrzuty sterty (*Take heap snapshot for the selected isolate*) i różnica między dwoma. Kolumny *Shallow Size* i *Retained Size*. Dla wybranego obiektu panel *Retaining path for …* pokazuje ścieżkę utrzymania.
- **Trace Instances**: śledzenie alokacji wybranych klas ze stosami wywołań (pod spodem `setTraceClassAllocation` i `getAllocationTraces` z VM Service). Wymaga włączonego profilera.

Zasada pracy jest taka sama jak w sekcji 3: zrzut przed operacją, operacja, zrzut po, różnica, ścieżka utrzymania największego przyrostu.

---

## 6. Słabe referencje i `Finalizer`

Gdy chcesz coś pamiętać, ale **nie przedłużać życia** obiektu, masz trzy narzędzia z `dart:core`:

- `WeakReference<T>(obiekt)`: `target` zwraca obiekt albo `null`, jeśli GC go już sprzątnął,
- `Expando<T>`: dołącza wartość do obiektu bez modyfikowania jego klasy (słaby klucz, sekcja 4),
- `Finalizer<T>(callback)`: `attach(obiekt, token)` sprawia, że po sprzątnięciu obiektu callback dostanie `token`, *być może*. Specyfikacja nie gwarantuje wywołania, np. przy zakończeniu programu. Do zwalniania zasobów natywnych służy `NativeFinalizer` z `dart:ffi`.

Cache tekstur oparty na słabych referencjach, z wymuszonym GC (`getAllocationProfile(gc: true)`), żeby przykład był powtarzalny:

```dart
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service_io.dart';

class Tekstura {
  final String nazwa;
  final Uint8List dane;
  Tekstura(this.nazwa, int bajty) : dane = Uint8List(bajty);
}

/// Cache, który nie przedłuża życia tekstur: trzyma tylko słabe referencje.
class SlabyCache {
  final _mapa = <String, WeakReference<Tekstura>>{};
  late final _sprzatacz = Finalizer<String>((klucz) {
    if (_mapa[klucz]?.target != null) return; // pod kluczem jest już nowa
    print('  finalizer: usuwam wpis "$klucz"');
    _mapa.remove(klucz);
  });

  Tekstura pobierz(String nazwa, Tekstura Function() wczytaj) {
    final t = _mapa[nazwa]?.target;
    if (t != null) return t;
    final nowa = wczytaj();
    _mapa[nazwa] = WeakReference(nowa);
    _sprzatacz.attach(nowa, nazwa, detach: nowa);
    return nowa;
  }

  int get wpisow => _mapa.length;
  int get zywych => _mapa.values.where((w) => w.target != null).length;
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;

  final cache = SlabyCache();
  final trzymana = cache.pobierz('kamien', () => Tekstura('kamien', 4 << 20));
  cache.pobierz('trawa', () => Tekstura('trawa', 4 << 20)); // nikt nie trzyma
  print('przed GC: wpisów ${cache.wpisow}, żywych ${cache.zywych}');

  await serwis.getAllocationProfile(izolat, gc: true); // pełne GC
  print('po GC:    wpisów ${cache.wpisow}, żywych ${cache.zywych}');

  print('kamien z cache to ten sam obiekt: '
      '${identical(cache.pobierz('kamien', () => throw StateError('x')), trzymana)}');
  await serwis.dispose();
}
// Oczekiwane wyjście:
// przed GC: wpisów 2, żywych 2
//   finalizer: usuwam wpis "trawa"
// po GC:    wpisów 1, żywych 1
// kamien z cache to ten sam obiekt: true
```

Finalizer nie wykonuje się w trakcie GC. VM planuje go jako osobne zdarzenie w pętli zdarzeń isolate'u. Tu zdążył się wykonać, zanim `await` na odpowiedź serwisu wrócił. W kodzie synchronicznym, bez oddania sterowania, nie miałby kiedy się wykonać.

Taki cache ma dwa ograniczenia. Po pierwsze, tekstura, której nikt nie używa, znika przy najbliższym GC. Słabe referencje pozwalają więc współdzielić obiekty używane, a nie przechowywać je na później. Do tego służy cache z limitem (ćwiczenie 4). Po drugie, finalizer działa z opóźnieniem. Stara tekstura może zostać sprzątnięta, a `pobierz` zdąży wczytać nową pod tą samą nazwą, zanim wykona się finalizer starej. Dlatego callback najpierw sprawdza, czy pod kluczem nie ma już żywego obiektu. Bez tego usunąłby wpis **nowej** tekstury i kolejne `pobierz` wczytałoby ją drugi raz.

> **Pułapka:** `Finalizer` z callbackiem, który odwołuje się do obiektu przypiętego przez `attach`, nigdy się nie wywoła, bo callback trzyma obiekt przy życiu. Token (`nazwa`) ma być osobną, małą wartością. Podobnie `detach: nowa` nie przedłuża życia, bo jest trzymany słabo.

---

## 7. Limit sterty i `OutOfMemoryError`

`--old_gen_heap_size=<MB>` ogranicza starą generację (domyślnie 30720 MB, czyli praktycznie bez limitu). Przydaje się do testowania zachowania przy braku pamięci i do szybkiego wyłapania wycieku w testach.

```dart
import 'dart:typed_data';

void main() {
  final bufory = <Uint8List>[];
  try {
    while (true) {
      bufory.add(Uint8List(8 << 20)); // po 8 MB
    }
  } on OutOfMemoryError {
    final mb = bufory.length * 8;
    bufory.clear(); // zwolnij, zanim cokolwiek zaalokujesz
    print('OutOfMemoryError po $mb MB');
  }
}
```

```console
$ dart --old_gen_heap_size=64 oom.dart
Exhausted heap space, trying to allocate 8388640 bytes.
OutOfMemoryError po 56 MB
$ dart --old_gen_heap_size=64 --heap_snapshot_on_oom=oom.heapsnapshot oom.dart
Exhausted heap space, trying to allocate 8388640 bytes.
OutOfMemoryError po 56 MB
$ dart run czytaj_zrzut.dart oom.heapsnapshot
obiektów: 54303, rozmiar płytki: 60.8 MB
  _Uint8List                11 szt.   56.0 MB
  _List                  14983 szt.    1.1 MB
  Function                6533 szt.    0.8 MB
  _Uint32List              157 szt.    0.4 MB
  _FunctionType           4493 szt.    0.3 MB
```

Pierwszą linię (`Exhausted heap space…`) wypisuje VM na stderr. `OutOfMemoryError` da się złapać, ale w tym miejscu bezpiecznie można tylko zwolnić duże struktury: każda nowa alokacja, nawet napis do logu, może znów się nie udać. Zrzut z chwili OOM pokazuje winowajcę: 7 buforów po 8 MB w liście (plus kilka buforów wewnętrznych VM).

> **W aplikacji graficznej:** backend uruchamiany jako proces potomny warto testować z `--old_gen_heap_size` ustawionym na rozsądny budżet (np. 512 MB). Wyciek objawi się w testach jako `OutOfMemoryError` ze zrzutem sterty, a nie dopiero u użytkownika jako rosnący RSS.

## Ściągawka

| Element | W Dart VM | Na co uważać |
|---------|-----------|--------------|
| nowa generacja | dwie półprzestrzenie, alokacja przesunięciem wskaźnika, **scavenge** kopiuje żywe obiekty | pauza zależy od liczby *żywych* obiektów, nie od śmieci |
| stara generacja | **mark-sweep** ze współbieżnym znakowaniem, kompakcja przyrostowa | pauzy krótkie, ale znakowanie zjada CPU w tle |
| jednostka sterty | grupa isolate'ów (wspólna sterta) | zrzut i profil dotyczą całej grupy |
| RSS procesu | `ProcessInfo.currentRss` / `maxRss` | obejmuje VM, kompilator, nieużywane strony; rośnie dopiero przy zapisie |
| sterta Darta | `getMemoryUsage`: `heapUsage`, `heapCapacity`, `externalUsage` | wymaga VM Service (JIT) |
| profil alokacji | `getAllocationProfile(gc: true)` | `gc: true` wymusza pełne GC, co przydaje się w testach |
| kto trzyma obiekt | `getRetainingPath` | pokazuje **najkrótszą** ścieżkę, nie jedyną |
| zrzut sterty | `HeapSnapshotGraph.getSnapshot`, `--heap_snapshot_on_oom`, `NativeRuntime.writeHeapSnapshotToFile` | ostatni nie działa w AOT (product) |
| słabe referencje | `WeakReference`, `Expando`, `Finalizer` | finalizer nie ma gwarancji wywołania |
| limit sterty | `dart --old_gen_heap_size=<MB>` | `dart run` tej flagi nie przyjmuje |

---

## Podsumowanie

1. Nowa generacja (scavenge) jest tania dla śmieci i droga dla obiektów, które przeżywają. Stara generacja (mark-sweep) pracuje głównie współbieżnie. `--verbose_gc` pokazuje każdy cykl.
2. RSS w JIT obejmuje VM i kompilator, a strony są przydzielane leniwie i rzadko oddawane. Do szukania wycieków używaj sterty (`getMemoryUsage`) i profilu alokacji, nie RSS.
3. `getAllocationProfile(gc: true)` przed i po operacji daje różnicę klas. `getInstances` + `getRetainingPath` mówi, kto trzyma obiekt.
4. Typowe wycieki to cache bez limitu, nieanulowany słuchacz, kontekst domknięcia współdzielony z innym domknięciem i `Expando` na długożyjącym kluczu.
5. Zrzut sterty: `HeapSnapshotGraph.getSnapshot` (JIT), `--heap_snapshot_on_oom`, `NativeRuntime.writeHeapSnapshotToFile` (nie w AOT). Plik czytasz przez `HeapSnapshotGraph.fromChunks`.
6. `WeakReference`, `Expando` i `Finalizer` pozwalają pamiętać bez przedłużania życia. Finalizer działa asynchronicznie i bez gwarancji.
7. Flagi sterty podawaj jako `dart <flagi> plik.dart`. `--old_gen_heap_size` zamienia wyciek w powtarzalny `OutOfMemoryError`.

---

## Ćwiczenia

### Ćwiczenie 1: Gdzie jest 100 MB? (Przewidź wynik)

Program alokuje `Uint8List(100 << 20)` i od razu, **bez zapisu do bufora**, wypisuje `heapUsage` z `getMemoryUsage` i `ProcessInfo.currentRss`. O ile w przybliżeniu wzrosną obie wartości względem stanu sprzed alokacji? Co się zmieni po `bufor.fillRange(0, bufor.length, 1)`?

<details><summary>Odpowiedź</summary>

Według wyniku z sekcji 2: sterta rośnie od razu o ok. 100 MB (13,6 → 115,1 MB), bo VM zarezerwowała obiekt. RSS praktycznie się nie zmienia (228,7 → 228,9 MB): system operacyjny przydziela fizyczne strony dopiero przy pierwszym dostępie. Po `fillRange` RSS rośnie o ok. 100 MB (do 328,4 MB), a sterta zostaje taka sama. Wniosek: RSS opisuje to, co dotknięte, a sterta to, co zaalokowane.

</details>

### Ćwiczenie 2: Zamknięte podglądy, które żyją (Znajdź błąd)

Aplikacja otwiera i zamyka 50 podglądów. Każdy ma 1 MB obrazu i nasłuchuje zmian motywu na globalnym strumieniu (klasa `Podglad` z sekcji 4). Po zamknięciu wszystkich, przy pełnym GC, profil alokacji pokazuje `żywych Obraz po 50 podglądach: 50`. Znajdź przyczynę i napraw.

<details><summary>Odpowiedź</summary>

Subskrypcja `zmianyMotywu.stream.listen(...)` nigdy nie jest anulowana. Kontroler broadcast (zmienna globalna) trzyma subskrypcję, subskrypcja trzyma domknięcie, a domknięcie trzyma `this` (ścieżka z sekcji 4). „Zamknięcie” podglądu musi anulować subskrypcję:

```dart
import 'dart:async';
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service_io.dart';

class Obraz {
  final Uint8List piksele = Uint8List(1 << 20);
}

final zmianyMotywu = StreamController<String>.broadcast();

class Podglad {
  final obraz = Obraz();
  late final StreamSubscription<String> _sub;
  Podglad() {
    _sub = zmianyMotywu.stream.listen((m) => print('odśwież ${obraz.hashCode}'));
  }
  void zamknij() => _sub.cancel(); // bez tego słuchacz trzyma podgląd
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;
  Future<int> zywe(String klasa) async {
    final p = await serwis.getAllocationProfile(izolat, gc: true);
    return p.members!
            .where((m) => m.classRef?.name == klasa)
            .firstOrNull
            ?.instancesCurrent ??
        0;
  }

  for (var i = 0; i < 50; i++) {
    Podglad().zamknij(); // otwórz i zamknij podgląd
  }
  print('żywych Obraz po 50 podglądach: ${await zywe('Obraz')}');
  await serwis.dispose();
}
// Oczekiwane wyjście:
// żywych Obraz po 50 podglądach: 0
```

Ten sam program z `Podglad();` zamiast `Podglad().zamknij();` wypisuje `50`. Tak samo zbudujesz **test na wyciek**: wykonaj operację N razy, wymuś GC, sprawdź liczbę żywych instancji.

</details>

### Ćwiczenie 3: Domknięcie bez balastu (Przepisz idiomatycznie)

Przepisz funkcję `zaplanuj` z sekcji 4 tak, żeby zadanie w liście `zadania` nie trzymało obrazu. Pomocnicza funkcja `wyczysc` ma zostać. Sprawdź wynik profilem alokacji po 20 wywołaniach.

<details><summary>Rozwiązanie referencyjne</summary>

Domknięcie musi powstać w zakresie, który zna tylko `rozmiar`. Zapewnia to osobna funkcja, która je zwraca:

```dart
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service_io.dart';

class Obraz {
  final Uint8List piksele = Uint8List(1 << 20);
}

final zadania = <void Function()>[];

/// Domknięcie powstaje w funkcji, która widzi tylko `rozmiar`.
void Function() zadanieWypisz(int rozmiar) => () => print(rozmiar);

void zaplanuj() {
  final duzy = Obraz();
  final rozmiar = duzy.piksele.length;
  void wyczysc() => duzy.piksele.fillRange(0, 1, 0);
  zadania.add(zadanieWypisz(rozmiar));
  if (rozmiar < 0) wyczysc();
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;
  for (var i = 0; i < 20; i++) {
    zaplanuj();
  }
  final p = await serwis.getAllocationProfile(izolat, gc: true);
  final obrazy = p.members!.where((m) => m.classRef?.name == 'Obraz').firstOrNull;
  print('zadań: ${zadania.length}, żywych Obraz: ${obrazy?.instancesCurrent ?? 0}');
  await serwis.dispose();
}
// Oczekiwane wyjście:
// zadań: 20, żywych Obraz: 0
```

Z oryginalnym `zadania.add(() => print(rozmiar));` ten sam program wypisuje `zadań: 20, żywych Obraz: 20`, czyli 20 MB trzymanych przez lambdy, które obrazu nie używają.

</details>

### Ćwiczenie 4: Cache LRU z limitem bajtów (Zadanie)

Zastąp cache bez limitu z sekcji 3 cache'em LRU (*least recently used*) z limitem bajtów pikseli (4 MB). Miniatura 0 jest używana w każdej klatce i nie może wypaść. Sprawdź profilem alokacji, że po 2000 klatkach żyje dokładnie tyle miniatur, ile mieści limit.

<details><summary>Rozwiązanie referencyjne</summary>

```dart
import 'dart:developer';
import 'dart:isolate';
import 'dart:typed_data';

import 'package:vm_service/vm_service_io.dart';

class Miniatura {
  final int nr;
  final Uint8List piksele = Uint8List(64 * 64 * 4); // 16 KB
  Miniatura(this.nr);
}

/// Cache LRU z limitem bajtów. Map w Darcie pamięta kolejność wstawiania,
/// więc pierwszy klucz to najdawniej używany.
class CacheLru {
  final int limitBajtow;
  final _mapa = <int, Miniatura>{};
  var _bajty = 0;
  CacheLru(this.limitBajtow);

  Miniatura pobierz(int nr, Miniatura Function() utworz) {
    final m = _mapa.remove(nr);
    if (m != null) return _mapa[nr] = m; // odśwież pozycję
    final nowa = utworz();
    _mapa[nr] = nowa;
    _bajty += nowa.piksele.lengthInBytes;
    while (_bajty > limitBajtow) {
      final najstarszy = _mapa.keys.first;
      _bajty -= _mapa.remove(najstarszy)!.piksele.lengthInBytes;
    }
    return nowa;
  }

  int get bajty => _bajty;
  int get wpisow => _mapa.length;
}

Future<void> main() async {
  final info = await Service.controlWebServer(enable: true, silenceOutput: true);
  final serwis = await vmServiceConnectUri(info.serverWebSocketUri!.toString());
  final izolat = Service.getIsolateId(Isolate.current)!;

  final cache = CacheLru(4 << 20); // 4 MB
  for (var klatka = 0; klatka < 2000; klatka++) {
    cache.pobierz(klatka, () => Miniatura(klatka));
    cache.pobierz(0, () => Miniatura(0)); // miniatura 0 jest ciągle używana
  }
  final p = await serwis.getAllocationProfile(izolat, gc: true);
  final m = p.members!.firstWhere((m) => m.classRef?.name == 'Miniatura');
  print('wpisów: ${cache.wpisow}, bajtów pikseli: ${cache.bajty}');
  print('żywych Miniatura po GC: ${m.instancesCurrent}');
  final a = cache.pobierz(0, () => throw StateError('brak'));
  final b = cache.pobierz(0, () => throw StateError('brak'));
  print('miniatura 0 w cache: ${identical(a, b)}');
  await serwis.dispose();
}
// Oczekiwane wyjście:
// wpisów: 256, bajtów pikseli: 4194304
// żywych Miniatura po GC: 256
// miniatura 0 w cache: true
```

4 MB / 16 KB = 256 miniatur. Liczba żywych instancji po pełnym GC zgadza się z liczbą wpisów, więc poza cache'em nic ich nie trzyma. `pobierz(0, () => throw …)` nie rzuca, czyli miniatura 0 przetrwała 2000 klatek. To samo sprawdzenie (liczba żywych instancji ≤ limit) nadaje się na test regresji pamięci.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Timeline i śledzenie zdarzeń](03-timeline.md) · **Następny moduł:** [Profilowanie AOT narzędziami systemowymi](05-profilery-natywne.md) · [Spis treści](../../README.md#część-4-debugowanie-profilowanie-i-wydajność)
