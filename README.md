# Projekt grupowy - klasyfikacja binarna ryzyka zawału serca
***Uwaga: Projekt ma charakter wyłącznie edukacyjny. Uzyskane wyniki nie mogą być wykorzystywane w praktyce klinicznej.***
<br>

## 1. Opis projektu
Celem projektu jest analiza statystyczna oraz budowa modeli uczenia maszynowego do klasyfikacji binarnej pacjentów pod kątem wystąpienia zawału mięśnia sercowego. 

Zbiór podzielono na dwie klasy decyzyjne:
- klasa 0: pacjenci bez zawału (No MI)
- klasa 1: pacjenci po zawale serca typu STEMI lub NSTEMI

Do predykcji wykorzystano informacje kliniczne (wiek, BMI, obciążenia chorobowe), wyniki badań biochemicznych oraz stężenia wybranych biomarkerów we krwi, w tym białka α-Klotho oraz czynnika wzrostu fibroblastów 23 (FGF23). 


## 2. Źródło danych i licencja
Ze względu na ochronę danych wrażliwych (RODO) surowy zbiór danych nie jest udostępniany w ramach repozytorium.

- **Źródło danych:** Dane zostały udostępnione na potrzeby projektu grupowego przez prowadzącą zajęcia.
- **Krótka charakterystyka zbioru:** Zbiór obejmuje dane 153 osób. Surowy zbiór zawiera ponad 100 zmiennych wejściowych, w tym dane demograficzne, wywiad kliniczny (informacje o paleniu, chorobach współistniejących czy przebytych zabiegach) oraz wyniki badań biochemicznych i oznaczenie stężenia biomarkerów we krwi. Na potrzeby analizy liczbę cech zredukowano do 30.
- **Licencja:** Dane zastrzeżone, udostępnione wyłącznie na potrzeby realizacji projektu grupowego. Kod źródłowy zawarty w repozytorium jest udostępniany na licencji MIT (szczegóły w pliku [LICENSE](./LICENSE)).
