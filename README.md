# Projekt końcowy z podstaw programowania (C#) - PROPOZYCJA DO DYSKUSJI
## Gry konsolowe oparte na dylemacie Eutyfrona Platona

---

## 1. Cel projektu i założenia dydaktyczne

Celem projektu jest stworzenie turowej gry konsolowej w języku **C#** z wykorzystaniem **programowania proceduralnego** (bez konieczności definiowania własnych klas i obiektów).

Wszystkie warianty łączy ta sama oś filozoficzna i mechaniczna — **dylemat Eutyfrona Platona**:
> *Czy coś jest słuszne, dobre lub ważne dlatego, że tak postanawia autorytet (bogowie, redakcja, moduły AI, frakcje, mistrzowie), czy też autorytet powinien to popierać dlatego, że ma ono niezależną, obiektywną wartość?*

W trakcie gry student modeluje to napięcie w kodzie poprzez:
* **Macierz ocen autorytetów** (tablica dwuwymiarowa `bool[,]`),
* **Niezależną cechę obiektywną** (tablica jednowymiarowa `bool[]`),
* **Przełączalną regułę rozstrzygania** (3 tryby definicji: jednomyślność autorytetów, większość głosów, kryterium niezależne),
* **Trzy zasady równowagi**, które muszą być spełnione na koniec każdej tury.

### Wymagany zakres narzędzi języka C#
* Zmienne i typy podstawowe (`int`, `bool`, `string`).
* Tablice jednowymiarowe (`string[]`, `bool[]`) oraz dwuwymiarowe (`bool[,]`).
* Instrukcje sterujące (`if / else`, `switch`) oraz pętle (`for`, `while`).
* Podział logiki na metody statyczne (`static`), z rozdzieleniem obliczeń od wypisywania w konsoli.
* Bezpieczne wczytywanie danych od użytkownika (`int.TryParse` oraz walidacja zakresów).
* Opcjonalnie: losowość (`Random`) z gwarancją faktycznej zmiany stanu gry.

---

## 2. Wspólny szkielet rozgrywki

Niezależnie od wybranego scenariusza gra działa według wspólnego cyklu:

1. **Inicjalizacja:** Utworzenie tablic nazw, początkowej macierzy głosów oraz tablicy cech niezależnych. Ustawienie liczników zasobów (np. stabilności/reputacji = `3`, punktów wpływu/perswazji na turę = `2`, początkowego trybu definicji = `1`).
2. **Początek tury:** Zdarzenie losowe lub skryptowane zmienia stan gry (np. autorytet zmienia zdanie w macierzy albo zmienia się cecha niezależna) i wyświetla krótki komunikat fabularny.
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

Student wybiera **jeden** z poniższych pięciu scenariuszy. Wszystkie mają zbliżony poziom trudności, różnią się jednak detalami warunków logicznych i liczbą elementów w tablicach.

---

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
* *Jako kronikarz chcę otrzymywać wyraźny komunikat, która zasada miasta została naruszona, abym wiedział, jak zaplanować perswazję przed zatwierdzeniem Tablic.*

**Kroki rozwiązania zadania:**
1. **Przygotuj stan gry w `Main`:** Zadeklaruj tablice `bogowie`, `czyny`, `lubi` (`3x4`), `sprawiedliwy` (`4`) oraz zmienne `trybDefinicji`, `stabilnosc` i `punktyPerswazji`.
2. **Zaimplementuj dylemat Eutyfrona jako funkcję:** Napisz `static bool CzyCzynDobry(int nrCzynu, int tryb, bool[,] lubi, bool[] sprawiedliwy)`, używając instrukcji `switch` dla 3 kryteriów.
3. **Napisz 3 funkcje sprawdzające zasady miasta:** Zaimplementuj osobne funkcje zwracające `bool` dla Sensu, Autorytetu i Sumienia (wykorzystaj pętle `for` i wczesne `return`).
4. **Oddziel wyświetlanie od logiki:** Napisz funkcje `void` drukujące tabelę macierzy wraz z kolumną `Dobry?` oraz raport `[OK]` / `[BŁĄD]` dla każdej zasady.
5. **Zbuduj pętlę 5 godzin:** Na początku tury zmień wybraną komórkę w `lubi` (zdarzenie losowe z gwarancją zmiany lub skryptowane), a następnie w wewnętrznej pętli `while` obsłuż akcje gracza z walidacją przez `int.TryParse`.
6. **Rozlicz turę i dodaj 4 zakończenia:** Złamanie choć jednej zasady odejmuje `1` ze `stabilnosc`. Po wyjściu z głównej pętli wyświetl zakończenie dla przegranej albo jednego z 3 finalnych trybów definicji.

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
* *Jako sekretarz redakcji chcę mieć podgląd, czy Wydawca popiera choć jeden temat na okładce, aby nie doprowadzić gazety do kryzysu finansowego.*

**Kroki rozwiązania zadania:**
1. **Zdefiniuj model redakcji:** Utwórz tablice `redakcja` (`4`), `tematy` (`4`), `zgoda` (`4x4`) oraz `potwierdzone` (`4`).
2. **Zaimplementuj liczenie głosów i regułę druku:** Napisz pomocniczą funkcję `PoliczGlosy(bool[,] zgoda, int nrTematu)` oraz `CzyDoDruku(...)` obsługującą 3 tryby.
3. **Napisz 3 funkcje kontrolne wydania:** Zaimplementuj `CzyJestCoDrukowac`, `CzyBezpiecznePrawnie` (z warunkiem alternatywy `||`) oraz `CzyBudzetSieSpina`.
4. **Dodaj zdarzenia dnia redakcyjnego:** Stwórz funkcję modyfikującą tablicę `zgoda` na starcie dnia (np. wycofanie zgody przez Wydawcę lub poparcie niepotwierdzonego przecieku) i zwracającą opis zdarzenia.
5. **Obsłuż dzień roboczy i walidację:** W pętli 5 dni pozwól graczowi wydawać punkty perswazji na zmianę zdania redaktora lub zmianę polityki; zabezpiecz wejście przed literami i indeksami spoza zakresu `0..3`.
6. **Zaimplementuj licznik reputacji i epilogi:** Błąd w dowolnej funkcji kontrolnej na końcu dnia obniża `reputacja` o `1`. Po 5 dniach wyświetl profil gazety zgodny z końcową polityką.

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
* *Jako operator bezpieczeństwa chcę widzieć skutki nagłych awarii stacji na starcie cyklu, aby reagować na sytuacje, gdy wcześniej bezpieczna procedura staje się groźna.*

**Kroki rozwiązania zadania:**
1. **Przygotuj dane stacji orbitalnej:** Zadeklaruj `moduly` (`3`), `procedury` (`4`), `akceptuje` (`3x4`) oraz dwie tablice cech niezależnych: `bezpieczna` (`4`) i `pilna` (`4`).
2. **Zbuduj funkcję decyzyjną rdzenia:** Napisz `CzyUruchomic(...)` łączącą w trybie 3 obie tablice cech operatorem koniunkcji `&&`.
3. **Zaimplementuj 3 zasady bezpieczeństwa:** Napisz osobne funkcje zwracające `bool` dla Reakcji, Pierwszego Prawa i Spójności Logiki.
4. **Wprowadź zdarzenia zmieniające oba wymiary:** Napisz funkcję zdarzeń cyklu, która może zmienić zarówno wpis w `akceptuje`, jak i stan fizyczny w `bezpieczna` lub `pilna`.
5. **Stwórz panel operatora na 6 cykli:** Zbuduj główną pętlę z tabelą procedur, podglądem zasad i menu akcji (korekta oceny modułu za `1` pkt, przełączenie protokołu za `2` pkt, zatwierdzenie cyklu) z pełną walidacją wejścia.
6. **Rozlicz integralność i raport końcowy:** Złamanie choć jednej zasady zmniejsza `integralnosc` o `1`. Po 6 cyklach (lub spadku do `0`) wypisz raport z misji odpowiadający finałowemu protokołowi.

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
* *Jako koordynator Rady chcę widzieć bieżącą liczbę aktywnych dekretów, aby nie przeciążyć załogi podczas burzy piaskowej.*

**Kroki rozwiązania zadania:**
1. **Zadeklaruj strukturę kolonii:** Przygotuj tablice `frakcje` (`4`), `dekrety` (`4`), `glosujeZa` (`4x4`) oraz `wykonalny` (`4`).
2. **Napisz funkcję uchwalania dekretów:** Stwórz `CzyUchwalony(...)` obsługującą Konsensus, Większość kwalifikowaną oraz Stan Wyjątkowy.
3. **Zaimplementuj licznik i 3 zasady przetrwania:** Napisz funkcję `PoliczUchwalone(...)`, a następnie funkcje sprawdzające Moce Przerobowe (`liczba >= 1 && liczba <= 2`), Fizykę oraz Zasilanie.
4. **Przygotuj zdarzenia burzy piaskowej:** Zaprojektuj zdarzenia zmieniające głosy w `glosujeZa` lub stan techniczny w `wykonalny` (uwzględniając sytuację, gdy 3 dekrety są wykonalne naraz, co czyni Stan Wyjątkowy niekorzystnym).
5. **Zbuduj pętlę 5 dni Rady:** Wyświetlaj tabelę głosów, licznik aktywnych dekretów i status zasad; obsłuż przekonywanie frakcji (`1` pkt) i zmianę trybu (`2` pkt) z walidacją danych.
6. **Dodaj licznik stabilności i epilogi:** Błąd w rozliczeniu dnia odejmuje `1` ze `stabilnoscKopuly`. Po 5 dniach wyświetl podsumowanie ustroju, w jakim kolonia przetrwała burzę.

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
4. **Dodaj zdarzenia sesji Kongresu:** Zaplanuj zdarzenia zmieniające opinię Mistrza w `uznaje` albo wynik doświadczenia w `udowodniona`.
5. **Zbuduj pętlę 5 sesji i interfejs skryby:** Wyświetlaj czytelną tabelę (z wyraźnym oznaczeniem pary wykluczających się tez) oraz obsługuj akcje gracza (argumentacja z Mistrzem za `1` pkt, zmiana reguły za `2` pkt) z walidacją wejścia.
6. **Dodaj obsługę reputacji i epilogów:** Każda sesja zakończona z błędem odbiera `1` punkt z `reputacjaAkademii`. Po 5 sesjach wyświetl zakończenie odpowiadające zwycięstwu dogmatu, kompromisu lub empiryzmu.

---

## 4. Tabela oceniania (Kryteria i punktacja)

Projekt oceniany jest w skali **0–100 punktów**. Warunkiem zaliczenia jest samodzielnie napisany, kompilujący się i uruchamiający program w języku C# oraz krótka obrona (umiejętność wyjaśnienia działania własnych funkcji i tablic).

| Obszar oceny | Wymagania szczegółowe | Maks. pkt |
| :--- | :--- | :---: |
| **1. Model danych i dylemat Eutyfrona** | Poprawne użycie tablic 1D i macierzy 2D (`bool[,]`); poprawna funkcja rozstrzygająca dla wszystkich 3 trybów definicji (jednomyślność, większość, kryterium niezależne). | **20 pkt** |
| **2. Logika 3 zasad równowagi** | Każda z 3 zasad wybranego wariantu jest zaimplementowana jako osobna funkcja zwracająca `bool` i działa poprawnie także w przypadkach brzegowych (np. 0 aktywnych elementów, nieparzysta liczba tez w wariancie 5). | **25 pkt** |
| **3. Pętla rozgrywki, zdarzenia i zakończenia** | Działająca pętla tur z mechanizmem zdarzeń (faktycznie zmieniających stan gry), poprawnym zużyciem punktów akcji, naliczaniem kar do stabilności/reputacji oraz obsługą 4 różnych zakończeń. | **20 pkt** |
| **4. Interfejs konsolowy i walidacja wejścia** | Czytelna tabela stanu gry, jasne komunikaty `[OK]` / `[BŁĄD]` dla zasad, odporność na błędne dane wejściowe (`int.TryParse`, sprawdzanie zakresów indeksów — program nie wyrzuca wyjątków przy wpisaniu liter lub złych liczb). | **15 pkt** |
| **5. Jakość kodu i podział proceduralny** | Kod podzielony na przejrzyste funkcje `static` (brak jednego wielkiego `Main`), rozdzielenie obliczeń od `Console.WriteLine`, sensowne nazwy zmiennych i brak zbędnego powielania kodu. | **15 pkt** |
| **6. Zadanie dodatkowe (dla chętnych)** | Co najmniej jedno własne, sensowne rozszerzenie (np. historia tur, tryb trudny, losowe startowe układy z gwarancją rozwiązywalności, podpowiedź konsekwencji ruchu, kolorowanie statusów w konsoli). | **5 pkt** |
| **RAZEM** | | **100 pkt** |

### Skala ocen
* **91–100 pkt:** bardzo dobry (`5.0`)
* **81–90 pkt:** dobry plus (`4.5`)
* **71–80 pkt:** dobry (`4.0`)
* **61–70 pkt:** dostateczny plus (`3.5`)
* **50–60 pkt:** dostateczny (`3.0`)
* **0–49 pkt:** niedostateczny (`2.0`)

---

## 5. Wskazówki techniczne przed startem

* **Nie używaj `int.Parse` bez ochrony:** Zamiast tego napisz jedną pomocniczą funkcję `static int WczytajLiczbe(string komunikat, int min, int max)` z pętlą `while` i `int.TryParse`, a następnie wykorzystuj ją w całym programie.
* **Sprawdzaj wymiary tablic przez `.Length` oraz `.GetLength(0)` / `.GetLength(1)`:** Dzięki temu unikniesz błędów `IndexOutOfRangeException` przy zmianie liczby elementów.
* **Testuj skrajne przypadki:** Sprawdź ręcznie, jak zachowują się Twoje 3 funkcje kontrolne, gdy wszystkie elementy są na `false`, wszystkie są na `true` oraz gdy zmieniasz tryb definicji z `1` na `3` i z powrotem.
* **Upewnij się, że zdarzenie naprawdę coś zmienia:** Jeśli zdarzenie losuje komórkę w macierzy `bool[,]` i ustawia ją na stałe `false`, sprawdź, czy nie była już `false` — w przeciwnym razie gracz dostanie pustą turę. Najprościej odwracać aktualną wartość (`macierz[w, k] = !macierz[w, k]`).
