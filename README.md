# 📱 Google Play Store Apps — Exploratory Data Analysis (EDA)

##  Problem Statement
With millions of applications competing for user attention on the Google Play Store, developers and product managers face significant challenges in understanding what drives app success, user satisfaction, and high ratings. Raw app store data is often messy, containing inconsistent formatting, missing values, and duplicate entries that obscure meaningful trends. 

##  Project Purpose
The objective of this project is to clean, preprocess, and perform **Exploratory Data Analysis (EDA)** on the Google Play Store dataset (`10,841` records across `13` features) to uncover actionable insights regarding:
- How **app genres and categories** impact average user ratings.
- The difference in user satisfaction between **Free and Paid** applications.
- Data quality challenges commonly found in real-world scraped datasets and how to systematically resolve them.

---

##  Tech Stack & Libraries Used
- **Language:** Python
- **Environment:** Google Colab / Jupyter Notebook
- **Data Manipulation:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`

---

##  Data Cleaning & Preprocessing Workflow
Before conducting visual analysis, the raw dataset (`10,841 rows × 13 columns`) underwent a structured cleaning pipeline:
1. **Column Standardization:** Renamed columns with spaces (`Content Rating`, `Last Updated`, `Current Ver`, `Android Ver`) to snake_case for cleaner programmatic access.
2. **Data Type Conversion:** 
   - Stripped special characters (`M`, `$`, `+`, `,`) from `Size`, `Price`, and `Installs` and converted them into numeric (`float64`) formats.
   - Converted `Reviews` and `Current_Ver` to numeric types and parsed `Last_Updated` into standard `datetime64` objects.
3. **Handling Missing Values:** 
   - Imputed missing numeric values in `Rating`, `Size`, and `Current_Ver` using their respective **medians** to avoid skewing from outliers.
   - Imputed missing categorical values in `Android_Ver` using the **mode**.
4. **Deduplication:** Identified and removed **483 exact duplicate rows**, resulting in a clean dataset of **10,358 unique records**.

---

##  Key Findings & Results
- **Overall App Ratings:** Across the dataset, apps maintain a strong average rating of **~4.19** (median: **4.30**), indicating that the majority of listed apps receive favorable user feedback.
- **Top-Performing Genres:** Niche and specialized genres—such as **Board;Pretend Play**, **Comics;Creativity**, and **Health & Fitness;Education**—achieved the highest average user ratings (reaching **4.80**), outperforming broader, oversaturated categories.
- **Free vs. Paid Apps:** Both **Free** and **Paid** applications show nearly identical average user ratings (~50/50 split in average rating comparison), demonstrating that charging for an app does not negatively impact user satisfaction as long as the app delivers value.
- **Top Categories by Rating:** Categories such as **Events**, **Education**, **Art & Design**, and **Books & Reference** consistently rank among the highest-rated app categories on the platform.

---

## 📂 Repository Structure
```text
├── Google_Play_Store_EDA.ipynb   # Main Jupyter/Colab notebook with code and visualizations
├── googleplaystore.csv           # Dataset used for analysis
└── README.md                     # Project documentation
