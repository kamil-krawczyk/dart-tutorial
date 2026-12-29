---
id: "8.2"
title: "Wiele rdzeni"
difficulty: "advanced"
section: "08-production"
prerequisites:
  - "Logi, monitoring i zamykanie"
---

# 8.2 Wiele rdzeni *(opcjonalny)*

## Informacje o module

- **Poziom trudności:** advanced
- **Wymagania wstępne:** [Logi, monitoring i zamykanie](01-logi-zamykanie.md)
- **Cele nauki:**
  1. Rozumieć, kiedy jeden isolate przestaje wystarczać, i sprawdzać to pomiarem, a nie przeczuciem
  2. Uruchomić kilka isolate'ów na jednym porcie (`shared: true`)
  3. Wskazać, co w serwerze z tej części psuje się przy wielu isolate'ach, i dlaczego
  4. Wybierać między `Isolate.run` dla ciężkich obliczeń, wieloma isolate'ami i wieloma procesami

Serwer działa na maszynie z ośmioma rdzeniami, a monitor procesora pokazuje, że pod obciążeniem pracuje głównie jeden. Odruch podpowiada, żeby uruchomić więcej isolate'ów i mieć sprawę z głowy, tym bardziej że sam port to jeden parametr. Po takiej zmianie testy nadal przechodzą, pojedyncze żądania działają, a kłopoty są dziwne: Ala przestaje dostawać część powiadomień o zmianach, a limit prób logowania przepuszcza kilka razy więcej, niż powinien. Przyczyna leży w tym, że isolate'y nie dzielą pamięci i każdy ma własny, niepełny obraz świata.

Zanim więc cokolwiek przebudujesz, trzeba wiedzieć, czy jeden isolate naprawdę jest wąskim gardłem, a jeśli tak, to co z dotychczasowego kodu zakłada, że jest sam. W tym module mierzysz serwer pod obciążeniem, uruchamiasz go w kilku isolate'ach, przechodzisz przez to, co się wtedy psuje, i porównujesz trzy drogi skalowania razem z ich kosztami. Wniosek dla tablicy zadań może cię zaskoczyć, bo nie brzmi „użyj wszystkich rdzeni”.

---

## 1. Jeden isolate to nie jeden klient naraz

Program w Darcie działa w isolate'cie: wątku z własną pamięcią i pętlą zdarzeń (moduł 0.1). Serwer z tej części ma jeden isolate, a mimo to obsługuje wiele połączeń jednocześnie. Gdy czeka na sieć, pętla zdarzeń zajmuje się innymi żądaniami. Ograniczeniem jest czas, przez który żądanie **zajmuje isolate**: kod, który liczy, blokuje wszystkich. Tak samo działają zapytania do SQLite, bo pakiet `sqlite3` wykonuje je synchronicznie (moduł 3.5).

Najdroższe obliczenie w serwerze, Argon2id przy logowaniu (około 100 ms), od modułu 4.2 działa w `Isolate.run`. Każde haszowanie dostaje osobny isolate na osobnym rdzeniu, a isolate główny w tym czasie obsługuje inne żądania. To najmniej inwazyjny sposób na wykorzystanie wielu rdzeni: **przenieść ciężką pracę, a stan zostawić w jednym miejscu**.

Co z resztą? Zanim cokolwiek zmienimy, zmierzmy.

### Co zbudujemy

Moduł jest eksperymentem: kod serwera się nie zmienia, dochodzą dwa narzędzia w `tool/`.

1. **Generator obciążenia** `tool/load.dart` (sekcja 2): mierzy, ile żądań na sekundę obsługuje serwer w jednym isolate'cie.
2. **Serwer na wielu isolate'ach** `tool/multicore.dart` (sekcja 3): ten sam `buildHandler` uruchomiony w kilku isolate'ach na jednym porcie, z pomiarem zysku.
3. **Przegląd kosztów** (sekcje 4–5): co w naszym serwerze przestaje działać, gdy isolate'ów jest kilka, i jak wybrać między dostępnymi podejściami.

## 2. Pomiar

Prosty generator obciążenia: N klientów, każdy wysyła kolejne żądanie po zakończeniu poprzedniego. Na końcu wypisuje liczbę żądań na sekundę i czasy odpowiedzi: medianę (p50) i 99. percentyl (p99), czyli czas, którego nie przekracza 99% żądań.

```dart nocheck
// Plik: packages/taskboard_server/tool/load.dart
import 'dart:io';

/// Prosty generator obciążenia: [concurrency] klientów przez [seconds]
/// sekund wysyła `GET` pod adres, każdy po zakończeniu poprzedniego.
///
/// ```
/// dart run tool/load.dart <adres> [współbieżność] [sekundy] [token]
/// ```
Future<void> main(List<String> args) async {
  if (args.isEmpty) {
    stderr.writeln('Użycie: dart run tool/load.dart <adres> [32] [5] [token]');
    exitCode = 64;
    return;
  }
  final url = Uri.parse(args[0]);
  final concurrency = args.length > 1 ? int.parse(args[1]) : 32;
  final duration = Duration(seconds: args.length > 2 ? int.parse(args[2]) : 5);
  final token = args.length > 3 ? args[3] : null;

  final client = HttpClient()..maxConnectionsPerHost = concurrency;
  final latencies = <int>[]; // mikrosekundy
  var errors = 0;
  final deadline = DateTime.now().add(duration);

  Future<void> worker() async {
    while (DateTime.now().isBefore(deadline)) {
      final stopwatch = Stopwatch()..start();
      try {
        final request = await client.getUrl(url);
        if (token != null) {
          request.headers.set('authorization', 'Bearer $token');
        }
        final response = await request.close();
        await response.drain<void>();
        if (response.statusCode == 200) {
          latencies.add(stopwatch.elapsedMicroseconds);
        } else {
          errors++;
        }
      } on IOException {
        errors++;
      }
    }
  }

  final total = Stopwatch()..start();
  await Future.wait([for (var i = 0; i < concurrency; i++) worker()]);
  total.stop();
  client.close(force: true);

  latencies.sort();
  String ms(double q) => latencies.isEmpty
      ? '-'
      : (latencies[(q * (latencies.length - 1)).round()] / 1000)
            .toStringAsFixed(1);
  final perSecond = latencies.length / (total.elapsedMilliseconds / 1000);
  print(
    '${perSecond.round()} żądań/s  p50 ${ms(0.5)} ms  p99 ${ms(0.99)} ms  '
    'błędów: $errors',
  );
}
```

Pomiar na serwerze `bin/server.dart` z dwoma ustawieniami, bez których mierzylibyśmy coś innego niż serwer:

- `RATE_LIMIT=0`: inaczej limit 300 żądań na minutę z jednego adresu (moduł 4.6) zwracałby `429` po pierwszych 300,
- `LOG_LEVEL=warning`: inaczej każde żądanie to linia w logu, a jej zapis kosztuje.

Projekt ma 100 zadań. 32 klientów przez 5 sekund (wyniki z 14-rdzeniowego komputera, u ciebie będą inne):

```
=== bin/server.dart (1 isolate)
  /health:        16662 żądań/s  p50 1.8 ms  p99 4.6 ms  błędów: 0
  lista 100 zadań: 1569 żądań/s  p50 20.1 ms  p99 23.4 ms  błędów: 0
```

`/health` to minimalny koszt żądania: routing, middleware, mały JSON. Lista 100 zadań jest dziesięć razy wolniejsza: zapytanie SQL, budowanie 100 obiektów `Task`, `jsonEncode`, a do tego skrót SHA-256 całej odpowiedzi w `conditionalGet` (moduł 2.1). Wszystko to praca procesora w jednym isolate'cie.

Te liczby mają ograniczenia. Generator działa na tym samym komputerze co serwer, więc zabiera mu część procesora i nie widzi opóźnień sieci. Każdy klient czeka też na odpowiedź, zanim wyśle następne żądanie, więc gdy serwer zwalnia, dostaje mniej żądań. Prawdziwi użytkownicy tak nie robią i pod przeciążeniem czasy odpowiedzi byłyby gorsze. Wyniki nadają się do porównywania wariantów, a nie do wyliczenia, ilu użytkowników obsłuży serwer.

Czy to dużo, czy mało? 1569 żądań/s przez całą dobę to ponad 135 milionów. Ruch nie rozkłada się równo, więc liczy się godzina szczytu, ale aplikacja z listą zadań dla kilku tysięcy użytkowników i tak jest daleko od tej granicy. Jeśli serwer jest wolny, przyczyna zwykle leży gdzie indziej: brakujący indeks (moduł 3.5), zapytanie w pętli, zbyt duże odpowiedzi.

## 3. Kilka isolate'ów na jednym porcie

`HttpServer.bind` (a za nim `shelf_io.serve`) ma parametr `shared`. Jeśli kilka isolate'ów otworzy ten sam port z `shared: true`, przychodzące połączenia są rozdzielane między nie. Isolate'y mogą pracować na różnych rdzeniach, więc obsługują żądania równolegle.

Gniazdo współdzielą tylko isolate'y **jednego procesu**. Drugi proces, który spróbuje otworzyć ten sam port, dostanie błąd `Address already in use`, także z `shared: true`. Do podziału ruchu między procesy potrzebny jest równoważnik obciążenia.

Eksperyment: każdy isolate buduje cały serwer od nowa, z własnym połączeniem z bazą. Isolate główny też obsługuje żądania, a przy okazji trzyma program przy życiu: gdy kończy się isolate główny, kończy się cały program, razem z isolate'ami potomnymi.

Plik ma dwie funkcje:

- **`main`** czyta konfigurację, raz wykonuje migracje, uruchamia `ISOLATES - 1` isolate'ów potomnych przez `Isolate.spawn`, a na końcu sam staje się jednym z serwerów,
- **`_serve`** to uproszczona wersja `bin/server.dart`: otwiera własne połączenie z bazą, składa wszystkie usługi i nasłuchuje na wspólnym porcie z `shared: true`. Nie ma tu zamykania z modułu 8.1, limitu żądań ani wysyłki powiadomień w tle. Dlaczego te dwa ostatnie przy wielu isolate'ach przeszkadzają, wyjaśnia sekcja 4.

```dart nocheck
// Plik: packages/taskboard_server/tool/multicore.dart
import 'dart:io';
import 'dart:isolate';

import 'package:shelf/shelf_io.dart' as shelf_io;
import 'package:taskboard_server/taskboard_server.dart';

/// EKSPERYMENT (moduł 8.2), nie do produkcji: N isolate'ów obsługuje ten
/// sam port (`shared: true`), każdy z własnym połączeniem z bazą
/// i WŁASNYM stanem w pamięci (kanał na żywo, limity, sesje WebSocket).
///
///   ISOLATES=4 dart run tool/multicore.dart
Future<void> main() async {
  final environment = Platform.environment;
  final config = ServerConfig.fromEnvironment(environment);
  final count = int.parse(environment['ISOLATES'] ?? '4');
  // Migracje raz, przed startem isolate'ów: równoległe wykonanie tych samych
  // kroków przez kilka połączeń skończyłoby się błędem.
  final setup = openDatabase(config.databasePath);
  migrate(setup);
  setup.close();
  for (var i = 1; i < count; i++) {
    // Do isolate'u wysyłamy mapę zmiennych, a nie ServerConfig: obiekty
    // z zasobami systemu (InternetAddress) nie zawsze da się przesłać.
    await Isolate.spawn(_serve, environment, debugName: 'serwer-$i');
  }
  await _serve(environment); // główny isolate też obsługuje żądania
  print("$count isolate'ów na porcie ${config.port} (Ctrl+C kończy)");
}

Future<void> _serve(Map<String, String> environment) async {
  final config = ServerConfig.fromEnvironment(environment);
  final db = openDatabase(config.databasePath); // osobne połączenie
  final sessions = SessionService(
    db,
    JwtSigner(
      loadOrCreateSecret(config.tokenSecret, '${config.dataDir}/token.secret'),
    ),
  );
  final repository = SqliteRepository(db);
  final handler = buildHandler(
    repository: repository,
    attachments: AttachmentStore(config.dataDir),
    accounts: AccountService(
      db,
      hasher: PasswordHasher(),
      mailer: FileMailer('${config.dataDir}/outbox'),
      publicUrl: config.publicUrl,
    ),
    sessions: sessions,
    live: LiveHub(repository, sessions, EventLog(db)),
    rateLimiter: null, // limit w pamięci byłby osobny w każdym izolacie
    idempotencyDb: db,
    devices: DeviceStore(db),
    notifications: NotificationOutbox(db),
    logger: Logger.silent(),
  );
  // `shared: true`: kilka isolate'ów może nasłuchiwać na tym samym porcie,
  // a system rozdziela między nie przychodzące połączenia.
  await shelf_io.serve(handler, config.host, config.port, shared: true);
}
```

```
=== tool/multicore.dart (ISOLATES=4)
  /health:        36634 żądań/s  p50 0.8 ms  p99 2.1 ms  błędów: 0
  lista 100 zadań: 5266 żądań/s  p50 6.3 ms  p99 8.3 ms  błędów: 0
=== tool/multicore.dart (ISOLATES=8)
  /health:        33755 żądań/s  p50 0.9 ms  p99 2.4 ms  błędów: 0
  lista 100 zadań: 7599 żądań/s  p50 4.0 ms  p99 7.5 ms  błędów: 0
```

Lista zadań przyspieszyła 3,4 raza przy 4 isolate'ach i 4,8 raza przy 8. `/health` przestaje rosnąć powyżej 4 isolate'ów, bo granicą staje się sam generator obciążenia, który działa w jednym isolate'cie. Odczyty z SQLite w trybie WAL nie blokują się nawzajem, więc tu podział działa dobrze.

## 4. Co się psuje

Isolate'y **nie dzielą pamięci**. Każdy ma własne kopie wszystkich obiektów, które serwer trzyma w pamięci. W naszym serwerze to:

| Element | Gdzie żyje | Skutek przy N isolate'ach |
|---------|-----------|-------------------------|
| `LiveHub` (moduł 5.3) | lista połączeń WebSocket i SSE | Zmiana z isolate'u A trafia tylko do klientów połączonych z A. |
| `TokenBuckets` (moduł 4.6) | liczniki żądań na adres | Limit 300/min staje się w praktyce limitem do 300·N/min. |
| `LoginThrottle` (moduł 4.2) | nieudane logowania na konto i adres | N razy więcej prób zgadywania hasła przed blokadą. |
| `NotificationDispatcher` (moduł 6.4) | wysyłka w tle | N dyspozytorów wybiera z kolejki te same wiersze i wysyła je N razy. |
| `idempotency` (moduł 6.3) | rezerwacja klucza: `SELECT`, potem `INSERT` | Dwa isolate'y mogą jednocześnie nie znaleźć klucza i oba wykonać operację. |
| `migrate` (moduł 3.2) | przy starcie | N isolate'ów wykonujących migracje naraz to błędy. |

Pierwszy punkt widać od razu. Ala obserwuje projekt (połączenie trafiło do jednego z 4 isolate'ów), a Olek dodaje 8 zadań:

```
Obserwuję projekt 1 (ostatnie zdarzenie: 100)
#107 created zadanie 107: Na żywo 7 [ ]
```

Dotarła jedna zmiana z ośmiu: ta, którą obsłużył ten sam isolate, z którym połączyła się Ala. Reszta trafiła do centrów w innych isolate'ach, gdzie nikt jej nie słuchał. Nadrabianie z modułu 5.4 dostarczyłoby brakujące zdarzenia dopiero przy ponownym połączeniu.

```mermaid
flowchart LR
    O["Olek: POST zadania"] --> OS{"wspólny port:<br/>podział połączeń"}
    A["Ala: WebSocket"] --> OS
    OS -->|"połączenie Ali"| I1["isolate 1<br/>LiveHub 1: zna Alę"]
    OS -->|"żądanie Olka"| I2["isolate 2<br/>LiveHub 2: pusty"]
    I2 -->|"zapis zdarzenia"| DB["wspólna baza SQLite"]
    I2 -. "publish: brak odbiorców" .-> X["zdarzenie nie trafia do Ali"]
```

Zdarzenie jest zapisane w bazie, więc nie ginie. Nie ma jednak nikogo, kto powiedziałby isolate'owi 1, że powinien je wysłać Ali.

Ostatnie dwa wiersze tabeli wynikają z tego samego założenia, które przewijało się przez całą tę część: **jedno połączenie z bazą i synchroniczne SQLite** oznaczały, że kod bez `await` między odczytem a zapisem wykonuje się w całości, zanim ktokolwiek inny dostanie głos (moduły 3.3, 5.4, 6.3). Przy kilku połączeniach to już nie zachodzi: dwa isolate'y mogą wykonać swoje `SELECT` jednocześnie. Atomowość zapewnia wtedy tylko baza: transakcja (`BEGIN IMMEDIATE`), `INSERT ... ON CONFLICT DO NOTHING` ze sprawdzeniem liczby zmienionych wierszy albo `UPDATE ... WHERE` z warunkiem, który może spełnić tylko jeden.

> **Pułapka:** SQLite przyjmuje zapisy **po kolei**, bez względu na liczbę połączeń. Gdy jedno połączenie pisze, drugie czeka do `busy_timeout` (5 s, moduł 3.1), a potem dostaje `SQLITE_BUSY`. Wiele isolate'ów przyspiesza odczyty, ale nie zapisy. Serwer, którego wąskim gardłem są zapisy, potrzebuje innej bazy, a nie więcej isolate'ów.

## 5. Jak wybierać

| Podejście | Kiedy | Koszt |
|-----------|-------|-------|
| **Jeden isolate + `Isolate.run`** dla ciężkich obliczeń | domyślny wybór na początek | Mały: stan zostaje w jednym miejscu, ale liczbę jednoczesnych obliczeń trzeba ograniczyć samemu (moduł 4.2). |
| **Wiele isolate'ów**, stan współdzielony przez isolate koordynujący | jeden mocny serwer, odczyty ograniczone procesorem | Komunikacja przez `SendPort`: kanał na żywo, limity i zadania w tle muszą przejść przez koordynatora. |
| **Wiele procesów** (albo maszyn) za równoważnikiem obciążenia | wysoka dostępność, wiele maszyn | Stan na zewnątrz: baza sieciowa (PostgreSQL), pub/sub (Redis, `LISTEN/NOTIFY`), wspólne limity. |

Nasz serwer zostaje przy pierwszym podejściu. `tool/multicore.dart` to eksperyment, który pokazuje zysk i koszt, a nie wzór do wdrożenia. Trzecie podejście jest naturalnym następnym krokiem przy przejściu na PostgreSQL (moduł 10.1): i tak trzeba wtedy przenieść cały stan w pamięci poza proces.

> **W produkcji:** zanim zwiększysz liczbę isolate'ów, sprawdź, na co idzie czas. Po uruchomieniu `dart run --observe` DevTools pokazują profil procesora: które funkcje zajmują czas w isolate'cie głównym. Często pomaga zapamiętanie wyniku kosztownej operacji albo mniejsza odpowiedź.

---

## Ściągawka

| Zagadnienie | Rozwiązanie | Na co uważać |
|-------------|-------------|--------------|
| Jeden isolate | jeden wątek: pętla zdarzeń obsługuje tysiące połączeń | Ogranicza go czas pracy isolate'u na żądanie (obliczenia, SQLite), nie liczba połączeń. |
| Ciężkie obliczenia | `Isolate.run` (Argon2 od modułu 4.2) | Rozwiązuje problem bez dzielenia stanu. |
| Pomiar | `tool/load.dart`: żądania/s, p50, p99 | Bez `LOG_LEVEL=warning` i `RATE_LIMIT=0` mierzysz log i limit. |
| Wiele isolate'ów | `shelf_io.serve(..., shared: true)` w każdym | Każdy ma **własną** pamięć: osobne zmienne, klasy, połączenia. |
| Stan w pamięci | kanał na żywo, limity, blokady logowania | Przy N isolate'ach działa w 1/N przypadków albo N razy luźniej. |
| SQLite | osobne połączenie w każdym isolate'cie, WAL, `busy_timeout` | Zapisy i tak idą po kolei; atomowość tylko w transakcji. |
| Zadania w tle | dyspozytor powiadomień N razy = wysyłka N razy | Rezerwacja wierszy albo jeden isolate do zadań w tle. |

---

## Podsumowanie

- Jeden isolate obsługuje wiele połączeń; ogranicza go czas pracy na żądanie, a nie liczba klientów.
- Najpierw pomiar: żądania/s oraz p50 i p99, bez logowania każdego żądania i bez limitów.
- Ciężkie obliczenia (Argon2) przenosi `Isolate.run`, bez zmiany architektury.
- `shared: true` pozwala kilku isolate'om obsługiwać ten sam port i przyspiesza odczyty: w naszym pomiarze 3,4 raza przy 4 isolate'ach i 4,8 raza przy 8.
- Isolate'y nie dzielą pamięci: kanał na żywo, limity, blokady logowania i zadania w tle trzeba wtedy przebudować, a atomowość zapewnia tylko baza.

---

## Ćwiczenia

### Ćwiczenie 1: Limity przy wielu isolate'ach (Przewidź wynik)

Serwer z `tool/multicore.dart` (4 isolate'y), ale z włączonym `TokenBuckets` (300 żądań na minutę na adres) w każdym isolate'cie. Klient z jednego adresu wysyła 1000 żądań w ciągu kilku sekund, każde nowym połączeniem. Ile z nich dostanie `429`? A ile, gdyby klient wysłał wszystkie przez jedno połączenie *keep-alive*?

<details><summary>Odpowiedź</summary>

- Nowe połączenia trafiają do isolate'ów mniej więcej po równo, a każdy isolate ma własne wiadro na 300 żądań. Przejdzie więc około 4 · 300 = 1200, czyli wszystkie 1000. `429` dostanie niewiele żądań albo żadne, zależnie od nierówności podziału.
- Jedno połączenie *keep-alive* trafia do jednego isolate'u na cały czas swojego życia. Przejdzie 300 żądań, a około 700 dostanie `429`, jak przy jednym isolate'cie.
- Ten sam limit działa więc różnie zależnie od tego, jak klient używa połączeń. Dlatego przy wielu isolate'ach albo procesach liczniki trzyma się we wspólnym miejscu (koordynator, Redis) albo w równoważniku obciążenia.

</details>

### Ćwiczenie 2: Licznik odwiedzin (Znajdź błąd)

```dart nocheck
var visits = 0;

Future<void> main() async {
  for (var i = 0; i < 4; i++) {
    await Isolate.spawn((_) => serve(), null);
  }
}

Future<void> serve() async {
  final db = sqlite3.open('stats.db');
  await shelf_io.serve((request) async {
    visits++;
    final row = db.select('SELECT total FROM stats').single;
    db.execute('UPDATE stats SET total = ?', [(row['total'] as int) + 1]);
    return Response.ok('Odwiedzin: $visits / ${(row['total'] as int) + 1}');
  }, 'localhost', 8080, shared: true);
}
```

Wskaż co najmniej cztery problemy.

<details><summary>Odpowiedź</summary>

1. **`visits` jest osobne w każdym isolate'cie:** każdy liczy tylko swoje żądania, a wynik zależy od tego, który isolate trafił się klientowi.
2. **Odczyt i zapis bez transakcji, z kilku połączeń:** dwa isolate'y mogą odczytać `total = 41` jednocześnie i oba zapisać `42`. Rozwiązaniem jest jedno zapytanie: `UPDATE stats SET total = total + 1 RETURNING total`.
3. **Brak `busy_timeout` i WAL:** przy równoległych zapisach połączenia dostaną `SQLITE_BUSY` od razu, zamiast poczekać.
4. **Po `spawn` funkcja `main` się kończy, a isolate główny nie ma nic otwartego.** Program w Darcie kończy się razem z isolate'em głównym, więc isolate'y potomne giną po chwili, a serwer nie przyjmie ani jednego żądania. `tool/multicore.dart` dlatego uruchamia serwer także w isolate'cie głównym. Do tego błąd w isolate'cie potomnym zginąłby bez śladu (brak `onError`, brak logu).
5. **Brak migracji/tworzenia tabeli przed startem isolate'ów:** gdyby każdy isolate zakładał tabelę, robiłyby to naraz.

</details>

### Ćwiczenie 3: Kanał na żywo przez koordynatora (Zadanie)

Zaprojektuj zmiany, dzięki którym `tool/multicore.dart` dostarcza zdarzenia na żywo wszystkim klientom, niezależnie od isolate'u. Wskazówka: `EventLog.append` daje kolejny numer `seq` w bazie, wspólnej dla wszystkich isolate'ów.

<details><summary>Propozycja rozwiązania</summary>

- Isolate główny tworzy `ReceivePort` i przekazuje każdemu isolate'owi `SendPort` koordynatora. Każdy isolate przy starcie odsyła własny `SendPort`.
- `LiveHub.publish` w isolate'cie, który obsłużył zmianę, zapisuje zdarzenie w dzienniku (jak dotąd) i wysyła do koordynatora wiadomość `(projectId, seq)`. Koordynator rozsyła ją do wszystkich isolate'ów.
- Każdy isolate po otrzymaniu `(projectId, seq)` czyta zdarzenie z **własnego** połączenia z bazą (`events.since(projectId, seq - 1, limit: 1)`) i rozsyła je swoim subskrybentom, z kontrolą uprawnień jak w `publish`. Przez porty przesyłamy tylko numery, a dane pochodzą z bazy, więc nie ma problemu z kolejnością ani z obiektami, których nie da się przesłać.
- Alternatywa bez koordynatora: każdy isolate co 100 ms pyta bazę o zdarzenia nowsze niż ostatnie znane. Kodu jest mniej, ale dochodzi opóźnienie i stałe zapytania nawet przy braku zmian.
- Przy wielu procesach rolę koordynatora przejmuje zewnętrzny mechanizm pub/sub, np. `LISTEN/NOTIFY` w PostgreSQL.

</details>

<!-- nawigacja -->

---

**Poprzedni moduł:** [Logi, monitoring i zamykanie](01-logi-zamykanie.md) · **Następny moduł:** [Wdrożenie](03-wdrozenie.md) · [Spis treści](../../README.md#część-3-backend-dla-aplikacji-flutter)
