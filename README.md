
# 🎬 IMDb Data Analysis Using SQL

## 📌 Project Overview

This project is a comprehensive SQL-based data analysis case study centered around **IMDb data**. The goal is to simulate the launch of a **production house** aiming to release a **blockbuster movie**. Using structured query logic, I uncover actionable insights from a large-scale IMDb dataset.

All data analysis is performed using **SQL** on a **MySQL relational database**, showcasing real-world data ingestion, relationship modeling, and business-driven data querying.

---

## ❓ Problem Statement  
The movie industry is highly unpredictable, with success often dependent on multiple factors like cast, genre, release timing, and budget.  

**Business Challenge:**  
👉 How can a new production house make informed decisions on producing a blockbuster movie using historical IMDb data?  

---

## 🧩 Project Highlights

- 📂 Ingested and structured **5+ million records** across **5 related tables**
- 🛠 Built and queried a **MySQL database** using **SQL** 
- 🔍 Solved **70 business-relevant questions** using advanced SQL
- 🧾 Designed an **Entity-Relationship Diagram (ERD)**
- 📊 Preprocessed data from **multiple IMDb sources**
- 📁 Organized project into clearly structured folders

---

## 🛠️ Tools & Technologies Used

| Tool/Tech             | Purpose                            |
|-----------------------|-------------------------------------|
| **MySQL**             | Relational database & querying      |
| **SQL**               | Data analysis and logic             |
| **Pandas**            | Data ingestion into MySQL           |
| **Jupyter Notebook**  | Interactive scripting and logging   |
| **Excel**             | Metadata & ERD documentation        |

---

## 📚 Dataset Information

- **Source:** IMDb and other open data sources
- **Tables:** 5 related tables (normalized)
- **Record Volume:**  
  - Largest table: **5,869,758 rows**  
  - Total data: **~4+ lakh records across others**

---

## 📌 Project Structure

```
imdb-sql-analysis/
│
├── dataset/                      # Raw and cleaned dataset files
├── erd_image/                    # ERD diagram image
├── imdb_metadata_erd.xlsx        # Metadata and ERD documentation
├── ingestion_script/            # Jupyter notebook with pandas-to-MySQL ingestion
├── sql_queries/                 # Folder with all 70 structured SQL solutions
└── README.md                    # Project overview and guide
```

---

## 🧠 Key Analysis Topics Covered

- Genre-based movie trends
- Top-rated directors and actors
- Revenue and rating correlation
- Country-wise film performance
- Release timing and success patterns
- Career trajectory of key artists
- Deep joins, aggregations, window functions, CTEs, and subqueries

---

## 📈 Entity-Relationship Design (ERD)

A fully normalized schema design was implemented to ensure referential integrity and efficient querying. The ERD diagram is available in the `/image/` folder and documented in the Excel file.

---

## 📝 How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/imdb-sql-analysis.git
   ```
2. Import the dataset using the `ingestion_script/` notebook
3. Explore and run the structured SQL queries in the `sql_queries/` folder
4. Refer to `imdb_metadata_erd.xlsx` for schema and metadata details

---

## 🏆 Results and Conclusion

- Designed and implemented a scalable database for large-scale IMDb data.
- Answered 70+ structured queries to simulate real-world production house decisions.
- Identified critical success factors for planning a blockbuster movie.

---

## 🚀 Future Enhancements  

- Add interactive dashboards using Power BI or Tableau
- Integrate Python for deeper analysis and visualization

---

## 📌 Keywords

`SQL` · `Data Science` · `MySQL` · `IMDb Analysis` · `ERD` · `Pandas` · `Jupyter Notebook` · `Relational Database` · `SQL Joins` · `Window Functions` · `Query Optimization` · `Data Modeling` · `Movie Analytics` · `ETL` · `Data Ingestion`
