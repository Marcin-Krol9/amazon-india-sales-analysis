
# Analiza sprzedaży Amazon India

Projekt analityczny w R Markdown obejmujący przygotowanie danych, eksplorację i wizualizację sprzedaży.

## Zawartość repozytorium
- `projekt.Rmd` — kod źródłowy analizy i raportu
- `Projekt.html` — wyrenderowany raport (podgląd bez uruchamiania R)
- `amazon_sales_project.Rproj` — konfiguracja projektu RStudio
- `data/Amazon_Sale_Report.csv` — zbiór danych wejściowych
- `.gitignore` — reguły ignorowania plików tymczasowych

## Jak uruchomić
1. Otwórz `amazon_sales_project.Rproj` w RStudio.
2. Upewnij się, że masz zainstalowane używane w raporcie pakiety.
3. Kliknij **Knit** w `projekt.Rmd` lub uruchom w konsoli R:
   
   ```r
   rmarkdown::render("projekt.Rmd")
   ```
