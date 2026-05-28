# 🎬 Task 4 — Netflix Content Visualization

<p align="center">
  <img src="https://img.shields.io/badge/Internship-CodTech-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Task-4%20of%204-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-Data%20Science-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-3.8%2B-yellow?style=for-the-badge&logo=python" />
</p>

---

## 📌 Overview

A complete visual exploration of **Netflix's content library** — analyzing content types, countries, genres, ratings, directors, and release trends, followed by a machine learning classifier to distinguish Movies from TV Shows.

> **Intern:** Rahul Prasad  
> **Internship:** CodTech Data Science Internship  
> **Task:** 4 — Content Visualization & Classification  

---

## 🎯 Objective

- Visualize Netflix content trends across countries, genres, ratings, and time
- Analyze duration patterns for Movies vs TV Shows
- Engineer features that capture content characteristics
- Build and evaluate a **Random Forest Classifier** to classify Movie vs TV Show

---

## 📂 File Structure

```
📁 Task4-Netflix-Content/
 └── Netflix_Content_Visualization.ipynb   ← Main notebook (run top to bottom)
```

---

## 📊 Dataset

| Property    | Details                                                       |
|------------|---------------------------------------------------------------|
| Source      | Netflix Titles (auto-downloaded from GitHub)                 |
| Rows        | ~8,807 titles                                                 |
| Features    | 12 columns (type, country, genre, rating, duration, etc.)    |
| Target      | `type` — Movie / TV Show                                      |
| Fallback    | Auto-generates realistic synthetic data if URL is unavailable ✅ |

---

## 🔬 Notebook Structure

| Section | Description |
|---------|-------------|
| 1 | Import Libraries (auto-installs if missing) |
| 2 | Load Dataset (auto-downloads; synthetic fallback if offline) |
| 3 | Data Overview (stats, missing value chart) |
| 4 | Data Cleaning (fill nulls, remove duplicates) |
| 5 | EDA — 7 detailed visualizations |
| 6 | Feature Engineering (duration_mins, content_age, genre_count, is_recent, etc.) |
| 7 | Model Preparation — stratified split by content type |
| 8 | Random Forest Classifier (200 trees, class_weight=balanced) |
| 9 | Evaluation (Accuracy, ROC-AUC, Confusion Matrix, Feature Importance) |
| 10 | Complete Summary & Conclusion |

---

## 📊 EDA Highlights (7 Charts)

| Chart | Description |
|-------|-------------|
| 1 | Movie vs TV Show Distribution (Pie + Bar) |
| 2 | Top 10 Countries by Content Count |
| 3 | Rating Distribution (Overall + by Type) |
| 4 | Content Released per Year (Line + Stacked Area) |
| 5 | Top 15 Genres on Netflix |
| 6 | Duration Analysis (Movie minutes + TV Show seasons) |
| 7 | Top Directors + Feature Correlation Heatmap |

---

## 📈 Key Findings

| Insight | Detail |
|---------|--------|
| **Content Split** | ~70% Movies, ~30% TV Shows |
| **Top Country** | United States leads content production |
| **Most Common Rating** | TV-MA (mature audience content dominates) |
| **Peak Year** | Most content added around 2018–2020 |
| **Avg Movie Length** | ~100 minutes |
| **Most TV Shows** | 1 season (most are short series) |

---

## 🤖 Model Performance

| Metric | Value |
|--------|-------|
| Algorithm | Random Forest Classifier |
| Trees | 200 |
| Max Depth | 12 |
| Class Weight | Balanced |
| Test Accuracy | ~90%+ |
| Test ROC-AUC | ~0.95+ |

---

## 🛠️ Technologies Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)

---

## ▶️ How to Run

```bash
# Option 1 — Jupyter Notebook
# Upload Netflix_Content_Visualization.ipynb → Kernel → Restart & Run All

# Option 2 — Install dependencies if needed
pip install pandas numpy matplotlib seaborn scikit-learn
```

> ✅ Dataset auto-downloads from GitHub. If unavailable, synthetic data is generated automatically — no manual download ever needed.

---

## 📜 License

This project is part of the **CodTech Data Science Internship** program.

---

<p align="center">Made with ❤️ by <b>Rahul Prasad</b> | CodTech Internship 2026</p>
