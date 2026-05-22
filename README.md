# 🏏 IPL 2022 Data Analysis

An exploratory data analysis (EDA) project on the Indian Premier League 2022 season, covering match outcomes, player performances, toss trends, and venue statistics.

---

## 📁 Project Structure

```
IPL_Project/
├── IPL.csv               # Dataset with match-level stats
└── IPL_Project.ipynb     # Jupyter notebook with full analysis
```

---

## 📊 Dataset Overview

The dataset (`IPL.csv`) contains **74 matches** from IPL 2022 (April 1 – May 29, 2022), spanning Group stage, Playoffs, and the Final.

| Column | Description |
|---|---|
| `match_id` | Unique match identifier |
| `date` | Match date |
| `venue` | Stadium where the match was played |
| `team1`, `team2` | Competing teams |
| `stage` | Group / Playoff / Final |
| `toss_winner`, `toss_decision` | Toss result and choice (bat/field) |
| `first_ings_score`, `first_ings_wkts` | First innings score and wickets |
| `second_ings_score`, `second_ings_wkts` | Second innings score and wickets |
| `match_winner` | Winning team |
| `won_by`, `margin` | Win type (Runs/Wickets) and margin |
| `player_of_the_match` | Man of the Match |
| `top_scorer`, `highscore` | Best batter and their score |
| `best_bowling`, `best_bowling_figure` | Best bowler and their figures |

**Teams covered:** Chennai, Delhi, Bangalore, Gujarat, Hyderabad, Kolkata, Mumbai, Lucknow, Punjab

---

## 🔍 Analysis Sections

### 1. Basic EDA
- Dataset shape, data types, and null value check

### 2. Team Performance
- Which team won the most matches
- Toss decision trends (bat vs field)
- Toss winner vs match winner correlation

### 3. Match Outcomes
- Win type distribution — by Runs vs Wickets

### 4. Key Player Performances
- Top 10 "Player of the Match" award winners
- Top scorers by cumulative high scores
- Best bowling figures across the tournament

### 5. Venue Analysis
- Most matches played by venue

### 6. Custom Insights
- Highest win margin by runs
- Player with the highest individual score
- Bowler with the best bowling figures

---

## 🛠️ Libraries Used

```python
numpy
pandas
matplotlib
seaborn
```

---

## 🚀 Getting Started

1. Clone or download the repository.

2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook IPL_Project.ipynb
   ```

4. Make sure `IPL.csv` is in the same directory as the notebook.

---

## 📌 Notes

- The `best_bowling_figure` column uses a `--` delimiter (e.g., `3--24`) to separate wickets from runs conceded. A derived column `highest_wickets` is computed from this during analysis.
- All visualizations are rendered inline within the notebook using `matplotlib` and `seaborn`.
