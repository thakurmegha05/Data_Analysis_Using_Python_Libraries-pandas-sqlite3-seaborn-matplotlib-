# Data_Analysis_Using_Python_Libraries-pandas-sqlite3-seaborn-matplotlib

A data analysis project that uses Python, SQLite, pandas, seaborn and matplotlib to explore customer spending across cities. The project demonstrates how to create and query a SQLite database, summarize sales data, and present the results in a bar chart.

## Project Overview

This project follows a simple data analysis workflow:

1. Import Python libraries for database access, data analysis, and visualization.
2. Connect to a SQLite database and create a cursor to run SQL commands.
3. Create a `customers` table and insert sample customer records.
4. Query the database and load results into pandas DataFrames.
5. Analyze total customer spending by city.
6. Visualize the city totals with Matplotlib and Seaborn.

## Tools and Libraries

- **Python**
- **SQLite** and Python’s built-in `sqlite3` module
- **pandas** for querying and analyzing data
- **Matplotlib** and **Seaborn** for visualization
- **Jupyter Notebook** for running the analysis

## Database Structure

The `customers` table contains the following fields:

| Column | Description |
|---|---|
| `id` | Unique customer ID |
| `name` | Customer name |
| `age` | Customer age |
| `city` | Customer’s city |
| `total_spent` | Customer spending amount |

## Analysis

1. The SQL query groups customers by city and calculates the sum of `total_spent` for each city. The result is loaded into a pandas DataFrame and used to create a bar chart comparing total sales across cities.
2. Which customers have a total_spent value greater than 500?
3. What is the average age of the customers?
4. How many customers are there in each city?

## Results

The chart makes it easy to compare the combined customer spending recorded for each city.
<img width="1917" height="923" alt="Screenshot 2026-12-31 000334" src="https://github.com/user-attachments/assets/c0c170fa-f476-4984-9ecd-fe3de5bfc9d4" />

