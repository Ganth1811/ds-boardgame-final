# Boardgame Data Science Project

> Final Project — CSC17104 (Programming for Data Science)

## Team Members & Student IDs

| Student ID | Full Name | Role / Contact |
| --- | --- | --- |
| ... | ... | ... |

## Question Ownership & Task Breakdown

| Question # | Question Owner | Summary / Scope |
| --- | --- | --- |
| Q1 | Member 1 | ... |
| Q2 | Member 1 | ... |
| Q3 (ML) | Member 2 | ... |
| Q4 | Member 2 | ... |

## Dataset Description, Source & License

- **Subject**: ...
- **Source**: Platform, full URL, original author/organization, publication date
- **License**: ...
- **Size & Format**: ... rows × ... columns
- **Related Public Notebooks / Existing Work**: List any existing public analyses (e.g., Kaggle notebooks) and explain how your questions differ.

## List of Questions

1. **Q1**: ...
2. **Q2**: ...
3. **Q3 (ML)**: ...
4. **Q4**: ...

## Key Findings

- Finding 1: ...
- Finding 2: ...
- Finding 3: ...

## Repository Structure

```text
boardgame/
├── README.md
├── environment.yml
├── LLM_USAGE.md
├── data/
│   ├── raw/                     # Raw, immutable data (large files not committed)
│   └── processed/               # Cleaned and transformed data (large files not committed)
├── src/                         # Reusable Python modules
├── notebooks/
│   ├── 01_collection_exploration.ipynb
│   ├── 02_analysis.ipynb        # Split per question if large
│   └── 03_ml_question.ipynb
└── slides.pdf                   # Final presentation slides
```

## How to Run the Project

1. **Create and activate the environment**:
   ```bash
   conda env create -f environment.yml
   conda activate boardgame
   ```
2. **Download the data**:
   - Place raw dataset files into `data/raw/` (describe exact download link/steps here).
3. **Run the notebooks in order**:
   1. `notebooks/01_collection_exploration.ipynb` — data collection documentation, EDA, cleaning, and export to `data/processed/`.
   2. `notebooks/02_analysis.ipynb` — non-ML research questions, preprocessing, analysis, visualizations, and summary.
   3. `notebooks/03_ml_question.ipynb` — ML prediction question, pipeline comparison, evaluation, error analysis, and interpretation.
