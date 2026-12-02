# Step 8: Consolidated Findings, SDG Mapping and Final Conclusion

**Project:** Rainfall Pattern Analysis and Its Impact on Agriculture Across India

## Executive Summary

This project examined whether historical rainfall patterns can be meaningfully compared with agricultural performance in India. It used the historical rainfall dataset (`rainfall_area-wt_sd_1901-2015.csv`) and the district-level agriculture dataset (`district_apy.csv`), with Python, Pandas, NumPy, Matplotlib and Seaborn for data understanding, quality assessment, compatibility checks and exploratory analysis.

The rainfall source contains annual records for meteorological subdivisions from 1901 to 2015, with monthly, annual and period rainfall measures. The agriculture source contains crop-year records with State, District, Crop, Season, Area, Production and Yield. Step 4 prepared separate analysis-ready files covering rainfall calendar years 1998–2012 and the selected agriculture crops Rice, Maize, Moong and Urad for valid crop-years 1998–99 through 2011–12.

Univariate analysis found a strongly right-skewed annual rainfall distribution in the prepared period: 537 of 540 annual values were available, with mean 1,359.6 and median 1,087.4 (source units not documented). Coastal Karnataka had the highest subdivision-level mean annual rainfall (3,479.9), while West Rajasthan had the lowest (286.6). In agriculture-only summaries excluding rows labelled `Total`, Rice had the highest mean Production per record (105,948.5), while Maize had the highest mean supplied Yield (1.949). These are record-level summaries, not national totals.

Step 6 did **not** calculate rainfall-production or rainfall-yield correlations because the rainfall and agriculture geography and time periods could not be validly aligned. Rainfall is subdivision/calendar-year level, agriculture is district/crop-year level, and the files provide neither an authoritative geographic crosswalk nor crop-specific growing calendars. Step 7 therefore analyzed multivariate patterns within each dataset separately. It found an agriculture-only pooled Pearson correlation of 0.880 between Area and Production, while rainfall's strongest monthly Pearson correlation was 0.764 between June and July. Neither result connects rainfall to agricultural outcomes.

The project provides a useful descriptive baseline for separate rainfall and agriculture EDA and explains what data is needed for a reliable joint study. It does not predict crop failures or prove that rainfall caused any observed agricultural outcome. The work is relevant to SDG 2, SDG 6 and SDG 13 as an exploratory contribution, not as a direct intervention or measured SDG impact.

## 1. Scope and Evidence Base

The conclusions below consolidate the executed notebooks and actual prepared datasets; no new statistical analysis is introduced here.

| Step | Work completed | Evidence used in this summary |
|---|---|---|
| Step 2 | Dataset loading and understanding | Actual columns, types, records, time coverage and geographic units |
| Step 3 | Rainfall data quality review and cleaning validation | Missingness, duplicate checks, value ranges, and unchanged historical rainfall values; existing agriculture cleaning retained |
| Step 4 | Compatibility assessment and separate analysis-ready copies | Year coverage, geography, crop/season counts, and compatibility decisions |
| Step 5 | Univariate EDA | Executed distributions, summaries, charts and interpretations |
| Step 6 | Bivariate compatibility gate | Verified that a direct rainfall-agriculture merge/correlation was not supported |
| Step 7 | Multivariate EDA | Within-rainfall and within-agriculture relationships, plus crop/season/state descriptive groupings |

### Actual analysis-ready scope

| Dataset | Prepared size | Time coverage | Geography and variables |
|---|---:|---|---|
| Rainfall | 540 rows × 19 columns | Calendar years 1998–2012 (15 years) | 36 meteorological subdivisions; `JAN`–`DEC`, `ANNUAL`, and period totals |
| Agriculture | 40,135 rows × 10 columns | 14 valid crop-years, 1998–99 through 2011–12 | 33 States, 661 observed State-District pairs; Rice, Maize, Moong, Urad; seven source season labels |

The Step 4 agriculture subset retains all seven season labels, including 7,635 rows labelled `Total`. Agriculture metric summaries in Steps 5 and 7 excluded `Total` rows to avoid mixing a likely aggregate category with component season records; the source definition of `Total` was not verified. The `Year = 0` records (753 in the cleaned source) were not included in the prepared agriculture subset because they cannot be aligned to a calendar year.

## 2. Consolidated Findings by Analysis Area

### Rainfall distribution and historical patterns

- In the Step 4 analysis-ready window, `ANNUAL` had 537 valid observations of 540. The mean was 1,359.6, the median 1,087.4, and skewness 1.16, indicating a right-skewed distribution.
- The observed annual maximum was 3,908.6 for Coastal Karnataka in 2011; the minimum was 92.4 for West Rajasthan in 2002. These are sample extremes, not automatically data errors.
- Monthly medians were highest in July (269.1) and lowest in December (1.5). Monthly and annual measurement units are not stated in the CSV.
- The simple mean of available subdivision annual values by year was lowest in 2002 (1,148.8) and highest in 1998 (1,526.8) within this selected 15-year window. This is not a national area-weighted rainfall estimate and is not evidence of a long-term climate trend.
- Thirty-three annual values were flagged by the pooled 1.5×IQR rule in Step 5. Such flags identify candidates for review and do not establish that extreme rainfall values are invalid.
- The regional mean annual rainfall varied substantially across subdivision labels: Coastal Karnataka was highest (3,479.9); West Rajasthan was lowest (286.6). These are meteorological subdivisions, not a state or district ranking.
- Rainfall variability depends on how it is measured. In Step 7, Arunachal Pradesh had the highest absolute standard deviation of annual rainfall (506.4), while West Rajasthan had the lowest (100.0). By coefficient of variation, Saurashtra & Kutch was highest (0.386) and Coastal Karnataka lowest (0.108). Absolute and relative variability are different descriptive quantities.

### Agriculture distributions, crops and seasons

Agriculture summaries below are record-level and exclude `Total` rows when describing crop or season metrics. The data units are undocumented.

| Crop | Non-`Total` records | Mean Area | Mean Production | Mean supplied Yield |
|---|---:|---:|---:|---:|
| Rice | 10,266 | 51,483.9 | 105,948.5 | 1.891 |
| Maize | 9,338 | 8,997.2 | 18,511.8 | 1.949 |
| Moong | 6,706 | 5,679.8 | 2,049.6 | 0.425 |
| Urad | 6,190 | 5,179.2 | 2,371.5 | 0.475 |

- Rice had the largest mean Area and Production per record. This does not mean it had the highest productivity: Maize had the highest mean supplied Yield among the four crops.
- Moong had the lowest mean Production and Yield per record in this subset. The figures are not controlled for region, season, crop-year, or other farming conditions.
- For non-`Total` records, Area, Production and Yield distributions were right-skewed. Mean Area was 21,006.1 versus median 2,200; mean Production was 39,745.1 versus median 1,816; mean Yield was 1.336 versus median 1.000.
- All four crops had strong positive Area–Production Pearson correlations: Maize 0.843 (n=9,305), Moong 0.845 (n=6,672), Rice 0.870 (n=10,258), and Urad 0.870 (n=6,155). This is an agriculture-only association and is consistent with larger cultivated area tending to accompany larger production in these records; it does not show a rainfall effect.
- Area–Yield correlations within crops were weak in Pearson terms: Maize 0.036, Moong −0.087, Rice 0.129, and Urad −0.029. This supports keeping yield distinct from total production and area, but it does not identify causes.
- Pooled agriculture-only Pearson correlations were Area–Production 0.880, Area–Yield 0.215, and Production–Yield 0.371. Corresponding Spearman correlations were 0.958, 0.305 and 0.545. These pooled statistics may reflect crop, location, season, scale and repeated-key composition.
- Kharif was the most frequent source label (18,657 rows in the selected dataset). `Total` had 7,635 rows and was kept separate from season means. Among non-`Total` labels, Winter had the highest record-level mean Production (130,863.9) and Area (73,686.5); `Whole year` had the highest mean Yield (2.203), based on 487 valid Yield records. These descriptive differences are affected by crop/region composition and unequal sample size; season meanings are not source-validated.
- Step 7's state/crop table showed observed mean supplied Yield cells from Moong in Haryana (0.158) to Rice in Chandigarh (4.704). The sample counts differ; these state-level agriculture values cannot be paired with meteorological subdivision rainfall using the current files.

### Rainfall-production and rainfall-yield relationships

- No rainfall-production, rainfall-yield, or rainfall-area correlation was computed in Step 6 or Step 7. A valid shared geographic/time key is absent.
- Exact text comparison found 10 subdivision names that also occur as State labels, but these are not confirmed geographic equivalences; no subdivision labels matched District labels.
- Agriculture is recorded by crop-year (1998–99 to 2011–12), while rainfall uses calendar years. Start-year overlap gives 1998–2011; treating both crop-year endpoints as calendar components gives 1998–2012. Neither convention establishes the actual crop exposure period.
- A hypothetical join using crop-year start year alone would expand 40,135 agriculture rows to 1,444,860 by repeating agriculture rows across rainfall subdivisions. This would create pseudo-replication, not valid matched observations. The join was not executed.
- Consequently, the project cannot state whether crops showed positive, negative, or weak rainfall associations. It cannot identify regions with low yield under similar rainfall, or years where low rainfall corresponded to poor agriculture, from these data as currently matched.

### Within-dataset multivariate patterns

- Within the rainfall dataset, the strongest absolute Pearson monthly pair was June–July (r = 0.764), across subdivision-year observations. This measures monthly rainfall co-variation, not crop response.
- In the agriculture dataset, Area–Production showed the strongest pooled Pearson association (r = 0.880). Crop-specific coefficients ranged from 0.843 to 0.870.
- The Step 7 pairplot used 2,000 complete agriculture records sampled at up to 500 per crop and a display-only log scale. It visualizes agriculture measures jointly but is not evidence about rainfall.
- The agriculture crop-year line charts showed record-level means, not national totals. The 2011–12 selected-crop subset has only 12 records (four each for Maize, Rice and Urad; none for Moong), so its end-year values are particularly sparse.

## 3. Important Project Insights

1. **The rainfall and agriculture datasets cannot currently answer the central impact question jointly.** Rainfall is subdivision/calendar-year data; agriculture is district/crop-year data. No authoritative geographic crosswalk or crop calendar is supplied. This is the most important interpretive boundary.
2. **Rainfall was strongly right-skewed in the selected window.** Of 540 subdivision-year records, 537 had annual rainfall; mean 1,359.6 exceeded median 1,087.4, with skewness 1.16. This indicates a high-value tail, not necessarily incorrect records.
3. **Rainfall levels differed across meteorological subdivisions.** Mean annual values ranged from 286.6 in West Rajasthan to 3,479.9 in Coastal Karnataka. This is a subdivision comparison, not a direct state/district comparison or an agricultural outcome.
4. **Rainfall variability rankings depend on the metric.** Arunachal Pradesh had the largest absolute annual standard deviation (506.4); Saurashtra & Kutch had the largest coefficient of variation (0.386). The difference shows why “most variable” must specify its measure.
5. **Seasonal rainfall contribution cannot be assigned to crop seasons from this source alone.** July had the highest monthly median (269.1), but the dataset does not identify crop-specific growing months, and agriculture season labels cannot be translated into rainfall windows without a documented calendar.
6. **Rice dominated record-level area and production averages, but Maize had the highest mean supplied Yield.** Non-`Total` mean Production was 105,948.5 for Rice and 18,511.8 for Maize; mean Yield was 1.891 for Rice and 1.949 for Maize. The supplied units are undocumented and these are averages per record, not totals.
7. **Area and Production were strongly associated within the agriculture records.** Pooled Pearson r was 0.880; within-crop values ranged from 0.843 to 0.870. This supports distinguishing production scale from productivity, but repeated keys and differences in crop/region remain relevant.
8. **Yield associations with area were weak in the within-crop Pearson results.** Values ranged from −0.087 for Moong to 0.129 for Rice. This is descriptive and does not establish that yield is independent of area or explain crop performance.
9. **Some seasonal averages are based on uneven or smaller groups.** `Whole year` had mean Yield 2.203 with 487 valid records; Kharif had mean Yield 1.171 with 18,593 valid records. These should not be read as isolated season effects because the crop mix and locations differ, and the category definitions are undocumented.
10. **Missing and repeated agriculture records constrain interpretation.** The selected dataset has 4,970 missing Production and Yield values each, and 1,686 rows participate in repeated State-District-Year-Crop-Season keys. These were retained; correlation or aggregation must account for them.

## 4. Final Results Summary Table

| Analysis | Main finding | Evidence | Significance |
|---|---|---|---|
| Rainfall distribution | Annual rainfall values in the prepared window are right-skewed | 537/540 annual values; mean 1,359.6, median 1,087.4, skewness 1.16; 33 pooled IQR flags | Averages alone do not describe the high-value tail; IQR flags are review prompts, not confirmed errors |
| Regional rainfall | Mean rainfall differs among meteorological subdivisions | Coastal Karnataka mean 3,479.9; West Rajasthan mean 286.6; Arunachal Pradesh highest absolute SD 506.4; Saurashtra & Kutch highest CV 0.386 | Regional rainfall descriptions are supported, but these regions are not mapped to agriculture districts |
| Crop analysis | Rice has highest record-level mean Area and Production; Maize highest mean supplied Yield | Rice means: Area 51,483.9, Production 105,948.5, Yield 1.891; Maize Yield mean 1.949 | Production volume and productivity are distinct; units are undocumented and averages are not national totals |
| Rainfall-production relationship | Not reliably estimated | Step 6 blocked the join; no validated common geography/time key | No claim of positive, negative, or weak rainfall-production relationship is supported |
| Rainfall-yield relationship | Not reliably estimated | Step 6 blocked the join; crop-year months/geography cannot be matched; units not documented | No rainfall-yield correlation or vulnerability conclusion should be reported |
| Multivariate analysis | Within-dataset relationships exist, but no cross-dataset association was tested | Rainfall June–July Pearson r=0.764; agriculture Area–Production r=0.880 pooled, 0.843–0.870 by crop | Supports separate EDA; does not show rainfall impact or causality |

## 5. Societal Significance

The analyses can help demonstrate why historical rainfall variability and agricultural performance are important planning topics. The rainfall results identify differences among meteorological subdivisions and show that rainfall distributions are not uniform. Agriculture summaries show that crop, area, season label and yield should be distinguished when describing performance.

Potential uses, subject to further validation:

- **Farmers and agricultural communities:** Reliable local rainfall histories and crop-specific calendars could inform discussions of sowing windows, water storage, and crop choices. The current subdivision summaries are not local forecasts or farm-level recommendations.
- **Agricultural planners:** Crop-wise area, production and yield summaries can help identify questions for further investigation, while highlighting that production totals and yield measure different aspects of performance.
- **Water resource authorities:** Monthly rainfall histories may support water availability and seasonal planning after units, completeness and geographic coverage are verified.
- **Policymakers:** The compatibility findings show the importance of linked, well-documented datasets before designing evidence-based regional programs.
- **Climate adaptation initiatives:** Historical variability can inform future risk assessment, but this project does not estimate climate-change attribution, predict drought, or measure adaptation effectiveness.

This project is exploratory. It does not predict crop failure, prescribe farming decisions, or provide a complete solution to food, water, or climate risks.

## 6. Sustainable Development Goals Mapping

| SDG and relevant target | Project connection | Contribution and boundary |
|---|---|---|
| **SDG 2 – Zero Hunger; Target 2.4**: sustainable food production systems and resilient agricultural practices | Agriculture performance and rainfall conditions are relevant to sustainable production and resilience | The project organizes descriptive crop, yield, and rainfall evidence and identifies data gaps that block a valid joint analysis. It does not measure food security, agricultural resilience, or adoption of sustainable practices. |
| **SDG 6 – Clean Water and Sanitation; Target 6.4**: water-use efficiency and sustainable freshwater withdrawals | Rainfall is an input to water-resource planning and agricultural water availability | Monthly rainfall summaries can support exploratory hydrological context after the source unit and geography are verified. No water withdrawals, irrigation use, water efficiency, or water stress outcomes are measured here. |
| **SDG 13 – Climate Action; Target 13.1**: resilience and adaptive capacity to climate-related hazards and natural disasters | Historical rainfall variability is relevant to understanding climate-related exposure | The project describes rainfall variation over a limited analysis window and documents the need for compatible spatial and crop-calendar data. It does not attribute changes to climate change, model hazards, or evaluate adaptation capacity. |

The SDG links describe the project's relevance and potential future use, not proof that the project achieved these targets or caused measurable social impact.

## 7. Project Limitations

1. **Different geographic units:** Rainfall is recorded by 36 meteorological subdivisions; agriculture is district-level across 33 States and 661 observed State-District pairs in the prepared subset. No authoritative mapping is available.
2. **Different temporal definitions:** Rainfall uses calendar years; agriculture uses crop-year labels. Crop start/end labels do not establish planting, growing or harvest months.
3. **No valid rainfall-agriculture correlation:** Step 6 appropriately did not merge or calculate rainfall-production/yield correlations. Therefore, the principal impact relationship remains unanswered.
4. **Limited EDA window:** The rainfall source spans 1901–2015, but Step 4 prepared rainfall for 1998–2012 to cover the calendar-year components of the agriculture labels. EDA trends are limited to that 15-year window, not the full historical series.
5. **Measurement units and definitions:** Rainfall, Area, Production and Yield units are not documented in the supplied CSVs. The filename's `area-wt` fragment alone does not confirm the rainfall method.
6. **Missing values:** The prepared rainfall file has 3 missing `ANNUAL` values. The agriculture subset has 4,970 missing Production and Yield values each (110 each among non-`Total` rows); no imputation was performed.
7. **Repeated logical keys:** 1,686 selected agriculture rows participate in repeated State-District-Year-Crop-Season keys. They were retained because the correct source-level resolution is unknown.
8. **Crop selection and coverage:** Step 4 selected Rice, Maize, Moong and Urad based on valid crop-year record counts; this is not a complete analysis of all 49 crops in the original agriculture dataset. Moong lacks the final crop-year, and the selected-crop subset contains only 12 records for 2011–12.
9. **Season labels:** `Total` and `Whole year` definitions are not verified. `Total` was excluded from component-season means, but the source semantics need confirmation.
10. **Potential confounding:** Irrigation, soil properties, temperature, fertilizer, seed varieties, pests, crop management and socioeconomic conditions are absent. They can influence production and yield.
11. **Descriptive correlation limits:** Within-dataset correlation does not establish cause. Pooled coefficients may reflect different crops, regions, scales, missingness and repeated observations.
12. **No model or forecast:** No prediction of crop failure, yield, rainfall, or climate risk was attempted.

## 8. Future Scope

1. Obtain a documented, preferably time-aware, crosswalk from meteorological subdivisions to administrative units, or use rainfall data at matching district/state resolution.
2. Obtain crop-year definitions and crop-specific planting/growing/harvest calendars, along with definitions of `Total` and `Whole year`.
3. Verify units and methodology for rainfall, Area, Production and Yield from the dataset owners or metadata.
4. Investigate repeated agriculture keys with source documentation and develop a transparent, non-destructive resolution or aggregation rule.
5. Add more recent rainfall and agriculture records to extend the study beyond 2012, while maintaining consistent variable definitions.
6. Include additional crops and administrative regions after assessing completeness and comparability.
7. Integrate irrigation, soil, temperature and other relevant climate/agricultural inputs to better contextualize yield and production.
8. After matching is validated, analyze drought and excess-rainfall periods using documented thresholds and crop-specific growth stages.
9. Develop a dashboard for descriptive, geographically valid rainfall and crop summaries, with clear uncertainty and coverage notes.
10. Consider predictive modelling only in future work, after reliable aligned observations, sufficient coverage, validation design and relevant explanatory variables are available.

## 9. Final Conclusion

The project set out to explore rainfall patterns and their relevance to agricultural performance across India. Steps 2–4 established the actual structure and limitations of the supplied sources, validated the rainfall cleaning, and prepared separate analysis-ready datasets. Steps 5 and 7 described rainfall distributions, subdivision differences, selected crop outcomes, season labels, and relationships among agricultural measures. Step 6 tested whether a defensible rainfall-agriculture comparison could be made and concluded that the available files do not support one.

In the 1998–2012 rainfall subset, annual values were right-skewed, and mean rainfall differed substantially across meteorological subdivisions. July had the highest monthly median among the observed months. In the selected agriculture records, Rice had the highest record-level mean area and production, while Maize had the highest mean supplied yield. Within agriculture, Area and Production were strongly associated; within rainfall, June and July values co-varied. These results describe patterns within their respective datasets and do not connect rainfall to crop outcomes.

The most important result is therefore both substantive and methodological: rainfall variability is visible in the historical source, but the current spatial units, crop-year timing, missingness, repeated keys and undocumented units prevent a reliable estimate of its relationship with production or yield. A verified geographic crosswalk and crop calendar, together with complete source metadata, are essential before making such a comparison.

The findings can inform future discussions of agricultural planning, water resource management and climate adaptation, and align conceptually with SDG 2, Target 2.4; SDG 6, Target 6.4; and SDG 13, Target 13.1. The project is an exploratory baseline rather than a prediction or policy evaluation. It emphasizes that evidence-based decisions require compatible, well-documented data and careful distinction between association and causation.

## Related Project Notebooks

- [Step 2: Dataset understanding](./step2_dataset_understanding.ipynb)
- [Step 3: Data quality and cleaning](./step3_data_quality_cleaning.ipynb)
- [Step 4: Compatibility and preparation](./step4_dataset_compatibility_preparation.ipynb)
- [Step 5: Univariate EDA](./step5_univariate_eda.ipynb)
- [Step 6: Bivariate EDA compatibility assessment](./step6_bivariate_eda.ipynb)
- [Step 7: Multivariate EDA](./step7_multivariate_eda.ipynb)
