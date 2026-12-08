# Netflix Data Analysis

Exploratory data analysis of Netflix movies and TV shows using Python.

## Dataset
Netflix Movies and TV Shows dataset from Kaggle.

## What I did
- Cleaned missing values (filled text columns, dropped rows missing rating/date/duration)
- Converted `date_added` to datetime and created `year_added`
- Split `duration` into a numeric value and a unit (minutes for movies, seasons for TV shows)
- Checked duplicates and logical errors (14 titles have release year later than year added)
- Visualized movie runtime, release year vs movie duration, and titles added per year
- Detected outliers using the IQR rule

## Key findings
- Most movies run between about 85 and 115 minutes; the longest is 312 minutes
- Release year and movie duration have a weak negative correlation (-0.21), so older movies in this dataset tend to be slightly longer
- Titles added per year grew slowly until 2015, rose sharply from 2016, and peaked in 2019

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## How to run
1. Clone the repository
2. Install the libraries: `pip install pandas numpy matplotlib seaborn`
3. Open `Netflix_EDA.ipynb` in Jupyter Notebook and run all cells
