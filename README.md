# Streaming BI Project: Disney+ Content Strategy

## Project Overview

This business-intelligence project analyzes the content catalogs of four major subscription video-on-demand platforms:

- Netflix
- Hulu
- Prime Video
- Disney+

The analysis uses movie and television-show datasets to compare catalog scale, content mix, release-year patterns, genre coverage, language representation, exclusivity, and quality indicators. The primary business question is:

> How can Disney+ compete more effectively when rival platforms offer substantially larger content libraries?

The project combines data preparation, exploratory analysis, product-strategy analysis, competitive frameworks, and a simplified financial-impact scenario. Its final recommendation is designed to help Disney+ increase engagement and subscriber growth without abandoning its franchise-led differentiation.

## Business Objective

The project aims to:

1. Measure the relative size and composition of each platform's catalog.
2. Identify differences in movies, television shows, genres, languages, release years, and ratings.
3. Evaluate Disney+'s strengths and competitive disadvantages.
4. Translate analytical findings into a practical content-investment strategy.
5. Estimate the potential revenue effect of an illustrative subscriber-growth scenario.

## Datasets

The project contains separate datasets for movies and television shows.

### Raw data

- `Data/raw/MoviesOnStreamingPlatforms.csv`
- `Data/raw/TVShowsOnStreamingPlatforms.csv`

The raw files contain title-level attributes such as:

- Title and release year
- Age classification
- Genre, country, and language
- IMDb and Rotten Tomatoes information
- Binary availability flags for Netflix, Hulu, Prime Video, and Disney+

### Cleaned data

- `Data/cleaned/MoviesOnStreamingPlatforms_Cleaned.csv`
- `Data/cleaned/TVShowsOnStreamingPlatforms_Cleaned.csv`

The cleaned datasets are produced by the ETL notebook and are used by the remaining notebooks.

The combined cleaned data contains 14,883 movie and television records. Catalog totals are non-exclusive: a title carried by multiple platforms is counted once for every service that carries it.

## Methodology

### 1. Data extraction and cleaning

The ETL workflow:

- Loads the raw movie and television CSV files.
- Standardizes title text and content-type values.
- Converts age classifications into numeric minimum-age values.
- Parses Rotten Tomatoes percentages into numeric scores.
- Converts IMDb values to numeric form.
- Removes duplicate titles.
- Handles missing values in analysis-critical fields.
- Exports reproducible cleaned CSV files.

Some missing categorical values are imputed. Genre and language rankings should therefore be interpreted cautiously because imputation can increase the apparent frequency of common categories.

### 2. Exploratory data analysis

The EDA notebook examines:

- Dataset dimensions and descriptive statistics
- Catalog growth and release-year patterns
- Leading languages by platform
- Leading genres by platform
- Movie and television catalog totals
- Differences in platform content composition

Platform totals are calculated by independently summing each binary availability column. This preserves multi-platform titles instead of assigning each title to only one service.

### 3. Product and platform analysis

The product-analysis notebook reshapes the data into a platform-level long format and creates comparison tables and visualizations for:

- Total title counts
- Movie versus television mix
- Genre composition
- Release-year distributions
- Rotten Tomatoes score distributions
- Mean score by platform and content type

These outputs support the strategic interpretation of how each catalog is designed to compete.

### 4. Strategic analysis

The project applies:

- Platform strategy comparison
- Porter's Five Forces
- Disney+ SWOT analysis
- Insight-to-action strategic reasoning
- A simplified subscriber and revenue scenario

The financial scenario is illustrative, not a forecast. It assumes constant pricing and excludes content costs, churn effects, taxes, marketing, and distribution expenses.

## Key Findings

### Catalog scale

| Platform | Movies | TV shows | Total titles |
|---|---:|---:|---:|
| Prime Video | 4,113 | 1,831 | 5,944 |
| Netflix | 3,695 | 1,971 | 5,666 |
| Hulu | 1,047 | 1,621 | 2,668 |
| Disney+ | 922 | 351 | 1,273 |

- Disney+ has the smallest catalog in the comparison.
- Prime Video's catalog is approximately 4.7 times the size of Disney+'s catalog.
- Disney+'s television library is especially limited, reducing opportunities for binge-watching and habitual engagement.

### Freshness and quality

| Platform | Titles released in 2015 or later | Mean Rotten Tomatoes score |
|---|---:|---:|
| Netflix | 76.0% | 54.1 |
| Hulu | 49.0% | 55.8 |
| Prime Video | 40.8% | 46.5 |
| Disney+ | 36.6% | 55.9 |

- Netflix has the most recent catalog mix.
- Disney+ has the lowest proportion of titles released in 2015 or later.
- Disney+'s average quality signal remains competitive despite its smaller catalog.
- The primary Disney+ gap is catalog breadth and release frequency rather than average quality.

### Competitive position

- Netflix competes through catalog freshness and frequent releases.
- Prime Video competes through scale and aggregation.
- Hulu has a television-oriented catalog that supports episodic viewing.
- Disney+ differentiates through premium franchises, recognizable intellectual property, family-oriented positioning, and content quality.
- Consumers have high bargaining power because subscriptions are easy to cancel or switch.
- Competition for entertainment time also comes from gaming, social media, YouTube, sports, and traditional television.

## Strategic Recommendation

Disney+ should increase investment in high-quality original content, with particular emphasis on television series and carefully selected adjacent genres.

The recommendation is to:

1. Continue protecting premium franchises and production quality.
2. Expand episodic television content to encourage repeat viewing.
3. Develop originals in thriller, comedy, documentary, and selected adult-oriented categories.
4. Use a steadier release schedule to reduce gaps between major franchise launches.
5. Evaluate content investments using engagement and retention per content dollar, not title count alone.

Expected benefits include greater competitiveness, higher user engagement, broader audience reach, lower release-driven churn, and stronger long-term subscriber growth.

For a fuller interpretation, see [`PROJECT_INSIGHTS.md`](PROJECT_INSIGHTS.md).

## Repository Structure

```text
streaming-bi-template/
|-- Data/
|   |-- raw/                   # Original movie and TV datasets
|   `-- cleaned/               # ETL outputs used by analysis notebooks
|-- notebooks/
|   |-- 01_Data_ETL.ipynb
|   |-- 02_EDA.ipynb
|   |-- 03_Product_Analysis.ipynb
|-- presentation/              # Presentation-related project material
|   `-- Final_Presentation.pptx
|-- src/
|   `-- utils.py                # Reusable Python helpers
|-- visuals/                    # Exported or supporting visual assets
|-- PROJECT_INSIGHTS.md         # Detailed findings and recommendations
|-- requirements.txt            # Python dependencies
`-- README.md
```

## Requirements

- Python 3.10 or later is recommended.
- Jupyter Notebook or JupyterLab
- Packages listed in `requirements.txt`:
  - pandas
  - NumPy
  - Matplotlib
  - Jupyter

## Installation

Open a terminal in the `streaming-bi-template` directory.

### 1. Create a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If the `python` command is unavailable, use the Python launcher or interpreter name configured on your system, such as `py` on Windows or `python3` on macOS and Linux.

## Running the Notebooks

The notebooks should be run in numerical order because the analytical notebooks depend on the cleaned files produced by the ETL notebook.

### Recommended method

Start Jupyter from the `notebooks` directory. This is important because the notebooks resolve the `Data` directory relative to their working directory.

Windows PowerShell:

```powershell
Set-Location notebooks
jupyter notebook
```

macOS or Linux:

```bash
cd notebooks
jupyter notebook
```

Then run:

1. **`01_Data_ETL.ipynb`**
   - Reads the raw CSV files.
   - Performs cleaning and transformations.
   - Recreates both files in `Data/cleaned/`.

2. **`02_EDA.ipynb`**
   - Loads the cleaned datasets.
   - Produces descriptive statistics and exploratory charts.
   - Reviews years, languages, genres, and platform totals.

3. **`03_Product_Analysis.ipynb`**
   - Reshapes the cleaned data by platform.
   - Creates pivot tables and platform-comparison visualizations.
   - Supports the competitive and strategic conclusions.


In each notebook, select **Kernel > Restart Kernel and Run All Cells** to verify that the workflow runs from a clean state.

## Reproducing the Analysis from the Command Line

With the virtual environment active and the terminal located in `notebooks`, the notebooks can also be executed in place with Jupyter:

```bash
jupyter nbconvert --to notebook --execute --inplace 01_Data_ETL.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_EDA.ipynb
jupyter nbconvert --to notebook --execute --inplace 03_Product_Analysis.ipynb
```

Run the commands sequentially. If the ETL notebook changes the cleaned data, rerun both downstream notebooks so their outputs remain consistent.

## Outputs

- Cleaned movie and television CSV files in `Data/cleaned/`
- Tables and charts stored within the executed notebooks
- Detailed written insights in `PROJECT_INSIGHTS.md`
- Final strategic presentation in `outputs/Final_Presentation.pptx`

## Limitations

- Catalog data represents the supplied dataset snapshot and is not a live view of platform availability.
- Streaming catalogs vary by country and change over time.
- Ratings are descriptive indicators and do not directly measure engagement or commercial performance.
- The project does not contain title-level viewing hours, content costs, subscriber churn, revenue, or regional availability.
- Imputed genre and language values can affect category rankings.
- The presentation's revenue scenario is illustrative and should not be interpreted as profit or a guaranteed outcome.

## Tools Used

- Python
- pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- PowerPoint
