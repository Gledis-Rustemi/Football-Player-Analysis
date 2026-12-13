# Who Produces Goals? Top 5 European Leagues, 2026/27

An analysis of attacking output across the Premier League, La Liga, Serie A, Bundesliga and Ligue 1, looking at how goals and assists vary by position, age and league, and how shot volume relates to scoring.

**Interactive dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/gledis.rustemi/viz/FootballDataset_17971977667380/Dashboard)

## Question

Which players produce the most goals and assists per 90 minutes, and how does that output differ by position, age and league?

## Data

- **Source:** FBref player statistics via Kaggle: [Football Players Stats 2026-2027](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2026-2027) by hubertsidorowicz
- **Coverage:** Top 5 European leagues, 2026/27 season, up to 6 December 2026 (roughly 15 matchdays)
- **Size:** 2,352 player rows, 102 columns

## Tools

- **Python** (pandas, Plotly) in JupyterLab for cleaning and analysis
- **Tableau Public** for the interactive dashboard

## Method

1. **Combined transfers:** 36 players appeared twice after moving clubs mid-season. Their minutes, goals, assists and shots were summed into one row (2,352 rows to 2,316).
2. **Filtered the sample:** removed goalkeepers and kept outfield players with 450+ minutes (about five full matches), leaving 1,102 players. The threshold was set lower than a full-season standard because the season is still early.
3. **Calculated per-90 metrics:** goals, assists, goals + assists and shots per 90 minutes, recalculated from combined totals rather than using the source's per-90 columns.
4. **Grouped and compared** output by position, age group and league.
5. **Analysed finishing** for players with 20+ shots (211 players): shots per 90 against goals per 90, and goals per shot.

## Key findings

1. **Position drives output.** Forwards average 0.60 goals + assists per 90, midfielders 0.29 and defenders 0.09. Forwards produce about twice as much as midfielders.
2. **Shot volume pays off for forwards, not midfielders.** For forwards, more shots per 90 is clearly linked to more goals per 90. For midfielders the trend is almost flat, possibly because they shoot more often from lower-quality positions, though this data cannot confirm that.
3. **Finishing varies widely, but much of it is likely noise this early.** The average conversion rate is 13%, with individuals ranging from 0% to 39% (Raphinha, 18 goals from 46 shots). At the average rate, a player has about a 6% chance of going 20 shots without scoring, so several players on zero goals is consistent with chance.
4. **No clear age or league effect.** Once position is accounted for, differences between age groups and leagues are small and inconsistent.

The minutes threshold also changes who looks best: some players near the top at 450+ minutes drop out of the 900+ minute Top 10, while others come in.

## Limitations

- About 15 matchdays of data, so samples are small and hot streaks have a big effect.
- No expected goals (xG) in the dataset, so shot quality is not captured.
- Goals likely include penalties, while shots may exclude them, which slightly inflates conversion rates for penalty takers.
- Position uses the first one listed for players with two positions.
- Thresholds (450 and 900 minutes, 20 shots) are judgement calls.

## Next steps

- Add xG from a source that includes it, to separate finishing skill from chance quality.
- Use non-penalty goals for the finishing analysis.
- Re-run at the end of the season, when samples are larger.

## Files

- `football_analysis.ipynb`: data cleaning and analysis
- `players_clean.csv`: cleaned dataset used for the dashboard
