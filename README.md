# 💼 Job Analysis Dashboard — Power BI

An interactive Power BI dashboard analysing AI/ML job market trends across companies, locations, skills, and experience levels. Built using a relational dataset of 10 job postings across 5 leading tech companies and 5 global cities.

---

## 📸 Dashboard Pages

The report is organised into **4 focused pages**:

### 1. Overview
High-level summary of the job market at a glance.
- **KPI Cards** — Total Jobs, Average Salary, Median Salary, Remote Job %, Average Salary by Experience
- **Line Chart** — Total Jobs posted by Month
- **Clustered Column Chart** — Job count by Experience Level
- **Donut Chart** — Job distribution by Experience Level
- **Waterfall Chart** — Count of Countries by City & Salary

### 2. Location Insights
Geographic breakdown of job postings and salaries.
- **Slicer** — Filter by Region, Experience Level, and Year-Month
- **Map Visual** — Country-level view of Remote status and Average Salary
- **KPI** — Total Jobs and Average Salary by Country
- **Treemap** — Country → City → Total Jobs hierarchy
- **Pivot Table** — Average Salary by Region, Country, City, and Experience Level

### 3. Company & Role Insights
Deep-dive into companies and job roles.
- **100% Stacked Column Chart** — Jobs per Company broken down by Experience Level
- **Waterfall Chart** — Company Ratings vs. Average Company Rating
- **Clustered Column Chart** — Job Titles vs. Total Jobs, split by Remote status and Experience Level
- **Scatter Chart** — Remote Ratio vs. Salary, annotated by Job Title and Skill Usage

### 4. Skill & Hiring Insights
Skills in demand and their relationship with salaries and seniority.
- **100% Stacked Column Chart** — Skill Usage by Experience Level
- **Treemap** — Remote status → Skill Name → Salary
- **Line Chart** — Job Title vs. Average Salary by Seniority Rank
- **Bar Chart** — Skill Name vs. Usage by Experience Level
- **Pie Chart** — Experience-wise Skill Count
- **KPI Card** — Total Jobs

---

## 🗂️ Dataset

The dataset (`Dataset.zip`) contains **5 CSV files** that form a star-schema-style relational model:

| File | Description | Key Columns |
|---|---|---|
| `Jobs.csv` | Core job listings | `Job_ID`, `Job_Title`, `Experience_Level`, `Employment_Type`, `Remote_Ratio`, `Salary_USD`, `Posted_Date`, `Company_ID`, `Location_ID` |
| `Companies.csv` | Company details | `Company_ID`, `Company_Name`, `Company_Size`, `Industry`, `Rating` |
| `Locations.csv` | City/country info | `Location_ID`, `City`, `Country`, `Region` |
| `Skills.csv` | Skill catalogue | `Skill_ID`, `Skill_Name` |
| `Job_Skills.csv` | Job–Skill mapping (bridge table) | `Job_ID`, `Skill_ID` |

### Companies Covered
OpenAI · Google DeepMind · HuggingFace · NVIDIA · DataCamp

### Locations Covered
San Francisco · London · Bengaluru · Toronto · Berlin

### Skills Tracked
Python · TensorFlow · PyTorch · SQL · Machine Learning · Deep Learning · Data Visualization · NLP · Computer Vision · Cloud Computing

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — report authoring and data modelling
- **Power Query (M)** — data transformation and table relationships
- **DAX** — calculated columns and measures (salary aggregations, remote %, seniority ranking)
- **CSV** — raw data source format

---

## 🚀 Getting Started

1. **Clone or download** this repository.
2. Open `Job_Analysis_Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. If prompted to locate the data source, point it to the extracted `Dataset/` folder from `Dataset.zip`.
4. Refresh the data model — all visuals will populate automatically.

> **Requirements:** Power BI Desktop (free) — any recent version works.

---

## 📁 Repository Structure

```
├── Job_Analysis_Dashboard.pbix   # Power BI report file
├── Dataset.zip                   # Raw CSV dataset
│   ├── Jobs.csv
│   ├── Companies.csv
│   ├── Locations.csv
│   ├── Skills.csv
│   └── Job_Skills.csv
└── README.md
```

---

## 📊 Key Insights You Can Explore

- Which experience level commands the highest average salary?
- What percentage of jobs offer full remote work?
- Which cities have the highest concentration of AI/ML roles?
- Which skills appear most frequently across job postings?
- How does remote ratio correlate with compensation?
- How do company ratings compare across the industry?

---

## 🙋 Author

Feel free to open an issue or reach out if you have questions or suggestions!