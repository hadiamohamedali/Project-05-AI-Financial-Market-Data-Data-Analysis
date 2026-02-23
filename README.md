# AI Financial Market Data Analysis 📊🤖

A project analyzing synthetic daily financial market data for AI companies.  
This project demonstrates data cleaning 🧹, exploration 🔍, visualization 📈, and insights extraction 💡.

## Dataset 📂
- Source: `ai_financial_market_daily_realistic_synthetic.csv`
- Columns include:
  - `Date` 📅
  - `Company` 🏢
  - `R&D Spending USD` 💰
  - `AI Revenue USD` 🤖💵
  - `AI Revenue Growth %` 📈
  - `Stock Impact %` 📊

## Key Features ✨
- **Data Cleaning** 🧹: Removed duplicates and unnecessary columns (`Event`), handled missing values.
- **Exploratory Data Analysis (EDA)** 🔍:
  - Distribution of numeric columns 📊
  - Comparison of R&D Spending among companies 💰🏢
  - Scatter plots to visualize relationships 🔗:
    - R&D Spending vs AI Revenue 🤖💵
    - R&D Spending vs Stock Impact 📈
  - Correlation matrix to detect strong relationships 🔗💡
- **Insights** 💡:
  - Identified top companies by R&D Spending 💰🏆
  - Highlighted strong correlations between R&D, AI Revenue, and Stock Impact 📊

## Technologies Used 💻
- Python 🐍
- Pandas 🗃️
- Matplotlib 📈
- Seaborn 🎨

## Usage 🛠️
```python
# Import libraries
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
data = pd.read_csv("ai_financial_market_daily_realistic_synthetic.csv")

# Data cleaning and EDA scripts as provided
