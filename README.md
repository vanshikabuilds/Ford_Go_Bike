<div align="center">

# 🚲 Ford GoBike | Trip Data Analysis

**Uncovering rider behavior, commute patterns, and trip duration trends through exploratory data analysis.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Focus-Exploratory_Analysis-0D9488?style=for-the-badge)

</div>

---

## 📖 Project Overview

How do subscribers and casual customers use bike-sharing services differently?

This project explores **183,412 Ford GoBike trip records** from the San Francisco Bay Area to investigate how trip duration varies with user type, age, gender, and time of travel.

The analysis moves from individual variable distributions to multivariate comparisons, then presents the findings through a separate explanatory notebook.

## 📊 Key Findings

| Metric | Finding |
|---|---|
| Trip records | 183,412 |
| Subscriber share | Over 85% of rides |
| Subscriber median duration | Around 8–9 minutes |
| Casual customer median duration | Around 14–15 minutes |
| Weekday commute peaks | 8 AM and 5 PM |
| Weekend peak | 1–3 PM |

### What the data tells us

- **Subscribers favor shorter rides.** Their weekday morning and evening peaks are consistent with commuting.
- **Casual customers take longer trips.** Their usage is more evenly spread and is relatively stronger on weekends.
- **Most rides are short.** Trip durations are right-skewed, with a strong concentration around 8–12 minutes.
- **User type stands out.** Age and gender show less variation in trip duration than the subscriber/customer distinction.

## 🔍 Analysis Workflow

```mermaid
flowchart LR
    A[Trip Data] --> B[Data Wrangling]
    B --> C[Univariate Analysis]
    C --> D[Bivariate Analysis]
    D --> E[Multivariate Analysis]
    E --> F[Visual Storytelling]
```

- **Data wrangling:** Inspect data types, missing values, and trip timestamps.
- **Univariate analysis:** Examine trip duration and user-type distributions.
- **Bivariate analysis:** Compare duration by age and user type, and ride volume by weekday.
- **Multivariate analysis:** Explore hourly usage across user types and weekdays versus weekends.
- **Explanatory analysis:** Communicate the most useful patterns through charts and conclusions.

## 🛠️ Tech Stack

- **Python** for data analysis
- **Pandas and NumPy** for data manipulation
- **Matplotlib and Seaborn** for visualization
- **Jupyter Notebook** for exploration and presentation

## 📂 Repository Structure

```text
Ford_GoBike_Project/
├── Part_I_exploration_template.ipynb
├── Part_I_exploration_template.html
├── Part_II_explanatory_template.ipynb
├── Part_II_explanatory_template.html
└── README.md
```

## 📓 Explore the Project

| Part | Notebook | HTML export |
|---|---|---|
| I: Exploration | [Open notebook](Part_I_exploration_template.ipynb) | [View export](Part_I_exploration_template.html) |
| II: Explanation | [Open notebook](Part_II_explanatory_template.ipynb) | [View export](Part_II_explanatory_template.html) |

Start with Part II for the key findings, or open Part I to follow the analysis in detail.

## 🚀 Getting Started

```bash
git clone https://github.com/vanshikabuilds/Ford_Go_Bike.git
cd Ford_Go_Bike
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open the Part I notebook to explore the analysis. The original trip dataset is not included in this archive; to rerun the data-loading cells, provide the dataset and update its path as needed.

## 👩‍💻 Author

**Vanshika Agrawal**  
Python Developer | Data Science | Backend Development

---

If you found this analysis useful, consider giving the repository a ⭐.
