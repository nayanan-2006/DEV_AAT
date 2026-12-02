# Rainfall Pattern Analysis and Its Impact on Agriculture Across India

An **Exploratory Data Analysis (EDA)** project describing historical rainfall patterns and selected agricultural records in India. It analyzes the two datasets separately and assesses whether they can be compared reliably; the available files do not support a defensible direct rainfall-versus-agriculture correlation.

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Datasets Used](#datasets-used)
- [Technologies and Libraries](#technologies-and-libraries)
- [Project Folder Structure](#project-folder-structure)
- [Methodology](#methodology)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [Key Findings](#key-findings)
- [Dataset Compatibility and Limitations](#dataset-compatibility-and-limitations)
- [How to Run the Project](#how-to-run-the-project)
- [Social Impact and SDG Alignment](#social-impact-and-sdg-alignment)
- [Future Scope](#future-scope)
- [Conclusion](#conclusion)
- [Contributors](#contributors)
- [References](#references)

## Project Overview

Rainfall is important to Indian agriculture because it influences water availability and the conditions in which crops are grown. Historical rainfall summaries can describe variation across months, years, and meteorological subdivisions; they are not, by themselves, measures of crop exposure or agricultural impact.

Agricultural **area**, **production**, and **yield** describe different aspects of crop records. Area and production indicate scale, while the supplied yield field is a separate productivity measure. Studying these alongside rainfall is a useful research question, but a meaningful joint analysis requires compatible locations, time periods, crop calendars, and documented measurement units.

This project explores the supplied rainfall and agricultural data, summarizes patterns within each dataset, and checks whether their geographic and temporal definitions permit a reliable comparison.

## Problem Statement

Historical datasets can help describe rainfall variation and agricultural performance, but the supplied files use different geographic units and time labels. Without a verified way to align meteorological subdivisions with agricultural districts, or to align calendar-year rainfall with crop-year growing periods, a direct comparison could produce misleading results.

The project examines what each dataset can support on its own and documents the additional information needed before testing a rainfall-agriculture relationship.

## Objectives

- Understand the datasets, their columns, coverage, and observation units.
- Assess data quality and prepare separate analysis-ready subsets.
- Perform univariate analysis of rainfall and agricultural measures.
- Assess bivariate compatibility and avoid unsupported cross-dataset comparisons.
- Explore multivariate relationships within each dataset.
- Interpret descriptive statistics and correlations with appropriate caveats.
- Visualize distributions, temporal patterns, regional differences, and within-dataset associations.
- Identify meaningful findings, data gaps, and limitations.

## Datasets Used

The main workflow uses the two datasets below. The repository does not record their original publisher or download URLs; these are left unverified rather than inferred from filenames.

### 1. Historical rainfall

| Property | Details |
|---|---|
| File | [`data/rainfall_area-wt_sd_1901-2015.csv`](data/rainfall_area-wt_sd_1901-2015.csv) |
| Source / download link | Not documented in the project files. |
| Source dataset size | 4,116 rows × 19 columns |
| Time period | Calendar years 1901–2015 (115 year labels overall; not every subdivision has every year). |
| Geographic coverage | 36 meteorological `SUBDIVISION` labels. |
| Prepared analysis subset | 540 rows × 19 columns, calendar years 1998–2012. |
| Units / metadata | Measurement units and the exact meaning of the filename's `area-wt` fragment are not established by the CSV or project documentation. |

| Columns | Description |
|---|---|
| `SUBDIVISION`, `YEAR` | Meteorological subdivision label and calendar year. |
| `JAN`–`DEC` | Monthly rainfall measures. |
| `ANNUAL` | Annual rainfall measure. |
| `Jan-Feb`, `Mar-May`, `Jun-Sep`, `Oct-Dec` | Period rainfall measures. |

### 2. District-level agriculture

| Property | Details |
|---|---|
| File | [`data/district_apy.csv`](data/district_apy.csv) |
| Source / download link | Not documented in the project files. |
| Source dataset size | 177,600 rows × 10 columns |
| Time period | 14 valid crop-year labels from 1998–99 through 2011–12, plus non-standard `Year = 0` records in the source. |
| Geographic coverage | 33 state labels and 643 distinct district labels in the source. |
| Prepared analysis subset | 40,135 rows × 10 columns; 14 valid crop-years, four selected crops, 33 states, and 661 observed state-district pairs. |
| Units / metadata | Units for `Area`, `Production`, and `Yield`, and definitions for some season labels, are not documented in the supplied files. |

| Columns | Description |
|---|---|
| `ID`, `Sno` | Row identifier and source sequence/serial field; the exact meaning of `Sno` is undocumented. |
| `State`, `District` | Administrative labels recorded for the agriculture row. |
| `Year` | Crop-year label, such as `1998-99`; the source also contains `0`. |
| `Crop`, `Season` | Crop and source season/category labels. The prepared subset retains `Autumn`, `Kharif`, `Rabi`, `Summer`, `Total`, `Whole year`, and `Winter`. |
| `Area`, `Production`, `Yield` | Supplied agricultural measures; values are used as recorded and units are undocumented. |

The project also contains [`data/rainfall_districtwise_daily_imd.csv`](data/rainfall_districtwise_daily_imd.csv) and a cleaned copy under `outputs/cleaned/`. They are **not inputs to the documented Step 2–7 analysis** or the consolidated findings. Their provenance is not documented in the project.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Python standard library modules used in notebooks, including `pathlib`, `re`, and `uuid`

Install the notebook and analysis dependencies in a Python environment:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
```

There is no `requirements.txt` in the project. The command above reflects the libraries imported by the analysis notebooks; it is not a pinned or tested dependency lockfile.

## Project Folder Structure

```text
DEV_AAT/
├── .venv/                                      # Local virtual environment
├── data/
│   ├── district_apy.csv
│   ├── rainfall_area-wt_sd_1901-2015.csv
│   └── rainfall_districtwise_daily_imd.csv     # Not used by the documented Step 2–7 workflow
├── outputs/
│   ├── analysis_ready/
│   │   ├── agriculture_analysis_ready.csv
│   │   └── rainfall_analysis_ready.csv
│   └── cleaned/
│       ├── district_apy_cleaned.csv
│       ├── rainfall_cleaned.csv
│       ├── rainfall_cleaned_candidate_9106d413805a40a1b7a9988cafc011af.csv
│       ├── rainfall_cleaned_candidate_d71ad1f68a75468e9988eb1a84f6a459.csv
│       └── rainfall_districtwise_daily_imd_cleaned.csv
├── eda.ipynb
├── step2_dataset_understanding.ipynb
├── step3_data_quality_cleaning.ipynb
├── step4_dataset_compatibility_preparation.ipynb
├── step5_univariate_eda.ipynb
├── step6_bivariate_eda.ipynb
├── step7_multivariate_eda.ipynb
├── step8_consolidated_findings_and_conclusion.md
└── README.md
```

- `data/` contains the source CSV files.
- `outputs/cleaned/` contains cleaned/intermediate CSVs. The two rainfall candidate files are preserved outputs; the notebooks are designed not to overwrite existing files.
- `outputs/analysis_ready/` contains the separate datasets used by Steps 5–7.
- `step2_...ipynb` through `step7_...ipynb` contain the documented analysis sequence.
- `step8_consolidated_findings_and_conclusion.md` consolidates results and limitations.
- `.venv/` is a local environment folder and is not needed in a published repository.
- No Python script, presentation, or dependency manifest is present.

## Methodology

1. **Dataset acquisition:** The two analysis datasets are already present in `data/`. Their original source links are not recorded in the project.
2. **Dataset understanding:** Step 2 examines the supplied rainfall and agriculture files, including shapes, column names, data types, descriptive summaries, missingness, time coverage, and geographic units.
3. **Preprocessing and cleaning:** Step 3 assesses rainfall missingness, duplicate keys, values, and formatting. Missing values and extreme observations are retained; no imputation or removal is performed. It saves a separate rainfall-cleaned file. The project includes `district_apy_cleaned.csv`, but the Step 3 notebook does not document how that agriculture-cleaned file was created.
4. **Compatibility assessment:** Step 4 compares time labels, observation geography, crop and season coverage, and required fields. It prepares separate subsets; it does not merge them.
5. **Univariate EDA:** Step 5 summarizes distributions, central tendency, spread, skew, extremes, and IQR flags, and visualizes rainfall and agricultural measures. IQR flags are review prompts, not confirmed errors. Agriculture records labelled `Total` are excluded from crop/season metric averages and plots.
6. **Bivariate analysis:** Step 6 checks whether a valid rainfall-agriculture comparison can be constructed. It documents why a direct comparison is blocked and quantifies the row expansion a hypothetical year-only join would cause; the invalid join is not executed.
7. **Multivariate EDA:** Step 7 analyzes monthly rainfall relationships and agricultural `Area`, `Production`, and supplied `Yield` relationships separately, with crop, season, state, and crop-year groupings.
8. **Visualization:** The notebooks use distribution plots, boxplots, regional and temporal summaries, and correlation heatmaps to communicate descriptive patterns.
9. **Interpretation:** Results are interpreted within their data and measurement limitations. Correlation is not treated as causation, and no rainfall impact estimate is claimed.
10. **Conclusion:** The consolidated findings document summarizes results, limits, and data needed for a future joint analysis.

## Exploratory Data Analysis

### Rainfall Analysis

- **Annual distribution:** In the prepared 1998–2012 subset, 537 of 540 `ANNUAL` values are present. The analysis reports the distribution, summary statistics, and IQR flags.
- **Monthly patterns:** Monthly distributions and descriptive statistics are compared across subdivision-year records. Monthly values are not mapped to crop seasons.
- **Regional comparisons:** Annual means and variability are compared across meteorological subdivisions, not administrative states or districts.
- **Descriptive statistics:** Counts, missingness, means, medians, standard deviations, quartiles, ranges, skewness, and IQR-based flags are examined.
- **Correlations:** Step 7 compares monthly rainfall measures using Pearson and Spearman correlations within the rainfall dataset.

### Agricultural Analysis

- **Crop-wise area, production, and yield:** The supplied measures are summarized by crop for the selected crops. The analysis excludes `Total` rows from these metric summaries and uses the supplied `Yield` without recalculating it.
- **Season and regional comparisons:** Descriptive summaries include season, state/crop, and crop-year groupings. Uneven coverage and undocumented season definitions limit interpretation.
- **Descriptive statistics:** Missing values, distributions, means, medians, spreads, skewness, extremes, and IQR flags are reported. Missing values are not imputed.
- **Correlation analysis:** Pearson and Spearman relationships among agricultural measures are examined overall and by crop. These are agriculture-only relationships, not rainfall-agriculture correlations.

## Key Findings

All figures below are from the saved analysis outputs and consolidated findings. Agricultural crop averages are **per record**, exclude rows labelled `Total`, and are not national totals. Units are undocumented in the supplied CSVs.

| Finding | Result | Interpretation |
|---|---:|---|
| Annual rainfall distribution | 537 of 540 values; mean **1,359.6**, median **1,087.4**, skewness **1.16** | The prepared values have a right-skewed distribution: a higher-value tail pulls the mean above the median. |
| Rainfall subdivision means | Coastal Karnataka **3,479.9**; West Rajasthan **286.6** | Mean annual values differ substantially across meteorological subdivisions in this subset. |
| Monthly rainfall medians | July **269.1** (highest); December **1.5** (lowest) | Monthly levels vary in the analyzed records; this is not a crop-season comparison. |
| Strongest monthly rainfall Pearson pair | June–July, **r = 0.764** | The two monthly measures co-vary within the rainfall dataset; this does not describe crop response. |
| Crop record-level mean Production | Rice **105,948.5**; highest among the four selected crops | Rice has the highest mean production per included record, not a verified national total. |
| Crop record-level mean Yield | Maize **1.949**; highest among the four selected crops | The supplied mean yield is highest for Maize in this selected subset; units and confounding factors are undocumented. |
| Agriculture Area–Production Pearson correlation | Pooled **r = 0.880**; by crop **0.843–0.870** | Larger area is associated with larger production in these records. This is an agriculture-only association, not evidence of a rainfall effect or causation. |
| Direct rainfall-agriculture correlation | **Not calculated** | The available geography and time definitions do not support valid matching. |

For the four selected crops, the mean record-level area and yield were: Rice **51,483.9** and **1.891**; Maize **8,997.2** and **1.949**; Moong **5,679.8** and **0.425**; Urad **5,179.2** and **0.475**. These values should not be compared as national totals or interpreted without documented units and context.

## Dataset Compatibility and Limitations

The two datasets cannot currently support a reliable direct rainfall-versus-agricultural-performance correlation:

- Rainfall is recorded by **meteorological subdivision and calendar year**; agriculture is recorded by **district, crop, season, and crop-year**.
- No authoritative geographic mapping from rainfall subdivisions to agricultural districts or states is supplied. Ten subdivision labels match state labels as text, but those matches are not verified geographic equivalences; no subdivision labels match district labels.
- Agriculture crop-years such as `1998-99` do not specify the crop's exposure months. A crop-specific growing calendar is unavailable, so rainfall months cannot be assigned reliably to crop outcomes.
- A hypothetical join on crop-year start year alone would repeat agriculture rows across rainfall subdivisions, expanding 40,135 rows to 1,444,860. This would create pseudo-replication, not valid matched observations; the join was not performed.
- Units for rainfall, area, production, and yield are undocumented. The meaning of `Total` and some season labels is also unverified.
- In the prepared subset, rainfall has 3 missing `ANNUAL` values. Agriculture has 4,970 missing `Production` and 4,970 missing `Yield` values.
- The agriculture subset retains repeated State-District-Year-Crop-Season keys: 1,686 rows participate in such repeats. They were not silently removed.
- The rainfall analysis covers 1998–2012, while agriculture has 14 crop-year labels from 1998–99 to 2011–12; the apparent year overlap does not establish crop exposure alignment.

Accordingly, the project does **not** claim that rainfall caused an increase or decrease in agricultural area, production, or yield. It does not report a positive, negative, or weak rainfall-agriculture correlation.

## How to Run the Project

1. **Get the project.** Clone your repository URL or download and extract its ZIP. Replace the placeholder below with the actual repository URL:

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. **Keep the data paths intact.** The source CSVs should remain in `data/`. The documented notebooks expect the project folders `outputs/cleaned/` and `outputs/analysis_ready/` to remain in place.
3. **Install dependencies.** From the project root, run:

   ```bash
   python -m pip install jupyter pandas numpy matplotlib seaborn
   ```

4. **Start Jupyter from the project root:**

   ```bash
   python -m jupyter notebook
   ```

5. **Run the documented notebooks in order:**

   1. [`step2_dataset_understanding.ipynb`](step2_dataset_understanding.ipynb)
   2. [`step3_data_quality_cleaning.ipynb`](step3_data_quality_cleaning.ipynb)
   3. [`step4_dataset_compatibility_preparation.ipynb`](step4_dataset_compatibility_preparation.ipynb)
   4. [`step5_univariate_eda.ipynb`](step5_univariate_eda.ipynb)
   5. [`step6_bivariate_eda.ipynb`](step6_bivariate_eda.ipynb)
   6. [`step7_multivariate_eda.ipynb`](step7_multivariate_eda.ipynb)

   The consolidated findings are in [`step8_consolidated_findings_and_conclusion.md`](step8_consolidated_findings_and_conclusion.md); it is a Markdown document, not a notebook.

6. **Check the cleaned agriculture input.** Step 4 expects `outputs/cleaned/district_apy_cleaned.csv`. This file is present in the project, but its creation is not documented by the Step 3 notebook. Keep the supplied file in that exact location when following the included workflow. Rebuilding it from the raw agriculture CSV is not reproducible from the documented notebooks alone.
7. **Review outputs if regenerating them.** Step 4 writes prepared CSVs under `outputs/analysis_ready/` and avoids overwriting existing files. If it creates versioned outputs because existing files differ, ensure Steps 5–7 read the intended filenames before continuing.

The top-level [`eda.ipynb`](eda.ipynb) is not part of the documented Step 2–7 sequence. Its current path and variable assignments do not match the dataset roles used by the documented analysis; review and correct those before running it. The additional districtwise daily rainfall CSV is likewise not used in the documented findings.

## Social Impact and SDG Alignment

- **SDG 2 – Zero Hunger, Target 2.4:** Descriptive crop and rainfall information is relevant to discussions of sustainable food production and resilient agriculture. This project does not measure food security, resilience, or adoption of sustainable practices.
- **SDG 6 – Clean Water and Sanitation, Target 6.4:** Rainfall patterns are relevant context for water availability and planning. The project does not measure water withdrawals, irrigation, water-use efficiency, or water stress.
- **SDG 13 – Climate Action, Target 13.1:** Historical rainfall variability can inform future questions about climate-related exposure and resilience. This project does not attribute rainfall changes to climate change, model hazards, or evaluate adaptation capacity.

These are areas of relevance, not claims that the project directly measures or achieves any SDG target.

## Future Scope

- Obtain district-level rainfall observations or a documented, time-aware geographic crosswalk.
- Verify crop-year definitions and acquire crop-specific planting, growing, and harvest calendars.
- Confirm units, variable definitions, and the meaning of `Total` and other season labels with dataset documentation.
- Investigate repeated agriculture keys using source documentation and a transparent resolution approach.
- Add relevant agricultural and climatic variables, such as irrigation, soil, and temperature, where reliable data is available.
- Expand the crop and historical coverage after checking consistency and missingness.
- Analyze rainfall-yield relationships only after spatial and crop-calendar alignment is validated.
- Develop interactive dashboards for descriptive results with coverage and uncertainty clearly shown.

## Conclusion

This EDA describes historical rainfall patterns and selected agricultural records in India. In the prepared rainfall subset, annual values are right-skewed and subdivision means vary; in the selected agriculture records, Rice has the highest mean area and production per record, while Maize has the highest mean supplied yield. Within-dataset relationships are descriptive and do not establish causes.

Because rainfall and agriculture differ in geography and time definitions, and because a verified geographic crosswalk and crop calendar are unavailable, the project does not estimate a rainfall-production or rainfall-yield relationship. Its main contribution is a separate-dataset descriptive baseline and a clear statement of the data needed for a defensible future comparison.

## Contributors

| Name | Role / contribution |
|---|---|
| `[Team member name]` | `[Role or contribution]` |

Replace the placeholder with the project team members and their contributions.

## References

### Project data and analysis

- [`rainfall_area-wt_sd_1901-2015.csv`](data/rainfall_area-wt_sd_1901-2015.csv) — source data file; original publisher and download URL are not documented.
- [`district_apy.csv`](data/district_apy.csv) — source data file; original publisher and download URL are not documented.
- [`step8_consolidated_findings_and_conclusion.md`](step8_consolidated_findings_and_conclusion.md) — consolidated project findings and limitations.

### Libraries

- [Python](https://www.python.org/)
- [Jupyter](https://jupyter.org/)
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [NumPy documentation](https://numpy.org/doc/)
- [Matplotlib documentation](https://matplotlib.org/stable/)
- [Seaborn documentation](https://seaborn.pydata.org/)

### Sustainable Development Goals

- [UN Sustainable Development Goal 2: Zero Hunger](https://sdgs.un.org/goals/goal2) — including Target 2.4.
- [UN Sustainable Development Goal 6: Clean Water and Sanitation](https://sdgs.un.org/goals/goal6) — including Target 6.4.
- [UN Sustainable Development Goal 13: Climate Action](https://sdgs.un.org/goals/goal13) — including Target 13.1.

