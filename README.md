# Projekt końcowy z podstaw programowania (C#)

## Gry konsolowe oparte na dylemacie Eutyfrona Platona

## 1. Cel projektu i założenia dydaktyczne

Celem projektu jest stworzenie turowej gry konsolowej w języku **C#** z wykorzystaniem **programowania proceduralnego** (bez definiowania własnych klas, struktur `struct`, rekordów i bez użycia LINQ).

Wszystkie warianty łączy ta sama oś filozoficzna i mechaniczna — **dylemat Eutyfrona Platona**:

> *Czy coś jest słuszne, dobre lub ważne dlatego, że tak postanawia autorytet (bogowie, redakcja, moduły AI), czy też autorytet powinien to popierać dlatego, że ma ono niezależną, obiektywną wartość?*

W trakcie gry student modeluje to napięcie w kodzie poprzez dwie główne struktury danych:

* **Macierz ocen autorytetów (`bool[,]`)** — przechowuje relację między podmiotami (wiersze) a obiektami (kolumny), np. `lubi`, `zgoda`, `akceptuje`.
* **Tablicę cech niezależnych (`bool[]`)** — przechowuje obiektywną właściwość każdego obiektu, niezależną od opinii autorytetów, np. `sprawiedliwy`, `potwierdzone`, `bezpieczna`.

Dodatkowo gra wykorzystuje:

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

Niezależnie od wybranego wariantu gra działa według wspólnego cyklu:

1. **Inicjalizacja:** Utworzenie tablic nazw (`string[]`), początkowej **macierzy ocen autorytetów (`bool[,]`)** oraz **tablicy cech niezależnych (`bool[]`)**. Ustawienie zasobów początkowych (stabilność/reputacja/integralność = `3`, punkty wpływu na turę = `2`, początkowy tryb definicji = `1`).
2. **Początek tury — zdarzenie losowe (obowiązkowe `Random`):**
   * W każdej turze zachodzi dokładnie **1 zdarzenie** losowane z puli **minimum 3 typów**:
     1. *Pojedyncza zmiana zdania:* losowy autorytet zmienia ocenę 1 losowego obiektu (negacja 1 komórki w **macierzy ocen autorytetów `bool[,]`**).
     2. *Kryzys podwójny:* zmiana 2 **różnych** komórek w **macierzy ocen autorytetów `bool[,]`** w jednej turze (zmusza gracza do wyboru przy budżecie `2` pkt akcji).
     3. *Wstrząs zewnętrzny:* zmiana 1 elementu w **tablicy cech niezależnych `bool[]`** **albo** nagłe wymuszenie zmiany aktywnego trybu definicji (`trybDefinicji`) na inny.
   * **Zakaz „pustych” zdarzeń:** Zdarzenie musi gwarantować realną zmianę stanu gry (np. nie wolno wylosować dwukrotnie tej samej komórki macierzy ocen w kryzysie podwójnym ani „zmienić” trybu na ten sam, który już obowiązuje).
   * Gra wyświetla czytelny komunikat fabularny opisujący, co dokładnie się zmieniło.
3. **Faza decyzji gracza (pętla `while` w ramach tury):**
   * Wyświetlenie czytelnej tabeli stanu wraz z wyliczoną kolumną wynikową i podglądem 3 zasad (`[OK]` / `[BŁĄD]`).
   * Menu akcji:
     1. **Wpływ na autorytet (koszt: 1 pkt)** — zmiana jednej wybranej wartości w **macierzy ocen autorytetów `bool[,]`** na przeciwną (`!`).
     2. **Zmiana trybu definicji (koszt: 2 pkt)** — przełączenie `trybDefinicji` między `1`, `2` i `3`.
     3. **Zakończenie tury** — przejście do rozliczenia.
4. **Rozliczenie tury:** Wywołanie 3 funkcji kontrolnych. Jeśli choć jedna zwróci `false`, gracz traci `1` punkt stabilności/reputacji/integralności (a gra wyraźnie komunikuje, która zasada została złamana).
5. **Koniec gry i 4 zakończenia:**
   * **Przegrana:** licznik stabilności/reputacji/integralności spada do `0` przed końcem ostatniej tury.
   * **3 warianty zwycięstwa:** przetrwanie wszystkich tur, z epilogiem uzależnionym od tego, jaki `trybDefinicji` (`1`, `2` lub `3`) obowiązywał na końcu gry.

---

## 3. Warianty tematyczne projektu

Student wybiera **jeden** z poniższych trzech scenariuszy. Wszystkie mają zbliżony poziom trudności w części bazowej (80 pkt), różnią się jednak detalami warunków logicznych i liczbą elementów w tablicach.

### Wariant 1: „Kronikarz z Aten” *(klasyczny dylemat Eutyfrona)*

* **Rola gracza:** Kronikarz spisujący święte Tablice Prawa w Atenach podczas pięciogodzinnego sporu na Olimpie.
* **Oś dylematu:** Czy czyn jest dobry, bo lubią go bogowie, czy bogowie powinni go lubić, bo jest sprawiedliwy sam w sobie?
* **Czas gry:** 5 godzin (tur), początkowa `stabilnosc = 3`, `punktyPerswazji = 2` na turę.

**Model danych:**
* `string[] bogowie` (3): `Zeus`, `Atena`, `Ares`
* `string[] czyny` (4): np. `Obrona miasta`, `Złamanie przysięgi`, `Pomoc wędrowcowi`, `Zemsta rodowa`
* `bool[,] lubi` (`3x4`) — macierz ocen autorytetów (czy dany bóg popiera dany czyn)
* `bool[] sprawiedliwy` (`4`) — tablica cech niezależnych (niezależna wartość moralna czynu)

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

**Rozszerzenia domenowe (do wyboru w puli dodatkowej — 10 pkt każde):**
* *Rozszerzenie A:* Dodatkowy tryb **kampanii fabularnej** (wybierany w menu startowym obok trybu losowego) — 5 skryptowanych, narastających zdarzeń z opisami.
* *Rozszerzenie B:* **Tryb „Wyroczni”** — funkcja podpowiedzi, która na kopii macierzy `lubi` sprawdza metodą *brute-force*, czy istnieje choć jeden ruch za `1` pkt naprawiający wszystkie 3 zasady.

---

### Wariant 2: „Kurier Prawdy” *(dylemat Eutyfrona w mediach)*

* **Rola gracza:** Sekretarz redakcji składający pierwszą stronę gazety przez 5 dni tygodnia.
* **Oś dylematu:** Czy informacja zasługuje na druk, bo zatwierdziło ją kolegium redakcyjne, czy kolegium powinno ją zatwierdzić, bo potwierdzają ją fakty?
* **Czas gry:** 5 dni (tur), początkowa `reputacja = 3`, `punktyPerswazji = 2` na dzień.

**Model danych:**
* `string[] redakcja` (4): `Naczelny`, `Wydawca`, `Prawnik`, `Reporter`
* `string[] tematy` (4): np. `Afera w ratuszu`, `Plotka o gwiazdach`, `Raport o smogu`, `Wyciek z banku`
* `bool[,] zgoda` (`4x4`) — macierz ocen autorytetów (poparcie redaktorów dla tematów)
* `bool[] potwierdzone` (`4`) — tablica cech niezależnych (czy temat ma twarde dowody)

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
4. **Dodaj losowe zdarzenia dnia:** Stwórz funkcję opartą na `Random.Shared` z min. 3 typami zdarzeń (zmiana zdania 1 osoby w `zgoda`, kryzys 2 osób w `zgoda`, zmiana statusu w `potwierdzone`).
5. **Obsłuż dzień roboczy i walidację:** W pętli 5 dni pozwól graczowi wydawać punkty perswazji na zmianę zdania redaktora lub zmianę polityki; zabezpiecz wejście przed literami i błędnymi indeksami.
6. **Zaimplementuj licznik reputacji i epilogi:** Błąd w dowolnej funkcji kontrolnej na końcu dnia obniża `reputacja` o `1`. Po 5 dniach wyświetl profil gazety zgodny z końcową polityką.

**Rozszerzenia domenowe (do wyboru w puli dodatkowej — 10 pkt każde):**
* *Rozszerzenie A:* **Symulator „Co jeśli?”** — funkcja przeszukująca w podwójnej pętli kopię macierzy `zgoda` i podpowiadająca pojedynczy ruch naprawiający wszystkie zasady.
* *Rozszerzenie B:* **Mechanizm „Cofnij ruch”** w obrębie tury (kopia zapasowa stanu sprzed akcji) oraz eksport kroniki wszystkich 5 wydań do pliku `.txt` (`File.WriteAllText`).

---

### Wariant 3: „Rdzeń Decyzyjny” *(dylemat Eutyfrona w etyce AI)*

* **Rola gracza:** Operator bezpieczeństwa nadzorujący rdzeń AI na stacji orbitalnej przez 6 cykli awarii.
* **Oś dylematu:** Czy procedura ratunkowa jest słuszna, bo przegłosowały ją moduły AI, czy moduły powinny ją wybrać, bo obiektywnie jest bezpieczna i pilna?
* **Czas gry:** 6 cykli (tur), początkowa `integralnosc = 3`, `uprawnienia = 2` na cykl.

**Model danych:**
* `string[] moduly` (3): `Logika`, `Ekonomia`, `Ochrona`
* `string[] procedury` (4): np. `Odcięcie sekcji B`, `Zrzut chłodziwa`, `Restart reaktora`, `Ewakuacja kapsuł`
* `bool[,] akceptuje` (`3x4`) — macierz ocen autorytetów (zgoda modułów AI na uruchomienie procedur)
* `bool[] bezpieczna` (`4`) oraz `bool[] pilna` (`4`) — dwie tablice cech niezależnych (bezpieczeństwo załogi i pilność procedury)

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
4. **Wprowadź losowe zdarzenia cyklu:** Napisz funkcję z `Random.Shared` obsługującą min. 3 typy awarii (błąd 1 modułu w `akceptuje`, konflikt 2 modułów w `akceptuje`, zmiana flagi w `bezpieczna` lub `pilna`).
5. **Stwórz panel operatora na 6 cykli:** Zbuduj główną pętlę z tabelą procedur, podglądem zasad i menu akcji (korekta oceny modułu za `1` pkt, przełączenie protokołu za `2` pkt, zatwierdzenie cyklu) z pełną walidacją wejścia.
6. **Rozlicz integralność i raport końcowy:** Złamanie choć jednej zasady zmniejsza `integralnosc` o `1`. Po 6 cyklach (lub spadku do `0`) wypisz raport z misji odpowiadający finałowemu protokołowi.

**Rozszerzenia domenowe (do wyboru w puli dodatkowej — 10 pkt każde):**
* *Rozszerzenie A:* **Głosowanie ważone** (`int[] wagi` o wartościach `1..3` dla modułów) oraz nowa akcja w menu pozwalająca przekalibrować wagę wybranego modułu.
* *Rozszerzenie B:* **Tryb „Czarnej Skrzynki”** (osobna opcja w menu głównym) — gra losuje i ukrywa przed graczem aktywny protokół; gracz ma 3 tury testów na macierzy `akceptuje` i musi wydedukować, która zasada rządzi rdzeniem.

---

## 4. Tabela oceniania (Kryteria i punktacja — maks. 100 pkt)

Projekt podzielony jest na **część bazową (80 pkt)** oraz **rozszerzenia dodatkowe (maks. 20 pkt)**. Zdobyte punkty sumują się z wynikami z pozostałych zadań w semestrze.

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
| | Licznik stabilności/reputacji/integralności, warunek porażki oraz 4 zróżnicowane zakończenia (porażka + 3 tryby) | 4 |
| **5. Interfejs i walidacja (10 pkt)** | Czytelna tabela stanu świata oraz jasny raport `[OK]` / `[BŁĄD]` dla każdej z 3 zasad | 5 |
| | Pełna odporność na błędne dane wejściowe (`int.TryParse`, walidacja zakresów lub bezpieczne prompty z `Spectre.Console`) | 5 |
| **6. Czystość kodu (20 pkt)** | Krótka i czytelna metoda `Main` oraz wyraźne rozdzielenie funkcji obliczeniowych od wypisywania w konsoli | 8 |
| | Brak zduplikowanych bloków kodu, nieużywanych zmiennych oraz zbędnych ostrzeżeń kompilatora | 6 |
| | Konwencje nazewnicze C# (`PascalCase`/`camelCase`, spójny język) oraz konsekwentne wcięcia i formatowanie | 6 |
| **RAZEM — część bazowa** | | **80** |
| **7. Rozszerzenia (maks. 20 pkt)** | **Maksymalnie 2 wybrane rozszerzenia po 10 pkt** *(naliczane pod warunkiem zdobycia min. 50/80 pkt z części bazowej)*:<br>• **Rozszerzenie domenowe A** z wybranego wariantu (10 pkt)<br>• **Rozszerzenie domenowe B** z wybranego wariantu (10 pkt)<br>• **Interfejs w `Spectre.Console`:** wykorzystanie `Table`, `Panel`/`Rule`, kolorowego wyróżniania błędów oraz `SelectionPrompt` (10 pkt)<br>• **Testy jednostkowe (xUnit/NUnit):** osobny projekt testowy z min. 8 testami (`[Fact]`/`[Theory]`) sprawdzającymi tryby definicji, 3 zasady równowagi oraz przypadki brzegowe (10 pkt) | **20** |
| **RAZEM** | | **100** |

---

## 5. Warunki formalne zaliczenia zadania

* **Kompilacja:** Projekt, który się nie kompiluje, otrzymuje automatycznie `0` pkt.
* **Zgodność z paradygmatem:** Użycie własnych klas obiektowych, struktur (`struct`), rekordów lub LINQ w celu obejścia pracy na tablicach i pętlach skutkuje odesłaniem pracy do poprawy.
* **Krótka obrona kodu (3–5 min):** Student uruchamia grę na zajęciach, potrafi wyjaśnić działanie wskazanej przez prowadzącego funkcji (np. jak działa sprawdzenie wybranej zasady równowagi lub losowanie zdarzeń) oraz wprowadzić drobną modyfikację na żywo (np. zmienić koszt akcji lub próg większości). Brak umiejętności wytłumaczenia własnego kodu skutkuje przyznaniem `0` pkt za projekt.
