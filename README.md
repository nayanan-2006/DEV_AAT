# Rainfall Pattern Analysis and Agriculture Across India

This project uses exploratory data analysis (EDA) to describe historical rainfall patterns and selected agricultural records in India. The rainfall and agriculture datasets have different geographic and time units, so the project analyzes them separately and does not claim a rainfall-agriculture relationship.

## Contents

- [Datasets](#datasets)
- [Key findings](#key-findings)
- [Project structure](#project-structure)
- [Workflow](#workflow)
- [Running the project](#running-the-project)
- [Limitations](#limitations)
- [Future work](#future-work)
- [References](#references)

## Datasets

### Rainfall

The rainfall source is [`data/rainfall_area-wt_sd_1901-2015.csv`](data/rainfall_area-wt_sd_1901-2015.csv). It contains 4,116 records from 1901–2015 for 36 meteorological subdivisions. The analysis subset prepared in Step 4 covers calendar years 1998–2012.

### Agriculture

The agriculture source is [`data/district_apy.csv`](data/district_apy.csv). It contains 177,600 district-level crop records with area, production and yield fields. The analysis subset covers 14 valid crop-years from 1998–99 through 2011–12 and the crops Rice, Maize, Moong and Urad.

The original publisher and download URLs are not recorded in the repository. Units and several source field definitions are also not documented.

## Key findings

The complete interpretation is available in [`step8_consolidated_findings_and_conclusion.md`](step8_consolidated_findings_and_conclusion.md).

- The prepared rainfall subset contains 537 valid `ANNUAL` observations out of 540. The mean is 1,359.6 and the median is 1,087.4.
- Coastal Karnataka has the highest prepared mean annual rainfall (3,479.9), while West Rajasthan has the lowest (286.6).
- July has the highest monthly median rainfall (269.1); December has the lowest (1.5).
- Rice has the highest record-level mean Area and Production among the four selected crops. Maize has the highest mean supplied Yield.
- The pooled agriculture-only Area–Production Pearson correlation is 0.880.
- The rainfall June–July Pearson correlation is 0.764 within the rainfall dataset.
- A direct rainfall-agriculture correlation was not calculated because the sources cannot be aligned reliably.

Agricultural averages are per record and exclude rows labelled `Total`; they are not national totals.

## Project structure

```text
DEV_AAT/
├── data/
│   ├── district_apy.csv
│   └── rainfall_area-wt_sd_1901-2015.csv
├── outputs/
│   ├── analysis_ready/
│   │   ├── agriculture_analysis_ready.csv
│   │   └── rainfall_analysis_ready.csv
│   └── cleaned/
│       ├── district_apy_cleaned.csv
│       └── rainfall_cleaned.csv
├── step2_dataset_understanding.ipynb
├── step3_data_quality_cleaning.ipynb
├── step4_dataset_compatibility_preparation.ipynb
├── step5_univariate_eda.ipynb
├── step6_bivariate_eda.ipynb
├── step7_multivariate_eda.ipynb
├── step8_consolidated_findings_and_conclusion.md
└── README.md
```

- `data/` contains the retained source datasets.
- `outputs/cleaned/` contains cleaned/intermediate datasets.
- `outputs/analysis_ready/` contains the separate datasets used in Steps 5–7.
- Steps 2–7 are the documented, ordered analysis notebooks.
- Step 8 consolidates the findings and limitations.

## Workflow

1. **Step 2 – Dataset understanding:** Inspect shapes, columns, data types, coverage and geographic units.
2. **Step 3 – Data quality and cleaning:** Check missing values, duplicates, ranges and cleaning validation.
3. **Step 4 – Compatibility and preparation:** Assess year and geographic compatibility and prepare separate analysis-ready subsets.
4. **Step 5 – Univariate EDA:** Examine distributions, descriptive statistics, regions, crops and seasons.
5. **Step 6 – Bivariate compatibility assessment:** Verify that the datasets cannot support a valid direct cross-dataset correlation.
6. **Step 7 – Multivariate EDA:** Analyze relationships within rainfall and agriculture separately.
7. **Step 8 – Consolidation:** Summarize findings, limitations and future data requirements.

The project does not merge the two datasets or treat correlation as causation.

## Running the project

Clone the repository:

```bash
git clone https://github.com/nayanan-2006/DEV_AAT.git
cd DEV_AAT
```

Create a virtual environment and install the required libraries:

```bash
python -m venv .venv
.venv\Scripts\python -m pip install jupyter pandas numpy matplotlib seaborn
```

Start Jupyter from the project root:

```bash
.venv\Scripts\python -m jupyter notebook
```

Run the notebooks in this order:

1. [`step2_dataset_understanding.ipynb`](step2_dataset_understanding.ipynb)
2. [`step3_data_quality_cleaning.ipynb`](step3_data_quality_cleaning.ipynb)
3. [`step4_dataset_compatibility_preparation.ipynb`](step4_dataset_compatibility_preparation.ipynb)
4. [`step5_univariate_eda.ipynb`](step5_univariate_eda.ipynb)
5. [`step6_bivariate_eda.ipynb`](step6_bivariate_eda.ipynb)
6. [`step7_multivariate_eda.ipynb`](step7_multivariate_eda.ipynb)

## Limitations

- Rainfall uses meteorological subdivisions and calendar years; agriculture uses districts, crops, seasons and crop-years.
- The data does not include an authoritative geographic crosswalk or crop-specific growing calendars.
- Rainfall, area, production and yield units are not documented.
- Missing values and repeated agriculture keys remain visible and affect sample counts.
- Text matches between subdivision and state names are not verified geographic equivalences.
- The prepared rainfall window is 1998–2012, rather than the full 1901–2015 source period.

Because of these limitations, this project reports only descriptive patterns and within-dataset associations. It does not estimate rainfall impact or claim causation.

## Future work

- Obtain district-level rainfall or a documented, time-aware geographic crosswalk.
- Add crop-specific planting and harvest calendars.
- Confirm units and source field definitions.
- Investigate repeated agriculture keys using source documentation.
- Add irrigation, soil, temperature and other relevant variables.
- Create a reproducible dependency manifest and automated notebook workflow.

## References

- [Python](https://www.python.org/)
- [Jupyter](https://jupyter.org/)
- [Pandas](https://pandas.pydata.org/docs/)
- [NumPy](https://numpy.org/doc/)
- [Matplotlib](https://matplotlib.org/stable/)
- [Seaborn](https://seaborn.pydata.org/)
- [UN SDG 2: Zero Hunger](https://sdgs.un.org/goals/goal2)
- [UN SDG 6: Clean Water and Sanitation](https://sdgs.un.org/goals/goal6)
- [UN SDG 13: Climate Action](https://sdgs.un.org/goals/goal13)
