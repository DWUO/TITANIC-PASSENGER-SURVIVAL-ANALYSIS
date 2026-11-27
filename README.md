# TITANIC PASSENGER SURVIVAL ANALYSIS
## KR Mangalam University (KRMU) | B.Tech CSE Core – First Year
### Python Programming Capstone Project (Syllabus Units 2 & 4)

- **Team Number:** T03
- **Course:** B.Tech CSE Core – 1st Year
- **Subject:** Python Programming
- **Project Domain:** Transport / History
- **Dataset:** Titanic (Seaborn Built-in Dataset)
- **Repository:** [https://github.com/DWUO/TITANIC-PASSENGER-SURVIVAL-ANALYSIS](https://github.com/DWUO/TITANIC-PASSENGER-SURVIVAL-ANALYSIS)

---

## 📌 Project Overview
This project performs an exploratory data analysis (EDA) on the Titanic passenger dataset to examine demographic and socioeconomic factors influencing passenger survival. It fulfills all 10 mandatory college capstone project requirements set by KR Mangalam University.

---

## 📂 Project Directory Structure

```
TITANIC-PASSENGER-SURVIVAL-ANALYSIS/
│
├── README.md                                  # Repository documentation
│
└── titanic_survival_analysis/
    ├── PROJECT_REPORT.docx                   # Official Project Report (14-Point Prescribed Index)
    ├── PROJECT_REPORT.html                   # Printable PDF Project Report (with embedded charts)
    ├── titanic_analysis.py                   # Clean Python implementation script
    ├── titanic_survival_analysis.ipynb       # Interactive Jupyter Notebook
    ├── titanic.csv                           # Local offline dataset backup
    │
    └── charts/                               # 5 Publication-Grade Visualization Figures
        ├── 01_overall_survival_countplot.png
        ├── 02_gender_survival_countplot.png
        ├── 03_pclass_survival_barchart.png
        ├── 04_age_group_survival_barchart.png
        └── 05_passenger_age_histogram.png
```

---

## 🎯 Official College Requirements Checklist

| Requirement | Implementation Method | Verified Analytical Result |
|---|---|:---:|
| 1. Handle missing Age values | Imputed with **Median** (robust to outliers) | 177 missing ages filled (Median = **28.0 yrs**) |
| 2. Handle missing Embarked values | Imputed with **Mode** (most frequent category) | 2 missing ports filled (Mode = **'S'**) |
| 3. Compare survival by Gender | `df.groupby('sex')['survived'].mean()` | **Female: 74.20%** vs **Male: 18.89%** |
| 4. Compare survival by Class | `df.groupby('pclass')['survived'].mean()` | **1st: 62.96%** \| **2nd: 47.28%** \| **3rd: 24.24%** |
| 5. Compare survival by Age Group | `df.groupby('age_group')['survived'].mean()` | **Child: 57.97%** vs **Senior: 26.92%** |
| 6. Custom Age Band Function | `categorize_age(age)` applied via `.apply()` | Child (0–12), Teen (13–19), Adult (20–59), Senior (60+) |
| 7. Count Plots | Seaborn `countplot()` | Graph 1 (Overall) & Graph 2 (Gender) |
| 8. Bar Charts | Seaborn `barplot()` | Graph 3 (Ticket Class) & Graph 4 (Age Group) |
| 9. Histogram | Seaborn `histplot(..., kde=True)` | Graph 5 (Age Distribution with KDE and Median) |
| 10. Summary Profile | Empirical Cross-Tabulation | **1st-Class Females (96.81%)** and **Children** survived most |

---

## 🚀 How to Run the Project

### Option 1: Run the Python Script
```bash
cd titanic_survival_analysis
python titanic_analysis.py
```
*Outputs all statistical tables to the console and saves the 5 figures into `charts/`.*

### Option 2: Run the Jupyter Notebook
Open `titanic_survival_analysis/titanic_survival_analysis.ipynb` in VS Code or Jupyter Notebook, then click **Run All**.

---

## 📊 Summary of Key Findings

1. **Gender Disparity:** Female passengers survived at nearly 4x the rate of males (**74.20% vs. 18.89%**), confirming the strict enforcement of the *"women and children first"* protocol.
2. **Socio-Economic Gradient:** 1st-class passengers had a **62.96%** survival rate compared to only **24.24%** in 3rd class, reflecting upper-deck cabin locations and priority lifeboat access.
3. **Age Priority:** Children had the highest age-group survival rate (**57.97%**), while seniors had the lowest (**26.92%**).
4. **Highest Survival Demographic:** **1st-class females (96.81%)** and young children.
5. **Lowest Survival Demographic:** **3rd-class males (13.54%)** and seniors.
