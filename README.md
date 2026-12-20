# Analiza sprzedaży Amazon India

*Exploratory analysis of 128k Amazon India orders in R: data cleaning, imputation, statistical testing and business insights.*

Projekt analityczny w R Markdown: naprawa uszkodzonego pliku CSV, czyszczenie i uzupełnianie danych, test statystyczny oraz analiza sprzedaży i anulowań.

## Cel

Dane: raport sprzedaży Amazon India z Kaggle (ok. 128 tys. zamówień). Pytania:

1. Czy dane o promocjach pozwalają ocenić ich wpływ na status zamówienia?
2. Który kanał wysyłki (Amazon czy zewnętrzni sprzedawcy, Merchant) ma wyższy odsetek anulowań i jaka jest wartość anulowanych zamówień?
3. Które stany odpowiadają za 80% wartości sprzedaży i czy w pozostałych częściej dochodzi do anulowań?

## Najważniejsze wnioski

- **Kanały wysyłki:** odsetek anulowań jest wyższy u zewnętrznych sprzedawców: ok. 17,5% zamówień vs ok. 12,8% u Amazona. Liczony względem wartości zamówień: ok. 16,5% vs ok. 12,4% (po doliczeniu zwrotów u Merchanta ok. 21,9%). Porównuję kanały po anulowaniach, bo statusy dostawy i zwrotów są raportowane różnie (Amazon prawie ich nie raportuje).
- **Wartość anulowanych zamówień:** w kwotach bezwzględnych wyższa u Amazona (ok. 7,35 mln INR vs ok. 4,27 mln INR u Merchanta, do czego dochodzi ok. 1,4 mln INR zwrotów), co wynika ze skali: Amazon realizuje ponad dwukrotnie większą wartość zamówień (ok. 59,2 mln INR vs ok. 25,9 mln INR).
- **Jakość danych:** ok. 41% anulowanych zamówień nie miało zapisanej kwoty, więc ich wartość jest szacunkiem (mediana anulowanych zamówień dla SKU, kategorii lub ogółu).
- **Promocje:** 98,4% anulowanych zamówień ma zero dyskontów, a wśród zamówień Merchanta bez dyskontów 99% to anulowania. Anulowane zamówienia prawdopodobnie nie mają zapisanych promocji, a liczba dyskontów w dużej mierze koduje kanał realizacji. Test chi-kwadrat daje V Craméra = 0,62 (silny związek), ale na tych danych nie da się ocenić wpływu kuponów na anulowania.
- **Geografia:** 11 stanów generuje ponad 80% wartości sprzedaży (analiza Pareto, tabela poniżej).
- **Anulowania w kraju:** odsetek anulowań jest zbliżony w stanach z top 80% i w pozostałych (ok. 14–15%), więc nie widać różnic między tymi grupami.

## Stany odpowiadające za 80% wartości sprzedaży (analiza Pareto)

|Stan           |Suma zamówień (INR) |Udział |Skumulowany |
|:--------------|:-------------------|:------|:-----------|
|MAHARASHTRA    |12 238 687          |17.0%  |17.0%       |
|KARNATAKA      |9 652 078           |13.4%  |30.5%       |
|TELANGANA      |6 295 044           |8.8%   |39.2%       |
|UTTAR PRADESH  |6 190 325           |8.6%   |47.8%       |
|TAMIL NADU     |5 961 074           |8.3%   |56.1%       |
|DELHI          |4 009 661           |5.6%   |61.7%       |
|KERALA         |3 378 844           |4.7%   |66.4%       |
|WEST BENGAL    |3 210 418           |4.5%   |70.9%       |
|ANDHRA PRADESH |2 887 211           |4.0%   |74.9%       |
|HARYANA        |2 657 156           |3.7%   |78.6%       |
|GUJARAT        |2 591 974           |3.6%   |82.2%       |

Maharashtra i Karnataka razem odpowiadają za ponad 30% wartości zamówień, a pierwsza piątka stanów za ponad połowę (56,1%).

## Czyszczenie danych

- Naprawa wierszy, w których dane z kilku kolumn wpadły do kolumny `index`.
- Uzupełnienie brakujących kwot zamówień medianą ceny jednostkowej dla SKU, a w razie braku dla kategorii; osobne oszacowanie wartości anulowanych zamówień bez kwoty.
- Ujednolicenie kodów pocztowych, nazw stanów i miast (liczba wierszy z podejrzaną nazwą miasta spadła z 986 do 161). Analiza jest prowadzona na poziomie stanów.

## Wykresy

![Statusy zamówień a liczba dyskontów](images/statusy_dyskonty.png)
![Wartość anulowanych zamówień i zwrotów według kanału wysyłki](images/straty_wysylka.png)

## Zawartość repozytorium

- `projekt.Rmd` — kod źródłowy analizy i raportu
- `Projekt.html` — wyrenderowany raport (podgląd bez uruchamiania R)
- `amazon_sales_project.Rproj` — konfiguracja projektu RStudio
- `data/Amazon_Sale_Report.csv` — zbiór danych wejściowych
- `images/` — wykresy użyte w README
- `.gitignore` — reguły ignorowania plików tymczasowych

## Jak uruchomić

1. Otwórz `amazon_sales_project.Rproj` w RStudio.
2. Zainstaluj pakiety: `install.packages(c("tidyverse", "stringi", "scales"))`.
3. Kliknij **Knit** w `projekt.Rmd` lub uruchom w konsoli R:

   ```r
   rmarkdown::render("projekt.Rmd")
   ```
