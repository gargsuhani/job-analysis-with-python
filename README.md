# Data Jobs Market Analysis - India 🇮🇳

**Exploratory Data Analysis of Data-related Job Postings, with a focus on Demand, Skills, and Salary Trends in India**

[Project Link](project_folder/projectcomplete.ipynb)

## 📌 Project Overview

This project investigates the data science / data analytics job market in India using a large, real-world global job postings dataset. The goal is to answer practical questions a job seeker, analyst, or hiring team would care about:

- Which data roles are in highest demand?
- Which technical skills are most requested?
- Which skills offer the best trade-off between **demand** and **salary**?
- How does skill demand shift across the year?
- How are salaries distributed, and which companies hire the most?
- Do different data roles (Data Engineer vs. Data Scientist vs. Senior Data Engineer) require different skill sets?

The analysis is performed in a single Jupyter Notebook using `pandas`, `matplotlib`, and `seaborn`.


## Dataset

[lukebarousse/data_jobs](https://huggingface.co/datasets/lukebarousse/data_jobs)

- **785,741** global job postings (data-related roles, scraped from job boards in 2023)
- **17 columns**, including:
  - job_title_short, job_title — role / standardized role
  - job_location, job_country — geography
  - job_via — job board the posting came from
  - job_schedule_type — full-time, contract, etc.
  - job_work_from_home, job_no_degree_mention, job_health_insurance — boolean flags
  - job_posted_date — posting date
  - salary_year_avg, salary_hour_avg, salary_rate — compensation
  - company_name — employer
  - job_skills, job_type_skills — skills required
  - 
## 🧹 Data Cleaning & Preparation

| Step | What was done |
|---|---|
| Date parsing | Converted job_posted_date from string → datetime64 |
| Skills parsing | Converted job_skills from a stringified list → actual Python list using ast.literal_eval |
| Null check | Confirmed no fully-empty job_title_short rows |
| Country filter | Filtered the dataset down to job_country == 'India' → **51,088** postings (from 785,741 globally) |
| Column pruning | Dropped irrelevant columns: job_title, job_via, salary_rate, job_type_skills, search_location |
| Skill explosion | Used .explode('job_skills') to create **one row per (job posting, skill)** pair, then dropped duplicates → **293,037** rows |
| Time features | Extracted job_posted_month (e.g. "Jan") and job_posted_month_no for seasonality analysis |

> **Note on row counts:** After exploding job_skills, role and skill counts represent **job–skill combinations**, not unique job postings (a posting requiring 5 skills contributes 5 rows).


## ❓ Key Questions & Findings

### 1. Which numerical variables correlate with salary?
A correlation matrix (`df.corr()` + heatmap) was built across job_work_from_home, job_no_degree_mention, job_health_insurance, and salary fields.

**Finding:** All correlations are weak (≤ 0.14 in magnitude). Salary isn't driven by any single flag — it depends on role and skill mix, which motivated the rest of the analysis at the skill/role level.

### 2. Which data roles are most frequently advertised in India?

| Role | Postings (skill-exploded) |
|---|---|
| Data Engineer | 126,518 |
| Data Scientist | 69,198 |
| Senior Data Engineer | 32,856 |
| Data Analyst | 22,904 |
| Senior Data Scientist | 13,689 |

**Finding:** Data Engineer and  Data Scientist roles dominate the Indian data job market.

### 3. Which technical skills are most frequently requested?

**Finding:** **SQL** and **Python** are the clear leaders, confirming their status as foundational skills for any data role in India.

### 4. Which skills offer the best demand vs. salary trade-off?

A scatter plot of skill demand (count) vs. average salary was built, with median reference lines, for the top 5 skills by demand:

| Skill | Avg Salary (₹) | Demand (count) |
|---|---|---|
| python | 117,946 | 316 |
| sql | 115,797 | 310 |
| spark | 120,189 | 179 |
| aws | 113,068 | 147 |
| azure | 112,491 | 123 |

**Finding & Recommendation:** Prioritize high-demand foundational skills first (SQL, Python), then layer in high-paying niche skills (Airflow, Docker, Spark) for a salary edge.

### 5. How does demand for key skills change throughout the year?
Tracked monthly posting volume for the top 6 in-demand skills (python, sql, spark, aws, azure, java) via a pivot table and line chart.

**Finding:** Demand is largely stable month-to-month, with a noticeable spike in **January** driven by an overall increase in job postings at the start of the year — not a skill-specific seasonal trend.

### 6. How are salaries distributed across Indian data jobs?
Visualized via sns.histplot on salary_year_avg.

**Finding:** Salary distribution is **right-skewed** — most roles cluster in a moderate salary band, with a smaller number of high-paying outlier roles pulling the tail upward.

### 7. Which companies post the most data jobs in India?
Top 5 hiring companies were visualized via a bar chart.

**Finding:** A small set of companies account for a disproportionate share of postings — useful prioritization targets for job seekers.

### 8. Do different roles need different skills?
Compared top 5 skills for the 3 most common roles — **Data Engineer**, **Data Scientist**, **Senior Data Engineer** — using a 3-panel horizontal bar chart.

**Finding:** Even within the "data" umbrella, skill expectations diverge meaningfully by role - specific upskilling matters more than generic "data skills."

## ⚠️ Limitations

- **Sparse salary data:** Only **582 of 51,088** India postings (~1.1%) had a non-null `salary_year_avg` before exploding skills — salary-based insights should be treated as directional, not definitive.
- **Skill-exploded counts inflate role/skill frequency:** Since one job posting can list multiple skills, raw counts reflect job–skill pairs, not unique postings.
- **2023 snapshot:** The dataset reflects a single year of postings and may not generalize to current market conditions.


## 🛠️ Tech Stack

- **Python 3**
- pandas — data wrangling
- matplotlib / seaborn — visualization
- adjustText — non-overlapping scatter plot labels
- datasets (Hugging Face) — dataset loading
- ast — safe parsing of stringified lists

## 🚀 Future Improvements

- Compare India's data job market against other countries in the dataset
- Handle missing salary data more robustly 
- Turn the static charts into an interactive Power BI / Tableau dashboard



## 🙋 Author

Suhani Garg — Final-year Electronics & Computer Engineering, TIET Patiala


