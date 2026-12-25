<div align="center">

# 📈 Student Performance Analytics & Power BI Dashboard

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=microsoftpowerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Weka](https://img.shields.io/badge/Weka-Data%20Mining-00D4FF?style=for-the-badge)](https://ml.cms.waikato.ac.nz/weka/)
[![Data Science](https://img.shields.io/badge/Analytics-EDA%20%26%20BI-0EA5E9?style=for-the-badge)]()

*Interactive Power BI dashboard and Weka data preprocessing pipeline analyzing secondary student academic performance.*

</div>

## 📊 Project Overview

This Data Science & Visual Analytics project explores socio-economic, family, and behavioral drivers of student academic outcomes across **Mathematics** and **Portuguese** cohorts. It combines **Weka** preprocessing and feature engineering with an interactive **Power BI** reporting dashboard (`DSC LATEST DESIGN BACKUP.pbix`).

## 🔬 Data Preprocessing & Feature Engineering (`mathsss dis.arff`)

Using Weka unsupervised attribute filters on the raw student performance data:
- **Attribute Cleaning & Renaming:** Standardized demographic and parental fields (`MotherEducation`, `FatherEducation`, `MotherJob`, `FatherJob`, `Urban`/`Rural`, `Apart`/`Together`).
- **Feature Engineering:** Derived `TotalParentEducation = MotherEducation + FatherEducation` to measure combined household educational background.
- **Discretization:** Applied 5-bin discretization on `health` and `absences` alongside grade progression tracking (`G1`, `G2`, `G3`).

## 📁 Repository Contents

```text
├── DSC LATEST DESIGN BACKUP.pbix   # Interactive Power BI report & data model
├── Maths_Raw.csv                   # Mathematics cohort dataset
├── Portuguese.csv                  # Portuguese cohort dataset
└── mathsss dis.arff                # Weka-preprocessed & discretized ARFF dataset
```

## 🚀 How to Open

- **Power BI Dashboard:** Open `DSC LATEST DESIGN BACKUP.pbix` using **Microsoft Power BI Desktop**.
- **Weka Dataset:** Load `mathsss dis.arff` in **Weka Explorer** to inspect the preprocessed features or train classification/regression models.
