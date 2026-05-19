# NHL Advanced Analytics Database

[![Database](https://img.shields.io/badge/Database-DuckDB-FFCD00?style=for-the-badge&logo=duckdb&logoColor=black)](https://duckdb.org/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

![Seasons](https://img.shields.io/badge/Seasons-2007--2025-FF4500?style=flat-square)
![Tables](https://img.shields.io/badge/Tables-10-4CAF50?style=flat-square)
![Total Rows](https://img.shields.io/badge/Rows-7.9M+-8B5CF6?style=flat-square)
![Columns](https://img.shields.io/badge/Total_Cells-1.1B+-E91E63?style=flat-square)
![Size](https://img.shields.io/badge/Size-1.13_GB-FF9800?style=flat-square)
![Players](https://img.shields.io/badge/Players-3%2C400-00BCD4?style=flat-square)
![Shots](https://img.shields.io/badge/Shots-2.08M-F44336?style=flat-square)
![Teams](https://img.shields.io/badge/Teams-38-2196F3?style=flat-square)
![Nationalities](https://img.shields.io/badge/Nationalities-30-9C27B0?style=flat-square)

A comprehensive NHL advanced analytics database covering 18 seasons (2007-2025) with expected goals (xG), Corsi, Fenwick, shot-level data, line combinations, and more — all in a single high-performance DuckDB file.

**Author:** Simon-Pierre Boucher

---

## Overview

| Table | Rows | Columns | Description |
|-------|-----:|--------:|-------------|
| `players` | 3,400 | 11 | Player biographical registry |
| `skaters_gamelogs` | 3,886,835 | 157 | Per-game advanced stats for skaters |
| `skaters_seasons` | 81,355 | 154 | Per-season aggregated skater stats |
| `goalies_gamelogs` | 231,540 | 39 | Per-game goalie advanced stats |
| `goalies_seasons` | 8,510 | 36 | Per-season aggregated goalie stats |
| `teams_gamelogs` | 232,060 | 111 | Per-game team stats |
| `teams_seasons` | 2,770 | 108 | Per-season team stats |
| `lines_gamelogs` | 1,323,417 | 111 | Per-game line/pairing stats |
| `lines_seasons` | 158,361 | 108 | Per-season line/pairing stats |
| `shots` | 2,078,100 | 137 | Individual shot-level data with xG |

## Quick Start

### Installation

```bash
pip install duckdb
```

### Python

```python
import duckdb

con = duckdb.connect('nhl_database.duckdb', read_only=True)

# Top scorers 2024-25
df = con.execute("""
    SELECT name, team, games_played, I_F_goals, I_F_points,
           ROUND(I_F_xGoals, 1) as xGoals
    FROM skaters_seasons
    WHERE situation = 'all' AND season = 2024 AND games_played >= 20
    ORDER BY I_F_points DESC
    LIMIT 20
""").fetchdf()

print(df)
```

### CLI

```bash
duckdb nhl_database.duckdb

SHOW TABLES;
SELECT name, I_F_goals FROM skaters_seasons 
WHERE situation='all' AND season=2024 ORDER BY I_F_goals DESC LIMIT 10;
```

### R

```r
library(DBI); library(duckdb)
con <- dbConnect(duckdb(), "nhl_database.duckdb", read_only = TRUE)
df <- dbGetQuery(con, "SELECT * FROM players LIMIT 10")
```

## Key Metrics

### Shot Types Distribution

| Type | Count | Goal Rate | Avg xGoal | Avg Distance |
|------|------:|----------:|----------:|-------------:|
| WRIST | 1,021,627 | 6.64% | 6.63% | 34.6 ft |
| SLAP | 381,856 | 4.16% | 3.86% | 49.4 ft |
| SNAP | 312,232 | 7.56% | 6.86% | 35.5 ft |
| BACK | 155,304 | 8.50% | 9.00% | 19.0 ft |
| TIP | 140,631 | 9.77% | 10.95% | 16.6 ft |
| DEFL | 42,124 | 9.65% | 10.61% | 17.6 ft |
| WRAP | 19,828 | 5.21% | 6.98% | 8.3 ft |

### Per-Game Averages (Skaters)

| Stat | Average |
|------|--------:|
| Ice Time | 16.5 min |
| Goals | 0.160 |
| Points | 0.430 |
| Shots on Goal | 1.68 |
| Hits | 1.24 |
| xGoals | 0.159 |

### Per-Game Averages (Goalies)

| Stat | Average |
|------|--------:|
| Ice Time | 56 min |
| Goals Against | 2.55 |
| xGA | 2.54 |
| Shots Against | 28.1 |
| High Danger Shots | 2.39 |
| Save % | ~.910 |

### Player Nationalities (Top 10)

| Country | Players | Share |
|---------|--------:|------:|
| Canada | 1,472 | 43.3% |
| USA | 850 | 25.0% |
| Sweden | 283 | 8.3% |
| Russia | 181 | 5.3% |
| Finland | 166 | 4.9% |
| Czechia | 135 | 4.0% |
| Slovakia | 43 | 1.3% |
| Switzerland | 33 | 1.0% |
| Germany | 28 | 0.8% |
| Denmark | 17 | 0.5% |

## Column Naming Conventions

| Prefix/Suffix | Meaning |
|---------------|---------|
| `I_F_` | Individual For — player's own stats |
| `OnIce_F_` | On-Ice For — team stats while player is on ice |
| `OnIce_A_` | On-Ice Against — opponent stats while player is on ice |
| `OffIce_F_` | Off-Ice For — team stats while player is on bench |
| `...For` | Statistic in favor of team/line |
| `...Against` | Statistic against team/line |

## Situations

| Value | Meaning |
|-------|---------|
| `all` | All situations combined |
| `5on5` | Even strength |
| `5on4` | Power play |
| `4on5` | Penalty kill |
| `other` | Other (4on4, 3on3, etc.) |

## Analysis Notebooks

Five showcase notebooks demonstrate advanced analytics on this dataset:

| Notebook | Description |
|----------|-------------|
| [`01_skater_xgoals_analysis.ipynb`](notebooks/01_skater_xgoals_analysis.ipynb) | Skater xG analysis — overperformers, positional trends, elite player profiles |
| [`02_shot_map_analytics.ipynb`](notebooks/02_shot_map_analytics.ipynb) | Shot location heatmaps, danger zones, shot type effectiveness, rebounds & rush analysis |
| [`03_goalie_advanced_analytics.ipynb`](notebooks/03_goalie_advanced_analytics.ipynb) | Goaltender GSAx rankings, high-danger saves, rebound control, career profiles |
| [`04_team_line_analytics.ipynb`](notebooks/04_team_line_analytics.ipynb) | Team possession (Corsi/Fenwick), special teams, home-ice advantage, line chemistry |
| [`05_stanley_cup_forecast_2025.ipynb`](notebooks/05_stanley_cup_forecast_2025.ipynb) | **Stanley Cup 2025 prediction** — ML model trained on 17 seasons of champion DNA |
| [`06_playoff_bracket_forecast_2025.ipynb`](notebooks/06_playoff_bracket_forecast_2025.ipynb) | **Live bracket forecast** — Monte Carlo simulation of remaining playoff series |
| [`07_deep_learning_playoff_forecast.ipynb`](notebooks/07_deep_learning_playoff_forecast.ipynb) | **Deep learning forecast** — PyTorch MLP + Siamese + GB ensemble with uncertainty |

## Documentation

See [NHL_DATABASE_DOCUMENTATION.md](NHL_DATABASE_DOCUMENTATION.md) for the full documentation including:
- Complete schema for all 10 tables
- Analytics glossary (xG, Corsi, Fenwick, GSAx, etc.)
- Detailed descriptive statistics
- 10 ready-to-use SQL query examples
- Join keys and data notes

## License

MIT License - See [LICENSE](LICENSE) for details.

---

*Built by Simon-Pierre Boucher*
