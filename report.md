# 🧾 CORD-19 Data Analysis and Visualization Project

## 1. Objective
To explore and visualize the CORD-19 dataset containing COVID-19-related research papers.

## 2. Process
### Part 1: Data Loading
- Loaded `metadata.csv` using pandas
- Checked structure, types, and missing values

### Part 2: Data Cleaning
- Removed rows missing title or abstract
- Converted `publish_time` to datetime
- Extracted `year` column
- Added `abstract_word_count`

### Part 3: Analysis & Visualizations
- Plotted publications by year
- Displayed top journals
- Created a word cloud of paper titles

### Part 4: Streamlit App
- Added year filter and interactive visualizations
- Showed data samples

## 3. Findings
- Most publications occurred in 2020–2021
- Top journals included major medical and scientific publishers
- Frequent title words included “COVID”, “SARS-CoV-2”, and “pandemic”

## 4. Challenges
- Large dataset → took time to load
- Many missing or duplicate entries
- Cleaning date formats required care

## 5. Reflection
This project improved my understanding of:
- Data cleaning in pandas
- Visualizations with matplotlib and seaborn
- Building dashboards in Streamlit
- The typical data science workflow
