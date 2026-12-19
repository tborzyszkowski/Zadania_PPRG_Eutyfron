# Projekt końcowy: Podstawy programowania (PPRG) i Warsztat programisty (WPR)

## Gry konsolowe w C# oparte na dylemacie Eutyfrona Platona

---

## 1. Cel projektu i założenia dydaktyczne

Projekt realizowany jest wspólnie dla dwóch przedmiotów pierwszego semestru:
* **Podstawy programowania (PPRG)** — oceniana jest implementacja turowej gry konsolowej w języku **C#** w paradygmacie **programowania proceduralnego** (bez definiowania własnych klas, struktur `struct`, rekordów i bez użycia LINQ).
* **Warsztat programisty (WPR)** — oceniany jest sposób prowadzenia projektu w repozytorium **Git/GitHub**, publikacja strony projektu na **GitHub Pages** oraz automatyzacja budowania i testowania w **GitHub Actions**.

Wszystkie trzy warianty gry łączy ta sama oś filozoficzna i mechaniczna — **dylemat Eutyfrona Platona**:

> *Czy coś jest słuszne, dobre lub ważne dlatego, że tak postanawia autorytet (bogowie, redakcja, moduły AI), czy też autorytet powinien to popierać dlatego, że ma ono niezależną, obiektywną wartość?*

W trakcie gry napięcie to modelowane jest w kodzie za pomocą dwóch głównych struktur danych:
* **Macierzy ocen autorytetów (`bool[,]`)** — przechowującej relację między podmiotami (wiersze) a obiektami (kolumny), np. `lubi`, `zgoda`, `akceptuje`.
* **Tablicy cech niezależnych (`bool[]`)** — przechowującej obiektywną właściwość każdego obiektu, niezależną od opinii autorytetów, np. `sprawiedliwy`, `potwierdzone`, `bezpieczna`.

Dodatkowo gra wykorzystuje:
* **Przełączalną regułę rozstrzygania** (3 tryby definicji: jednomyślność autorytetów, większość głosów, kryterium niezależne),
* **Trzy zasady równowagi**, które muszą być spełnione na koniec każdej tury,
* **Losowe zdarzenia turowe** (`Random`), wymuszające adaptację strategii gracza.

### Wymagany zakres narzędzi języka C# (PPRG)
* Zmienne, stałe (`const`) i typy podstawowe (`int`, `bool`, `string`).
* Tablice jednowymiarowe (`string[]`, `bool[]`) oraz dwuwymiarowe (`bool[,]`).
* Instrukcje sterujące (`if / else`, `switch`) oraz pętle (`for`, `while`).
* Podział logiki na metody statyczne (`static`), z wyraźnym rozdzieleniem obliczeń od wypisywania w konsoli.
* Obowiązkowe użycie generatora liczb losowych (`Random.Shared` lub jedna instancja `Random` przekazywana parametrem — **bez** tworzenia `new Random()` wewnątrz pętli).
* Bezpieczne wczytywanie danych od użytkownika (`int.TryParse` oraz walidacja zakresów).

### Wymagania dotyczące czystości kodu (C#)
* **Konwencje nazewnicze C#:** `PascalCase` dla nazw metod i stałych, `camelCase` dla zmiennych lokalnych i parametrów, spójny język nazewnictwa (polski albo angielski — bez mieszania obu).
* **Brak „magicznych liczb”:** Do iteracji po tablicach należy używać `.Length`, `.GetLength(0)` i `.GetLength(1)`, a koszty akcji lub progi zapisać jako stałe `const`.
* **Brak redundancji i zbędnego kodu:** Powtarzalna logika wydzielona do osobnych funkcji, brak nieużywanych zmiennych i zbędnych ostrzeżeń kompilatora.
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

Student wybiera **jeden** z poniższych trzech scenariuszy. Wszystkie mają zbliżony poziom trudności w części bazowej (80 pkt z PPRG), różnią się jednak detalami warunków logicznych i liczbą elementów w tablicach.

### Wariant 1: „Kronikarz z Aten” *(klasyczny dylemat Eutyfrona)*

* **Rola gracza:** Kronikarz spisujący święte Tablice Prawa w Atenach podczas pięciogodzinnego sporu na Olimpie.
* **Oś dylematu:** Czy czyn jest dobry, bo lubią go bogowie, czy bogowie powinni go lubić, bo jest sprawiedliwy sam w sobie?
* **Czas gry:** 5 godzin (tur), początkowa `stabilnosc = 3`, `punktyPerswazji = 2` na turę.

**Model danych:**
* `string[] bogowie` (`3`): `Zeus`, `Atena`, `Ares`
* `string[] czyny` (`4`): np. `Obrona miasta`, `Złamanie przysięgi`, `Pomoc wędrowcowi`, `Zemsta rodowa`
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

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* Dodatkowy tryb **kampanii fabularnej** (wybierany w menu startowym obok trybu losowego) — 5 skryptowanych, narastających zdarzeń z opisami.
* *Rozszerzenie B:* **Tryb „Wyroczni”** — funkcja podpowiedzi, która na kopii macierzy `lubi` sprawdza metodą *brute-force*, czy istnieje choć jeden ruch za `1` pkt naprawiający wszystkie 3 zasady.

---

### Wariant 2: „Kurier Prawdy” *(dylemat Eutyfrona w mediach)*

* **Rola gracza:** Sekretarz redakcji składający pierwszą stronę gazety przez 5 dni tygodnia.
* **Oś dylematu:** Czy informacja zasługuje na druk, bo zatwierdziło ją kolegium redakcyjne, czy kolegium powinno ją zatwierdzić, bo potwierdzają ją fakty?
* **Czas gry:** 5 dni (tur), początkowa `reputacja = 3`, `punktyPerswazji = 2` na dzień.

**Model danych:**
* `string[] redakcja` (`4`): `Naczelny`, `Wydawca`, `Prawnik`, `Reporter`
* `string[] tematy` (`4`): np. `Afera w ratuszu`, `Plotka o gwiazdach`, `Raport o smogu`, `Wyciek z banku`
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

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* **Symulator „Co jeśli?”** — funkcja przeszukująca w podwójnej pętli kopię macierzy `zgoda` i podpowiadająca pojedynczy ruch naprawiający wszystkie zasady.
* *Rozszerzenie B:* **Mechanizm „Cofnij ruch”** w obrębie tury (kopia zapasowa stanu sprzed akcji) oraz eksport kroniki wszystkich 5 wydań do pliku `.txt` (`File.WriteAllText`).

---

### Wariant 3: „Rdzeń Decyzyjny” *(dylemat Eutyfrona w etyce AI)*

* **Rola gracza:** Operator bezpieczeństwa nadzorujący rdzeń AI na stacji orbitalnej przez 6 cykli awarii.
* **Oś dylematu:** Czy procedura ratunkowa jest słuszna, bo przegłosowały ją moduły AI, czy moduły powinny ją wybrać, bo obiektywnie jest bezpieczna i pilna?
* **Czas gry:** 6 cykli (tur), początkowa `integralnosc = 3`, `uprawnienia = 2` na cykl.

**Model danych:**
* `string[] moduly` (`3`): `Logika`, `Ekonomia`, `Ochrona`
* `string[] procedury` (`4`): np. `Odcięcie sekcji B`, `Zrzut chłodziwa`, `Restart reaktora`, `Ewakuacja kapsuł`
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

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* **Głosowanie ważone** (`int[] wagi` o wartościach `1..3` dla modułów) oraz nowa akcja w menu pozwalająca przekalibrować wagę wybranego modułu.
* *Rozszerzenie B:* **Tryb „Czarnej Skrzynki”** (osobna opcja w menu głównym) — gra losuje i ukrywa przed graczem aktywny protokół; gracz ma 3 tury testów na macierzy `akceptuje` i musi wydedukować, która zasada rządzi rdzeniem.

---

## 4. Punktacja — Podstawy programowania (PPRG, maks. 100 pkt)

Projekt podzielony jest na **część bazową (80 pkt)** oraz **rozszerzenia dodatkowe (maks. 20 pkt)**. Punkty zdobyte w tym zadaniu sumują się z wynikami z pozostałych zadań z przedmiotu PPRG.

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
| **7. Rozszerzenia (maks. 20 pkt)** | **2 wybrane rozszerzenia po 10 pkt każde** *(punkty naliczane wyłącznie po uzyskaniu min. 50/80 pkt z części bazowej)*:<br>• **Rozszerzenie domenowe A** z wybranego wariantu (10 pkt)<br>• **Rozszerzenie domenowe B** z wybranego wariantu (10 pkt)<br>• **Rozbudowany interfejs w `Spectre.Console`:** użycie `Table`, `Panel`/`Rule`, `SelectionPrompt` oraz kolorowego wyróżniania konfliktów (10 pkt)<br>• **Rozbudowany zestaw testów jednostkowych (xUnit/NUnit):** min. 10 testów z użyciem `[Theory]`/`[InlineData]` pokrywających wszystkie 3 tryby, 3 zasady oraz przypadki brzegowe — ponad minimalne 3 testy wymagane w WPR (10 pkt) | **20** |
| **RAZEM (PPRG)** | | **100** |

### Warunki formalne i obrona (PPRG)
* **Kompilacja:** Projekt, który się nie kompiluje, otrzymuje **0 pkt**.
* **Paradygmat:** Użycie własnych klas, struktur lub LINQ w celu obejścia pracy na tablicach i pętlach skutkuje odesłaniem pracy do poprawy.
* **Obrona kodu (3–5 min):** Student uruchamia grę na zajęciach, wyjaśnia działanie wskazanej funkcji (np. wybranej zasady równowagi lub generatora zdarzeń) i wprowadza drobną zmianę na żywo (np. zmianę kosztu akcji lub progu większości). Brak znajomości własnego kodu skutkuje obniżeniem punktacji z zadania do **0 pkt**.

---

## 5. Wymagania i punktacja — Warsztat programisty (WPR, maks. 100 pkt)

Projekt rozwijany w ramach PPRG musi być prowadzony w repozytorium GitHub z zachowaniem standardów pracy z systemem kontroli wersji, publikacją dokumentacji oraz automatyzacją CI. Zdobyte punkty sumują się z wynikami z pozostałych zadań z przedmiotu WPR.

### 5.1. Historia Git, gałęzie, wersjonowanie i konflikty
* **Higiena repozytorium:** Poprawny plik `.gitignore` dopasowany do projektów .NET (brak katalogów `bin/`, `obj/` oraz lokalnych plików IDE) i uporządkowany plik `README.md`.
* **Przyrostowa historia commitów:** Praca dokumentowana na bieżąco (minimum 10–12 logicznych, atomowych commitów z czytelnymi opisami, np. w konwencji `feat:`, `fix:`, `docs:`).
* **Praca na gałęziach (*branches*):** Gałąź `main` stanowi stabilną linię projektu. Funkcjonalności i poprawki realizowane są na osobnych gałęziach (min. 3 gałęzie, np. `feature/logika-zasad`, `feature/zdarzenia`, `fix/walidacja`) i scalane do `main` (`git merge` lub Pull Request).
* **Wersje i poprawki:** Oznaczenie co najmniej **2 wersji projektu** tagami Git (np. `v0.1` dla prototypu, `v1.0` dla wersji końcowej; mile widziany tag poprawkowy `v1.0.1`).
* **Rozwiązanie konfliktu scalania (*merge conflict*):** W historii Git musi być widoczny co najmniej jeden rzeczywisty przypadek wystąpienia i ręcznego rozwiązania konfliktu podczas scalania gałęzi (bez nadpisywania historii przez `git push --force`).

### 5.2. Strona projektu na GitHub Pages
* Projekt posiada aktywną, publicznie dostępną stronę internetową opublikowaną przez **GitHub Pages** (np. z katalogu `/docs`, gałęzi `gh-pages` lub przez GitHub Actions), a link do niej znajduje się w `README.md` oraz w opisie repozytorium.
* **Wymagana zawartość strony:** opis wybranego wariantu gry (fabuła, dylemat Eutyfrona, zasady i tryby), instrukcja uruchomienia (`dotnet run`), zrzut ekranu lub nagranie GIF z przykładowej tury w konsoli oraz sekcja z opisem rozszerzeń i linkiem do repozytorium.

### 5.3. Automatyzacja w GitHub Actions (Workflows) i stabilność projektu
* W katalogu `.github/workflows/` znajduje się plik YAML wyzwalany automatycznie przy zdarzeniach `push` oraz `pull_request` skierowanych do `main`.
* Workflow automatycznie: pobiera kod (`actions/checkout`), konfiguruje .NET SDK (`actions/setup-dotnet`), buduje rozwiązanie (`dotnet build`) oraz uruchamia testy (`dotnet test` — na potrzeby WPR wymagane są **minimum 3 podstawowe testy jednostkowe** weryfikujące główne funkcje logiki).
* **Oznaczenie stabilności:** W pliku `README.md` umieszczony jest dynamiczny znacznik statusu (*status badge*) z GitHub Actions informujący, czy projekt na `main` jest stabilny (`passing`), czy zawiera błędy (`failing`).
* **Dowód działania weryfikacji:** W zakładce **Actions** widoczna jest historia uruchomień zawierająca co najmniej jedno wykrycie błędu (`failed`) oraz jego naprawę zakończoną statusem `passing` na `main`.

### Tabela oceniania — Warsztat programisty (WPR, maks. 100 pkt)

| Obszar | Szczegółowe kryterium | Maks. pkt |
|---|---|---:|
| **1. Historia Git i higiena repozytorium (40 pkt)** | Poprawny `.gitignore` (brak `bin/`, `obj/`, plików IDE) i uporządkowane `README.md` | 6 |
| | Regularna, przyrostowa historia commitów (min. 10–12 sensownych commitów z czytelnymi opisami) | 8 |
| | Praca na gałęziach (min. 3 gałęzie `feature`/`fix` poprawnie scalone do `main`) | 8 |
| | Wersjonowanie i poprawki (min. 2 tagi wersji np. `v0.1`, `v1.0` oraz widoczny cykl naprawy błędu) | 8 |
| | Poprawnie rozwiązany i widoczny w historii konflikt scalania (*merge conflict*, bez `force push`) | 10 |
| **2. Strona projektu na GitHub Pages (25 pkt)** | Poprawna publikacja i dostępność strony pod adresem GitHub Pages + link w repozytorium | 7 |
| | Kompletność treści (opis gry i zasad, instrukcja uruchomienia, zrzut ekranu/GIF z konsoli) | 10 |
| | Czytelna struktura, estetyka i brak zepsutych linków lub obrazków | 8 |
| **3. GitHub Workflows i stabilność (35 pkt)** | Poprawny plik `.github/workflows/*.yml` wyzwalany automatycznie na `push` i `pull_request` | 8 |
| | Automatyczne budowanie projektu (`dotnet build`) kończące się sukcesem na `main` | 7 |
| | Automatyczne uruchamianie testów (`dotnet test`, min. 3 testy logiki) w ramach workflow | 10 |
| | Dynamiczny status badge w `README.md` odzwierciedlający aktualną stabilność projektu | 5 |
| | Historia w zakładce Actions dokumentująca wykrycie błędu (`failed`) i jego naprawę (`passing`) | 5 |
| **RAZEM (WPR)** | | **100** |

### Warunki formalne i obrona (WPR)
* **Autentyczność historii:** Repozytorium utworzone tuż przed terminem oddania z jednym zbiorczym commitem otrzymuje **0 pkt** za obszar 1 (*Historia Git*).
* **Stabilność wersji końcowej:** Ostatni commit na gałęzi `main` w dniu oddania projektu musi przechodzić workflow ze statusem `passing`.
* **Weryfikacja na żywo (2–3 min):** Student potrafi wskazać w grafie historii (`git log --graph` lub *Insights → Network*) miejsce scalenia gałęzi i rozwiązania konfliktu, wytłumaczyć strukturę pliku `.github/workflows/*.yml` (`on`, `jobs`, `steps`) oraz wyjaśnić działanie status badge w `README.md`.
