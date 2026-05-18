# Matura Exam 2006 – Exercise 7 / Matura 2006 – Zadanie 7

---

## 🇬🇧 English

### Description

This project contains a solution to **Exercise 7** from the Polish **Matura Exam 2006**, implemented in Python using a Jupyter Notebook (`Matura_2006_exercise_7.ipynb`).

The exercise is based on fictitious euro exchange rates from 2005 and data on bank term deposits. It consists of three parts (A, B, C).

### Files

| File | Description |
|------|-------------|
| `Matura_2006_exercise_7.ipynb` | Jupyter Notebook with the full solution |
| `bank_deposits.txt` | List of customer deposit amounts (in PLN) |
| `exchange_rate.txt` | Daily EUR/PLN exchange rates for 365 days |

### Exercise Summary

**Part A – Bank Deposits**

MatBank customers placed their savings in one-year term deposits at the beginning of the year. The annual interest rate depends on the deposit amount:

| Deposit Amount (PLN) | Interest Rate |
|----------------------|---------------|
| below 10,000.00 | 6.0% |
| 10,000.00 – 19,999.99 | 7.0% |
| 20,000.00 – 29,999.99 | 8.0% |
| 30,000.00 – 39,999.99 | 9.0% |
| 40,000.00 – 49,999.99 | 10.0% |
| 50,000.00 and above | 11.0% |

**Results:**
- Total deposits at the beginning of the year: **7,959,613 PLN**
- Total deposits at the end of the year: **8,770,818.04 PLN**
- Largest deposit at the end of the year: **88,728.96 PLN**

**Part B – Currency Exchange Strategy**

Starting with 20,000.00 PLN on January 1, two saving strategies were compared:
- **Strategy 1:** Hold euros in odd months, złoty in even months
- **Strategy 2:** Exchange currency daily based on whether the rate is rising or falling

**Results:**
- Strategy 1 value at year end: **21,301.75 PLN**
- Strategy 2 value at year end: **4,582.00 PLN**

**Part C – Exchange Rate Analysis**

Counting how many days (from January 2nd) the euro exchange rate increased compared to the previous day.

**Result:** The euro rate increased **194 times**.

### Requirements

- Python 3.x
- Jupyter Notebook or Google Colab
- Libraries: `numpy`, `pandas`

### How to Run

```bash
# Clone the repository
git clone git@github.com:kulikpawel/Matura_exam_2005_05.git
cd Matura_exam_2005_05

# Open the notebook
jupyter notebook Matura_2006_exercise_7.ipynb
```

Or open directly in **Google Colab** and mount your Google Drive.

---

## 🇵🇱 Polski

### Opis

Projekt zawiera rozwiązanie **Zadania 7** z polskiej **Matury 2006**, zaimplementowane w języku Python w notatniku Jupyter (`Matura_2006_exercise_7.ipynb`).

Zadanie opiera się na fikcyjnych kursach euro z 2005 roku oraz danych dotyczących lokat bankowych. Składa się z trzech części (A, B, C).

### Pliki

| Plik | Opis |
|------|------|
| `Matura_2006_exercise_7.ipynb` | Notatnik Jupyter z pełnym rozwiązaniem |
| `bank_deposits.txt` | Lista kwot depozytów klientów (w PLN) |
| `exchange_rate.txt` | Dzienne kursy EUR/PLN przez 365 dni |

### Streszczenie zadania

**Część A – Lokaty bankowe**

Klienci banku MatBank złożyli swoje oszczędności na roczne lokaty terminowe na początku roku. Oprocentowanie roczne zależy od kwoty lokaty:

| Kwota lokaty (PLN) | Oprocentowanie |
|--------------------|----------------|
| poniżej 10 000,00 | 6,0% |
| 10 000,00 – 19 999,99 | 7,0% |
| 20 000,00 – 29 999,99 | 8,0% |
| 30 000,00 – 39 999,99 | 9,0% |
| 40 000,00 – 49 999,99 | 10,0% |
| 50 000,00 i powyżej | 11,0% |

**Wyniki:**
- Suma lokat na początku roku: **7 959 613 PLN**
- Suma lokat na końcu roku: **8 770 818,04 PLN**
- Największa lokata na końcu roku: **88 728,96 PLN**

**Część B – Strategia wymiany walut**

Startując z kwotą 20 000,00 PLN w dniu 1 stycznia, porównano dwie strategie oszczędzania:
- **Strategia 1:** Trzymanie euro w miesiącach nieparzystych, złotówek w parzystych
- **Strategia 2:** Codzienna wymiana waluty w zależności od kierunku kursu

**Wyniki:**
- Wartość oszczędności na koniec roku – strategia 1: **21 301,75 PLN**
- Wartość oszczędności na koniec roku – strategia 2: **4 582,00 PLN**

**Część C – Analiza kursu walutowego**

Zliczanie, ile dni (od 2 stycznia) kurs euro wzrósł w porównaniu z dniem poprzednim.

**Wynik:** Kurs euro wzrósł **194 razy**.

### Wymagania

- Python 3.x
- Jupyter Notebook lub Google Colab
- Biblioteki: `numpy`, `pandas`

### Jak uruchomić

```bash
# Sklonuj repozytorium
git clone git@github.com:kulikpawel/Matura_exam_2005_05.git
cd Matura_exam_2005_05

# Otwórz notatnik
jupyter notebook Matura_2006_exercise_7.ipynb
```

Lub otwórz bezpośrednio w **Google Colab** i podłącz swój Dysk Google.

---

*Rozwiązanie przygotowane w celach edukacyjnych / Solution prepared for educational purposes.*
