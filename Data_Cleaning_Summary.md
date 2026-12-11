# Group 10 – Data Cleaning Summary

**Project:** Healthcare Insurance Charges | **Stage:** 1 – Data Cleaning and Transformation | **Prepared by:** Oluka Aritha | Dec 10, 2026

## 1. Purpose

This stage turned the raw insurance dataset into a clean, reliable file for analysis. The work checked data quality, removed problem records, confirmed that every value is valid, and added two grouping variables to support the Exploratory Data Analysis (EDA) stage.

The cleaning was carried out in Python in a Jupyter notebook. The output, `Cleaned_Insurance_Dataset.csv`, is the input for the EDA notebook `02_EDA.ipynb`.

## 2. Dataset Before and After Cleaning

Cleaning removed one record and added two columns. Each record represents one insured individual.

| Number | Item | Raw dataset | Cleaned dataset |
| --- | --- | --- | --- |
| 1 | Records | 1,338 | 1,337 |
| 2 | Columns | 7 | 9 (2 engineered) |
| 3 | Missing values | 0 | 0 |
| 4 | Duplicate records | 1 | 0 |
| 5 | File | Raw insurance data | Cleaned\_Insurance\_Dataset.csv |

## 3. Method

The cleaning followed six steps:

1. **Initial inspection:** reviewed the dataset's shape, column names, data types and first rows.
2. **Missing value check:** counted empty values in every column.
3. **Duplicate check:** identified and removed fully repeated records.
4. **Validity checks:** confirmed numeric ranges and allowed category labels for each variable.
5. **Outlier review:** examined extreme values in `charges` and `bmi` to decide whether to keep them.
6. **Feature engineering:** created `bmi_category` and `age_band` to support group comparisons.

## 4. Cleaning Results

### 4.1 Missing values

No missing values were found in any of the seven original columns, so no imputation or row removal was needed.

### 4.2 Duplicates

One record was an exact copy of another and was removed, reducing the dataset from 1,338 to 1,337 records. Keeping it would have counted the same person twice.

### 4.3 Variable validation

All values fall within realistic limits, and every categorical variable uses a consistent set of labels.

| Number | Variable | Type | Valid values in cleaned data | Status |
| --- | --- | --- | --- | --- |
| 1 | age | numeric | 18 – 64 years | Valid |
| 2 | sex | categorical | male, female | Valid |
| 3 | bmi | numeric | 15.96 – 53.13 | Valid |
| 4 | children | numeric | 0 – 5 | Valid |
| 5 | smoker | categorical | yes, no | Valid |
| 6 | region | categorical | northeast, northwest, southeast, southwest | Valid |
| 7 | charges | numeric (target) | $1,121.87 – $63,770.43 | Valid |

### 4.4 Outliers

All extreme values were kept. `charges` is strongly right-skewed: the mean is $13,279, the median is $9,386 and the maximum is $63,770. The highest charges belong mainly to smokers with a high BMI, so they reflect real cost patterns rather than data errors. Removing them would hide the most expensive group in the data.

### 4.5 Feature engineering

Two grouping variables were added. The original `age` and `bmi` columns were kept as numeric values.

**a) bmi\_category** (WHO adult BMI classes)

| Number | Category | BMI range |
| --- | --- | --- |
| 1 | underweight | below 18.5 |
| 2 | normal | 18.5 – 24.9 |
| 3 | overweight | 25.0 – 29.9 |
| 4 | obese | 30.0 and above |

**b) age\_band**

| Number | Age band | Age range |
| --- | --- | --- |
| 1 | 18–29 | 18 to 29 years |
| 2 | 30–39 | 30 to 39 years |
| 3 | 40–49 | 40 to 49 years |
| 4 | 50–59 | 50 to 59 years |
| 5 | 60–64 | 60 to 64 years |

The final band ends at 64 because the oldest person in the dataset is 64.

## 5. Category Distribution of the Cleaned Data

Sex and region are evenly balanced, while smokers make up about one in five records and over half of all people fall in the obese BMI category. Percentages are of all 1,337 records.

| Number | Variable | Category | Count | Share |
| --- | --- | --- | --- | --- |
| 1 | sex | female | 662 | 49.5% |
| 2 | sex | male | 675 | 50.5% |
| 3 | smoker | no | 1,063 | 79.5% |
| 4 | smoker | yes | 274 | 20.5% |
| 5 | region | northeast | 324 | 24.2% |
| 6 | region | northwest | 324 | 24.2% |
| 7 | region | southeast | 364 | 27.2% |
| 8 | region | southwest | 325 | 24.3% |
| 9 | bmi\_category | underweight | 20 | 1.5% |
| 10 | bmi\_category | normal | 225 | 16.8% |
| 11 | bmi\_category | overweight | 386 | 28.9% |
| 12 | bmi\_category | obese | 706 | 52.8% |
| 13 | age\_band | 18–29 | 416 | 31.1% |
| 14 | age\_band | 30–39 | 257 | 19.2% |
| 15 | age\_band | 40–49 | 279 | 20.9% |
| 16 | age\_band | 50–59 | 271 | 20.3% |
| 17 | age\_band | 60–64 | 114 | 8.5% |

## 6. Summary of Changes

| Number | Action | Records affected | Reason |
| --- | --- | --- | --- |
| 1 | Removed duplicate record | 1 | Avoid double counting |
| 2 | Checked for missing values | 0 | None found |
| 3 | Validated ranges and labels | 0 | All values valid |
| 4 | Reviewed outliers | 0 removed | Genuine high-cost cases |
| 5 | Added `bmi_category` | All 1,337 | Support BMI group comparisons |
| 6 | Added `age_band` | All 1,337 | Support age group comparisons |

## 7. Data Quality Notes

1. **Small groups:** only 20 people are underweight, 25 have four children and 18 have five children. Results for these groups should be read with caution.
2. **Skewed target:** the right skew in `charges` was left as it is. A log transformation is suggested for the modelling stage rather than applied during cleaning.
3. **Sample data:** the dataset is a sample, so its patterns may not hold for other populations.

## 8. Handover and Conclusion

The cleaned dataset is complete, free of duplicates and valid in every column, and is ready for the EDA stage. The raw data was already in good condition: only one duplicate needed removal, and no missing or invalid values were found.

Extreme charges were kept because they represent real high-cost individuals. The two engineered variables, `bmi_category` and `age_band`, make group comparisons clearer. Together, these steps give the EDA and modelling stages a reliable 1,337-record base.
