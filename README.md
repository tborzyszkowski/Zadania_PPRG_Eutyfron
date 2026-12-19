# Projekt końcowy: Podstawy programowania (PPRG) i Warsztat programisty (WPR)

## Gry konsolowe w C# oparte na dylemacie Eutyfrona Platona

---

## 1. Cel projektu i założenia dydaktyczne

Projekt realizowany jest wspólnie dla dwóch przedmiotów pierwszego semestru:

* **Podstawy programowania (PPRG)** — oceniana jest implementacja turowej gry konsolowej w języku **C#** z wykorzystaniem podstaw programowania proceduralnego (zmienne, tablice, pętle, instrukcje sterujące, metody statyczne oraz zasady SRP i Clean Code).
* **Warsztat programisty (WPR)** — oceniany jest sposób prowadzenia projektu w repozytorium **Git/GitHub**, publikacja strony projektu na **GitHub Pages** oraz automatyzacja budowania i testowania w **GitHub Actions**.

Wszystkie trzy warianty gry łączy ta sama oś filozoficzna i mechaniczna — **dylemat Eutyfrona Platona**:

> *Czy coś jest słuszne, dobre lub ważne dlatego, że tak postanawia autorytet (bogowie, redakcja, moduły AI), czy też autorytet powinien to popierać dlatego, że ma ono niezależną, obiektywną wartość?*

W trakcie gry napięcie to modelowane jest w kodzie za pomocą dwóch struktur danych:

* **Macierzy ocen autorytetów (`bool[,]`)** — przechowującej relację między podmiotami (wiersze) a obiektami (kolumny), np. `lubi`, `zgoda`, `akceptuje`.
* **Tablicy cech niezależnych (`bool[]`)** — przechowującej obiektywną właściwość każdego obiektu, niezależną od opinii autorytetów, np. `sprawiedliwy`, `potwierdzone`, `bezpieczna`.

### Wymagany zakres narzędzi języka C# (PPRG)

Projekt należy zrealizować wyłącznie z użyciem podstawowych elementów programowania proceduralnego omawianych na pierwszym semestrze:

* Zmienne, stałe (`const`) i typy podstawowe (`int`, `bool`, `string`).
* Tablice jednowymiarowe (`string[]`, `bool[]`) oraz dwuwymiarowe (`bool[,]`).
* Instrukcje sterujące (`if / else`, `switch`) oraz pętle (`for`, `while`).
* Podział logiki na metody statyczne (`static`).
* Obowiązkowe użycie generatora liczb losowych (`Random.Shared` lub jedna instancja `Random` przekazywana parametrem — **bez** tworzenia `new Random()` wewnątrz pętli).
* Bezpieczne wczytywanie danych od użytkownika (`int.TryParse` oraz walidacja zakresów).

### Zasada jednej odpowiedzialności (SRP na poziomie funkcji)

Każda funkcja w programie powinna wykonywać dokładnie jedno, jasno określone zadanie:

* **Ścisłe oddzielenie logiki od wejścia/wyjścia (I/O):** Funkcje obliczające reguły gry i sprawdzające zasady (np. `CzyCzynDobry`, `CzyZasadaSumieniaSpelniona`, `PoliczGlosy`) nie mogą zawierać wywołań `Console.WriteLine` ani `Console.ReadLine`. Funkcje wyświetlające interfejs (`void`) nie powinny modyfikować tablic ani przeliczać reguł gry na własną rękę.
* **Funkcja sprawdzająca nie zmienia stanu:** Funkcja odpowiadająca na pytanie typu „czy warunek jest spełniony?” może wyłącznie odczytywać tablice — nie wolno jej przy okazji modyfikować danych gry.
* **Krótka funkcja `Main` jako dyrygent:** Metoda `Main` odpowiada wyłącznie za inicjalizację stanu gry i sterowanie kolejnością etapów tury przez wywołania nazwanych funkcji.

### Zasady Clean Code w C# proceduralnym

* **Znaczące nazwy i spójny język:** Nazwy zmiennych i funkcji jasno opisują swoją rolę (np. `liczbaPopierajacych`, `WczytajLiczbeZZakresu` zamiast `x`, `tab2`, `f1`). Cały kod napisany jest konsekwentnie w jednym języku (polskim albo angielskim) z zachowaniem konwencji C#: `PascalCase` dla metod i stałych, `camelCase` dla zmiennych lokalnych i parametrów.
* **Brak „magicznych liczb”:** Stałe zasady gry (liczba tur, koszty akcji, kody trybów definicji) zapisane są jako nazwane stałe `const`, a wymiary tablic pobierane są przez `.Length`, `.GetLength(0)` i `.GetLength(1)`.
* **Krótkie funkcje i płytkie zagnieżdżenie:** Funkcje są zwięzłe (orientacyjnie do 25–30 linii). Zamiast głęboko zagnieżdżonych instrukcji `if` należy stosować wczesny powrót (`early return`, np. `return false;` natychmiast po wykryciu naruszenia zasady).
* **Zasada DRY (bez kopiowania kodu):** Powtarzalne operacje (np. wczytanie liczby całkowitej z zakresu lub zliczenie głosów `true`) wydzielone są do wspólnych funkcji pomocniczych.
* **Czyste wyrażenia logiczne:** Zamiast `if (warunek == true)` piszemy `if (warunek)`, a zamiast `if (warunek) return true; else return false;` po prostu `return warunek;`.
* **Brak martwego kodu i spójne formatowanie:** Usunięte nieużywane zmienne, zakomentowane stare próby i zbędne komentarze powtarzające kod; jednolite wcięcia w całym pliku.

#### Przykład zastosowania SRP i Clean Code

```csharp
// ŹLE: łamie SRP (liczy i wypisuje naraz), magiczna liczba, zbędne == true i if/else
static bool f1(bool[,] t, bool[] s, int m)
{
    int c = 0;
    for (int i = 0; i < 4; i++)
    {
        if (CzyDobry(i, m, t, s) == true)
        {
            if (s[i] == false)
            {
                Console.WriteLine("Błąd sumienia!");
                c++;
            }
        }
    }
    if (c == 0) return true;
    else return false;
}

// DOBRZE: jedna odpowiedzialność (tylko weryfikacja), wczesny return, czytelne nazwy
static bool CzyZasadaSumieniaSpelniona(int trybDefinicji, bool[,] oceny, bool[] czySprawiedliwy)
{
    for (int nrCzynu = 0; nrCzynu < czySprawiedliwy.Length; nrCzynu++)
    {
        bool jestDobry = CzyCzynDobry(nrCzynu, trybDefinicji, oceny, czySprawiedliwy);
        if (jestDobry && !czySprawiedliwy[nrCzynu])
            return false;
    }

    return true;
}
```

---

## 2. Wspólny cel gry, szkielet rozgrywki i kontrakt zdarzeń

### Cel gry (wspólny dla wszystkich wariantów)

**Zadaniem gracza jest przetrwanie wszystkich 5 tur bez utraty całego zapasu stabilności (start: `3` pkt).**

Na początku każdej tury losowe zdarzenie zaburza układ sił w świecie gry, co może doprowadzić do złamania jednej lub kilku z **3 zasad równowagi**. Gracz dysponuje w każdej turze ograniczonym budżetem **2 punktów akcji** i musi tak zmodyfikować opinie autorytetów albo przełączyć obowiązującą definicję słuszności, aby **na koniec tury wszystkie 3 zasady były jednocześnie spełnione (`[OK]`)**.

* Jeśli na koniec tury wszystkie 3 zasady są spełnione — gracz bezpiecznie przechodzi do kolejnej tury.
* Jeśli choć jedna zasada jest złamana (`[BŁĄD]`) — świat traci `1` punkt stabilności.
* **Przegrana:** stabilność spada do `0` przed końcem 5. tury.
* **Wygrana:** ukończenie 5. tury ze stabilnością większą od `0` (zakończenie zależy od tego, jaki tryb definicji obowiązywał na końcu gry).

### Przebieg rozgrywki i kontrakt zdarzeń losowych

1. **Inicjalizacja:** Utworzenie tablic nazw (`string[]`), początkowej **macierzy ocen autorytetów (`bool[,]`)** oraz **tablicy cech niezależnych (`bool[]`)**. Stan początkowy musi spełniać wszystkie 3 zasady. Zasoby początkowe: stabilność = `3`, punkty akcji na turę = `2`, początkowy tryb definicji = `1`.
2. **Początek tury — zdarzenie losowe (obowiązkowe `Random`):**
   * W każdej turze zachodzi dokładnie **1 zdarzenie** losowane z puli **minimum 3 typów**:
     1. *Pojedyncza zmiana zdania:* losowy autorytet zmienia ocenę 1 losowego obiektu (negacja 1 komórki w **macierzy ocen autorytetów `bool[,]`**).
     2. *Kryzys podwójny:* zmiana 2 **różnych** komórek w **macierzy ocen autorytetów `bool[,]`** w jednej turze (zmusza gracza do decyzji przy budżecie `2` pkt akcji).
     3. *Wstrząs zewnętrzny:* zmiana 1 elementu w **tablicy cech niezależnych `bool[]`** **albo** nagłe wymuszenie zmiany aktywnego trybu definicji (`trybDefinicji`) na inny.
   * **Zakaz „pustych” zdarzeń i stanów nierozwiązywalnych (balans):**
     * Zdarzenie musi gwarantować realną zmianę stanu (nie wolno wylosować tej samej komórki dwa razy w kryzysie podwójnym ani „zmienić” trybu na ten sam, który już obowiązuje).
     * Zmiana w tablicy cech niezależnych (`bool[]`) **nie może** doprowadzić do stanu matematycznie nierozwiązywalnego (np. usunięcia ostatniego sprawiedliwego czynu lub ostatniej bezpiecznej i pilnej procedury). Jeśli wylosowana zmiana naruszałaby ten warunek, funkcja zdarzenia powinna wylosować inny obiekt albo inny typ zdarzenia.
   * Gra wyświetla czytelny komunikat fabularny opisujący, co dokładnie się zmieniło.
3. **Faza decyzji gracza (pętla `while` w ramach tury):**
   * Wyświetlenie czytelnej tabeli stanu wraz z wyliczoną kolumną wynikową i podglądem 3 zasad (`[OK]` / `[BŁĄD]`).
   * Menu akcji:
     1. **Wpływ na autorytet (koszt: 1 pkt)** — zmiana jednej wybranej wartości w **macierzy ocen autorytetów `bool[,]`** na przeciwną (`!`).
     2. **Zmiana trybu definicji (koszt: 2 pkt)** — przełączenie `trybDefinicji` między `1`, `2` i `3`.
     3. **Zakończenie tury** — przejście do rozliczenia.
4. **Rozliczenie tury:** Wywołanie 3 funkcji kontrolnych. Jeśli choć jedna zwróci `false`, gracz traci `1` punkt stabilności, a gra wskazuje, które zasady zostały złamane.
5. **Koniec gry i 4 zakończenia:** 1 komunikat porażki (stabilność = `0`) oraz 3 różne epilogi zwycięstwa zależne od końcowego `trybDefinicji` (`1`, `2` lub `3`).

---

## 3. Warianty tematyczne projektu

Student wybiera **jeden** z poniższych trzech scenariuszy. Wszystkie mają zbliżony poziom trudności w części bazowej (80 pkt z PPRG) oraz identyczny czas gry (**5 tur**, stabilność = `3`, budżet = `2` pkt na turę).

### Wariant 1: „Kronikarz z Aten” *(klasyczny dylemat Eutyfrona)*

* **Rola gracza:** Kronikarz spisujący święte Tablice Prawa w Atenach podczas pięciogodzinnego sporu na Olimpie.
* **Cel gry w tym wariancie:** Utrzymać spójność Tablic Prawa przez 5 godzin sporu bogów, nie dopuszczając, by sprzeczne kaprysy Olimpu doprowadziły do upadku porządku w Atenach (`stabilnosc > 0`).
* **Oś dylematu:** Czy czyn jest dobry, bo lubią go bogowie, czy bogowie powinni go lubić, bo jest sprawiedliwy sam w sobie?

**Model danych:**
* `string[] bogowie` (`3`): `Zeus`, `Atena`, `Ares`
* `string[] czyny` (`4`): np. `Obrona miasta`, `Złamanie przysięgi`, `Pomoc wędrowcowi`, `Zemsta rodowa`
* `bool[,] lubi` (`3x4`) — macierz ocen autorytetów (czy dany bóg popiera dany czyn)
* `bool[] sprawiedliwy` (`4`) — tablica cech niezależnych (startowo np. 2 razy `true`, 2 razy `false`; warunek balansu: zawsze min. 1 `true` i min. 1 `false`)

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
1. **Przygotuj stan gry w `Main`:** Zadeklaruj stałe `const` (koszty, limity, kody trybów), tablice `bogowie`, `czyny`, `lubi` (`3x4`), `sprawiedliwy` (`4`) oraz zmienne `trybDefinicji`, `stabilnosc`, `punktyPerswazji`.
2. **Zaimplementuj dylemat Eutyfrona jako funkcję:** Napisz `static bool CzyCzynDobry(int nrCzynu, int tryb, bool[,] lubi, bool[] sprawiedliwy)`, używając `switch` dla 3 kryteriów.
3. **Napisz 3 czyste funkcje sprawdzające zasady miasta:** Osobne funkcje `bool` dla Sensu, Autorytetu i Sumienia (bez `Console`, z `early return`).
4. **Zaimplementuj generator zdarzeń:** Napisz funkcję `WykonajZdarzenieLosowe(...)` korzystającą z `Random.Shared`, obsługującą min. 3 typy zdarzeń bez pustych tur i bez kasowania ostatniego czynu sprawiedliwego/niesprawiedliwego.
5. **Oddziel wyświetlanie od logiki:** Napisz funkcje `void` drukujące tabelę macierzy z kolumną `Dobry?` oraz raport `[OK]` / `[BŁĄD]` dla każdej zasady.
6. **Zbuduj pętlę 5 godzin i 4 zakończenia:** Obsłuż menu gracza z walidacją `int.TryParse`, rozliczaj `stabilnosc` na końcu każdej godziny i wyświetl właściwy epilog.

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* Dodatkowy tryb **kampanii fabularnej** (wybierany w menu startowym obok trybu losowego) — 5 skryptowanych, narastających zdarzeń z opisami.
* *Rozszerzenie B:* **Tryb „Wyroczni”** — funkcja podpowiedzi, która na kopii macierzy `lubi` sprawdza po kolei każdą pojedynczą zmianę za `1` pkt i wskazuje ruch, po którym wszystkie 3 zasady miasta stają się jednocześnie prawdziwe (`[OK]`), albo informuje, że jeden punkt nie wystarczy.

---

### Wariant 2: „Kurier Prawdy” *(dylemat Eutyfrona w mediach)*

* **Rola gracza:** Sekretarz redakcji składający pierwszą stronę gazety przez 5 dni tygodnia.
* **Cel gry w tym wariancie:** Zamknąć 5 kolejnych wydań gazety bez utraty zaufania czytelników i wydawcy (`reputacja > 0`), dbając o to, by na okładce zawsze było co drukować, bez ryzyka procesu sądowego i przy akceptacji budżetu.
* **Oś dylematu:** Czy informacja zasługuje na druk, bo zatwierdziło ją kolegium redakcyjne, czy kolegium powinno ją zatwierdzić, bo potwierdzają ją fakty?

**Model danych:**
* `string[] redakcja` (`4`): `Naczelny`, `Wydawca`, `Prawnik`, `Reporter`
* `string[] tematy` (`4`): np. `Afera w ratuszu`, `Plotka o gwiazdach`, `Raport o smogu`, `Wyciek z banku`
* `bool[,] zgoda` (`4x4`) — macierz ocen autorytetów (poparcie redaktorów dla tematów)
* `bool[] potwierdzone` (`4`) — tablica cech niezależnych (startowo min. 2 razy `true`; warunek balansu: zawsze min. 1 temat `potwierdzone == true`)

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
1. **Zdefiniuj model redakcji:** Utwórz stałe `const` oraz tablice `redakcja` (`4`), `tematy` (`4`), `zgoda` (`4x4`) i `potwierdzone` (`4`).
2. **Zaimplementuj liczenie głosów i regułę druku:** Napisz pomocniczą funkcję `PoliczGlosy(bool[,] zgoda, int nrTematu)` oraz `CzyDoDruku(...)` obsługującą 3 tryby.
3. **Napisz 3 czyste funkcje kontrolne wydania:** Zaimplementuj `CzyJestCoDrukowac`, `CzyBezpiecznePrawnie` (z warunkiem `||`) oraz `CzyBudzetSieSpina`.
4. **Dodaj losowe zdarzenia dnia:** Stwórz funkcję opartą na `Random.Shared` z min. 3 typami zdarzeń (zmiana zdania 1 osoby w `zgoda`, kryzys 2 osób w `zgoda`, zmiana statusu w `potwierdzone` z zachowaniem min. 1 potwierdzonego tematu).
5. **Obsłuż dzień roboczy i walidację:** W pętli 5 dni pozwól graczowi wydawać punkty perswazji na zmianę zdania redaktora lub zmianę polityki; zabezpiecz wejście przed literami i błędnymi indeksami.
6. **Zaimplementuj licznik reputacji i epilogi:** Błąd w dowolnej funkcji kontrolnej na końcu dnia obniża `reputacja` o `1`. Po 5 dniach wyświetl profil gazety zgodny z końcową polityką.

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* **Symulator „Co jeśli?”** — funkcja przeszukująca w podwójnej pętli kopię macierzy `zgoda` i wskazująca pojedynczy ruch za `1` pkt, po którym wszystkie 3 zasady wydania są jednocześnie spełnione (`[OK]`), albo informująca, że jeden ruch nie wystarczy.
* *Rozszerzenie B:* **Mechanizm „Cofnij ruch”** w obrębie tury (kopia zapasowa stanu sprzed akcji) oraz eksport kroniki wszystkich 5 wydań do pliku `.txt` (`File.WriteAllText`).

---

### Wariant 3: „Rdzeń Decyzyjny” *(dylemat Eutyfrona w etyce AI)*

* **Rola gracza:** Operator bezpieczeństwa nadzorujący rdzeń AI na uszkodzonej stacji orbitalnej przez 5 cykli awarii.
* **Cel gry w tym wariancie:** Przeprowadzić stację przez 5 cykli awarii bez zniszczenia kadłuba (`integralnosc > 0`), dbając o to, by rdzeń uruchamiał pilne procedury ratunkowe, nigdy nie łamał Pierwszego Prawa i pozostawał spójny z modułem Logiki.
* **Oś dylematu:** Czy procedura ratunkowa jest słuszna, bo przegłosowały ją moduły AI, czy moduły powinny ją wybrać, bo obiektywnie jest bezpieczna i pilna?

**Model danych:**
* `string[] moduly` (`3`): `Logika`, `Ekonomia`, `Ochrona`
* `string[] procedury` (`4`): np. `Odcięcie sekcji B`, `Zrzut chłodziwa`, `Restart reaktora`, `Ewakuacja kapsuł`
* `bool[,] akceptuje` (`3x4`) — macierz ocen autorytetów (zgoda modułów AI na uruchomienie procedur)
* `bool[] bezpieczna` (`4`) oraz `bool[] pilna` (`4`) — dwie tablice cech niezależnych (warunek balansu: zawsze musi istnieć min. 1 procedura, dla której jednocześnie `bezpieczna[p] == true` oraz `pilna[p] == true`)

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
1. **Przygotuj dane stacji orbitalnej:** Zadeklaruj stałe `const` oraz tablice `moduly` (`3`), `procedury` (`4`), `akceptuje` (`3x4`), `bezpieczna` (`4`) i `pilna` (`4`).
2. **Zbuduj funkcję decyzyjną rdzenia:** Napisz `CzyUruchomic(...)` łączącą w trybie 3 obie tablice cech operatorem koniunkcji `&&`.
3. **Zaimplementuj 3 czyste zasady bezpieczeństwa:** Osobne funkcje `bool` dla Reakcji, Pierwszego Prawa i Spójności Logiki.
4. **Wprowadź losowe zdarzenia cyklu:** Napisz funkcję z `Random.Shared` obsługującą min. 3 typy awarii (błąd 1 modułu w `akceptuje`, konflikt 2 modułów w `akceptuje`, zmiana flagi w `bezpieczna` lub `pilna` z zachowaniem warunku balansu).
5. **Stwórz panel operatora na 5 cykli:** Zbuduj główną pętlę z tabelą procedur, podglądem zasad i menu akcji (korekta oceny modułu za `1` pkt, przełączenie protokołu za `2` pkt, zatwierdzenie cyklu) z pełną walidacją wejścia.
6. **Rozlicz integralność i raport końcowy:** Złamanie choć jednej zasady zmniejsza `integralnosc` o `1`. Po 5 cyklach (lub spadku do `0`) wypisz raport z misji odpowiadający finałowemu protokołowi.

**Rozszerzenia domenowe (do wyboru w puli dodatkowej PPRG — 10 pkt każde):**
* *Rozszerzenie A:* **Głosowanie ważone** (`int[] wagi` o wartościach `1..3` dla modułów) oraz nowa akcja w menu pozwalająca przekalibrować wagę wybranego modułu.
* *Rozszerzenie B:* **Tryb „Czarnej Skrzynki”** (osobna opcja w menu głównym) — gra losuje i ukrywa przed graczem aktywny protokół; gracz ma 3 tury testów na macierzy `akceptuje` i musi wydedukować, która zasada rządzi rdzeniem.

---

## 4. Punktacja — Podstawy programowania (PPRG, maks. 100 pkt)

Projekt podzielony jest na **część bazową (80 pkt)** oraz **rozszerzenia dodatkowe (maks. 20 pkt)**. Punkty zdobyte w tym zadaniu sumują się z wynikami z pozostałych zadań z przedmiotu PPRG.

| Obszar | Szczegółowe kryterium | Maks. pkt |
|---|---|---:|
| **1. Model danych (8 pkt)** | Poprawne tablice 1D/2D (`bool[]`, `bool[,]`, `string[]`) i spójny stan początkowy spełniający zasady | 4 |
| | Konsekwentne użycie `.Length`, `.GetLength(0)`, `.GetLength(1)` bez wpisywania wymiarów „na sztywno” | 4 |
| **2. Silnik dylematu (18 pkt)** | Poprawna implementacja 3 trybów definicji (po 3 pkt za tryb) | 9 |
| | Poprawna implementacja 3 zasad równowagi jako osobnych funkcji `bool` z obsługą przypadków brzegowych (po 3 pkt za zasadę) | 9 |
| **3. Zdarzenia i `Random` (10 pkt)** | Poprawne użycie `Random.Shared` lub jednej instancji `Random` (brak `new Random()` w pętli) | 3 |
| | Min. 3 typy zdarzeń zmieniających 1–2 elementy stanu, brak „pustych” tur, zabezpieczenie balansu i czytelny opis zdarzenia | 7 |
| **4. Pętla gry i akcje (14 pkt)** | Pętla 5 tur, budżet 2 punktów akcji na turę oraz blokada wydawania punktów poniżej `0` | 5 |
| | Działające akcje (zmiana w `bool[,]` za 1 pkt, zmiana trybu za 2 pkt, wcześniejsze zakończenie tury) | 5 |
| | Licznik stabilności/reputacji/integralności, warunek porażki oraz 4 zróżnicowane zakończenia (porażka + 3 tryby) | 4 |
| **5. Interfejs i walidacja (10 pkt)** | Czytelna tabela stanu świata oraz jasny raport `[OK]` / `[BŁĄD]` dla każdej z 3 zasad | 5 |
| | Pełna odporność na błędne dane wejściowe (`int.TryParse`, walidacja zakresów lub bezpieczne prompty z `Spectre.Console`) | 5 |
| **6. SRP i Clean Code (20 pkt)** | **SRP na poziomie funkcji:** krótki `Main`, ścisłe oddzielenie funkcji logiki (bez `Console`) od funkcji I/O, brak modyfikacji stanu wewnątrz funkcji sprawdzających | 6 |
| | **DRY i struktura funkcji:** zwięzłe funkcje, brak kopiowania kodu (np. wspólna funkcja wczytywania liczb z zakresu), płytkie zagnieżdżenie i `early return` | 5 |
| | **Czytelność wyrażeń i stałe:** nazwane stałe `const` zamiast magicznych liczb oraz czyste wyrażenia boolowskie (bez `== true` i zbędnych `if/else`) | 4 |
| | **Nazewnictwo i higiena pliku:** znaczące nazwy w jednym języku (`PascalCase`/`camelCase`), brak martwego/zakomentowanego kodu, nieużywanych zmiennych i ostrzeżeń, spójne wcięcia | 5 |
| **Razem: część bazowa PPRG** | | **80** |
| **7. Rozszerzenia dodatkowe (maks. 20 pkt)** | **Maksymalnie 2 wybrane rozszerzenia po 10 pkt każde** *(naliczane wyłącznie po uzyskaniu min. 50/80 pkt z części bazowej)*:<br>• **Rozszerzenie domenowe A lub B** ze swojego wariantu (10 pkt)<br>• **Rozbudowa UI w `Spectre.Console`:** użycie `Table`, `Panel`/`Rule`, wyróżnianie konfliktów kolorami oraz `SelectionPrompt` (10 pkt)<br>• **Rozbudowany zestaw testów jednostkowych (xUnit/NUnit):** min. 10 testów z użyciem `[Theory]`/`[InlineData]` pokrywających wszystkie 3 tryby, wszystkie 3 zasady oraz przypadki brzegowe — ponad minimalne 3 testy wymagane w WPR (10 pkt) | **20** |
| **RAZEM (PPRG)** | | **100** |

### Warunki formalne i obrona (PPRG)

* **Kompilacja:** Projekt, który się nie kompiluje, otrzymuje automatycznie `0 pkt`.
* **Krótka obrona kodu (3–5 min):** Student uruchamia grę na zajęciach, wyjaśnia działanie wskazanej funkcji (w tym rozdział odpowiedzialności między logiką a konsolą) oraz wprowadza drobną modyfikację na żywo (np. zmianę kosztu akcji lub progu większości). Brak umiejętności wytłumaczenia własnego kodu skutkuje obniżeniem punktacji z PPRG do `0 pkt`.

---

## 5. Wymagania i punktacja — Warsztat programisty (WPR, maks. 100 pkt)

Ten sam projekt musi być prowadzony w repozytorium GitHub z zachowaniem standardów pracy z systemem kontroli wersji, publikacji dokumentacji oraz automatyzacji. Punkty z WPR sumują się z pozostałymi zadaniami z przedmiotu WPR.

### Wymagania WPR

1. **Historia Git, gałęzie, wersjonowanie i konflikty:**
   * Poprawny plik `.gitignore` dla .NET (brak `bin/`, `obj/` oraz plików lokalnych IDE) i kompletny plik `README.md`.
   * Regularna, przyrostowa historia pracy (min. 10–12 logicznych commitów z czytelnymi opisami, np. `feat:`, `fix:`, `docs:`).
   * Praca na gałęziach: `main` jako gałąź stabilna oraz min. 3 gałęzie robocze (`feature/...`, `fix/...`) poprawnie scalone do `main`.
   * Wersjonowanie: min. 2 tagi wersji (np. `v0.1`, `v1.0`) oraz widoczny cykl zgłoszenia/naprawy błędu.
   * Widoczny w historii, poprawnie rozwiązany **konflikt scalania (*merge conflict*)** między gałęziami (bez nadpisywania historii przez `git push --force`).
2. **Strona projektu na GitHub Pages:**
   * Aktywna strona opublikowana przez **GitHub Pages** (z `/docs`, `gh-pages` lub przez GitHub Actions), podlinkowana w `README.md` oraz w opisie repozytorium.
   * Zawartość strony: opis wybranego wariantu gry (cel, dylemat Eutyfrona, zasady), instrukcja kompilacji i uruchomienia (`dotnet run`), zrzut ekranu lub GIF z rozgrywki, opis rozszerzeń oraz link do repozytorium.
3. **GitHub Workflows (Actions) i stabilność projektu:**
   * Plik `.github/workflows/*.yml` uruchamiany automatycznie na `push` i `pull_request` do `main`.
   * Automatyczne pobranie kodu (`actions/checkout`), konfiguracja .NET (`actions/setup-dotnet`), budowanie (`dotnet build`) oraz uruchomienie testów (`dotnet test` — na potrzeby WPR wymagany jest minimalny zestaw **co najmniej 3 podstawowych testów** funkcji logiki).
   * Dynamiczny **status badge** w `README.md` pokazujący bieżącą stabilność projektu (`passing` / `failing`).
   * Historia w zakładce **Actions** zawierająca co najmniej jedno uruchomienie zakończone błędem (`failed`) oraz kolejną poprawkę przywracającą status `passing` na `main`.

### Tabela oceniania — Warsztat programisty (WPR, maks. 100 pkt)

| Obszar | Szczegółowe kryterium | Maks. pkt |
|---|---|---:|
| **1. Historia Git i higiena repozytorium (40 pkt)** | Poprawny `.gitignore` (brak `bin/`, `obj/`, śmieci IDE) i uporządkowane `README.md` | 6 |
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

### Warunki formalne i weryfikacja (WPR)

* **Autentyczność historii:** Repozytorium utworzone tuż przed terminem oddania z jednym zbiorczym commitem otrzymuje `0 pkt` za obszar 1 (*Historia Git*).
* **Stabilność wersji końcowej:** Ostatni commit na gałęzi `main` w dniu oddania musi przechodzić workflow ze statusem `passing`.
* **Weryfikacja na żywo (2–3 min podczas obrony):** Student wskazuje w grafie historii (`git log --graph` lub *Insights → Network*) miejsce rozwiązania konfliktu scalania, tłumaczy działanie sekcji `on`, `jobs`, `steps` w pliku workflow oraz wyjaśnia działanie status badge w `README.md`.
