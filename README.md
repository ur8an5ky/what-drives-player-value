# Co decyduje o wartości rynkowej piłkarza?

Projekt z zakresu eksploracji danych: analiza czynników wpływających na wycenę rynkową zawodników z pięciu czołowych lig europejskich na podstawie danych z Transfermarktu.

## Etap 0. Założenia projektu

### Główne pytanie badawcze

> Jaką część różnic w wycenach rynkowych piłkarzy można wyjaśnić cechami zawodnika (wiek, pozycja), jego występami i statystykami, a jaką samą ligą i klubem, w którym gra?

### Pytania szczegółowe

1. **Wiek:** w jakim wieku wycena zawodnika osiąga maksimum i czy ten szczyt różni się między pozycjami?
2. **Statystyki:** jak wycena zależy od liczby minut, goli i asyst na 90 minut? O ile procent rośnie wycena za dodatkowego gola lub asystę?
3. **Liga:** czy przy podobnych statystykach sama liga podnosi wycenę? Która z lig top 5 wycenia zawodników najwyżej?
4. **Klub:** jak duży wpływ na wycenę ma siła klubu, w którym gra zawodnik?
5. **Forma a historia:** co lepiej przewiduje wycenę — statystyki z bieżącego sezonu czy wycena z poprzedniego sezonu?
6. **Typy zawodników:** jakie grupy zawodników o podobnym profilu statystycznym można wyodrębnić i jak różnią się one wycenami?
7. **Zawodnicy nietypowi:** którzy zawodnicy są wyraźnie przewartościowani lub niedowartościowani względem modelu i co ich łączy?
8. **Jakość przewidywania:** jak dokładnie można przewidzieć wycenę na podstawie dostępnych danych i jakich czynników w nich brakuje?

### Hipotezy robocze

- **H1:** wycena rośnie z wiekiem do około 24–27 lat, a potem spada; u bramkarzy i obrońców szczyt przypada później niż u napastników.
- **H2:** przy podobnych statystykach zawodnicy Premier League mają wyraźnie wyższe wyceny niż zawodnicy pozostałych lig.
- **H3:** liczba rozegranych minut ma większy wpływ na wycenę niż gole i asysty, z wyjątkiem napastników.
- **H4:** poprzednia wycena jest najsilniejszym pojedynczym predyktorem bieżącej wyceny.
- **H5:** wśród zawodników niedowartościowanych przeważają gracze młodzi i grający w słabszych klubach.

### Zakres

| Element | Przyjęte założenie |
|---|---|
| Ligi | Premier League (`GB1`), LaLiga (`ES1`), Serie A (`IT1`), Bundesliga (`L1`), Ligue 1 (`FR1`) |
| Sezony | 2021/22 – 2025/26 (pięć pełnych sezonów po okresie pandemii, która zaburzyła rynek transferowy w latach 2020–2021; zbiór kończy się w lipcu 2026) |
| Jednostka analizy | zawodnik w danym sezonie (para zawodnik–sezon) |
| Zmienna celu | logarytm wyceny rynkowej w euro |
| Moment wyceny | ostatnia wycena zawodnika przed końcem sezonu (do 30 czerwca) |
| Cechy | liczone wyłącznie z meczów rozegranych przed datą wyceny (bez wycieku danych z przyszłości) |
| Minimalny czas gry | 900 minut w lidze w danym sezonie (około 10 pełnych meczów) |
| Bramkarze | wyłączeni z głównego modelu (statystyki ofensywne ich nie opisują), omówieni osobno |
| Podział danych | czasowy: uczenie na sezonach 2021/22 – 2024/25, test na sezonie 2025/26 |

### Czego projekt nie obejmuje

- Ocena stylu gry i podobieństwa zawodników (to temat osobnej pracy).
- Rzeczywiste kwoty transferów — zmienną celu są wyceny Transfermarktu, czyli szacunki społeczności, a nie ceny rynkowe.
- Dane o kontuzjach, wynagrodzeniach i szczegółach kontraktów.

### Dane i narzędzia

- **Dane:** [transfermarkt-datasets](https://www.kaggle.com/datasets/davidcariboo/player-scores) (Kaggle, licencja CC0; [repozytorium na GitHubie](https://github.com/dcaribou/transfermarkt-datasets)), kilkanaście powiązanych tabel: zawodnicy, kluby, rozgrywki, mecze, występy, transfery, historia wycen.
- **Narzędzia:** Python, pandas, scikit-learn, matplotlib/seaborn, Google Colab.

## Plan pracy

- [x] Etap 0. Założenia projektu
- [ ] Etap 1. Poznanie danych
- [ ] Etap 2. Wybór momentu wyceny i zmiennej celu
- [ ] Etap 3. Budowa cech z poszanowaniem czasu
- [ ] Etap 4. Czyszczenie danych
- [ ] Etap 5. Analiza eksploracyjna
- [ ] Etap 6. Przygotowanie danych do modelowania
- [ ] Etap 7. Modelowanie wyceny
- [ ] Etap 8. Grupowanie zawodników
- [ ] Etap 9. Wykrywanie zawodników nietypowych
- [ ] Etap 10. Wnioski i ograniczenia
- [ ] Etap 11. Porządek w repozytorium