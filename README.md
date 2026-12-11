# 🎬 Netflix Movies Data Analysis

**Exploratory Data Analysis (EDA) using Python**

A beginner-friendly Data Analytics project exploring a dataset of 9,827 movies to discover patterns in movie genres, audience ratings, popularity, and release trends.

---

## 📌 Project Overview

Netflix has a large collection of movies across different genres. Understanding movie trends, audience engagement, and popularity can help businesses make better content-related decisions.

In this project, I performed Exploratory Data Analysis (EDA) on a movie dataset containing more than 9,000 records using Python and its data analysis and visualization libraries.

The objective was to clean, transform, analyze, and visualize movie data to extract meaningful insights.

## 🎯 Problem Statement

The project focuses on answering the following five business questions:

1. What is the most frequent genre of movies released?
2. Which genre has the highest number of audience votes?
3. Which movie has the highest popularity, and what is its genre?
4. Which movie has the lowest popularity, and what is its genre?
5. Which year has the highest number of movie releases?

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

## 📂 Dataset Information

- Total Records: 9,827
- Total Columns: 9
- Dataset Format: CSV
- File Name: `mymoviedb.csv`

### Original Dataset Columns

- `Release_Date`
- `Title`
- `Overview`
- `Popularity`
- `Vote_Count`
- `Vote_Average`
- `Original_Language`
- `Genre`
- `Poster_Url`

## ⚙️ Project Workflow

### 1. Data Collection and Exploration
- Loaded the dataset using Pandas.
- Examined the first and last records.
- Checked dataset dimensions and data types.
- Performed statistical analysis using `describe()`.
- Checked missing values and duplicate records.

### 2. Data Cleaning and Preprocessing
- Converted `Release_Date` into datetime format.
- Extracted the release year.
- Removed unnecessary columns:
  - Overview
  - Original_Language
  - Poster_Url
- Checked duplicate records and missing values.

### 3. Feature Engineering
- Categorized `Vote_Average` into four groups:
  - Popular
  - Average
  - Below Average
  - Not Popular
- Used a custom `categorize_col()` function with quartile-based binning.

### 4. Genre Processing
- Split comma-separated genre values.
- Used Pandas `explode()` to separate multiple genres into individual rows.
- Converted the Genre column into categorical data type.

### 5. Exploratory Data Analysis
- Analyzed genre distribution.
- Examined vote average categories.
- Identified movies with maximum and minimum popularity.
- Studied movie release trends across different years.

### 6. Data Visualization
Created visualizations using Matplotlib and Seaborn to understand patterns and distributions.

## 📊 Key Findings

Based on the analysis performed:

| Analysis | Finding |
|---|---|
| Most Frequent Genre | Drama |
| Most Popular Movie | Spider-Man: No Way Home |
| Highest Popularity Score | 5083.954 |
| Lowest Popularity Movies | The United States vs. Billie Holiday and Threads (tie) |
| Year with Most Releases | 2020 |
| Total Unique Genres | 19 |

### Some Interesting Observations

- Drama was the most frequent genre, appearing 3,715 times in the expanded dataset.
- Spider-Man: No Way Home had the highest popularity score.
- Two movies shared the lowest popularity score of 13.354.
- The year 2020 had the highest number of movie releases in the dataset.

## 📈 Visualizations

The project includes:
- Genre distribution analysis.
- Vote average category distribution.
- Movie popularity analysis.
- Year-wise movie release distribution.

## 📁 Project Structure

```text
Netflix-Movies-Data-Analysis/
│
├── Netflix_Data_Analysis.ipynb
├── mymoviedb.csv
├── README.md
└── requirements.txt
```

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Netflix-Movies-Data-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Netflix-Movies-Data-Analysis
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open and Run

Open `Netflix_Data_Analysis.ipynb` and execute the notebook cells sequentially.

## 📦 Requirements

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

## 📚 Key Learnings

Through this project, I gained practical experience in:

- Understanding and exploring real-world datasets.
- Data cleaning and preprocessing.
- Handling categorical and numerical data.
- Working with Pandas functions such as `groupby()`, `explode()`, `value_counts()`, and `describe()`.
- Feature engineering and categorical binning.
- Creating meaningful visualizations.
- Extracting insights from raw data.

## 🔮 Future Improvements

- Perform deeper statistical analysis.
- Analyze total and average audience votes by genre.
- Investigate popularity outliers.
- Explore correlations between popularity, vote count, and ratings.
- Build an interactive dashboard using Streamlit or Power BI.

## 👨‍💻 Author

**Shantanu Kale**

Aspiring AI/ML Engineer | Python | Data Analytics | Machine Learning | Software Development

---

⭐ If you find this project interesting, consider giving the repository a star!

**This is my first practical project in my Data Analytics and AI/ML learning journey. More projects coming soon! 🚀**
