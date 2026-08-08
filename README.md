# World Cup 2026 Prediction Project

A football analytics project that predicts World Cup 2026 team probabilities using Poisson models and Monte Carlo simulation.

## Purpose

The goal of this project is to estimate each team's chance of reaching different stages of the 2026 FIFA World Cup, from the group stage to winning the tournament.

The project also includes an interactive Streamlit app to explore predictions, run one live tournament simulation, and compare match probabilities between teams.

## Quickstart

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone <repo-url>
cd WorldCup2026_predictions
uv run streamlit run simulation_app.py
```

`uv run` creates the virtual environment and installs the locked dependencies on first use, then opens the app at http://localhost:8501.

The app loads pre-trained models from `models/` and pre-computed data from `data/`, so no training step is needed to run it. To reproduce the pipeline from scratch, run the notebooks in numeric order (`0-` through `5-`).

## Using the app

The sidebar has three pages:

* **🏆 Precomputed probabilities** — the stage-by-stage probability table from the 1,000-run Monte Carlo simulation.
* **🎮 Live simulation** — runs one full tournament in the browser and shows group tables, the bracket, and the winner.
* **🔎 Match explorer** — pick any two teams for expected goals, win/draw/loss probabilities, a scoreline breakdown, and head-to-head history.

## What was done

* Collected and cleaned historical international football match data (1872–2026).
* Prepared the 2026 World Cup fixtures, group-stage structure, knockout bracket, FIFA ranking data, and confederation data.
* Built pre-match Elo ratings for teams.
* Created match-level features such as:

  * home Elo
  * away Elo
  * Elo difference
  * neutral venue
  * tournament weight
  * home and away confederations
* Trained two Poisson regression models:

  * one model for home-team goals
  * one model for away-team goals
* Converted expected goals into win, draw, and loss probabilities.
* Simulated:

  * group-stage matches
  * group tables
  * best third-placed teams
  * Round of 32 bracket
  * knockout rounds
  * full tournaments
* Ran Monte Carlo simulations to estimate stage probabilities.

## Model

The production models are two Poisson regressions predicting home and away goals from:

```text
const
home_elo_pre
away_elo_pre
tournament_weight
neutral
```

Confederation features were engineered and tested, but **dropped from the final model** because they introduced a regional bias in the simulation results. See [roadblocks.md](roadblocks.md) for the diagnosis and the fix.

Given the two expected-goal values, the scoreline distribution is the product of two independent Poisson PMFs over 0–10 goals per side, summed into win, draw, and loss probabilities.

Simulation details:

* Group matches allow draws. Knockout draws are resolved by sampling in proportion to each side's win probability, as a stand-in for extra time and penalties.
* All matches are treated as neutral-venue.
* Best third-placed teams are ranked on points, goal difference, goals for, then FIFA rank as the final tie-breaker, since fair-play cards are not simulated.

## Project structure

```text
WorldCup2026_predictions/
│
├── data/
│   ├── raw/            # source match results and FIFA rankings
│   ├── interim/        # cleaned matches and 2026 fixtures
│   ├── processed/      # model features, form, H2H, final probabilities
│   ├── reference/      # groups, knockout bracket, confederations
│   └── static/         # app images
│
├── models/
│   ├── poisson_home.pkl
│   ├── poisson_away.pkl
│   ├── feature_columns.pkl
│   └── experiments/
│
├── notebooks/
│   ├── 0-data_fetch.ipynb
│   ├── 1-data_cleaning.ipynb
│   ├── 2-feature_engineering_ELO.ipynb
│   ├── 3-feature_engineering_match_metadata.ipynb
│   ├── 4-model_training.ipynb
│   ├── 4b-model_training_experiments.ipynb
│   ├── 5-tournament_simulation.ipynb
│   └── 5b-tournament_simulation_experiments.ipynb
│
├── src/
│   ├── data_loader.py    # load models, datasets, and lookup tables
│   ├── prediction.py     # per-match features, xG, and W/D/L probabilities
│   ├── group_stage.py    # simulate groups and build group tables
│   ├── qualification.py  # group winners, runners-up, best third-placed
│   ├── bracket.py        # fill the Round of 32 bracket
│   ├── knockout.py       # simulate R32 through the Final
│   ├── tournament.py     # one full tournament end to end
│   └── styling.py        # shared app styling helpers
│
├── simulation_app.py     # Streamlit app entry point
├── roadblocks.md         # problems hit and how they were fixed
├── pyproject.toml
├── uv.lock
└── README.md
```

## Tools used

* Python
* pandas
* NumPy
* SciPy
* statsmodels
* scikit-learn
* Streamlit
* Plotly
* Matplotlib
* uv
* Jupyter notebooks

## Summary of results

The final output is a probability table showing each team's chance of reaching:

* Round of 32
* Round of 16
* Quarter-finals
* Semi-finals
* Final
* Winner

The 1,000-run Monte Carlo simulation showed that the model strongly favored teams with the highest Elo ratings, especially Argentina and Spain. By confederation, the winner probability split was roughly UEFA 60.7%, CONMEBOL 32.5%, CAF 2.6%, AFC 2.1%, CONCACAF 2.0%, and OFC 0.1%.

The final results were saved to:

```text
data/processed/wc2026_tournament_probabilities.csv
```

## Credits

Based on the World Cup 2026 prediction project by **Anas Riad** — [original repo](https://github.com/anesriad/football_WorldCup_2026_predictions) 

## Limitations

* The model uses only Elo, match context, and venue — no squad, injury, or player-level data.
* Elo is computed from historical results, so confederations that play different volumes and types of competitive matches are not perfectly comparable.
* Knockout ties are resolved probabilistically rather than by simulating extra time and penalties.
* FIFA ranking is shown in the app but is not an input to the prediction model.
