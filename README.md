# Projekt końcowy z podstaw programowania (C#)

## Gry konsolowe oparte na dylemacie Eutyfrona Platona

## 1. Cel projektu i założenia dydaktyczne

Celem projektu jest stworzenie turowej gry konsolowej w języku **C#** z wykorzystaniem **programowania proceduralnego** (bez definiowania własnych klas, struktur `struct`, rekordów i bez użycia LINQ).

Wszystkie warianty łączy ta sama oś filozoficzna i mechaniczna — **dylemat Eutyfrona Platona**:

> *Czy coś jest słuszne, dobre lub ważne dlatego, że tak postanawia autorytet (bogowie, redakcja, moduły AI, frakcje, mistrzowie), czy też autorytet powinien to popierać dlatego, że ma ono niezależną, obiektywną wartość?*

W trakcie gry student modeluje to napięcie w kodzie poprzez:

* **Macierz ocen autorytetów** (tablica dwuwymiarowa `bool[,]`),
* **Niezależną cechę obiektywną** (tablica jednowymiarowa `bool[]`),
* **Przełączalną regułę rozstrzygania** (3 tryby definicji: jednomyślność autorytetów, większość głosów, kryterium niezależne),
* **Trzy zasady równowagi**, które muszą być spełnione na koniec każdej tury,
* **Losowe zdarzenia turowe** (`Random`), wymuszające adaptację strategii gracza.

### Wymagany zakres narzędzi języka C#

* Zmienne, stałe (`const`) i typy podstawowe (`int`, `bool`, `string`).
* Tablice jednowymiarowe (`string[]`, `bool[]`) oraz dwuwymiarowe (`bool[,]`).
* Instrukcje sterujące (`if / else`, `switch`) oraz pętle (`for`, `while`).
* Podział logiki na metody statyczne (`static`), z wyraźnym rozdzieleniem obliczeń od wypisywania w konsoli.
* Obowiązkowe użycie generatora liczb losowych (`Random.Shared` lub jedna instancja `Random` przekazywana parametrem — **bez** tworzenia `new Random()` wewnątrz pętli).
* Bezpieczne wczytywanie danych od użytkownika (`int.TryParse` oraz walidacja zakresów).

### Wymagania dotyczące czystości kodu (C#)

Kod oceniany jest nie tylko pod kątem działania, lecz także jakości inżynierskiej:

* **Konwencje nazewnicze C#:** `PascalCase` dla nazw metod i stałych, `camelCase` dla zmiennych lokalnych i parametrów, spójny język nazewnictwa (polski albo angielski — nie mieszamy obu).
* **Brak „magicznych liczb”:** Do iteracji po tablicach należy używać `.Length`, `.GetLength(0)` i `.GetLength(1)`, a koszty akcji lub progi zapisać jako stałe `const`.
* **Brak redundancji i śmieci:** Powtarzalna logika wydzielona do osobnych funkcji, brak nieużywanych zmiennych i zbędnych ostrzeżeń kompilatora.
* **Czytelne formatowanie:** Konsekwentne wcięcia i układ klamer (np. `Ctrl+K, Ctrl+D` lub `dotnet format`).

---

## 2. Wspólny szkielet rozgrywki i kontrakt zdarzeń

Niezależnie od wybranego scenariusza gra działa według wspólnego cyklu:

1. **Inicjalizacja:** Utworzenie tablic nazw, początkowej macierzy głosów oraz tablicy cech niezależnych. Ustawienie zasobów początkowych (stabilność/reputacja = `3`, punkty wpływu na turę = `2`, początkowy tryb definicji = `1`).
2. **Początek tury — zdarzenie losowe (obowiązkowe `Random`):**
   * W każdej turze zachodzi dokładnie **1 zdarzenie** losowane z puli **minimum 3 typów**:
     1. *Pojedyncza zmiana zdania:* losowy autorytet zmienia ocenę 1 losowego obiektu (negacja 1 komórki w macierzy `bool[,]`).
     2. *Kryzys podwójny:* zmiana 2 **różnych** komórek w macierzy `bool[,]` w jednej turze (zmusza gracza do wyboru przy budżecie `2` pkt akcji).
     3. *Wstrząs zewnętrzny:* zmiana 1 elementu w tablicy cech niezależnych (`bool[]`) **albo** nagłe wymuszenie zmiany aktywnego trybu definicji na inny.
   * **Zakaz „pustych” zdarzeń:** Zdarzenie musi gwarantować realną zmianę stanu gry (np. nie wolno wylosować dwukrotnie tej samej komórki w kryzysie podwójnym ani „zmienić” trybu na ten sam, który już obowiązuje).
   * Gra wyświetla czytelny komunikat fabularny opisujący, co dokładnie się zmieniło.
3. **Faza decyzji gracza (pętla `while` w ramach tury):**
   * Wyświetlenie czytelnej tabeli stanu wraz z wyliczoną kolumną wynikową i podglądem 3 zasad (`[OK]` / `[BŁĄD]`).
   * Menu akcji:
     1. **Wpływ na autorytet (koszt: 1 pkt)** — zmiana jednej wartości w macierzy `bool[,]` na przeciwną (`!`).
     2. **Zmiana trybu definicji (koszt: 2 pkt)** — przełączenie między trybem `1`, `2` i `3`.
     3. **Zakończenie tury** — przejście do rozliczenia.
4. **Rozliczenie tury:** Wywołanie 3 funkcji kontrolnych. Jeśli choć jedna zwróci `false`, gracz traci `1` punkt stabilności/reputacji (a gra wyraźnie komunikuje, która zasada została złamana).
5. **Koniec gry i 4 zakończenia:**
   * **Przegrana:** stabilność/reputacja spada do `0` przed końcem ostatniej tury.
   * **3 warianty zwycięstwa:** przetrwanie wszystkich tur, z epilogiem uzależnionym od tego, jaki `trybDefinicji` (`1`, `2` lub `3`) obowiązywał na końcu gry.

---

## 3. Warianty tematyczne projektu

Student wybiera **jeden** z poniższych pięciu scenariuszy. Wszystkie mają zbliżony poziom trudności w części bazowej (80 pkt), różnią się jednak detalami warunków logicznych i liczbą elementów w tablicach.

### Wariant 1: „Kronikarz z Aten” *(klasyczny dylemat Eutyfrona)*

* **Rola gracza:** Kronikarz spisujący święte Tablice Prawa w Atenach podczas pięciogodzinnego sporu na Olimpie.
* **Oś dylematu:** Czy czyn jest dobry, bo lubią go bogowie, czy bogowie powinni go lubić, bo jest sprawiedliwy sam w sobie?
* **Czas gry:** 5 godzin (tur), początkowa `stabilnosc = 3`, `punktyPerswazji = 2` na turę.

**Model danych:**
* `string[] bogowie` (3): `Zeus`, `Atena`, `Ares`
* `string[] czyny` (4): np. `Obrona miasta`, `Złamanie przysięgi`, `Pomoc wędrowcowi`, `Zemsta rodowa`
* `bool[,] lubi` (`3x4`) — czy dany bóg popiera dany czyn
* `bool[] sprawiedliwy` (`4`) — niezależna wartość moralna czynu

**Tryby definicji dobra (`CzyCzynDobry`):**
1. **Jednomyślność Panteonu:** czyn jest dobry, gdy lubią go wszyscy 3 bogowie.
2. **Większość na Olimpie:** czyn jest dobry, gdy lubi go co najmniej 2 z 3 bogów.
3. **Niezależna Idea Dobra:** czyn jest dobry, gdy `sprawiedliwy[nrCzynu] == true`.

**3 zasady miasta:**
1. **Zasada Sensu:** co najmniej 1 czyn jest dobry oraz co najmniej 1 czyn jest niedobry.
2. **Zasada Autorytetu:** Zeus (indeks `0`) lubi co najmniej 1 czyn uznany za dobry.
3. **Zasada Sumienia:** żaden czyn z `sprawiedliwy == false` nie może zostać uznany za dobry.

**Przykładowe User Stories:**
* *Jako kronikarz chcę widzieć w tabeli zdanie każdego boga obok niezależnej sprawiedliwości czynów, abym mógł od razu wykryć sprzeczność między wolą Panteonu a sumieniem.*
* *Jako kronikarz chcę móc przełączyć definicję dobra z woli bogów na niezależną Ideę Dobra, aby uratować spójność Tablic, gdy bogowie kłócą się o słuszne czyny.*
* *Jako kronikarz chcę, aby w każdej godzinie losowe zdarzenie z Olimpu zmieniało układ sił, dzięki czemu każda rozgrywka stawia przede mną inny dylemat.*

**Kroki rozwiązania zadania:**
1. **Przygotuj stan gry w `Main`:** Zadeklaruj stałe `const` dla kosztów i limitów, tablice `bogowie`, `czyny`, `lubi` (`3x4`), `sprawiedliwy` (`4`) oraz zmienne `trybDefinicji`, `stabilnosc`, `punktyPerswazji`.
2. **Zaimplementuj dylemat Eutyfrona jako funkcję:** Napisz `static bool CzyCzynDobry(int nrCzynu, int tryb, bool[,] lubi, bool[] sprawiedliwy)`, używając instrukcji `switch` dla 3 kryteriów.
3. **Napisz 3 funkcje sprawdzające zasady miasta:** Zaimplementuj osobne funkcje zwracające `bool` dla Sensu, Autorytetu i Sumienia (pętle `for` z `.Length` / `.GetLength` i wczesnym `return`).
4. **Zaimplementuj generator zdarzeń:** Napisz funkcję `WykonajZdarzenieLosowe(...)` korzystającą z `Random.Shared` i obsługującą min. 3 typy zdarzeń bez pustych tur.
5. **Oddziel wyświetlanie od logiki:** Napisz funkcje `void` drukujące tabelę macierzy z kolumną `Dobry?` oraz raport `[OK]` / `[BŁĄD]` dla każdej zasady.
6. **Zbuduj pętlę 5 godzin i 4 zakończenia:** Obsłuż menu gracza z walidacją `int.TryParse`, rozliczaj `stabilnosc` na końcu każdej godziny i wyświetl właściwy epilog po zakończeniu gry.

**Rozszerzenia domenowe (do wyboru w puli na 4.5 / 5.0):**
* *Rozszerzenie A (10 pkt):* Dodatkowy tryb **kampanii fabularnej** (wybierany w menu startowym obok trybu losowego) — 5 skryptowanych, narastających zdarzeń z opisami.
* *Rozszerzenie B (10 pkt):* **Tryb „Wyroczni”** — funkcja podpowiedzi, która na kopii tablicy `lubi` sprawdza metodą *brute-force*, czy istnieje choć jeden ruch za `1` pkt naprawiający wszystkie 3 zasady.

---

### Wariant 2: „Kurier Prawdy” *(dylemat Eutyfrona w mediach)*

* **Rola gracza:** Sekretarz redakcji składający pierwszą stronę gazety przez 5 dni tygodnia.
* **Oś dylematu:** Czy informacja zasługuje na druk, bo zatwierdziło ją kolegium redakcyjne, czy kolegium powinno ją zatwierdzić, bo potwierdzają ją fakty?
* **Czas gry:** 5 dni (tur), początkowa `reputacja = 3`, `punktyPerswazji = 2` na dzień.

**Model danych:**
* `string[] redakcja` (4): `Naczelny`, `Wydawca`, `Prawnik`, `Reporter`
* `string[] tematy` (4): np. `Afera w ratuszu`, `Plotka o gwiazdach`, `Raport o smogu`, `Wyciek z banku`
* `bool[,] zgoda` (`4x4`) — poparcie redaktorów dla tematów
* `bool[] potwierdzone` (`4`) — czy temat ma twarde dowody

**Tryby polityki wydawniczej (`CzyDoDruku`):**
1. **Jednomyślność kolegium:** 4 z 4 redaktorów jest za.
2. **Większość redakcyjna:** co najmniej 3 z 4 redaktorów jest za.
3. **Czyste fakty:** temat idzie do druku, gdy `potwierdzone[nrTematu] == true`.

**3 zasady wydania:**
1. **Zasada Okładki:** co najmniej 1 temat musi trafić do druku.
2. **Zasada Bezpieczeństwa Prawnego:** każdy drukowany temat musi być potwierdzony faktami LUB mieć zgodę Prawnika (indeks `2`), czyli `potwierdzone[t] || zgoda[2, t]`.
3. **Zasada Budżetu:** Wydawca (indeks `1`) popiera co najmniej 1 temat trafiający do druku.

**Przykładowe User Stories:**
* *Jako sekretarz redakcji chcę widzieć poparcie czterech redaktorów obok statusu potwierdzenia faktów, abym mógł wyłapać temat ryzykowny prawnie przed zamknięciem wydania.*
* *Jako sekretarz redakcji chcę móc zmienić politykę doboru okładki z głosowania redakcji na czyste fakty, aby uchronić gazetę przed drukowaniem nieprawdy nawet wbrew naciskom.*
* *Jako sekretarz redakcji chcę reagować na losowe wydarzenia dnia (np. telefony nacisku lub nowe dowody), aby każde wydanie wymagało świeżej oceny sytuacji.*

**Kroki rozwiązania zadania:**
1. **Zdefiniuj model redakcji:** Utwórz tablice `redakcja` (`4`), `tematy` (`4`), `zgoda` (`4x4`) oraz `potwierdzone` (`4`).
2. **Zaimplementuj liczenie głosów i regułę druku:** Napisz pomocniczą funkcję `PoliczGlosy(bool[,] zgoda, int nrTematu)` oraz `CzyDoDruku(...)` obsługującą 3 tryby.
3. **Napisz 3 funkcje kontrolne wydania:** Zaimplementuj `CzyJestCoDrukowac`, `CzyBezpiecznePrawnie` (z warunkiem alternatywy `||`) oraz `CzyBudzetSieSpina`.
4. **Dodaj losowe zdarzenia dnia:** Stwórz funkcję opartą na `Random.Shared` z min. 3 typami zdarzeń (zmiana zdania 1 osoby, kryzys 2 osób, zmiana statusu `potwierdzone`).
5. **Obsłuż dzień roboczy i walidację:** W pętli 5 dni pozwól graczowi wydawać punkty perswazji na zmianę zdania redaktora lub zmianę polityki; zabezpiecz wejście przed literami i błędnymi indeksami.
6. **Zaimplementuj licznik reputacji i epilogi:** Błąd w dowolnej funkcji kontrolnej na końcu dnia obniża `reputacja` o `1`. Po 5 dniach wyświetl profil gazety zgodny z końcową polityką.

**Rozszerzenia domenowe (do wyboru w puli na 4.5 / 5.0):**
* *Rozszerzenie A (10 pkt):* **Symulator „Co jeśli?”** — funkcja przeszukująca w podwójnej pętli kopię tablicy `zgoda` i podpowiadająca pojedynczy ruch naprawiający wszystkie zasady.
* *Rozszerzenie B (10 pkt):* **Mechanizm „Cofnij ruch”** w obrębie tury (kopia zapasowa stanu sprzed akcji) oraz eksport kroniki wszystkich 5 wydań do pliku `.txt` (`File.WriteAllText`).

---

### Wariant 3: „Rdzeń Decyzyjny” *(dylemat Eutyfrona w etyce AI)*

* **Rola gracza:** Operator bezpieczeństwa nadzorujący rdzeń AI na stacji orbitalnej przez 6 cykli awarii.
* **Oś dylematu:** Czy procedura ratunkowa jest słuszna, bo przegłosowały ją moduły AI, czy moduły powinny ją wybrać, bo obiektywnie jest bezpieczna i pilna?
* **Czas gry:** 6 cykli (tur), początkowa `integralnosc = 3`, `uprawnienia = 2` na cykl.

**Model danych:**
* `string[] moduly` (3): `Logika`, `Ekonomia`, `Ochrona`
* `string[] procedury` (4): np. `Odcięcie sekcji B`, `Zrzut chłodziwa`, `Restart reaktora`, `Ewakuacja kapsuł`
* `bool[,] akceptuje` (`3x4`) — zgoda modułów AI na uruchomienie procedur
* `bool[] bezpieczna` (`4`) — czy procedura nie zagraża życiu załogi
* `bool[] pilna` (`4`) — czy procedura jest krytyczna w obecnym cyklu

**Tryby protokołu rdzenia (`CzyUruchomic`):**
1. **Zgodność Rdzenia:** wszystkie 3 moduły akceptują procedurę.
2. **Większość Modułów:** co najmniej 2 z 3 modułów akceptują procedurę.
3. **Protokół Asimova:** procedura uruchamia się wyłącznie, gdy `bezpieczna[nrProc] && pilna[nrProc]`.

**3 zasady bezpieczeństwa stacji:**
1. **Zasada Reakcji:** uruchomiono co najmniej 1 procedurę oznaczoną jako `pilna == true`.
2. **Pierwsze Prawo:** żadna uruchomiona procedura nie może mieć `bezpieczna == false`.
3. **Zasada Spójności Logiki:** moduł `Logika` (indeks `0`) akceptuje co najmniej 1 uruchomioną procedurę.

**Przykładowe User Stories:**
* *Jako operator bezpieczeństwa chcę widzieć na jednym ekranie decyzje modułów AI oraz niezależne flagi bezpieczeństwa i pilności, abym mógł powstrzymać niebezpieczną procedurę przegłosowaną przez rdzeń.*
* *Jako operator bezpieczeństwa chcę przełączać system między głosowaniem modułów a sztywnym Protokołem Asimova, aby wymusić ratowanie załogi bez czekania na zgodę zbuntowanych podsystemów.*
* *Jako operator bezpieczeństwa chcę widzieć skutki losowych awarii stacji na starcie cyklu, aby reagować na sytuacje, gdy wcześniej bezpieczna procedura staje się groźna.*

**Kroki rozwiązania zadania:**
1. **Przygotuj dane stacji orbitalnej:** Zadeklaruj `moduly` (`3`), `procedury` (`4`), `akceptuje` (`3x4`) oraz dwie tablice cech niezależnych: `bezpieczna` (`4`) i `pilna` (`4`).
2. **Zbuduj funkcję decyzyjną rdzenia:** Napisz `CzyUruchomic(...)` łączącą w trybie 3 obie tablice cech operatorem koniunkcji `&&`.
3. **Zaimplementuj 3 zasady bezpieczeństwa:** Napisz osobne funkcje zwracające `bool` dla Reakcji, Pierwszego Prawa i Spójności Logiki.
4. **Wprowadź losowe zdarzenia cyklu:** Napisz funkcję z `Random.Shared` obsługującą min. 3 typy awarii (błąd 1 modułu, konflikt 2 modułów, zmiana flagi w `bezpieczna` lub `pilna`).
5. **Stwórz panel operatora na 6 cykli:** Zbuduj główną pętlę z tabelą procedur, podglądem zasad i menu akcji (korekta oceny modułu za `1` pkt, przełączenie protokołu za `2` pkt, zatwierdzenie cyklu) z pełną walidacją wejścia.
6. **Rozlicz integralność i raport końcowy:** Złamanie choć jednej zasady zmniejsza `integralnosc` o `1`. Po 6 cyklach (lub spadku do `0`) wypisz raport z misji odpowiadający finałowemu protokołowi.

**Rozszerzenia domenowe (do wyboru w puli na 4.5 / 5.0):**
* *Rozszerzenie A (10 pkt):* **Głosowanie ważone** (`int[] wagi` o wartościach `1..3` dla modułów) oraz nowa akcja w menu pozwalająca przekalibrować wagę wybranego modułu.
* *Rozszerzenie B (10 pkt):* **Tryb „Czarnej Skrzynki”** (osobna opcja w menu głównym) — gra losuje i ukrywa przed graczem aktywny protokół; gracz ma 3 tury testów na tablicy `akceptuje` i musi wydedukować, która zasada rządzi rdzeniem.

---

### Wariant 4: „Kopuła Mars-4” *(dylemat Eutyfrona w polityce kolonii)*

* **Rola gracza:** Koordynator Rady Kolonii marsjańskiej podczas 5-dniowej burzy piaskowej.
* **Oś dylematu:** Czy dekret jest właściwy, bo poparła go Rada frakcji, czy Rada musi podporządkować się temu, co jest obiektywnie wykonalne technicznie?
* **Czas gry:** 5 dni (tur), początkowa `stabilnoscKopuly = 3`, `punktyWplywu = 2` na dzień.

**Model danych:**
* `string[] frakcje` (4): `Inżynierowie`, `Biolodzy`, `Górnicy`, `Osadnicy`
* `string[] dekrety` (4): np. `Racjonowanie wody`, `Wyłączenie szklarni`, `Naprawa paneli`, `Zamknięcie śluz`
* `bool[,] glosujeZa` (`4x4`) — głosy frakcji za dekretami
* `bool[] wykonalny` (`4`) — niezależna wykonalność techniczna dekretu

**Tryby uchwalania prawa (`CzyUchwalony`):**
1. **Konsensus Rady:** wszystkie 4 frakcje głosują za.
2. **Większość kwalifikowana:** co najmniej 3 z 4 frakcji głosują za.
3. **Stan Wyjątkowy:** dekret wchodzi w życie automatycznie, gdy `wykonalny[nrDekretu] == true`.

**3 zasady przetrwania kolonii:**
1. **Zasada Mocy Przerobowych:** liczba uchwalonych dekretów w danym dniu musi wynosić dokładnie `1` albo `2` (nie `0`, nie `3`, nie `4`).
2. **Zasada Fizyki:** żaden uchwalony dekret nie może mieć `wykonalny == false`.
3. **Zasada Zasilania:** `Inżynierowie` (indeks `0`) głosują za co najmniej 1 uchwalonym dekretem.

**Przykładowe User Stories:**
* *Jako koordynator Rady chcę widzieć poparcie frakcji oraz wykonalność techniczną każdego dekretu, abym mógł utrzymać liczbę ustaw w bezpiecznym przedziale od 1 do 2 dziennie.*
* *Jako koordynator Rady chcę móc ogłosić Stan Wyjątkowy albo wrócić do głosowania frakcji, aby w razie kryzysu obejść spory polityczne, a przy nadmiarze wykonalnych dekretów znów ograniczyć ich liczbę.*
* *Jako koordynator Rady chcę widzieć bieżącą liczbę aktywnych dekretów po każdym losowym zdarzeniu burzy, aby nie przeciążyć załogi.*

**Kroki rozwiązania zadania:**
1. **Zadeklaruj strukturę kolonii:** Przygotuj tablice `frakcje` (`4`), `dekrety` (`4`), `glosujeZa` (`4x4`) oraz `wykonalny` (`4`).
2. **Napisz funkcję uchwalania dekretów:** Stwórz `CzyUchwalony(...)` obsługującą Konsensus, Większość kwalifikowaną oraz Stan Wyjątkowy.
3. **Zaimplementuj licznik i 3 zasady przetrwania:** Napisz funkcję `PoliczUchwalone(...)`, a następnie funkcje sprawdzające Moce Przerobowe (`liczba >= 1 && liczba <= 2`), Fizykę oraz Zasilanie.
4. **Przygotuj losowe zdarzenia burzy:** Zaprojektuj funkcję z `Random.Shared` (min. 3 typy zdarzeń: zmiana 1 głosu, spór 2 frakcji, zmiana wykonalności technicznej dekretu).
5. **Zbuduj pętlę 5 dni Rady:** Wyświetlaj tabelę głosów, licznik aktywnych dekretów i status zasad; obsłuż przekonywanie frakcji (`1` pkt) i zmianę trybu (`2` pkt) z walidacją danych.
6. **Dodaj licznik stabilności i epilogi:** Błąd w rozliczeniu dnia odejmuje `1` ze `stabilnoscKopuly`. Po 5 dniach wyświetl podsumowanie ustroju, w jakim kolonia przetrwała burzę.

**Rozszerzenia domenowe (do wyboru w puli na 4.5 / 5.0):**
* *Rozszerzenie A (10 pkt):* **Macierz sojuszy i animozji** (`int[,] relacjeFrakcji` o wartościach `1` = sojusznik, `-1` = rywal, `0` = neutralny), która propaguje zmianę głosu jednej frakcji na jej sojuszników i rywali.
* *Rozszerzenie B (10 pkt):* **Wczytywanie konfiguracji kolonii z pliku CSV** (`File.ReadAllLines`, `string.Split(';')`) wraz z obsługą błędów formatu lub braku pliku.

---

### Wariant 5: „Kongres Alchemików” *(dylemat Eutyfrona w nauce)*

* **Rola gracza:** Skryba Wielkiego Kongresu spisujący Kanon Wiedzy podczas 5 sesji naukowych.
* **Oś dylematu:** Czy teza należy do Kanonu wiedzy, bo uznają ją Mistrzowie, czy Mistrzowie powinni ją uznać, bo dowiodły jej eksperymenty?
* **Czas gry:** 5 sesji (tur), początkowa `reputacjaAkademii = 3`, `punktyArgumentacji = 2` na sesję.

**Model danych:**
* `string[] mistrzowie` (3): `Mistrz Ognia`, `Mistrz Metalu`, `Mistrz Eteru`
* `string[] tezy` (4):
  * `0`: `Destylacja rtęci`
  * `1`: `Wieczny ogień` *(wyklucza się z tezą 3)*
  * `2`: `Krystalizacja soli`
  * `3`: `Zimna transmutacja` *(wyklucza się z tezą 1)*
* `bool[,] uznaje` (`3x4`) — czy dany Mistrz uznaje tezę
* `bool[] udowodniona` (`4`) — wynik niezależnego eksperymentu

**Tryby wpisu do Kanonu (`CzyWKanonie`):**
1. **Dogmat Konklawe:** wszyscy 3 Mistrzowie uznają tezę.
2. **Głos Akademii:** co najmniej 2 z 3 Mistrzów uznaje tezę.
3. **Czysty Empiryzm:** teza trafia do Kanonu, gdy `udowodniona[nrTezy] == true`.

**3 zasady Kanonu:**
1. **Zasada Postępu:** co najmniej 1 teza musi znajdować się w Kanonie.
2. **Zasada Niesprzeczności:** teza `1` (`Wieczny ogień`) oraz teza `3` (`Zimna transmutacja`) nie mogą znajdować się w Kanonie jednocześnie (`!(teza1 && teza3)`).
3. **Zasada Empirii:** co najmniej połowa tez wpisanych do Kanonu musi mieć `udowodniona == true` (uwaga na dzielenie całkowite — zalecany warunek: `ileUdowodnionychWKanonie * 2 >= ileWKanonie`).

**Przykładowe User Stories:**
* *Jako skryba Kongresu chcę widzieć przy każdej tezie zdanie Mistrzów, wynik eksperymentu oraz oznaczenie tez wykluczających się, abym mógł zapobiec wpisaniu sprzecznych praw do Wielkiego Kanonu.*
* *Jako skryba Kongresu chcę móc przełączyć zasady Kanonu z dogmatu Mistrzów na Czysty Empiryzm, aby oprzeć naukę na doświadczeniach i utrzymać wymagany udział tez udowodnionych.*
* *Jako skryba Kongresu chcę widzieć, ile tez w Kanonie jest popartych eksperymentem, abym mógł ocenić ryzyko naruszenia Zasady Empirii przed zamknięciem sesji.*

**Kroki rozwiązania zadania:**
1. **Zbuduj tablice Kongresu:** Zadeklaruj `mistrzowie` (`3`), `tezy` (`4`), `uznaje` (`3x4`) oraz `udowodniona` (`4`).
2. **Zaimplementuj kryterium wpisu do Kanonu:** Napisz funkcję `CzyWKanonie(...)` dla Dogmatu Konklawe, Głosu Akademii oraz Czystego Empiryzmu.
3. **Napisz 3 funkcje weryfikujące Kanon:** Zaimplementuj `SprawdzPostep`, `SprawdzNiesprzecznosc` (dla indeksów `1` i `3`) oraz `SprawdzEmpirie` z warunkiem `ileUdowodnionychWKanonie * 2 >= ileWKanonie`.
4. **Dodaj losowe zdarzenia sesji:** Napisz funkcję z `Random.Shared` (min. 3 typy zdarzeń: zmiana zdania 1 Mistrza, spór 2 Mistrzów, nowy wynik eksperymentu w `udowodniona`).
5. **Zbuduj pętlę 5 sesji i interfejs skryby:** Wyświetlaj czytelną tabelę (z wyraźnym oznaczeniem pary wykluczających się tez) oraz obsługuj akcje gracza (argumentacja z Mistrzem za `1` pkt, zmiana reguły za `2` pkt) z walidacją wejścia.
6. **Dodaj obsługę reputacji i epilogów:** Każda sesja zakończona z błędem odbiera `1` punkt z `reputacjaAkademii`. Po 5 sesjach wyświetl zakończenie odpowiadające zwycięstwu dogmatu, kompromisu lub empiryzmu.

**Rozszerzenia domenowe (do wyboru w puli na 4.5 / 5.0):**
* *Rozszerzenie A (10 pkt):* **Ogólna macierz sprzeczności** (`bool[,] wykluczaSie` o wymiarach `4x4`), sprawdzana zagnieżdżoną pętlą `for` dla wszystkich par tez w Kanonie.
* *Rozszerzenie B (10 pkt):* **Diagnosta Logiczny** — funkcja raportująca dokładną przyczynę błędu (np. konkretną parę sprzecznych tez), liczbę brakujących głosów do naprawy oraz informację, czy graczowi wystarczy punktów akcji w bieżącej turze.

---

## 4. Tabela oceniania (Kryteria i punktacja — 100 pkt)

Projekt podzielony jest na **część bazową (80 pkt — maksymalnie ocena 4.0)** oraz **rozszerzenia na wyższą ocenę (20 pkt — na 4.5 i 5.0)**.

| Obszar | Szczegółowe kryterium | Maks. pkt |
|---|---|---:|
| **1. Model danych (8 pkt)** | Poprawne tablice 1D/2D (`bool[]`, `bool[,]`, `string[]`) i spójny stan początkowy | 4 |
| | Brak „magicznych wymiarów” — konsekwentne użycie `.Length`, `.GetLength(0)`, `.GetLength(1)` oraz stałych `const` | 4 |
| **2. Silnik dylematu (18 pkt)** | Poprawna implementacja 3 trybów definicji (po 3 pkt za tryb) | 9 |
| | Poprawna implementacja 3 zasad równowagi jako osobnych funkcji `bool` z obsługą przypadków brzegowych (po 3 pkt za zasadę) | 9 |
| **3. Zdarzenia i `Random` (10 pkt)** | Poprawne użycie `Random.Shared` lub jednej instancji `Random` (brak `new Random()` w pętli) | 3 |
| | Minimum 3 typy zdarzeń zmieniających 1–2 elementy stanu, gwarancja braku „pustych” tur i czytelny opis zdarzenia | 7 |
| **4. Pętla gry i akcje (14 pkt)** | Pętla 5–6 tur, budżet punktów akcji oraz blokada wydawania punktów poniżej `0` | 5 |
| | Działające akcje (zmiana relacji za 1 pkt, zmiana trybu za 2 pkt, wcześniejsze zakończenie tury) | 5 |
| | Licznik stabilności/reputacji, warunek porażki oraz 4 zróżnicowane zakończenia (porażka + 3 tryby) | 4 |
| **5. Interfejs i walidacja (10 pkt)** | Czytelna tabela stanu świata oraz jasny raport `[OK]` / `[BŁĄD]` dla każdej z 3 zasad | 5 |
| | Pełna odporność na błędne dane wejściowe (`int.TryParse`, walidacja zakresów lub bezpieczne prompty z `Spectre.Console`) | 5 |
| **6. Czystość kodu (20 pkt)** | Krótka i czytelna metoda `Main` oraz wyraźne rozdzielenie funkcji obliczeniowych od wypisywania w konsoli | 8 |
| | Brak zduplikowanych bloków kodu, nieużywanych zmiennych oraz zbędnych ostrzeżeń kompilatora | 6 |
| | Konwencje nazewnicze C# (`PascalCase`/`camelCase`, spójny język) oraz konsekwentne wcięcia i formatowanie | 6 |
| **RAZEM: CZĘŚĆ BAZOWA** | *(maksymalna ocena bez rozszerzeń: 4.0)* | **80** |
| **7. Rozszerzenia (maks. 20 pkt)** | **2 wybrane rozszerzenia po 10 pkt** *(naliczane dopiero po uzyskaniu min. 50/80 pkt z części bazowej)*:<br>• **Rozszerzenie domenowe A** z wybranego scenariusza (10 pkt)<br>• **Rozszerzenie domenowe B** z wybranego scenariusza (10 pkt)<br>• **Rozbudowany interfejs w `Spectre.Console`** — realne użycie `Table`, `Panel`/`Rule`, wyróżnianie konfliktów kolorami oraz `SelectionPrompt` (10 pkt)<br>• **Projekt testów jednostkowych** (xUnit lub NUnit) dla czystych funkcji `static` logiki — min. 8 sensownych testów sprawdzających tryby definicji, 3 zasady i przypadki brzegowe (10 pkt) | **20** |
| **RAZEM** | | **100** |

### Skala ocen i warunki formalne

| Suma punktów | Ocena |
|---:|---|
| 91 – 100 pkt | **5.0 (bdb)** |
| 81 – 90 pkt | **4.5 (db+)** |
| 71 – 80 pkt | **4.0 (db)** |
| 61 – 70 pkt | **3.5 (dst+)** |
| 50 – 60 pkt | **3.0 (dst)** |
| 0 – 49 pkt | **2.0 (ndst)** |

**Warunki konieczne do ocenienia pracy:**
* **Kompilacja:** Projekt, który się nie kompiluje, otrzymuje automatycznie `0` pkt.
* **Zgodność z paradygmatem:** Użycie własnych klas obiektowych lub LINQ w celu obejścia pracy na tablicach i pętlach skutkuje odesłaniem pracy do poprawy.
* **Krótka obrona kodu (3–5 min):** Student uruchamia grę na zajęciach, wyjaśnia działanie wskazanej przez prowadzącego funkcji oraz wprowadza drobną modyfikację na żywo (np. zmianę kosztu akcji lub progu większości). Brak umiejętności wytłumaczenia własnego kodu obniża ocenę do `2.0`.

---

## 5. Wskazówki techniczne przed startem

* **Jedna funkcja do wczytywania liczb:** Zamiast powielać `int.TryParse`, napisz jedną pomocniczą funkcję `static int WczytajLiczbe(string komunikat, int min, int max)` z pętlą `while` i używaj jej w całym programie (chyba że realizujesz rozszerzenie z `SelectionPrompt` w `Spectre.Console`).
* **Poprawne użycie `Random`:** W nowoczesnym C# (.NET 6+) najprościej używać `Random.Shared.Next(...)` — unikniesz wtedy błędu powtarzających się wyników przy wielokrotnym tworzeniu `new Random()`.
* **Testuj przypadki brzegowe:** Sprawdź ręcznie (lub w testach jednostkowych), jak działają Twoje 3 zasady, gdy wszystkie elementy są na `false`, wszystkie są na `true` oraz gdy przełączasz tryb definicji z `1` na `3` i z powrotem.
