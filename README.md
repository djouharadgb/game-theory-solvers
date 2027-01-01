# Game Theory Solvers

Python notebooks that solve finite games in normal form, from iterated dominance to mixed Nash equilibria and zero-sum games.

Lab work for the Game Theory course, Master 2 MIV, USTHB. The notebooks are written in French.

## Labs

| Lab | Topic | Notebook |
|---|---|---|
| TP 1 | Strict and weak dominance | `tp1/dominance_solver.ipynb` |
| TP 2 | Pure Nash equilibria and Pareto optimality | `tp2/TP2_Nash.ipynb` |
| TP 4 | Mixed Nash equilibria | `tp4/TP4_Nash_mixte.ipynb` |
| TP 5 | Value of zero-sum games | `tp5/TP5_Somme_nulle.ipynb` |

### TP 1: Dominance
- Iterated elimination of strictly or weakly dominated strategies, for N players
- Step-by-step trace showing which strategy is removed and why

### TP 2: Pure Nash equilibria
- Best responses and pure Nash equilibria, for 2 players and for N players
- Pareto check for each equilibrium

### TP 4: Mixed Nash equilibria
- Expected payoffs and elimination of strategies dominated by a mix (linear programming)
- 2 players: support enumeration and the indifference principle, checked against `nashpy`
- N players: grid search, which only finds equilibria that lie on the grid
- Extra notebook: the Lemke-Howson algorithm (`tp4/TP4_Devoir_Lemke_Howson.ipynb`)

### TP 5: Zero-sum games
- Maxmin, minmax and saddle points
- Mixed value and prudent strategies, with a numerical check of von Neumann's theorem

## Getting started

```bash
git clone https://github.com/djouharadgb/game-theory-solvers.git
cd game-theory-solvers
pip install notebook numpy scipy nashpy
jupyter notebook
```

Open a notebook and choose **Run All**. Keep each `jeux/` folder next to its notebook, since it holds the JSON games.

## Game format

TP 2 and TP 4 read games like this:

```json
{
  "players": 2,
  "strategies": [2, 2],
  "payoffs": {
    "0,0": [3, 3], "0,1": [0, 5],
    "1,0": [5, 0], "1,1": [1, 1]
  }
}
```

TP 5 only needs player 1's payoffs, since player 2 gets the opposite:

```json
{
  "player1_strategies": 3,
  "player2_strategies": 2,
  "matrix": [[2, 1], [1, 2], [0, 4]]
}
```

To type a game in by hand in TP 2, 4 or 5, set `clavier = True ` in the keyboard cell.
