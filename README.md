# ⚽ Footalyzer

Desktop app to explore football results from **8 leagues** and predict match scores with a model
combining **Elo ratings** and a **Poisson distribution**.

Team project (4 students, one month), INSA Lyon integrated preparatory program.

## Features

- 📂 **Data import**: match results loaded from JSON files, or downloaded from the
  [football-data.org](https://www.football-data.org/) REST API with local JSON caching.
- 📊 **Statistics**: automatic league table, home/away performance, goals scored and conceded.
- 📈 **Visualisation**: league tables, results by matchday, and a graph of each team's wins, draws and losses.
- 🤖 **Score prediction**: each team gets an Elo rating updated match after match (with home advantage);
  the Elo gap then adjusts the expected goals of a Poisson model, which gives the most likely score.
  The model is built on 3,500+ matches (Ligue 1, Premier League, La Liga, Bundesliga, Serie A, 2023 and 2024 seasons).

**Leagues:** Ligue 1 · Premier League · La Liga · Bundesliga · Serie A · Eredivisie · Primeira Liga · Brasileirão Série A

## How to use

1. On the home page, choose a league and a season.
2. **Results**: pick a matchday with the counter, then click *Show*.
3. **Standings**: full league table with all computed statistics.
4. **Team graph**: enter a team name, then click *Generate* to see its wins, draws and losses.
5. **Friendly match**: shows the scores predicted by the model for 5 matches from the top 5 European leagues
   (standings and team graph are not available for this mode).

The *Back* button returns to the home page.

## Installation

```bash
pip install -r requirements.txt
python "Code python/Controleur.py"   # run from the project root
```

The team graph also needs [Graphviz](https://graphviz.org/download/) installed on your machine.

The league data already in `data/` is read directly. To download other seasons from football-data.org,
create a free API key and put it in the `FOOTBALL_DATA_TOKEN` environment variable.

## Project structure

| File | Role |
|---|---|
| `Controleur.py` | Controller: links the interface to the data and models |
| `FootalyzerGUI.py` | Tkinter interface |
| `Championnat.py` | League data: import, standings, predictions |
| `Match.py` | Match model |
| `Probabilite.py` | Elo ratings and Poisson score prediction |
| `Graphe.py` | Team result graphs (Graphviz) |

## Team

Built by a team of 4 students.
