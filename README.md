# BoardGameGeek: Ratings, Solo Play and Rule Complexity

**CSC17104 · Programming for Data Science · Final Project**

What can players learn from a game's rating or the age printed on its box? We study how ratings relate to rule complexity, how solo play has changed across releases, and how closely a game's specifications predict its difficulty before release.

## Team Members and Responsibilities

[View the detailed task breakdown in Google Sheets](https://docs.google.com/spreadsheets/d/1w_OmG6KUxXcQg4TtlzkS50zUYl7MBzcB7QhXGNPCNZQ/edit?usp=sharing)

| Student ID | Name | Scope | Responsibilities |
| --- | --- | --- | --- |
| 23127360 | Lê Thanh Hải | Q1, Q2 | Compared ratings and complexity across decades and studied changes in solo play. |
| 23127473 | Ngô Quang Thắng | Q3, Q4 | Set up the project, collected and cleaned the data, examined age labels, and trained and evaluated the prediction models. |
| 23127360, 23127473 | Lê Thanh Hải and Ngô Quang Thắng (pair programming) | [EDA](notebooks/01_collection_exploration.ipynb) | We explored the data together and chose our four research questions. Thắng committed our joint work. |

We prepared the slides together and merged our changes into `main`. We each documented our own [LLM use](LLM_USAGE.md).

## Dataset

Each row represents one ranked game in a **February 2021** snapshot of [BoardGameGeek](https://boardgamegeek.com/). The CSV contains **20,343 games and 14 columns** covering release year, player counts, playing time, minimum age, ratings, complexity, ownership, mechanics and game categories (domains).

- **Original publication** — Dilini Samarasinghe, [BoardGameGeek Dataset on Board Games](https://doi.org/10.21227/9g61-bs59), IEEE DataPort, July 5, 2021.
- **Download** — [Board Games on Kaggle](https://www.kaggle.com/datasets/andrewmvd/board-games), dataset ID `andrewmvd/board-games`.
- **License** — [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). We retain the raw file and create a separate copy that treats zero placeholders in seven fields as missing values.

A game needed at least 30 ratings to qualify for ranking. This limits coverage of new and less widely played titles. The scores come from a single snapshot. Comparing release years tells us how groups of games differ, but cannot establish how individual players' preferences changed over time.

### Related public work

- Michelle Ballard's [Board Games Visualization and Analysis](https://rstudio-pubs-static.s3.amazonaws.com/885456_3aa9c2c05ec04e569760339f1721bae2.html) compares ratings and complexity across years, domains and player counts. We measure how strongly complexity and ratings move together within each decade and separate two sources of growth in solo play.
- Ícaro Bernardes dos Santos Coutinho's [BGG Explorer](https://forum.posit.co/t/bgg-explorer-table-contest-submission/121478) lets users filter games and explore relationships in a scatter plot. We examine age labels within groups of games with similar mechanics and test complexity predictions on later releases.

## Research Questions and Key Findings

### [Q1. Do more complex board games tend to receive higher ratings on BoardGameGeek? How does the strength of this relationship vary across games released in the 1990s, 2000s and 2010s?](notebooks/02_Question%201.ipynb)

Across **16,440 games**, more complex games tended to receive higher ratings in all three decades. Spearman's rank correlations were **0.557, 0.589 and 0.557**, respectively. The decade with the strongest correlation changed when we raised the minimum number of ratings.

### [Q2. Among BGG games released from 2000 to 2019, how did the share supporting solo play change? How much of that change came from solo-only games and how much from multiplayer games with a solo option? Did the pattern hold across domains?](notebooks/03_Question%202.ipynb)

The share of releases supporting solo play rose from **6.46% in 2000–2004** to **23.38% in 2015–2019**. Multiplayer games with a solo option accounted for **89.8% of the increase**. They contributed more than solo-only games in all eight domains at the 30-rating threshold. At 100 ratings, solo-only games contributed more in Abstract Games.

### [Q3. Does a board game's minimum age accurately reflect its rule complexity and user ratings, meaning higher age labels lead to higher difficulty and higher ratings, or is this relationship controlled by game genre and gameplay mechanics?](notebooks/04_Question%203.ipynb)

From the 11–15 age group to the 16+ group, mean complexity fell from **2.55 to 1.96** and mean rating fell from **6.76 to 6.29**. Among 16+ titles, mean complexity ranged from **1.32 for Party Games** to **3.56 for Wargames**. The age label alone gives buyers limited guidance about rule difficulty.

### [Q4. Can we predict a board game's rule complexity before release using only pre-launch specifications, and which design features matter most?](notebooks/05_ml_question.ipynb)

On **4,306 held-out games** with listed release years from 2017 to 2022, histogram-based gradient boosting achieved a mean absolute error of **0.36 points** and an **R² of 0.649**. It reduced root mean squared error by **41%** compared with predicting the training mean. Playing time was the strongest predictor.

## How to Run

### 1. Set up the environment

Use the `main` branch for the complete set of five notebooks. From the repository root, run the following commands with Conda installed.

```bash
conda env create -f environment.yml
conda activate boardgame
jupyter lab
```

Use the Python kernel from the `boardgame` environment. Run each notebook from top to bottom.

### 2. Get the data and run the notebooks

Start with [01_collection_exploration.ipynb](notebooks/01_collection_exploration.ipynb). It downloads the dataset through `kagglehub` if the raw file is missing. To supply the data manually, download the [Kaggle archive](https://www.kaggle.com/datasets/andrewmvd/board-games), extract `bgg_dataset.csv` and place it in `data/raw/` before running the notebook.

Notebook 01 reads the semicolon-delimited CSV with decimal commas and writes `data/processed/bgg_cleaned.csv`. Check that the cleaned file contains **20,343 rows**. Each remaining notebook reads that file independently.

| Order | Notebook                                                                | Output                                                                |
| ----- | ----------------------------------------------------------------------- | --------------------------------------------------------------------- |
| 01    | [Collection and exploration](notebooks/01_collection_exploration.ipynb) | Data quality checks, exploratory plots and cleaned CSV                |
| 02    | [Question 1](notebooks/02_Question%201.ipynb)                           | Correlations by decade and bootstrap intervals                        |
| 03    | [Question 2](notebooks/03_Question%202.ipynb)                           | Solo play trends and contributions by game type                       |
| 04    | [Question 3](notebooks/04_Question%203.ipynb)                           | Age groups, domain comparisons and checks by mechanic count           |
| 05    | [Question 4 · Machine learning](notebooks/05_ml_question.ipynb)         | Model comparison, test metrics, error analysis and feature importance |

## Repository Structure

```text
ds-boardgame-final/
├── data/
│   ├── raw/
│   │   └── bgg_dataset.csv                 # Downloaded from Kaggle
│   └── processed/
│       └── bgg_cleaned.csv                 # Generated by Notebook 01
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_Question 1.ipynb
│   ├── 03_Question 2.ipynb
│   ├── 04_Question 3.ipynb
│   └── 05_ml_question.ipynb
├── src/
│   └── __init__.py
├── environment.yml                         # Conda environment
├── LLM_USAGE.md                            # LLM usage log
├── README.md
```
