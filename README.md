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
- **Krótka charakterystyka zbioru:** Zbiór obejmuje dane 153 osób. Surowy zbiór zawiera ponad 100 zmiennych wejściowych, w tym dane demograficzne, wywiad kliniczny (informacje o paleniu, chorobach współistniejących czy przebytych zabiegach) oraz wyniki badań biochemicznych i oznaczenie stężenia biomarkerów we krwi. Na potrzeby wstępnej analizy liczbę cech zredukowano do 30, z czego ostatecznie do modelowania wykorzystano 23 cechy wejściowe (po odrzuceniu identyfikatorów, wycieków danych i cech wykluczonych dziedzinowo). Z powodu braku oznaczeń laboratoryjnych u pacjentów z grupy kontrolnej oraz po usunięciu duplikatów, ostateczne modele zbudowano i przetestowano na grupie 87 pacjentów z pełnym profilem badań.
- **Licencja:** Dane zastrzeżone, udostępnione wyłącznie na potrzeby realizacji projektu grupowego. Kod źródłowy zawarty w repozytorium jest udostępniany na licencji MIT (szczegóły w pliku [LICENSE](./LICENSE)).

## 3. Struktura repozytorium 
**STRUKTURA DO UZUPEŁNIENIA PO DODANIU FOLDERÓW!!!**
foldery do dodania: 
- data/
- notebook/

## 4. Instrukcja odtworzenia wyników
W celu uruchomienia analizy i odtworzenia wyników konieczne jest spełnienie wymagań i wykonanie poniższych kroków.

### Wymagania
- Python 3.12+
- Wszystkie wymagane biblioteki i ich wersje zostały wymienione w pliku [requirements.txt](./requirements.txt)

### Instalacja
1. Pobranie repozytorium
   ```bash
   git clone https://github.com/olixxns/bialko-klotho-projekt.git
   cd bialko-klotho-projekt
   ```
2. Instalacja zależności
   ```bash
   pip install -r requirements.txt
   ```
3. Przygotowanie pliku z danymi
   <br>Plik z danymi należy umieścić w folderze data/ pod nazwą *Baza danych pacjentów 2025 NPI - analiza (1).xlsx* **NAZWA PLIKU DO ZMIANY !!!**

4. Uruchomienie analizy i modelowania
   <br>Aby uruchomić plik należy uruchomić środowisko Jupyter Notebook i wykonać cały notatnik od początku do końca:
   <br>Otworzenie pliku Projekt grupowy - zawały.ipynb ** CZY ZOSTAWIAMY NAZWĘ?**, wybór z menu opcji Run -> Run All.

## 5. Spis głównych rezultatów



