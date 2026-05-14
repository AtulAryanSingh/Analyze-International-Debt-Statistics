# 🌍 Analyze International Debt Statistics

[![SQL](https://img.shields.io/badge/Language-SQL-blue.svg)](https://en.wikipedia.org/wiki/SQL)
[![Data Analysis](https://img.shields.io/badge/Domain-Data_Analysis-success.svg)]()
[![Dataset](https://img.shields.io/badge/Dataset-The_World_Bank-orange.svg)](https://www.worldbank.org/en/home)

## 📌 Project Overview
Humans not only take debts to manage necessities; countries also take debt to manage their economies. For example, infrastructure spending is a costly ingredient required for a country's citizens to lead comfortable lives. The World Bank is the organization that provides debt to developing countries.

In this project, we analyze international debt data collected by The World Bank. The dataset contains information about the amount of debt (in USD) owed by developing countries across several categories. 

## 🎯 Objectives
This analysis aims to answer three primary questions regarding the international debt dataset:
1. **Total Distinct Countries:** What is the number of distinct countries present in the database?
2. **Maximum Debt:** What country has the highest overall amount of debt?
3. **Lowest Repayment:** What country has the lowest amount of principal repayments (specifically for the `"DT.AMT.DLXF.CD"` indicator)?

## 📊 Dataset Schema
The analysis is performed on the `international_debt` table. Below is the schema definition:

| Column Name | Data Type | Definition |
| :--- | :--- | :--- |
| `country_name` | `varchar` | Name of the country |
| `country_code` | `varchar` | Code representing the country |
| `indicator_name` | `varchar` | Description of the debt indicator |
| `indicator_code` | `varchar` | Code representing the debt indicator |
| `debt` | `float` | Value of the debt indicator for the given country (in current USD) |

## 🛠️ Tech Stack & Requirements
* **Language:** SQL (PostgreSQL dialect)
* **Environment:** Jupyter Notebook / DataCamp Datalab
* **Dependencies:** Defined in `requirements.txt` (typically includes `pandas`, `sqlalchemy`, or similar database connection libraries for executing the SQL queries in a notebook environment).

## 🚀 Key Insights & Queries
The project leverages SQL aggregations, filtering, and sorting to extract meaningful insights. 

* **Aggregation:** Utilizing `SUM()` and `MIN()` to calculate total debt and lowest repayments.
* **Filtering:** Using `WHERE` clauses to isolate specific debt indicators (e.g., Principal Repayments).
* **Grouping:** Employing `GROUP BY` to roll up debt metrics to the country level.

---
*This repository serves as a demonstration of foundational data extraction, aggregation, and analytical SQL querying techniques.*
