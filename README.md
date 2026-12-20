# Analiza sprzedaży Amazon India

*Exploratory analysis of 128k Amazon India orders in R: data cleaning, statistical testing and business insights.*

Projekt analityczny w R Markdown: przygotowanie danych, eksploracja, test statystyczny i wizualizacja sprzedaży.

## Cel

Dane: raport sprzedaży Amazon India z Kaggle (ok. 128 tys. zamówień). Pytania:

1. Jak liczba dyskontów wiąże się ze statusem zamówienia?
2. Który kanał wysyłki generuje największe straty z anulowań i zwrotów?
3. Które stany odpowiadają za 80% przychodu i czy tam częściej dochodzi do problemów z dostawą?

## Najważniejsze wnioski

- **Anulowania:** największy udział anulowanych zamówień jest w grupie bez dyskontów (ok. 1/3 tej grupy).
- **Dyskonty a status:** test chi-kwadrat wykazał istotną zależność, ale wynik należy interpretować ostrożnie, bo odzwierciedla głównie różnice w raportowaniu statusów Amazon vs Merchant.
- **Straty:** Amazon ok. 3,7 mln INR (anulowania); zewnętrzni sprzedawcy ok. 3,2 mln INR (anulowania) + ok. 1,4 mln INR (zwroty), łącznie ok. 4,6 mln INR.
- **Geografia:** 11 stanów generuje ponad 80% wartości sprzedaży (analiza Pareto).
- **Dostawy:** odsetek anulowań jest zbliżony w stanach z top 80% i w pozostałych (ok. 14–15%), czyli nie różni się znacząco w skali kraju.
   
## Stany odpowiadające za 80% przychodu (analiza Pareto)

|Stan           |Suma zamówień (INR) |Udział |Skumulowany |
|:--------------|:-------------------|:------|:-----------|
|MAHARASHTRA    |12 224 770          |17.1%  |17.1%       |
|KARNATAKA      |9 649 981           |13.5%  |30.5%       |
|TELANGANA      |6 290 128           |8.8%   |39.3%       |
|UTTAR PRADESH  |6 186 656           |8.6%   |47.9%       |
|TAMIL NADU     |5 954 349           |8.3%   |56.2%       |
|DELHI          |4 007 579           |5.6%   |61.8%       |
|KERALA         |3 376 968           |4.7%   |66.5%       |
|WEST BENGAL    |3 207 213           |4.5%   |71.0%       |
|ANDHRA PRADESH |2 882 206           |4.0%   |75.0%       |
|HARYANA        |2 654 274           |3.7%   |78.7%       |
|GUJARAT        |2 486 393           |3.5%   |82.2%       |

Maharashtra i Karnataka razem odpowiadają za ponad 30% wartości zamówień, a pierwsza piątka stanów za ponad połowę (56,2%).

## Czyszczenie danych

- Naprawa wierszy, w których dane z kilku kolumn wpadły do kolumny `index`.
- Imputacja brakujących kwot zamówień medianą dla SKU, a w razie braku dla kategorii.
- Ujednolicenie kodów pocztowych, nazw stanów i miast (liczba podejrzanych nazw miast spadła z 986 do 161).

## Wykresy

![Statusy zamówień a liczba dyskontów](images/statusy_dyskonty.png)
![Straty według kanału wysyłki](images/straty_wysylka.png)

## Zawartość repozytorium

- `projekt.Rmd` — kod źródłowy analizy i raportu
- `Projekt.html` — wyrenderowany raport (podgląd bez uruchamiania R)
- `amazon_sales_project.Rproj` — konfiguracja projektu RStudio
- `data/Amazon_Sale_Report.csv` — zbiór danych wejściowych
- `images/` — wykresy użyte w README
- `.gitignore` — reguły ignorowania plików tymczasowych

## Jak uruchomić

1. Otwórz `amazon_sales_project.Rproj` w RStudio.
2. Zainstaluj pakiety: `install.packages(c("tidyverse", "stringr", "stringi", "scales"))`.
3. Kliknij **Knit** w `projekt.Rmd` lub uruchom w konsoli R:

   ```r
   rmarkdown::render("projekt.Rmd")
   ```
