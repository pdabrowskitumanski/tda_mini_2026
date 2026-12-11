# Topologiczna Analiza Danych (TDA) — sylabus wykładu

**Format:** 21 jednostek tematycznych, ~90 min każda (opcje kompresji do 15 sesji — patrz Aneks B)
**Filozofia konstrukcji:** realne podstawy → kanon klasyczny → statystyka i reprezentacje → rozszerzenia spektralne/geometryczne (własny obszar badawczy) → grafy → ML i zastosowania

---

## Wymagania wstępne

**Twarde wymagania (zakładane od Wykładu 1):**
- Algebra liniowa: przestrzenie wektorowe, przekształcenia liniowe, jądro/obraz, przestrzenie ilorazowe, wartości/wektory własne, macierze symetryczne/dodatnio półokreślone
- Podstawy analizy rzeczywistej: przestrzenie metryczne, ciągłość, zwartość
- Podstawy teorii grafów: wierzchołki/krawędzie, spójność

**Uwaga o algebrze abstrakcyjnej:** kurs celowo unika teorii grup jako osobnego wymagania. Pracując nad ciałem (typowo ℤ/2ℤ), grupy homologii stają się przestrzeniami ilorazowymi — czysta algebra liniowa. Jedyne dwa miejsca, gdzie pojawia się coś więcej (moduły perystencji nad k[t] w W10, grupa podstawowa π₁ w W17), są podane jako samodzielne, nieformalne dygresje typu „czarna skrzynka" — nie wymagają wcześniejszego wprowadzenia teorii grup.

**Wbudowane w kurs, ale warto zasygnalizować do samodzielnego powtórzenia:**
- Ogólna topologia (W1 to pokrywa, ale wcześniejsza styczność pomaga w tempie)
- Podstawy rachunku prawdopodobieństwa (miary probabilistyczne) — potrzebne od W6 (transport optymalny) i W11 (statystyka topologiczna); przy braku kursu teorii miary, ograniczyć W6 do przypadku dyskretnego/skończonego nośnika
- Analiza wielu zmiennych / rozmaitości — pomocne dla teorii Morse'a (W8); pełne moduły różniczkowe (Hodge/de Rham w W16) traktować jako opcjonalny dodatek, nie wymóg
- Podstawy analizy funkcjonalnej (przestrzeń Hilberta) — krótkie przypomnienie wystarczy przy W12 (landscapes/images jako elementy przestrzeni Hilberta)

---

## Struktura kursu

| Część | Zakres | Wykłady |
|---|---|---|
| I | Fundamenty | 1–2 |
| II | Geometria i wymiar danych | 3–6 |
| III | Topologia danych: kanon | 7–10 |
| IV | Statystyka, reprezentacje, dynamika perystencji | 11–14 |
| V | Rozszerzenia spektralne i geometryczne TDA | 15–17 |
| VI | Grafy | 18–19 |
| VII | ML i zastosowania | 20–21 |

---

## Część I — Fundamenty

### Wykład 1. Podstawy topologii ogólnej *(nowy)*
Przestrzenie topologiczne, ciągłość, homeomorfizm, homotopia, przestrzenie metryczne.
**Cel:** dać podstawę pod „Wprowadzenie do topologii danych" (W7), które bez tego nie ma się na czym oprzeć.

### Wykład 2. Algebra liniowa homologii: kompleksy łańcuchowe nad ciałem *(nowy, wcześniej „algebra dla topologii")*
Przestrzenie wektorowe i ilorazowe, operator brzegu jako macierz, ∂²=0, liczby Bettiego jako dim H_k (twierdzenie o rzędzie i jądrze zastosowane dwukrotnie).
**Kluczowe uproszczenie:** praca nad ciałem eliminuje potrzebę teorii grup — patrz sekcja „Wymagania wstępne".

---

## Część II — Geometria i wymiar danych

### Wykład 3. Geometria danych wysokowymiarowych *[oryginalny #1]*
- „Przekleństwo wymiarowości": koncentracja miary, zanik kontrastu odległości (wszystkie punkty stają się „prawie równoodległe")
- Paradoksy objętości w wysokich wymiarach (objętość kuli vs sześcianu, zjawisko cienkiej powłoki)
- Niestabilność najbliższego sąsiada jako konsekwencja powyższego — dlaczego klasyczne metryki zawodzą
- Hipoteza rozmaitości (manifold hypothesis): dane leżą blisko rozmaitości o wymiarze wewnętrznym dużo mniejszym niż wymiar otoczenia
- Krótkie wprowadzenie triangulacji Delaunaya/diagramu Woronoja jako zapowiedź kompleksów Alpha (W9)

### Wykład 4. Redukcja wymiarowości *[oryginalny #2]*
- Metody liniowe: PCA, skalowanie wielowymiarowe (MDS, klasyczne i metryczne)
- Metody nieliniowe: Isomap, LLE, t-SNE, UMAP
- Kompromis: zachowanie struktury lokalnej vs globalnej
- Co ginie przy redukcji wymiaru — deformacje topologiczne wprowadzane przez t-SNE/UMAP (sztuczne rozdzielanie/sklejanie klastrów) jako motywacja dla podejścia topologicznego zamiast czysto geometrycznego
- Przykład zastosowania: UMAP na embeddingach ESM2 białek węzłowych jako pomost do własnych badań prowadzącego

### Wykład 5. Teoria wymiaru danych i metody estymacji wymiaru *[oryginalny #3]*
- Definicje wymiaru: topologiczny (pokryciowy), Hausdorffa, fraktalny
- Estymatory: wymiar korelacyjny (Grassberger–Procaccia), estymator największej wiarygodności (Levina–Bickel MLE), metody lokalnego PCA, TwoNN
- Wymiar wewnętrzny jako deskryptor danych — zastosowania w analizie generalizacji sieci głębokich
- Pułapki praktyczne: czułość na szum, wymagana liczność próby, obciążenie estymatorów w wysokich wymiarach

### Wykład 6. Dynamika danych: transport optymalny, geodezje, zanurzenia Takensa *[oryginalny #4, rozszerzony]*
- Odległość Wassersteina, geodezje w przestrzeni Wassersteina, barycentra
- Dynamika chmur punktów jako ścieżka w przestrzeni miar
- Twierdzenie Takensa o zanurzeniu z opóźnieniem (rekonstrukcja atraktora z szeregu czasowego) — samodzielny wynik z teorii układów dynamicznych, nie wymaga jeszcze PH
- Domknięcie koncepcyjne: krzywizna Ricciego jako wypukłość entropii wzdłuż geodezji Wassersteina (Lott–Villani–Sturm) — przygotowanie pod W19

---

## Część III — Topologia danych: kanon

### Wykład 7. Wprowadzenie do topologii danych *[oryginalny #5]*
- Motywacja: dlaczego sama geometria (odległości) nie wystarcza — potrzeba opisu jakościowego/kształtu
- Chmura punktów jako próbka z przestrzeni topologicznej; wnioskowanie typu homotopijnego z próbki skończonej
- Ilustracyjne przykłady „na oko": okrąg, ósemka, torus jako chmury punktów — co je odróżnia topologicznie
- Mapa drogowa kursu: zapowiedź teorii Morse'a, kompleksów symplicjalnych i perystencji jako narzędzi realizujących ten program

### Wykład 8. Teoria Morse'a *[oryginalny #6]*
- Funkcje Morse'a, punkty krytyczne, indeks punktu krytycznego
- Dekompozycja uchwytowa (handle decomposition) / struktura CW wynikająca z punktów krytycznych
- Nierówności Morse'a wiążące liczbę punktów krytycznych z liczbami Bettiego
- Dyskretna teoria Morse'a (Forman) — znaczenie obliczeniowe, redukcja rozmiaru kompleksu bez zmiany typu homotopii
- Pomost do W10: zbiory podpoziomicowe funkcji Morse'a jako koncepcyjny poprzednik filtracji w persystencji

### Wykład 9. Kompleksy symplicjalne i homologia *[oryginalny #7]*
- Definicja kompleksu symplicjalnego
- **Kompleksy Vietoris–Rips, Čech, Alpha** — trzy standardowe konstrukcje z chmury punktów, nierówność Rips(r) ⊆ Čech(r) ⊆ Rips(2r)
- Alpha wymaga triangulacji Delaunaya/diagramu Woronoja — krótkie samodzielne wprowadzenie, jeśli W3 tego nie pokryło

### Wykład 10. Persistent homology *[oryginalny #8]*
- Filtracja, kod kreskowy (barcode), diagram perystencji
- Moduły perystencji jako moduły graficzne nad k[t] (Zomorodian–Carlsson) — podane jako twierdzenie czarnej skrzynki uzasadniające istnienie barcode'ów
- **Twierdzenie o stabilności — pierwsze podejście:** Cohen-Steiner–Edelsbrunner–Harer (2007), odległość bottleneck, komunikat: „dlaczego persystencja jest wiarygodna na zaszumionych danych"

---

## Część IV — Statystyka, reprezentacje, dynamika perystencji

### Wykład 11. Statystyka topologiczna *[oryginalny #9]*
Wnioskowanie statystyczne dla perystencji: pasma ufności dla landscapes, metody bootstrapowe, wczesne testy hipotez.

### Wykład 12. Reprezentacje persistent homology *[oryginalny #10]*
- Landscapes, images, jądra (kernels)
- **Twierdzenie o stabilności — drugie podejście (uogólnione):** stabilność L_p (Cohen-Steiner–Edelsbrunner–Harer–Mileyko), algebraiczne twierdzenie o stabilności (Chazal i in.) via odległość interleaving, twierdzenie o izometrii (d_I = d_B dla modułów jednoparametrowych)
- **Multiparameter persistence jako domknięcie tematu stabilności:** dekompozycja modułów wieloparametrowych jest niestabilna w precyzyjnym sensie; rozszerzenie twierdzenia o izometrii na ogólne posety pozostaje otwarte (wynik ze stycznia 2026) — most do części V

### Wykład 13. Persystencja układów dynamicznych *(nowy)*
- Zanurzenie z opóźnieniem + persistent homology do wykrywania okresowości i quasi-okresowości
- Evolutionary homology (Cang i in.) dla sprzężonych oscylatorów
- Indeks Conleya w ujęciu perystencji

### Wykład 14. Mapper algorithm *[oryginalny #11]*
- Kroki algorytmu: funkcja soczewki (lens/filter), pokrycie przedziału obrazu, klastrowanie przeciwobrazów, nerw pokrycia jako graf wyjściowy
- Wybór parametrów: funkcja filtrująca, procent nakładania pokrycia, rozdzielczość — i jak te wybory zmieniają wynikowy graf
- Interpretacja grafu Mappera: węzły jako klastry, krawędzie jako nakładanie się klastrów
- Flagowy przykład: Nicolau–Levine–Carlsson (PNAS 2011) — odkrycie podgrupy raka piersi metodą Progression Analysis of Disease

---

## Część V — Rozszerzenia spektralne i geometryczne TDA

### Wykład 15. Laplasjany perystentne (spectral TDA) *(nowy)*
Laplasjan kombinatoryczny → perystentny Laplasjan kombinatoryczny. Widmo harmoniczne = homologia (odzyskuje liczby Bettiego), widmo niehармoniczne = geometria niewidoczna dla PH. Koncepcyjny zawias całej Części V.

### Wykład 16. Uogólnienia: snopy, ścieżki, Dirac, Quantum TDA *(nowy)*
- Perystentne Laplasjany snopowe (dane etykietowane/ważone)
- Perystentne Laplasjany ścieżkowe (grafy skierowane)
- **Ewolucyjna / perystentna teoria de Rhama–Hodge'a** *(dla odbiorców ze znajomością form różniczkowych — oznaczyć jako materiał zaawansowany, nieobowiązkowy)*: przeniesienie tej samej logiki „jądro = topologia, widmo = geometria" z obiektów kombinatorycznych na gładkie rozmaitości; ewolucyjne Laplasjany Hodge'a, których krotności zerowych wartości własnych odtwarzają perystentne liczby Bettiego w wymiarach 0, 1, 2; wersja perystentna (Eulerowska, na siatkach kartezjańskich) jako praktyczna poprawka usuwająca niespójność numeryczną wynikającą z przesiatkowania w oryginalnym ujęciu Lagrange'owskim
- Operator Diraca jako „pierwiastek kwadratowy" Laplasjanu — wspólny mianownik dla wszystkich powyższych wariantów
- **Quantum TDA** (podsekcja zamykająca): kwantowe algorytmy estymacji liczb Bettiego, wykładnicze przyspieszenie teoretyczne, ograniczenie sprzętowe — uczciwy przykład „matematyka poprawna, sprzęt jeszcze nie"

### Wykład 17. Topologia węzłów i krzywych w 3D: Persistence Knotting *(nowy — własny obszar badawczy)*
- Multiscale Gauss linking integral (mGLI)
- Multiscale/persistent Jones polynomial dla otwartych krzywych
- Persistent Khovanov homology
- Khovanov Laplacians/Dirac (2026) — najnowsza synteza tematu
- Ramowanie: „oto autentyczna otwarta granica, i oto jak może wyglądać następny wkład"

---

## Część VI — Grafy

### Wykład 18. Geometria grafów *[oryginalny #12]*
- Grafy jako przestrzenie metryczne (odległość najkrótszej ścieżki)
- Osadzenia grafów, podstawy spektralnej teorii grafów (macierz sąsiedztwa, widmo Laplasjanu grafowego)
- Odległość grafowa vs odległość geodezyjna w przestrzeniach ciągłych — gdzie ta analogia się załamuje
- Modele grafów losowych, zjawiska „small-world"/bezskalowości jako fenomeny geometryczne
- Przygotowanie gruntu pod krzywiznę (W19): widmo Laplasjanu grafowego jako pierwszy „geometryczny" niezmiennik grafu, poza samą kombinatoryką

### Wykład 19. Krzywizna grafów *[oryginalny #13]*
Krzywizna Olliviera–Ricciego wyprowadzona z odległości Wassersteina między miarami sąsiedztwa — otwarcie wykładu od tej derywacji (zamiast podawania wzoru) wykorzystuje materiał z W6.
**Domknięcie syntezy (na końcu wykładu lub jako osobny dodatek):** Topological Optimal Transport (TpOT) — jedna przestrzeń łącząca transport optymalny, homologię perystentną i geometrię grafów, z geodezjami o nieujemnej krzywiźnie Aleksandrowa. Spina klamrą W6 → W10/12 → W19.

---

## Część VII — ML i zastosowania

### Wykład 20. Topologia reprezentacji ML *[oryginalny #14]*
- Topological Deep Learning: przejście od grafów do bogatszych domen kombinatorycznych (kompleksy symplicjalne/komórkowe, hipergrafy, snopy) jako podłoża sieci neuronowych
- Message-passing simplicial networks (Bodnar i in.) — propagacja informacji po sympleksach wyższego rzędu, nie tylko krawędziach
- Neural sheaf diffusion — zastosowanie do przeciwdziałania nadmiernemu wygładzaniu (oversmoothing) i heterofilii w GNN
- Persystencja jako warstwa sieci neuronowej / wektoryzacja dla GNN, straty regularyzujące oparte na topologii
- Ekosystem oprogramowania: TopoX, HyperNetX, XGI, benchmark TopoBench (2024)

### Wykład 21. Zastosowania biomedyczne *[oryginalny #15]*
- Prognozowanie wariantów SARS-CoV-2 (BA.4/BA.5) metodą perystentnych Laplasjanów — przykład predykcji, nie tylko opisu
- Wiązanie białko–ligand, inżynieria białek, głębokie skanowanie mutacyjne (deep mutational scanning) z użyciem topologicznych Laplasjanów
- Odkrywanie podtypów choroby w danych wysokoprzepustowych (nawiązanie do W14 — Mapper)
- Klasyfikacja białek węzłowych jako domknięcie kursu — powrót do W17 i własnego obszaru badawczego prowadzącego
- Kontrapunkt intelektualnej uczciwości: gdzie PH ma mocne, dobrze rozumiane uzasadnienie (proste zadania kształtu) a gdzie sukces empiryczny wyprzedza teoretyczne wyjaśnienie

---

## Aneks A — Lista lektur wg części

**Część I–II (fundamenty, geometria, dynamika):**
- Hatcher, *Algebraic Topology*
- Edelsbrunner & Harer, *Computational Topology: An Introduction*
- Ambrosio & Gigli, *A User's Guide to Optimal Transport*
- Takens, "Detecting Strange Attractors in Turbulence" (1981)

**Część III (kanon):**
- Edelsbrunner, Letscher, Zomorodian, "Topological Persistence and Simplification" (2002)
- Zomorodian & Carlsson, "Computing Persistent Homology" (2005)
- Cohen-Steiner, Edelsbrunner, Harer, "Stability of Persistence Diagrams" (2007)
- Carlsson, "Topology and Data", Bull. AMS (2009)

**Część IV (statystyka, reprezentacje, dynamika perystencji):**
- Bubenik, "Statistical Topological Data Analysis Using Persistence Landscapes" (2015)
- Chazal, de Silva, Glisse, Oudot, *The Structure and Stability of Persistence Modules* (2016)
- Botnan & Lesnick, "An Introduction to Multiparameter Persistence"
- "Multi-Parameter Persistence Modules are Generically Indecomposable" (arXiv 2211.15306)
- García-Redondo, Monod, Wang, "Confidence Bands for Multiparameter Persistence Landscapes" (2026)
- Ali, Needham, Stefanou, Zhou, "On the Hausdorff Stability of Barcodes over Posets" (2026)
- Cang et al., Evolutionary Homology — zastosowania biofizyczne
- Singh, Mémoli, Carlsson, "Topological Methods for the Analysis of High Dimensional Data Sets" (2007) — Mapper
- Nicolau, Levine, Carlsson, PNAS 108(17):7265–7270 (2011) — flagowy przykład zastosowania

**Część V (spektralne/geometryczne rozszerzenia — własny obszar):**
- Su, Liu, Bou Hamdan, Maroulas, Wu, Carlsson, Wei, "TDA and TDL Beyond Persistent Homology — A Review" (arXiv 2507.19504) — główny punkt wejścia
- Wei & Wei, przegląd perystentnych Laplasjanów topologicznych
- Davies, Wan, Sánchez-García, "The Persistent Laplacian for Data Science" (ICML 2023)
- Memoli, Wan i in., *Persistent Laplacians: Properties, Algorithms and Implications*, SIAM J. Math. Data Sci.
- Hansen & Ghrist, "Toward a Spectral Theory of Cellular Sheaves" (2019)
- Ameneyro, Maroulas, Siopsis, "Quantum Persistent Homology" (2022)
- Chen, Zhao, Tong, Wei, "Evolutionary de Rham-Hodge Method" (arXiv 1912.12388, 2019)
- Su, Tong, Wei, "Persistent de Rham-Hodge Laplacians in Eulerian Representation for Manifold Topological Learning", AIMS Mathematics 9(10) (2024)
- Shen, Feng, Li, Lei, Wu, Wei, "Knot Data Analysis Using Multiscale Gauss Link Integral", PNAS 121(42) (2024)
- Song, Li, Wu, Lei, Wei, "Multiscale Jones Polynomial and Persistent Jones Polynomial for Knot Data Analysis", AIMS Mathematics (z arXiv 2411.17331)
- Jones & Wei, Khovanov Laplacians/Dirac (2026)

**Część VI (grafy):**
- Ollivier, oryginalna praca o krzywiźnie Ricciego na grafach
- Lin, Lu, Yau, wariant krzywizny
- "Beyond Distance: Quantifying Point Cloud Dynamics with Persistent Homology and Dynamic Optimal Transport" (arXiv 2603.15683)
- "Topological Optimal Transport for Geometric Cycle Matching", J. Applied and Computational Topology (2025)

**Część VII (ML i zastosowania):**
- Bodnar i in., "Weisfeiler and Lehman Go Topological: Message Passing Simplicial Networks" (ICML 2021)
- Papamarkou i in., "Position: Topological Deep Learning is the New Frontier for Relational Learning" (ICML 2024)
- Bramer & Wei, "Atom-Specific Persistent Homology and Its Application to Protein Flexibility Analysis" (2020)
- Chen, Qiu, Wang, Wei, "Persistent Laplacian Projected Omicron BA.4 and BA.5 to Become New Dominating Variants" (2022)

---

## Aneks B — Opcje kompresji do 15 sesji

Jeśli liczba slotów jest ograniczona do 15:
1. Połączyć W1–W2 (fundamenty) w jedną sesję „przygotowawczą"
2. Połączyć W15–W16 (Laplasjany + uogólnienia) w jedną sesję, ograniczając głębię wariantów snopowych/ścieżkowych/Diraca do przeglądu bez pełnych wyprowadzeń
3. Połączyć W18–W19 (geometria i krzywizna grafów) w jedną sesję, jeśli teoria grafów nie jest centralna dla odbiorców
4. Rozważyć przesunięcie W13 (dynamika perystencji) do materiału opcjonalnego/samodzielnej lektury, jeśli czas jest krytyczny — jest to najbardziej „odczepialny" nowy blok, ponieważ nie jest wymagany dla żadnego późniejszego wykładu
