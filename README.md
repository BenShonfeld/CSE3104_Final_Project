CSE 3104 final project

Here you can find a more detailed explanation on what our files are, how they are organized, and some misc. notes. 
These should all be helpful when trying to execute our code and replicating our work.

## Repo structure

```
data/
  nba_games_all.csv              # raw game results (2 rows per game, one per team)
  nba_betting_money_line.csv     # raw moneyline odds (1 row per sportsbook per game)
  nba_analytics.db               # SQLite db created by the pipeline (not in repo)
nba_pipeline.py  # dagster pipeline: load CSVs, clean, build features, save to SQLite
train_model.py   # time-based train/test split, trains model, saves predictions to db
backtest.py      # betting backtest on test games
charts.py        # makes all the graphs + prints the stats used in our report
query_db.py      # SQL sanity checks (game count, market prob vs actual win rate)
```
Both raw CSVs are already in `data/`.

## Notes

- Results should come out the same on every run.
- Market probability = average implied probability across sportsbooks, with the vig removed so home + away = 100%.
- Rolling stats use `shift(1)`, so a game's features only use games played before it (no leakage).
- If a test game has missing or invalid home odds, the backtest uses the no-vig fair odds for that game instead.
