# Solving the Travelling Salesman Problem with Search and Optimisation Algorithms

Assessment project for *UFCEL1-15-M AI for Search and Optimisation*.

This project finds short routes for a 50-city Travelling Salesman Problem (TSP): visit every city exactly once and return to the start, using the shortest possible total distance. Checking every possible route is impossible, so heuristic search algorithms are used and compared.

The work is done in two stages:

- **Stage 1:** three single-solution algorithms are implemented, tuned and compared: **Hill Climbing**, **Simulated Annealing** and **Tabu Search**. The best one is selected.
- **Stage 2:** a **Genetic Algorithm** is implemented, tuned and compared with the best Stage 1 algorithm, and a final recommendation is made.

---

## Project structure

```
tsp-search-optimisation/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── cities.csv                    # 50 cities with X, Y coordinates
├── notebooks/
│   ├── 01_hill_climbing.ipynb        # Stage 1 - algorithm 1
│   ├── 02_simulated_annealing.ipynb  # Stage 1 - algorithm 2
│   ├── 03_tabu_search.ipynb          # Stage 1 - algorithm 3
│   ├── 04_stage1_comparison.ipynb    # Stage 1 - comparison and selection
│   ├── 05_genetic_algorithm.ipynb    # Stage 2 - Genetic Algorithm
│   └── 06_stage2_comparison.ipynb    # Stage 2 - GA vs best Stage 1 algorithm
├── results/                          # CSV and JSON outputs (created when run)
└── figures/                          # PNG charts at 300 dpi (created when run)
```


## How to run

Open the `notebooks/` folder and run the notebooks **in order**, each with **Kernel → Restart & Run All**. Later notebooks read the results saved by earlier ones.

| Order | Notebook | What it does | Approx. run time |
|---|---|---|---|
| 1 | `01_hill_climbing.ipynb` | Hill Climbing, neighbourhood tuning, 30 runs × 5 sizes 
| 2 | `02_simulated_annealing.ipynb` | Simulated Annealing, temperature tuning, 30 runs × 5 sizes 
| 3 | `03_tabu_search.ipynb` | Tabu Search, tenure and sample-size tuning, 30 runs × 5 sizes 
| 4 | `04_stage1_comparison.ipynb` | Compares 01–03 with statistical tests and selects the best 
| 5 | `05_genetic_algorithm.ipynb` | Genetic Algorithm, operator and parameter tuning, 30 runs × 5 sizes 
| 6 | `06_stage2_comparison.ipynb` | GA vs Simulated Annealing, budget test, final recommendation

Each algorithm notebook **prints the shortest total distance** to the console and **saves the best route** to a CSV file in `results/`.

Jupyter runs each notebook from inside the `notebooks/` folder, so the paths in the settings cell of every notebook point one level up to the project folder:

```python
DATA_FILE = "../data/cities.csv"
RESULTS_DIR = "../results"
FIGURES_DIR = "../figures"
```

This keeps `data/`, `results/` and `figures/` at the top level of the repository.

---

## Experimental setup

All algorithms follow the same rules so the comparison is fair:

| Setting | Value | Meaning |
|---|---|---|
| `MAX_EVALUATIONS` | 20,000 | Stopping criterion: routes scored per run |
| `NUM_RUNS` | 30 | Independent runs per problem size |
| `BASE_SEED` | 42 | Run *r* uses seed 42 + *r* (42–71), so every run is reproducible |
| `CITY_SIZES` | 10, 20, 30, 40, 50 | First *n* cities, used to test scalability |
| `RECORD_EVERY` | 100 | Progress saved every 100 evaluations for convergence curves |
| `TUNING_RUNS` | 10 | Runs per setting during parameter tuning (50 cities) |

- **Representation:** a route is a permutation of city indices, so every city is visited exactly once.
- **Objective:** total Euclidean length of the closed tour (minimised).
- **Neighbourhood:** 2-opt move (reverse a segment of the route).

---

## Results summary

Mean route length over 30 runs (lower is better):

| Cities | Hill Climbing | Simulated Annealing | Tabu Search | Genetic Algorithm |
|---|---|---|---|---|
| 30 | 480.5 | 459.0 | 458.5 | 471.3 |
| 40 | 532.8 | 501.8 | 504.3 | 516.2 |
| 50 | 597.3 | **587.1** | 589.2 | 603.6 |
| Best route (50 cities) | 559.86 | **559.86** | 568.42 | 568.43 |

- **Stage 1:** Hill Climbing was significantly worse on 30–40 cities (Friedman + Wilcoxon with Holm correction). **Simulated Annealing** had the best average rank (1.61) and was selected.
- **Stage 2:** Simulated Annealing gave significantly shorter routes than the Genetic Algorithm on 30–50 cities (Mann-Whitney U, p < 0.01; A12 = 0.24–0.30) and was about 3× faster.
- **Recommendation:** **Simulated Annealing**, especially when time is limited. The Genetic Algorithm only becomes competitive with much larger budgets.

---

## Code quality

- Code follows **PEP 8**:


- All functions have docstrings, and file loading includes error handling.

---
