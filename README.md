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

```text
├── .gitignore                           # Konfiguracja blokująca wysyłanie plików z danymi na GitHub
├── LICENSE                              # Licencja MIT dla kodu źródłowego
├── Projekt grupowy - zawały.ipynb       # Główny notatnik Jupyter
├── README.md                            # Dokumentacja projektu
├── config.yaml                          # Plik konfiguracyjny (ścieżka danych, ziarno losowości)
├── requirements.txt                     # Zależności projektu z przypiętymi wersjami
└── wybór zmiennych.xlsx                 # Tabela z decyzjami, które cechy zostają przyjęte do projektu
```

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
   <br>Plik z danymi należy umieścić bezpośrednio w głównym katalogu projektu (obok pliku config.yaml i notatnika .ipynb) pod nazwą *Baza danych pacjentów 2025 NPI - analiza (1).xlsx*. 

5. Uruchomienie analizy i modelowania
   <br>Aby uruchomić plik należy uruchomić środowisko Jupyter Notebook i wykonać cały notatnik od początku do końca:
   <br>Otworzenie pliku Projekt grupowy - zawały.ipynb, wybór z menu opcji Run -> Run All.

## 5. Spis głównych rezultatów

### Wyniki

W ramach eksperymentów porównano modele **Lasu Losowego (RF)** oraz **Regresji Logistycznej (LR)** w trzech wariantach selekcji cech (bez selekcji, metoda *Filter* oraz *Embedded*). Ewaluację przeprowadzono za pomocą walidacji krzyżowej (CV) oraz na wydzielonym zbiorze testowym N = 18.

| Pipeline | CV AUC | Test AUC | CV Accuracy | Test Accuracy | CV Recall | Test Recall | CV F1 | Test F1 | Śr. liczba cech |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **RF – bez selekcji** | 0.845 | **0.917** | 0.748 | 0.667 | 0.896 | **0.917** | 0.821 | 0.786 | 23.0 |
| **RF – Embedded** | 0.829 | 0.875 | 0.740 | 0.667 | 0.876 | **0.917** | 0.811 | 0.786 | 8.0 |
| **RF – Filter** | 0.820 | 0.799 | 0.734 | **0.722** | 0.836 | **0.917** | 0.802 | **0.815** | 5.0 |
| **LR – Embedded L1** | 0.815 | 0.792 | 0.786 | 0.667 | 0.816 | 0.833 | 0.830 | 0.769 | 5.3 |
| **LR – Filter** | 0.819 | 0.750 | **0.796** | 0.667 | 0.824 | 0.833 | **0.838** | 0.769 | 5.0 |
| **LR – bez selekcji** | 0.808 | 0.736 | 0.771 | 0.667 | 0.802 | 0.750 | 0.815 | 0.750 | 23.0 |

### Wnioski:
- **Las Losowy (RF)** poradził sobie na zbiorze testowym lepiej niż w CV (AUC: 0.845  →  0.917). Drzewa decyzyjne świetnie odnalazły się w silnych, nieliniowych relacjach biomarkerów (FGF23, Klotho).
- **Regresja Logistyczna (LR)** zanotowała spadek formy na zbiorze testowym (AUC: 0.819  →  0.750). Jest to zachowanie znacznie bardziej typowe dla małych zbiorów danych – model liniowy ma tendencję do lekkiego przeuczenia na małej próbie roboczej (69 pacjentów), a prostoliniowe założenia gorzej generalizują się na nieliniowych, silnie skośnych rozkładach nowych pacjentów.

### Podsumowanie i rekomendacja:
- Wysokie AUC na zbiorze testowym nie jest wynikiem błędu ani wycieku informacji, lecz połączeniem bardzo dobrej separowalności biologicznej głównych biomarkerów (FGF23, Klotho, IL-6) oraz efektu małej próby testowej (N = 18), która sprzyjała optymistycznemu zbiegowi okoliczności przy sortowaniu predykcji.
- W celu wdrożenia modelu w warunkach klinicznych, bezwzględnie rekomenduje się zweryfikowanie wybranego Pipeline'u (RF - bez selekcji lub RF - Embedded) na znacznie większej, zewnętrznej kohorcie pacjentów (np. N > 100), aby potwierdzić stabilność metryki AUC bliżej realnej wartości z walidacji krzyżowej (~0.83 - 0.84).


