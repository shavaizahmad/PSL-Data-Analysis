# PSL-Data-Analysis
Data Analysis of PSL matches from 2016 to 2025 by using numpy, pandas, matplotlib and seasborn

**🏏 PSL Data Analysis (Exploratory Data Analysis)**
An end-to-end exploratory data analysis of the Pakistan Super League (PSL) using ball-by-ball match data. The project covers data cleaning, analysis, and visualization using Python, and is the first step of my journey towards Machine Learning.
---
📌 Project Overview
The dataset contains ball-by-ball records of PSL matches. In this project I:
Cleaned the data and handled missing values
Analysed team, venue, player and match-situation performance
Created visualizations with Matplotlib and Seaborn
Used NumPy for statistical calculations (strike rate, percentiles, correlation)
---
📂 Dataset
Source: https://www.kaggle.com/datasets/zeeshanahmad124586/psl-complete-dataset-2016-2025
Granularity: 1 row = 1 ball
Key columns: `match\_id`, `season`, `venue`, `inning`, `batting\_team`, `bowling\_team`, `over`, `ball`, `batter`, `bowler`, `batsman\_runs`, `extra\_runs`, `total\_runs`, `is\_wicket`, `dismissal\_kind`, `winner`, `player\_of\_match`
> Match-level questions (wins, venues, player of the match) use a de-duplicated table (1 row = 1 match), created with `df.drop\_duplicates(subset='match\_id')`. Ball-level questions (runs, wickets, strike rate) use the original table.
---
🧹 Data Cleaning
Checked missing values with `isnull().sum()`
Missing values in `extras\_type`, `player\_dismissed`, `dismissal\_kind` and `fielder` are not errors. They mean the event did not happen on that ball, so they were filled with labels (`None`, `Not Out`) instead of being dropped
Filled missing `player\_of\_match` with `No Result`
Separated match-level and ball-level data to avoid counting a match hundreds of times
---
❓ Questions Answered
Teams
Which team won the most matches?
Which team has the best win percentage?
Which teams reached the most finals?
Venues
Which stadiums hosted the most matches?
Which venues are high scoring?
Players
Top run scorers
Most fours and sixes
Best strike rates (minimum 300 balls faced)
Most Player of the Match awards
Match situations
Average runs per over (powerplay vs death overs)
Wickets per over
Most common dismissal types
Distribution of innings scores
---
📊 Visualizations
Bar and horizontal bar charts (team wins, top venues)
Line charts (runs per over)
Histograms (innings score distribution)
Pie charts (dismissal types)
Stacked and grouped bar charts
Boxplots (score by innings)
Heatmaps (team vs season wins)

🔍** Key Insights**
> Replace these with your own findings from your results.
Most successful team: Islamabad United
Toss impact: Bat first team 43.6% win matches and chasing team 56.1% win matches
Highest scoring phase: on avg 20th over is highest scorer
Top run scorer: Babar Azam - 3792 runs
Most common dismissal: caught - 2399
---
🛠️ Tools & Libraries
Tool	Use
Python	Core language
Pandas	Data cleaning and analysis
NumPy	Statistical calculations
Matplotlib	Custom plots and subplots
Seaborn	Statistical visualizations
Jupyter Notebook	Analysis and documentation
---
▶️ How to Run
Clone the repository
```bash
   https://github.com/shavaizahmad/PSL-Data-Analysis.git
   ```
Install the requirements
```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
Place the dataset CSV in the project folder
Open the notebook
```bash
   jupyter notebook
   ```
---
📁 Project Structure
```
├── data/         # dataset (CSV)
├── psl.ipynb     # main analysis
└── README.md


🚀 Future Work

* Feature engineering on match and player data
* Predict the match winner using **Logistic Regression** (scikit-learn)
* Compare Decision Tree and Random Forest models
* Player performance prediction

\---

## 👤 Author

**Your Name: Shavaiz Ahmad(Software Engineering Student)**

* GitHub: https://github.com/shavaizahmad
* LinkedIn: *https://www.linkedin.com/in/malik-shavaiz-ahmad-403b81340?utm\_source=share\_via\&utm\_content=profile\&utm\_medium=member\_android*

\---

⭐ If you found this project useful, consider giving it a star!
