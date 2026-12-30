# 🍽️ Zomato Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on the Zomato dataset to understand restaurant distribution, ratings, country-wise records, and city-wise restaurant information.

The main objective was to explore the dataset, clean the data, combine additional information, and visualize meaningful patterns using Python libraries.

## 🎯 Objectives

- Understand the structure and characteristics of the Zomato dataset.
- Identify and handle missing and duplicate values.
- Merge datasets to obtain additional country information.
- Explore restaurant distribution across different countries and cities.
- Analyse ratings and currency information.
- Create visualizations to understand patterns in the dataset.

## 📂 Dataset Description

The project uses:
- Zomato dataset containing 20 columns.
- Country Code Excel dataset containing country-related information.

The two datasets were merged using the common country code.

## 🔍 Exploratory Data Analysis Performed

### 1. Data Inspection and Cleaning
- Examined the dataset structure and columns.
- Checked missing values.
- Identified duplicate records.
- Explored the data types and basic statistical information.

### 2. Data Merging
- Loaded the country code Excel file.
- Merged the country information with the Zomato dataset using the country code.

### 3. Data Visualization

Used Matplotlib and Seaborn to explore the dataset through different visualizations:

- **Pie Chart:** Analysed country-wise restaurant records and observed that India had the highest number of records, followed by the USA and UK.
- **Bar Plot:** Compared different categories and explored restaurant-related information.
- **Count Plot:** Analysed ratings across different regions.
- Identified countries with zero ratings.
- Explored the currencies used by different countries.
- Created a pie chart to understand the distribution of Zomato records across Indian cities.

## 🛠️ Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📚 Key Learnings

- Understanding and cleaning real-world datasets.
- Handling missing and duplicate values.
- Merging datasets using common columns.
- Performing univariate and categorical analysis.
- Creating meaningful data visualizations.
- Extracting insights from restaurant-related data.

## 📁 Project Files

- `Zomato_EDA.ipynb` – Jupyter Notebook containing the complete analysis.
- `README.md` – Project documentation.

## 🚀 Conclusion

This project helped me gain practical experience in data cleaning, dataset merging, exploratory data analysis, and visualization. It also improved my understanding of how to extract useful insights from real-world datasets.